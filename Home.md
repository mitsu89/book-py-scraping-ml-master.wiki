Welcome to the book-py-scraping-ml-master wiki!
# **Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
# Chapter1
## Chapter 1-2
### 1. bs-kawase.py
- url変更　"https://api.aoikujira.com/index.php?fx"
- code変更　cssセレクタ　"input#f_rate > value" は作動しない。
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

## Chapter1-3
### 1. sel-avocado.py
- code変更   cssセレクタ soup.select("li:nth-of-type(8)")は記述通りのふるまいはしない。
    
      nth-of-type(8)はnoneとなる。　id="fr-list"で4要素、id="ve-list"で５要素の合計を順番にカウントしない。 

      要素数は５までしか存在しない。
       
      nth-of-type(1)は["リンゴ", "ダイコン"]       

      nth-of-type(2)は["ブドウ", "パプリカ"] 

      nth-of-type(3)は["レモン", "ナス"] 

      nth-of-type(4)は["オレンジ", "アボカド"] 

      nth-of-type(5)は["レンコン"] 

    #####  変更前code
        print(soup.select_one("li:nth-of-type(8)").string)
    #####  変更前code
        print(soup.select("li:nth-of-type(4)")[1].string)