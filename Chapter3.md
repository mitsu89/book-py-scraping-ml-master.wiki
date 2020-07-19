**Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
## Chapter3-2
1. MySQLについて
-  私の環境では外部接続の設定
-  MySQL Driverは　mysql.connectorを使用
　　
##### codeは以下の通り
     import mysql.connector as MySQLdb
     MySQLに接続する --- (※2)
     conn = MySQLdb.connect(
     user='cedar',
     passwd='kujira2019',
     host='192.168.0.4',
     db='test')
 