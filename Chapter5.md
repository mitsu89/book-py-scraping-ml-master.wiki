## TensorFlow について
1. TensorFlow version2.1.0 で　古いversionのプログラムを実行するには
- tensorflowの代わりにtensorflow.compat.v1をimport

##### code 
   import tensorflow as tf
   import tensorflow.compat.v1 as tf
   tf.disable_v2_behavior()