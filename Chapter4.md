**Pythonによるスクレイピング＆機械学習[開発テクニック] サンプルコードの修正点**
## Pandas Dataframe ix[ ]について
- Pythonでは、パッケージpandasのDataFrameのデータスライスの場合、.ixはパンダ0.20.0から既に廃止されています。
- ix[ ] の代替として iloc[ ]を使用