---
title: "My Free Software Activities in November 2026"
emoji: "🪔"
type: "tech"
topics: ["Debian"]
published: false
---

### 11月のハイライト

11月は、パッケージの問題をあれこれ直していました。
dh-bazelの開発進捗をDebian勉強会で発表したりしたのも印象的な出来事でした。

これまでMozc一辺倒だったのですが、karukanを試してみたりもしました。
癖で短く変換してしまいがちなので、ハマると変換体験がよろしくないことになりがちなのは、
もうしばらく使い込んでみるとまた違った印象を受けるようになるのかもしれないと感じています。

### 11月の活動記録

* 11/1
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1152726
    * uim: RCバグに関してMRだしていることをフィードバックした
  * 11月Debian勉強会の資料を修正した
  * olekさんにbazel-buildtoolsのリポジトリをbazel-team配下にtransferするように依頼
* 11/5
  * Debian勉強会資料作成
* 11/6
  * https://github.com/Tatakinov/ninix-kagari/pull/15
    * ninix-kagari: busy loopの問題をフィードバックした
* 11/7
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153208
    * groonga: Multi-Arch: sameの不具合を修正して、16.1.5+dfsg-1をアップロードした
* 11/8
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=967462
    * growl-for-linux: GTK2からGTK3に移行させるパッチを適用して延命した
* 11/10
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153551
    * bazel-buildtools: dfsgレビューで指摘された点を修正して10.2.0-1をアップロードした。
* 11/11
  * https://github.com/togatoga/karukan/pull/154
    * karukan: Ctrl+Hで変換キャンセル処理出来ない問題をフィードバックした
* 11/12
  * https://salsa.debian.org/debian/uim/-/merge_requests/47
    * uim: ppc64el環境でビルドできない問題をフィードバックした
* 11/13
  * aklomp-base64: 0.5.3-1をアップロードした
* 11/15
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1150813
    * ftp.d.o: mozcのarmhfやi386バイナリがまだアーカイブに残っているので削除依頼のバグをreopenしておいた
* 11/17
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153081
    * deskflow: 再現しなくなったということなのでバグをクローズした
* 11/19
  * https://github.com/rvm/rvm/pull/5682
    * rvm: 3.3.14,3.4.13,4.0.10をインストールできるようにフィードバックした
* 11/21
  * https://slide.rabbit-shocker.org/authors/kenhys/tokyodebian-dh-bazel-202611/
    * Debian勉強会でdh-bazelの進捗について発表した
  * https://lists.debian.org/debian-bazel/2026/11/msg00007.html
    * dh-bazelに関するフィードバックを求める投稿を投げておいた
  * https://github.com/aklomp/base64
    * https://github.com/aklomp/base64/pull/161 に関して個別に作者にフィードバックした。Security Policyが設定されていないと報告が面倒だな。
* 11/22
  * ウェブサイトのコンテンツの再構築実施
  * aklomp-base64: 懸念事項に関して個別にフィードバック
* 11/23
  * sentencepiece: 0.2.3-1をアップロードしておいた
* 11/28
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1155626
    * adduser 3.160のリグレッションについてフィードバックした
* 11/30
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1150813
    * mozc: RMリクエストで指摘されたBuild-Dependsでの指摘事項を修正して3.33.6133+ds1-0.3をアップロードした
  * https://salsa.debian.org/debian/mozc
    * mozc: salsa CIの問題を修正した
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1155626
    * adduser: バグ報告に対する返信きていたので、再度フィードバックした。REUSE_IDS=yesでも動作はするが、弊害あるしな
