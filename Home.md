Welcome to the jetson-inference wiki!


# [Deploying Deep Learning](https://github.com/dusty-nv/jetson-inference#deploying-deep-learning)

　NVIDIA [DIGITS](https://github.com/NVIDIA/DIGITS)と[Jetson Xavier/TX1/TX2](http://www.nvidia.com/object/embedded-systems.html)のための推論と [deep vision runtime library](https://rawgit.com/dusty-nv/jetson-inference/master/docs/html/index.html)のトレーニングガイドへようこそ。

このレポは、NVIDIA [TensorRT](https://developer.nvidia.com/tensorrt)を使用して、組み込みプラットフォームにニューラルネットワークを効率的に導入し、グラフ最適化、カーネル融合、Jetsonの半精度FP16を使用してパフォーマンスと電力効率を改善します。

画像認識のための[imageNet](https://rawgit.com/dusty-nv/jetson-inference/master/docs/html/index.html)、オブジェクトのローカリゼーションのための[detectNet](https://github.com/dusty-nv/jetson-inference/blob/master/detectNet.h)、セグメンテーションのための[segNet](https://github.com/dusty-nv/jetson-inference/blob/master/segNet.h)などのビジョンプリミティブは、
共用 [tensorNet](https://github.com/dusty-nv/jetson-inference/blob/master/tensorNet.h) objectから継承します。 ライブカメラからのストリーミングやディスクからの画像処理の例が提供されています。 付属のドキュメントについては、[Deep Vision API Reference Specification](https://rawgit.com/dusty-nv/jetson-inference/master/docs/html/index.html) を参照してください。

![](https://raw.githubusercontent.com/dusty-nv/jetson-inference/master/docs/images/deep-vision-primitives.png)

   See [Image Segmentation](https://github.com/dusty-nv/jetson-inference?fbclid=IwAR3s-NcAAUAUpIkmWGCYJmEu7HK6yWvZBE_WgxXKbTjNeZl9MBnccs8cOD0#image-segmentation-with-segnet) models and training guide with aerial drone dataset.   
   Try [Object Detection](https://github.com/dusty-nv/jetson-inference?fbclid=IwAR3s-NcAAUAUpIkmWGCYJmEu7HK6yWvZBE_WgxXKbTjNeZl9MBnccs8cOD0#locating-object-coordinates-using-detectnet) training guide using DIGITS & MS-COCO training dataset.   
   Use [Image Recognition](https://github.com/dusty-nv/jetson-inference?fbclid=IwAR3s-NcAAUAUpIkmWGCYJmEu7HK6yWvZBE_WgxXKbTjNeZl9MBnccs8cOD0#re-training-the-network-with-digits) training guide with DIGITS & ImageNet ILSVRC12 dataset.  
   Check out our next GitHub tutorial, [Deep Reinforcement Learning in Robotics](http://github.com/dusty-nv/jetson-reinforcement).   
   Jetson AGX Xavier Developer Kit and JetPack 4.1 EA is [now available](https://news.developer.nvidia.com/nvidia-jetson-agx_xavier-developer-kit-now-available/) and supported in the repo.  

>空中無人機データセットを使用した画像セグメンテーションモデルとトレーニングガイドを参照してください。  
> DIGITS＆MS-COCOトレーニングデータセットを使用して、Object Detectionトレーニングガイドを試してください。  
> DIGITSおよびImageNet ILSVRC12データセットを使用した画像認識トレーニングガイドを使用してください。  
>次のGitHubチュートリアル「ロボットの深い強化学習」をチェックしてください。  
> Jetson AGX Xavier Developer KitとJetPack 4.1 EAが利用可能になり、レポでサポートされます。  

note: this branch is verified against the following BSP versions for Jetson AGX Xavier and Jetson TX1/TX2: 
             > Jetson AGX Xavier - JetPack 4.1 DP EA / L4T R31.0.2 aarch64 (Ubuntu 18.04 LTS) inc. TensorRT 5.0 RC
             > Jetson AGX Xavier - JetPack 4.0 DP EA / L4T R31.0.1 aarch64 (Ubuntu 18.04 LTS) inc. TensorRT 5.0 RC
             > Jetson TX2 - JetPack 3.3 / L4T R28.2.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 4.0
             > Jetson TX1 - JetPack 3.3 / L4T R28.2 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 4.0
             > Jetson TX2 - JetPack 3.2 / L4T R28.2 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 3.0 
             > Jetson TX2 - JetPack 3.1 / L4T R28.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 3.0 RC 
             > Jetson TX1 - JetPack 3.1 / L4T R28.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 3.0 RC 
             > Jetson TX2 - JetPack 3.1 / L4T R28.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 2.1
             > Jetson TX1 - JetPack 3.1 / L4T R28.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 2.1
             > Jetson TX2 - JetPack 3.0 / L4T R27.1 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 1.0
             > Jetson TX1 - JetPack 2.3 / L4T R24.2 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 1.0
             > Jetson TX1 - JetPack 2.3.1 / L4T R24.2.1 aarch64 (Ubuntu 16.04 LTS)



## Table of Contents

- [DIGITS Workflow](https://github.com/kaiyuryozin/jetson-inference/wiki/1.-DIGITS-Workflow)  
- [System Setup](https://github.com/kaiyuryozin/jetson-inference/wiki/2.System-Setup)  
- [Building from Source on Jetson](https://github.com/kaiyuryozin/jetson-inference/wiki/3.Building-from-Source-on-Jetson)  
- [Classifying Images with ImageNet](https://github.com/kaiyuryozin/jetson-inference/wiki/4.Classifying-Images-with-ImageNet)  
  + [Using the Console Program on Jetson]()  
  + [Running the Live Camera Recognition Demo]()  
  + [Re-training the Network with DIGITS]()  
  + [Downloading Image Recognition Dataset]()  
  + [Customizing the Object Classes]()  
  + [Importing Classification Dataset into DIGITS]()  
  + [Creating Image Classification Model with DIGITS]()  
  + [Testing Classification Model in DIGITS]()  
  + [Downloading Model Snapshot to Jetson]()  
  + [Loading Custom Models on Jetson]()  
- [Locating Object Coordinates using DetectNet](https://github.com/kaiyuryozin/jetson-inference/wiki/5.Locating-Object-Coordinates-using-DetectNet)  
  + [Detection Data Formatting in DIGITS]()  
  + [Downloading the Detection Dataset]()  
  + [Importing the Detection Dataset into DIGITS]()  
  + [Creating DetectNet Model with DIGITS]()  
  + [Testing DetectNet Model Inference in DIGITS]()  
  + [Downloading the Model Snapshot to Jetson]()  
  + [DetectNet Patches for TensorRT]()  
  + [Processing Images from the Command Line on Jetson]()  
  + [Multi-class Object Detection Models]()  
  + [Running the Live Camera Detection Demo on Jetson]()  
- [Image Segmentation with SegNet](https://github.com/kaiyuryozin/jetson-inference/wiki/6.Image-Segmentation-with-SegNet)  
  + [Downloading Aerial Drone Dataset]()  
  + [Importing the Aerial Dataset into DIGITS]()  
  + [Generating Pretrained FCN-Alexnet]()  
  + [Training FCN-Alexnet with DIGITS]()  
  + [Testing Inference Model in DIGITS]()  
  + [FCN-Alexnet Patches for TensorRT]()  
  + [Running Segmentation Models on Jetson]()  

## 推奨システム要件

トレーニングGPU：Maxwell、Pascal、またはVoltaベースのGPU（理想的には少なくとも6GBのビデオメモリを搭載）
                         オプションでAWS P2/P3インスタンスまたはMicrosoft Azure Nシリーズ
                         Ubuntu 14.04 x86_64またはUbuntu 16.04 x86_64。

展開：JetPack 4.0 DP EAを搭載したJetson Xavier開発キット（Ubuntu 18.04 aarch64）。
                         Jetson TX2 Developer Kit（Jet Pack 3.0以降）（Ubuntu 16.04 aarch64）。
                         Jetson TX1 Developer Kit（Jet Pack 2.3以降）（Ubuntu 16.04 aarch64）