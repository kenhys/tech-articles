---
title: "hazkey-communityをDebian unstableでビルドする方法"
emoji: "🍥"
type: "tech"
topics: ["Debian", "Linux"]
published: true
---

# はじめに

Linuxディストリビューションにおける日本語入力のデファクトスタンダードといえば(個人的には)Mozcだと思いますが、最近Mozc以外の選択肢も色々出てきているようです。

あまり日本語入力界隈に詳しくなくても、HazkeyやKarukan、Meltypeといった名前を目にすることがあります。

そこで、実際にいくつか試してみることにしました。試す基準はDebian unstableで使えるかどうか、です。

# Karukan

KarukanについてはRustの環境を用意しないといけないもののビルドに特に難しいところはありませんでした。
ただし、Rustの依存が多いので、Debianのお作法でパッケージ化するのはしんどそうです。

* https://github.com/togatoga/karukan
* https://github.com/riq0h/karukan (fork版)

ちなみに、Ctrl+Hが使えなかったので、フィードバックしてとりこんでもらいました。 
なお、本家とそのfork版のどちらが自分に向いているかはまだ十分な評価ができていません。

# Hazkey

* https://github.com/7ka-Hiira/hazkey
* https://github.com/presire/hazkey-community

Hazkeyのforkとしてhazkey-communityというものがあるようなので、そちらを試してみました。

まず必要な関連パッケージをインストールしておきます。

```
sudo apt-get install -y \
               binutils-gold libicu-dev libcurl4-openssl-dev libedit-dev \
               libsqlite3-dev libncurses-dev libpython3-dev libxml2-dev libstdc++-14-dev zip
sudo apt-get install swiftlang-dev
```

swiftlangをインストールしないといけないのがしんどいですね。
macOS向けの日本語入力アプリが出自のようなので、それをLinuxに持ってくるとなると
Linuxでは扱いにくくなるのは仕方がなさそうです。

ビルドするだけなら、コンテナで作業するのが良さそうです。

ただし、Debian unstableでビルドしようとする時には、一つ気をつけないといけないことがあります。

hazkey-communityはリリース版ではビルドする事ができません。少なくとも6.2.3-1ではまともにビルドできません。

唯一の回避策は、デバッグ版でビルドすることです。つまり、次のような感じで-DCMAKE_BUILD_TYPEを指定します。

```
mkdir -p build
cd build
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ..
ninja -j $(nproc)
```

hazkey-community自体の問題ではなくtoolchainの問題のようなのですが、こういうのはあまり踏み抜きたくないやつですね。

# swiftの既知の不具合に関する補足

どうやら最適化周りの既知の不具合を踏んでしまったようです。

[swiftlang: swift-frontend crashes in SIL memory lifetime verifier with -O -whole-module-optimization](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156764)
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156764

調べてみたところ、swift 6.4.0以降では修正されているようです。
特に強いこだわりがないなら、swiftlyなどでより新し目のswiftを使ってビルドするというのでも良いかもしれません。

# 最後に

Debian unstableでhazkey-communityをビルドする方法について紹介しました。

しばらくはあれこれ試しつつ、入力体験がよさげなやつを探してみようかと思います。
