# 概要
クロスプラットフォーム対応のUIフレームワーク

# 特徴 
* MacOS/Windows/Linuxで使用可能
* 高度なGUI構築が可能でデスクトップアプリ開発に向いている。
* ファイル操作・ネットワーク通信・スレッド管理などの機能も豊富

# 開発環境について
* 使用するなら「Qt Creator」というIDEでの開発が便利そう
* VS Codeの拡張機能としても設定あり

***

# 代表的なライブラリ関数
### QString: テキスト操作を行うクラス。
* QString::arg(): 文字列のフォーマット処理。
* QString::toUpper(): 小文字を大文字に変換。

### QFile: ファイル操作を扱うクラス。
* QFile::open(): ファイルを開く。
* QFile::readAll(): ファイル全体を読み込む。

### QTimer: タイマー処理を提供。
* QTimer::start(): タイマーを開始。
* QTimer::timeout: タイマーがタイムアウトしたときのシグナル。

### QDateTime: 日時を扱うクラス。
* QDateTime::currentDateTime(): 現在の日時を取得。
* QDateTime::toString(): 日時をフォーマット文字列として変換。