---
title: amd板卡拼接异常记录
date: 2026-11-12
tags: [ffmpeg,amd]
draft: false
---

# 视频拼接中出现问题
```
AMA.VPI.HDMA.ama_hwupload@0x7f023c007840:{189316} hwupload:: dma frame response failed (ret=-10)
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: can't get empty frame buffer, timeout occurs
Nov 12 10:45:15 localhost.localdomain sh[186404]: [AVHWFramesContext @ 0x7f023c00d780] vpi_processor_process_frame_list failed, error=SW_ERR(-10)(-10)
Nov 12 10:45:15 localhost.localdomain sh[186404]: [hwupload_ama @ 0x7f023c007840] Failed to upload frame, error=SW_ERR(-542398533)
Nov 12 10:45:15 localhost.localdomain sh[186404]: [fc#0 @ 0x2114dfc0] Error requesting a frame from the filtergraph: Generic error in an external library
Nov 12 10:45:15 localhost.localdomain sh[186404]: [fc#0 @ 0x2114dfc0] Error sending frames to consumers: Generic error in an external library
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: unable to allocate buffer from buffer pool
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: buffer config failed
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: can't get empty frame buffer, timeout occurs
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: unable to allocate buffer from buffer pool
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: buffer config failed
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: can't get empty frame buffer, timeout occurs
Nov 12 10:45:15 localhost.localdomain sh[186404]: [ERROR] AMA.VPI..hwupld_thread:{189316} hwupload:: unable to allocate buffer from buffer pool
```

## 错误排查
- 第 1 行：AMA ffmpeg 分支里的 `hwupload_ama` 滤镜把一帧提交给 VPE 上传，等 DMA 完成响应，
  `ret` 就是这次等待的返回码；
- 第 2 行：外层 VPI 调用 `vpi_processor_process_frame_list()` 返回同一个 -10。
  `SW_ERR(-10)(-10)` 是 AMA 的包装宏：**第一个括号是 VPI 返回码，第二个是底层原始码**；
- 第 3 行起：滤镜把错误往上传，filtergraph 归类为 "external library" 错误；
- 最后一行：上传线程反复等不到**空 buffer**（池已不可用），每 30s 刷一次同样的日志。

##  从 ret 号查到含义

日志只给了数字（如 `ret=-10`），**含义要从板上 SDK 的头文件里拿**。VPI 的错误码统一定义在
`/opt/amd/ama/ma35/include/vpi/vpi_types.h`，查的顺序是：
日志里的 API 名 → 该 API 的返回类型 → 枚举定义

### 2.1 日志已经给出失败的 API 名，直接去 SDK 头文件里搜：
```bash
grep -rn "vpi_processor_process_frame_list" /opt/amd/ama/ma35/include | head
# include/vpi/vpi_api.h:109: VpiRet vpi_processor_process_frame_list(VpiProcHandle handle, VpiFrm * in, VpiFrm ** out);
```
关键是返回类型 `VpiRet`。

### 2.2 按类型名找枚举定义，把数字翻译成名字：

```bash
grep -rn "VPI_ERR_" /opt/amd/ama/ma35/include/vpi/vpi_types.h | sed -n '1,25p'
# 1067: VPI_ERR_SW           = -1
# 1075: VPI_ERR_TRY_AGAIN    = -9
# 1076: VPI_ERR_WAIT_TIMEOUT = -10
```


### 2.3 相邻返回码对照（用来判断"是不是这一类问题"）

| 值 | 名字 | 含义 | 本次日志是否出现 |
|---|---|---|---|
| -1 | VPI_ERR_SW | 通用软件错误 | 否 |
| -2 | VPI_ERR_SYSTEM | 系统错误 | 否 |
| -3 | VPI_ERR_WRONG_STATE | 状态机异常（句柄已坏/重复初始化） | 否 |
| -5 | VPI_ERR_OPTION | 选项不支持 | 否 |
| -6 | VPI_ERR_PARAM | 参数非法（分辨率/格式等） | 否 |
| -8 | VPI_ERR_DEVICE_TASK | 设备任务失败 | 否 |
| -9 | VPI_ERR_TRY_AGAIN | 可重试（通常是背压） | 否 |
| **-10** | **VPI_ERR_WAIT_TIMEOUT** | **等 VPE 完成超时** | **14 行，全部** |

内存不足是另一组常量（`VPI_ERR_NO_MEM = VPI_DRIVER_START - 1`，见同一头文件 1213 行起），
数值是很大的负数，与 -10 相差很远 —— 把 -10 读成"显存/内存不足"是误判。

## 如何确定错误点
在处理视频时，一般会认为时视频流出现问题，但是却忽略了音频流的问题
所以处理时 可以先去掉音频，只处理视频，使用相同的视频处理命令和流程，缩小问题范围，确定是视频流出现问题

## 最后如果时音频流出现问题
那就单独处理音频流，最后在对视频流和音频流中合并，合并过程中会出现音频视频不同步的问题
这就需要单独讨论，不同步时因为音频问题导致，需要补充还是调整