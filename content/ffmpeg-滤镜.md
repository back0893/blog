---
title: ffmpeg-滤镜
date: 2026-11-05
tags: [ffmpeg]
draft: false
---

## 滤镜
-filter_complex 作为处理复杂的特效滤镜，多进多出，
-vf 视频滤镜参数，单进单出，用于处理当个视频流 

维度|-vf / -filter:v|-filter_complex
|:--|:--|:--|
图类型|Simple filtergraph|Complex filtergraph
输入流|隐式「当前这一路视频」，只能 1 路|[0:v]、[1:a]… 显式指定，任意多路
输出流|隐式 1 路，自动送给编码器|用 [xxx] 打标签，可多路输出
链结构|一条串行链，, 分隔|多条链，; 分隔，能分叉、汇合
是否需要 -map|不需要|通常需要​ -map "[out]"
能处理的流|仅视频（音频对应 -af）|视频、音频一起，可跨流
典型场景|缩放、裁剪、旋转、调色、降帧|画中画、分屏、拼接、混音、多路合成、一进多出


## -filter_complex
[输入流或标记名]滤镜参数[临时标记名];[输入流或标记名]滤镜参数[临时标记名]…

```
./ffmpeg -i input.mp4 -i logo.png -filter_complex "[1:v]scale=176:144[logo];[0:v][logo]overlay=x=0:y=0" -map "[out]" -map 0:a -c:a copy output.mp4
```
从上述命令可以看出，将logo.png的图像流缩放为176×144的分辨率，然后定义一个临时标记名logo，最后将缩放后的图像[logo]铺在输入的视频input.mp4的视频流[0：v]的左上角。

## -vf
"参数，参数..."
```
ffmpeg -i in.mp4 -vf "scale=1280:720,fps=30" -c:a copy out.mp4
```
逗号表示「上一步的输出直接喂给下一步」，输入输出都是隐式的那一路视频