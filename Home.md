Welcome to the book-py-scraping-ml-master wiki!
# **Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの改善点**
## Chapter 1-2
### 1. bs-kawase.py
- url変更　"https://api.aoikujira.com/index.php?fx"
- 下記変更
     ##### 変更前code
         任意のデータを抽出 --- (※1)
         jpy = soup.select_one("jpy").string
         print("usd/jpy=", jpy.string)
         jpy_list = soup.select("input#f_rate > value"). xxxxx.py
     ##### 変更後code
         jpy_list = soup.select("input#f_rate")
         print(jpy_list)
         for jpy in jpy_list:
             print("usd/jpy=", jpy["value"])