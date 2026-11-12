---
title: amd板卡拼接异常记录
date: 2026-11-12
tags: [ffmpeg,amd]
draft: false
---
# 视频拼接修改

**V1（单进程）**

```
ExecConcatV1
 └─ concatArgsConvertV1 → 一条 ffmpeg
     -i src0  -i src1  -i src2
     filter_complex: [0:v]子链[v0]; [1:v]子链[v1]; [2:v]子链[v2]; [0:a]aformat[a0]; ...
                     [v0][a0][v1][a1][v2][a2]concat=n=3:v=1:a=1[vc][ac]; [vc]format,hwupload_ama[vout]
     -map [vout] -map [ac] -c:v h264_ama -g 60 -c:a aac
     → 直接 out.mp4
```

**V2（新增，两阶段多进程）**

```
ExecConcatV2
 ├─ 阶段1: concatArgsConvertV2Phase1 → N 条 ffmpeg（每段独立）
 │    -i src0
 │    filter_complex: [0:v]子链→h264_ama 硬编 [vout]; [0:a]aformat[aout]
 │    -map [vout] -map [aout] -c:v h264_ama -g 250 -pix_fmt yuv420p -c:a aac
 │    → tempDirPath/seg_000000.mp4（中间媒体）
 │
 ├─ 阶段2: concatArgsConvertV2Phase2 → 一条 ffmpeg
 │    -i seg_0 -i seg_1 -i seg_2
 │    filter_complex: [0:v]hwdownload_ama[v0]; [1:v]hwdownload_ama[v1]; ...
 │                    [v0][0:a][v1][1:a][v2][2:a]concat=n=3:v=1:a=1[vc][ac]; [vc]format=yuv420p,hwupload_ama[vout]
 │    -map [vout] -map [ac] -c:v h264_ama -g 250 -c:a aac
 │    → 直接 out.mp4
```

拆分因为amd板卡在fps>50时，会报错，通告frame buffer 获取失败，所以修改为v2拼接，使用中间参数+concat 滤镜，其中步骤二的concat 滤镜，只作为拼接，不进行编码。
为什么不使用concat demuxer？因为容器拼接 dts等问题处理和兼容性问题，最终还是需要重新编码解决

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
而且这个异常非常诡异
head.mp4 是一个头视频，只有5s
body.mp4 是一个主体视频，长度为10min

## 拼接顺序
1. head body 正常
2. body head 异常 出现上面的提示
3. body head head 正常

非常诡异，完成无法解释
只能通过实验发现，只能认为驱动问题，在长-短视频拼接时，申请的空间有问题，导致最后空间不足，导致拼接失败

## 解决
通过实验发现`lookahead_depth` 在较低水平时，拼接正常，通过配置-g=2*fps 来添加i帧时，拼接成功

## 猜想
因为lookahead_depth+i帧 降低预测帧，降低了空间使用，将使用的空间降低，满足了拼接需求。
