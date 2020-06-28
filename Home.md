Welcome to the book-py-scraping-ml-master wiki!
# **Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
## Chapter 1-2
1. bs-kawase.py
- url変更　"https://api.aoikujira.com/index.php?fx"
- 次の部分は抽出できない
    ### code
        任意のデータを抽出 --- (※1)
        jpy = soup.select_one("jpy").string
        print("usd/jpy=", jpy.string)
        jpy_list = soup.select("input#f_rate > value"). xxxxx.py
