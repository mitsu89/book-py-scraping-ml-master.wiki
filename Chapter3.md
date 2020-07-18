## Chapter3-2
1. MySQLについて
-  私の環境では外部接続の設定
- 
 
　　#####  code
     MySQLに接続する --- (※2)
     conn = MySQLdb.connect(
     user='cedar',
     passwd='kujira2019',
     host='192.168.0.4',
     db='test')
   #####