## TensorFlow について
1. TensorFlow version2.1.0 で　古いversionのプログラムを実行方法
- tensorflowの代わりにtensorflow.compat.v1 を importし　tf.disable_v2_behavior()

##### code 
    # import tensorflow as tf  --使用しない
    import tensorflow.compat.v1 as tf
    tf.disable_v2_behavior()

２． tensorflow.example.tutorials.mnist を使う方法(現在のバージョンでは使用できないが、以下の手順で使用可能になる。)
- まず、Tensorflowのgithubページへアクセスし、ファイルをどこでもいいのでダウンロードして解凍します。:https://github.com/tensorflow/tensorflow 
- tensorflow-masterというフォルダがあるので、そのなかのtensorflow-master\tensorflow\examples\場所に、tutorialsというフォルダがあります。
- このturorialsというフォルダをフォルダごと/Users/[username]/.pyenv/anaconda3-2020.02/envs/venv/lib/python3.7/site-packages/tensorflow_core/examplesの中にコピーします。

## Keras について
1. TensorFlow version2.1.0 で　古いversionのプログラムを実行方法
- 下記コードを参照
##### code 
