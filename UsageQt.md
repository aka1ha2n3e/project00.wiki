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


## 1. 基本的なコア機能（QtCoreモジュール）
* QString: テキスト操作を行うクラス。
   * QString::arg(): 文字列のフォーマット処理。
   * QString::toUpper(): 小文字を大文字に変換。

* QFile: ファイル操作を扱うクラス。
  * QFile::open(): ファイルを開く。
  * QFile::readAll(): ファイル全体を読み込む。

* QTimer: タイマー処理を提供。
  * QTimer::start(): タイマーを開始。
  * QTimer::timeout: タイマーがタイムアウトしたときのシグナル。

* QDateTime: 日時を扱うクラス。
  * QDateTime::currentDateTime(): 現在の日時を取得。
  * QDateTime::toString(): 日時をフォーマット文字列として変換。


## 2. GUI構築（QtWidgetsモジュール）
* QMainWindow: メインウィンドウの構造を提供。
  * QMainWindow::setCentralWidget(): メインエリアにウィジェットをセット。

* QPushButton: ボタンを作成するクラス。
  * QPushButton::setText(): ボタンのラベルを設定。
  * QPushButton::clicked: ボタンがクリックされたときのシグナル。

* QLabel: テキストや画像を表示するためのラベル。
  * QLabel::setText(): ラベルにテキストを設定。
  * QLabel::setPixmap(): ラベルに画像を設定。

* QLineEdit: テキスト入力フィールド。
  * QLineEdit::text(): 入力されたテキストを取得。
  * QLineEdit::setPlaceholderText(): プレースホルダテキストを設定。

* QTableWidget: 表形式のデータを表示するためのウィジェット。
  * QTableWidget::setRowCount(): 行数を設定。
  * QTableWidget::setItem(): セルにデータを設定。


## 3. ネットワーク処理（QtNetworkモジュール）
* QNetworkAccessManager: HTTPリクエストを処理するクラス。
  * QNetworkAccessManager::get(): GETリクエストを送信。
  * QNetworkAccessManager::post(): POSTリクエストを送信。

* QNetworkReply: ネットワークからの応答を処理。
  * QNetworkReply::readAll(): サーバーからの応答データを取得。

* QTcpSocket: TCPソケット通信を扱うクラス。
  * QTcpSocket::connectToHost(): ホストに接続。
  * QTcpSocket::write(): ソケットにデータを書き込む。

## 4. データベース操作（QtSqlモジュール）
* QSqlDatabase: データベース接続を管理するクラス。
  * QSqlDatabase::addDatabase(): 新しいデータベース接続を作成。
  * QSqlDatabase::open(): データベースを開く。

* QSqlQuery: SQLクエリを実行するクラス。
  * QSqlQuery::exec(): SQL文を実行。
  * QSqlQuery::next(): 結果セットの次の行に移動。

* QSqlTableModel: テーブルデータをモデルとして提供。
  * QSqlTableModel::setTable(): テーブル名を設定。
  * QSqlTableModel::select(): データを取得。

## 6. グラフィックス描画（QtGuiモジュール）
* QPainter: カスタム描画を行うクラス。
  * QPainter::drawRect(): 四角形を描画。
  * QPainter::drawText(): テキストを描画。
* QImage: 画像データを扱うクラス。
  * QImage::load(): 画像ファイルを読み込む。
  * QImage::save(): 画像データを保存。
* QPixmap: 高速な画像表示を提供。
  * QPixmap::scaled(): 画像のスケールを変更。

## 7. スレッド処理（QtConcurrentモジュール）
* QThread: スレッドを扱うクラス。
  * QThread::start(): スレッドを開始。
  * QThread::run(): 実行する処理を定義。
* QtConcurrent::run(): 任意の関数を非同期で実行。
