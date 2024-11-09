# 概要
コーディング関連のツール

# 動機
エディタ標準のも存在するけど環境が変わるとまた設定しなおす必要がある．

# できること
* clang-tidy
    * 構文チェックしてくれる
    * 静的解析ツール
* clang-format
    * 書式をインデントやスタイルに合わせてくれる

# 使い方
## 入手
* windows
1. LLVMをダウンロード/セットアップ
1. binを環境変数にいれる

* linux
```sh
sudo apt install clang-format clang-tidy
```

## 設定方法
### vscode
* clang-format
    1. vscodeの拡張機能にc/c++extention packを入れる
    1. .vscodeというフォルダが無ければ作りsettings.json を作成
    1. 例)"clang-format.executable": "/Program Files/LLVM/bin/clang-format.exe",

* clang-tidy  
    不明

## 実行
### VSCode
* clang-format
1. コードを選択してshift+alt+fで実行.

### Shell
* clang-format
~~~sh
# フォルダ内のhppファイルすべてに実行
clang-format -i *.hpp
# フォルダ内のcppファイルすべてに実行
clang-format -i *.cpp

# # ディレクトリに含まれるファイルを含めてフォルダ内のhppファイルすべてに実行
clang-format -i */*.hpp
# ディレクトリに含まれるファイルを含めてフォルダ内のcppファイルすべてに実行
clang-format -i */*.cpp
~~~

* clang-tidy  
~~~sh
# フォルダ内のhppファイルすべてに実行
clang-tidy *.hpp
# フォルダ内のcppファイルすべてに実行
clang-tidy *.cpp
~~~