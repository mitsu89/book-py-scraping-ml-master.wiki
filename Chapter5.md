**Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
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
    import tensorflow as tf
    # from keras.datasets import mnist     ---> tf.keras.datasets.mnist
    # from keras.models import Sequential  ---> ff.keras.models.Sequential()
    # from keras.layers.core import Dense, Dropout, Activation
    #                                      ---> tf.keras.layers.Dense()
    #                                      ---> tf.keras.layers.Activation()
    #                                      ---> tf.keras.layers.Dropout()
    # from keras.optimizers import Adam    ---> tf.keras.optimizers.Adam()
    # from keras.utils import np_utils     ---> tf.keras.utils

2. keras-mnist.py
- Epoch 10回実行されない。
- (* 6)で引数　epochs=10がぬけているので、追加

##### code
          # データで訓練 --- (※5)	
          hist = model.fit(
              X_train, y_train,
              epochs=10)