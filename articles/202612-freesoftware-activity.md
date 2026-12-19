---
title: "My Free Software Activities in December 2026"
emoji: "🪔"
type: "tech"
topics: ["Debian"]
published: false
---

### 12月のハイライト

### 12月の活動記録

* 12/2
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156106
    * mesa: 26.2.8-1に更新したところ、budgie-desktopが起動しなくなったのでフィードバックした。GNOMEは起動する。なのでデスクトップ環境次第。
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156140
    * gtk3: mesaの問題をGTK3側でもバックポートして修正してもらいたいのでフィードバックした
* 12/4
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1150813
    * mozc: RMの状況について確認するメールを投げておいた
* 12/5
  * aklomp-base64: 0.6.0-1をアップロードした
  * groonga: 16.1.8+dfsg-1をアップロードした
  * groonga-normalizer-mysql: 1.3.1-1をアップロードした
* 12/6
  * https://github.com/7ka-Hiira/hazkey/pull/31
    * hazkey: Ctrl+Hの別修正にかんするフィードバックをした
  * https://github.com/presire/hazkey-community/pull/3
    * hazkey-community: Ctrl+Hで削除できるようにフィードバックした hazkey側には別のPRがでていることも知った
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1152726
    * uim: ppc64elでftbfsとあるが1:2.0.0-2では解消しているので閉じた
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156510
    * uim: 32bit環境でftbfsが発生しているのでフィードバックした
  * https://github.com/uim/sigscheme/pull/36
    * sigscheme: 32bit環境サポートをフィードバックした
* 12/8
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156764
    * swiftlang: リリース版でクラッシュしてしまうのでフィードバックした
* 12/9
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156764
    * swiftlang: パッチをバックポートして問題が解消していることを確認してフィードバックした
* 12/10
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1143708
    * swiftlang: linux/scc.hが削除された件についてフィードバックした
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1154034
    * swiftlang: c2y-extensionsに関してフィードバックした
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1156764
    * swiftlang: パッチの添付漏れがあったので追加で投げておいた
  * https://github.com/rvm/rvm/pull/5696
    * rvm: actions/staleを適用する提案を投げた
* 12/11
  * https://github.com/rvm/rvm/issues/5621
  * https://github.com/rvm/rvm/issues/5636
    * rvm: 新リリースに関するフィードバックをした
* 12/14
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157560
    * mozc: uimとmozcが循環参照で移行できなくなっているのでbritneyでforce-hint設定するように依頼した
* 12/15
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157651
    * bazel-bootstrap: bazelでビルドできなくなっているのでフィードバックした
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157713
    * libgrpc-java: nettyとの組み合わせで問題が発生しているようなのでフィードバックしておいた
* 12/16
  * https://salsa.debian.org/debian/uim/-/merge_requests/51
    * uim: apparmorのプロファイルに関するレビューを実施した
  * gr-framework: 0.73.30+dfsg-1をアップロードした
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157713#12
    * libgrpc-java: MR!3でも問題が解決することをフィードバックした
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157651#15
    * bazel-bootstrap: grpc-java MR!3でも問題が解決することをフィードバックした
* 12/17
  * https://salsa.debian.org/debian/uim/-/merge_requests/51
    * uim: apparmorのプロファイルの扱いについて相談
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157958
    * rrdtool: FTBFSが32bitでなくても発生するのでフィードバックした
  * https://salsa.debian.org/rrdtool-team/rrdtool/-/merge_requests/7
    * rrdtool: FTBFSを修正するためのフィードバックをした
  * https://salsa.debian.org/rrdtool-team
    * rrdtool-team: メンテナンス状況のテコ入れをしたいのでRequest accessを出してみた。DebianのRRDtoolチームって現在3名しかいなくて、かつBerndさんは積極的にメンテナンスはしないと明言していた( https://salsa.debian.org/rrdtool-team/rrdtool/-/merge_requests/6 )
* 12/19
  * https://github.com/rvm/rvm/pull/5699
    * rvm: approveされているのにマージされていないのでマージしておいた
  * https://github.com/rvm/rvm/pull/5696
    * rvm: stale化するフィードバックのPRを更新した
  * https://github.com/rvm/rvm/pull/5702
    * rvm: issue templateが機能していないのでフォームに切り替えるフィードバックをした
  * rvm:  各種修正済み等のissueを閉じて回った
  * https://mentors.debian.net/package/dillo/
    * dillo: 3.3.0-4のスポンサーアップロードをした
