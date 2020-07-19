**Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
## Chapter2-2
1.selenium chromedriverの導入と注意点
-  conda　conda-forgeでinstall　chromedriverのversionはchromeのversionと合わせる。
-  chromedrivierのPATHを設定しなければならにので,Programごとにcodeで設定
-  selenium の各プログラで 最後にbrowser.quit()がない場合、  
何回も繰り返し実行するとprocessが残り、Chrome自体が起動しなくなるので注意

## Chapter2-5
1. everday-kawase.py
-  Chapter1 bs-kawase.py で求めたデータをjson.dumps
-  上記をjson.loadsしてからは、本書のプラグラムの通り。