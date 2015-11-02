# Cpp_SpeedyTextReader

## このソースの簡単な説明

* テキストデータ読込み時の速度とメモリ使用量を抑えた読込みクラスです。
* 学習用とノウハウのTips用として作成しています。

## なぜ作ったのか？

* テキストファイルを読み込む際に以下の問題があった
** 全ファイル内容を一度にメモリに確保した場合、ファイル内容によっては膨大なメモリを消費する
** メモリ確保に時間が掛かってしまったり、確保に失敗して読み込めなかったりする場合がある
** 結果読込み速度に難が生じる

* そのため、以下のようなクラスを作成しようと考えた
** 全内容を確保せず、一行ベースで取得し、メモリの使用量を抑える
** 低レベルベースの高速で動作することの出来るユーティリティクラス

## 簡単な使い方

* CSpeedTextReaderクラスを親クラスとし、継承した先で使用します
    * CallbackGetTextLineをオーバーライドし、取得した文字列の解析は継承クラス側に書き込みます
    * コンストラクタで「読込みファイルパス」を指定し、Read()を実行することで読込みを開始します

* Read後一行読み込む度にCallbackGetTextLineが呼ばれます
    * SplitTextLine()もしくはSplitTextLine_Safe()で分割文字で区切ったパラメータを取得できます
    * 取得したパラメータを適宜型変換するなどして用いてください

## コードサンプル
`aaaaaaa`
`aaaaaaa`
`aaaaaaa
 
 class Hoge : public CSpeedyTextReader
 {
     Hoge(...);
     virtual Hoge();
 
     virtual CallbackGetTextLine(
         char cTextLineBuf,
         const int iTextLineLength,
         const int iTextLineCount
         );
 };
 



