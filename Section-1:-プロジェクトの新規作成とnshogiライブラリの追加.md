# Section 1: プロジェクトの新規作成とnshogiライブラリの追加

> [!WARNING]
> Rustの開発環境は構築済みであるとします．

## プロジェクトの新規作成

本記事では，`simple-engine-rs`というプロジェクトを新規作成し，そこにAlphaZero型の思考エンジンを実装していきます．

何はともあれ，まず`simple-engine-rs`を作成しましょう．

> [!NOTE]
> 好きな名前で作成していただいても構いません．
> その場合には，本記事の`simple-engine-rs`の部分を，各自で作成したプロジェクト名に置き換えてください．

```bash
cargo new simple-engine-rs
```

無事に作成できていれば，`cargo run`で次のように表示されるはずです．

```bsah
$ cargo run
Hello, world!
```

## nshogiライブラリの追加

次に，`simple-engine-rs`プロジェクトに，nshogiライブラリを追加します．
ライブラリ追加のために以下のコマンドを使用します．

```bash
cargo add nshogi --git https://github.com/nyashiki/nshogi --rev 8919de46bfc91d02607520bff4c6f607de453d00
```

無事に追加できていれば，`cargo run`で次のように表示されるはずです．

```bsah
$ cargo run
Hello, world!
```

まだ思考エンジンとしてのコードを何も書いていないので，デフォルトの`Hello, world!`が表示されています．

ここまで出来ていれば，section 1の内容は完了です．


