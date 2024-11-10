# 概要


# 動機

# できること

# 使い方

## プラグイン
### インストール
```sh
cd ~\.local\share\nvim\plugged

git clone # 欲しいプラグインのURL

vi ~\.config\nvim\init.vim
```

### 設定
詳細はプラグインのページを参照
```vim
call plug#begin('~/.local/share/nvim/plugged')
Plug '作成者名/プロジェクト名(URLのプラグイン固有部分)'
call plug#end()
```

```vim
:PlugInstall
```

# 参考