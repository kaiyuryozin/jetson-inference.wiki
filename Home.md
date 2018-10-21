Welcome to the jetson-inference wiki!


# ディープラーニングの導入

NVIDIA [DIGITS](https://github.com/NVIDIA/DIGITS)と[Jetson　Xavier/TX1/TX2](http://www.nvidia.com/object/embedded-systems.html)のための推論と [deep vision runtime library](https://rawgit.com/dusty-nv/jetson-inference/master/docs/html/index.html)のトレーニングガイドへようこそ。

このレポは、NVIDIA TensorRTを使用して、組み込みプラットフォームにニューラルネットワークを効率的に導入し、グラフ最適化、カーネル融合、Jetsonの半精度FP16を使用してパフォーマンスと電力効率を改善します。

画像認識のためのimageNet、オブジェクトのローカリゼーションのためのdetectNet、セグメンテーションのためのsegNetなどのビジョンプリミティブは、共有テンソルネットオブジェクトから継承します。 ライブカメラからのストリーミングやディスクからの画像処理の例が提供されています。 付属のドキュメントについては、Deep Vision APIリファレンス仕様を参照してください。