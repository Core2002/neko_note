# Artificial Intelligence

## 前提摘要

### 网络问题

> ⚠ 警告：如果您处于网络受限的国家或地区，请首先参阅 [网络配置篇章](./operations.md#huggingface)。

### 相关仓库

AI 笔记选择 .ipynb 而不是 Markdown：

- 文字说明、代码与执行结果保存在同一文档中，阅读时无需在多个文件之间跳转。
- 单元格可以单独执行，修改后重跑即可更新结论，笔记可验证、可复现，不会停留在静态描述。
- 输出由执行直接产生并随文件保存，避免手工复制结果造成的不一致与抄录错误。
- 支持 Markdown 与代码混排，既保留写作的自由度，又能随时交互实验。
- 适合边实验边记录的渐进式整理，迭代过程与最终结论都能完整保留。
- 文件本身就是可运行的示例，便于后续复用和二次验证。
- GitHub 等平台可直接渲染，阅读者无需本地环境即可查看结果。

因此这部分内容单独维护在仓库：[Core2002/AI-Notebook](https://github.com/Core2002/AI-Notebook)。

## TensorFlow to ONNX

```bash
pip install tensorflow
pip install -U tf2onnx

python -m tf2onnx.convert --opset 16 --tflite facenet_512.tflite --output facenet_512.tflite.onnx
```

## ONNX to NCNN

[NCNN](https://github.com/Tencent/ncnn)安装过程略

```bash
# onnx2ncnn [onnxpb] [ncnnparam] [ncnnbin]
pip install pnnx
./onnx2ncnn facenet_512.tflite.onnx facenet_512.tflite.onnx.ncnn.parm facenet_512.tflite.onnx.ncnn.bin
```

## ControlNet 插件安装范例

前提：你要将 AI 绘画的 WebUI 更新到最新版本

将<https://github.com/Mikubill/sd-webui-controlnet>仓库中的内容拉取到 WebUI 文件目录下 extensions 文件夹内

也可以直接下载 zip

下载该网站下的内容<https://huggingface.co/lllyasviel/ControlNet/tree/main/annotator/ckpts>，将其放到插件目录下的 annotator 下的 ckpts 目录

下载<https://huggingface.co/webui/ControlNet-modules-safetensors/tree/main>下的模型到插件目录下的 models 目录

现在你的 ControlNet 已经安装完毕

具体使用教程推荐 B 站视频<https://www.bilibili.com/video/BV1W>

> 来自 <https://zhuanlan.zhihu.com/p/607139523>  

## 提示词

```text
rori,full body shot,([cute:taiwan:0.5] girl,masterpeice,High detail RAW color photo, best quality, photograph,realistic),holding gun,m4a1,(6 years old),bright,petite,loli,sunglasses,mafia,underworld \(ornament\), 

Negative prompt: (((deformed))), blurry, bad anatomy, disfigured, poorly drawn face, mutation, mutated, (extra_limb), (ugly),(bad_prompt:0.8), (poorly drawn hands), fused fingers, messy drawing,anime,ugly,fat,small face, low quality,grayscale,watermark 

Steps: 32, Sampler: Euler a, CFG scale: 12, Seed: 1368638829, Face restoration: CodeFormer, Size: 512x768, Model hash: 990f4a980b, Model: 0.5(RealisticRori_v1.0_RealisticRori_v1.0_148688) + 0.5(chilloutmix_Ni), Clip skip: 2 
```

```text
rori,amine,doll,([cute:taiwan:0.5] girl,masterpeice,High detail RAW color photo, best quality, photograph,realistic),(6 years old),bright eyes,brown eyes,petite,loli,hanfu-3000,full body shot,hand on railing, railing, wood railing, trees,cherry blossoms, flower,looking away, pink flower 

Negative prompt: (((deformed))), blurry, bad anatomy, disfigured, poorly drawn face, mutation, mutated, (extra_limb), (ugly),(bad_prompt:0.8), (poorly drawn hands), fused fingers, messy drawing,anime,ugly,fat,small face, low quality,grayscale,watermark,looking at viewer, 

Steps: 32, Sampler: Euler a, CFG scale: 12, Seed: 2873750764, Face restoration: CodeFormer, Size: 768x512, Model hash: 990f4a980b, Model: 0.5(RealisticRori_v1.0_RealisticRori_v1.0_148688) + 0.5(chilloutmix_Ni), Clip skip: 2 
```
