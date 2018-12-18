## Welcome ##

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

### インストール ###

* リポジトリのチェックアウト

```
#!sh

cd ~/
git clone git@bitbucket.org:hattorix0/.emacs.d.git
```

* サブモジュールの初期化

```
#!sh

cd ~/.emacs.d
git submodule init
git submodule update
```

### バイトコンパイル ###

インストールの項を行うことで、動作するようになります。
事前にバイトコンパイルを行うと、起動を高速化させることができます。

* バイトコンパイル

```
#!sh

cd ~/.emacs.d
cd elisp/anything && make; cd ../..
cd elisp/auto-complete && git submodule init && git submodule update && make byte-compile; cd ../..
cd elisp/js2-mode && make; cd ../..
cd elisp/magit && make; cd ../..
cd elisp/popwin && make; cd ../..
cd elisp/yasnippet && rake compile; cd ../..
emacs -Q -batch -f batch-byte-compile elisp/coffee-mode/coffee-mode.el
emacs -Q -batch -f batch-byte-compile elisp/init-loader/init-loader.el
emacs -Q -batch -f batch-byte-compile elisp/*.el
load_path=
for d in `find elisp elpa -maxdepth 1 -type d`
do
  load_path="${load_path} -L $d"
done
emacs -Q ${load_path} -batch -f batch-byte-compile inits/*.el
emacs -Q ${load_path} -batch -f batch-byte-compile init.el
```
Have fun!