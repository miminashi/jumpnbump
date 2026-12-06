# Jump 'n Bump

[English](README.md) | 日本語

![スクリーンショット](/dist/screenshot.png "スクリーンショット")

家族みんなで遊べるゲームです。ふわふわのかわいいウサギになって、
ほかのウサギの頭の上に飛び乗りましょう。

ゲームを起動するとまずメニュー画面になります。参加するプレイヤーはそれぞれ
木の切り株を飛び越えてプレイエリアに入り、そのまま右へ歩いてください。
するとアリーナに入ります。目的は、ほかのウサギの頭に飛び乗ることです……

Jump 'n Bump はもともと Brainchild Design による DOS 用のゲームでした。
GPL ライセンスでオープンソース化されたあと SDL に移植され、さらに SDL2 に
移植されました。

## 操作方法

操作キーはキーボード配列に依存しません。AZERTY や Dvorak など、どの配列を
使っていても、キーは QWERTY 配列での位置に割り当てられます。

**QWERTY** キーボードでの操作は次のとおりです。

- A、W、D で Dot を操作
- ←、↑、→ で Jiffy を操作（スペースキーでもジャンプできます）
- J、I、L で Fizz を操作
- 4、8、6 で Mijji を操作（テンキー）

ジョイスティックも使えます（メインの軸とボタン 1 を使います）。

- F10 でフルスクリーンを切り替え
- ESC でゲームを終了
- F12 でゲームを閉じて終了

## 追加レベル

追加のレベルは
[Brainchild Design](http://www.brainchilddesign.com/games/jumpnbump/levels/levels1.html)
のウェブサイトで公開されています。
`jumpnbump -dat levelname.dat` で起動できます。

## ネットワーク対戦

Jump 'n Bump はネットワーク越しにマルチプレイできます。次のコマンドを使います。

プレイヤー 1：`jumpnbump -server 1`
プレイヤー 2：`jumpnbump -connect <プレイヤー1のIPアドレスまたはホスト名>`

ファイアウォールで tcp/11111 番ポートを開けておく必要があります。

3 人目と 4 人目のプレイヤーには `-server 2` と `-server 3` を追加できます。
`-dat level.dat` を使う場合は、全員が同じレベルを指定してください。

## ビルド方法

Jump 'n Bump をビルドするには、SDL2、SDL2_mixer、SDL2_net の開発用
ライブラリと、BZip2、Zlib が必要です。

Debian や Ubuntu では、次のコマンドでインストールできます。

```
sudo apt install build-essential pkg-config libsdl2-dev libsdl2-mixer-dev libsdl2-net-dev libbz2-dev zlib1g-dev
```

`make` を実行するとゲーム本体がビルドされます。システム全体にインストール
するには、root 権限か sudo で `make install` を実行してください。インストール
先のパスは、`Makefile` の先頭で定義されている Make 変数で変更できます。

## ライセンス

Jump 'n Bump は GNU General Public License バージョン 2、または（あなたの
選択により）それ以降のバージョン（GPL-2.0+）のもとで配布されています。
クレジットについては AUTHORS ファイルを参照してください。
