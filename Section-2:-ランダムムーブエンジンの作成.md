# Section 2: ランダムムーブエンジンの作成

本節では，USIプロトコルに則ってコマンドを受け取り，思考開始の合図でランダムな指し手を１つ返す，USIエンジンを作成します．
なお，USIプロトコルの詳細については次の外部資料をご参照ください：[USIプロトコルとは](https://shogidokoro2.stars.ne.jp/usi.html)

## 実装するUSIコマンドの紹介

USIエンジンとして必須のコマンドは以下の通りです．

- `usi` コマンド
    - USIエンジンが起動して最初に渡されるコマンドです．
    - エンジンの名前，作者，そして設定可能なオプションを，エンジンが出力します．
    - 一通り上記の出力が終わったら，`usiok`を出力します．
- `isready` コマンド
    - エンジンが準備完了したか確認するコマンドです．
    - このコマンドを受け取ってから，時間のかかる初期化など (e.g., 大きなメモリの確保) を行うことが多いです．
    - 準備が完了したら，`readyok`を出力します．
- `usinewgame` コマンド
    - 対局開始を示すコマンドです．
- `position` コマンド
    - 現在の局面を設定するコマンドです．
    - 現在の局面のsfen表記を用いて，`position <sfen表記>`で渡されます．
    - 平手初期局面の場合には， 通常，`position startpos`と渡されます．
- `go` コマンド
    - 現在の局面で思考を開始するコマンドです．
    - 次の一手が決まったら，その手のsfen表記を用いて，`bestmove <sfen表記>`を出力します．
    - なお，投了の際には`bestmove resign`を，宣言勝ちの際には`bestmove win`を出力します．
- `quit` コマンド
    - エンジンを終了するコマンドです．

> [!CAUTION]
> 思考中に`stop`コマンドが渡された場合は，即座に思考を中止し，その時点での`bestmove`を出力すべきですが，本記事ではAlphaZero型の思考エンジンを実装するところに注目するため，`stop`コマンドは取り扱いません．なお、`stop`コマンド対応の際には、当然ですがエンジンが思考中に`stop`コマンドを受け取れる必要があるため、`stop`コマンドを受け取るメインスレッドと思考用のスレッドを分けるマルチスレッド化が必須になると思われます。

参考まで，エンジンの起動から，初手２六歩 (sfen表記で2g2f) を指すまでのシーケンス図は以下の通りです．

```mermaid
sequenceDiagram
    participant GUI as GUIなど
    participant Engine

    GUI->>Engine: usi
    Engine-->>GUI: id name <エンジンの名前>
    Engine-->>GUI: id author <エンジンの作者>
    Engine-->>GUI: usiok

    GUI->>Engine: isready
    Engine-->>GUI: readyok

    GUI->>Engine: usinewgame

    GUI->>Engine: position startpos
    GUI->>Engine: go

    Engine-->>GUI: bestmove 2g2f
```

### USIコマンドの受け取り

まずは先述のコマンドを受け取るだけの処理を実装します．

```rust
use std::io::{self, BufRead};

fn main() -> io::Result<()> {
    let stdin = io::stdin();

    for line in stdin.lock().lines() {
        let line = line?;
        let line = line.trim();

        match line {
            "usi" => {
            }
            "isready" => {
            }
            "usinewgame" => {
            }
            _ if line.starts_with("position") => {
            }
            _ if line.starts_with("go") => {
            }
            "quit" => break,
            _ => {
                println!("Unknown command: {}", line);
            }
        }
    }

    Ok(())
}
```

`position` コマンドと `go` コマンドについては，通常さらに文字列が続くため，文字列の先頭の一致で判定しています．
`position` コマンドでは， 先述の通り，現在の局面も併せて入力されます．
`go` コマンドでは，持ち時間も併せて入力されます．

ここまでの実装で，`cargo run`でプログラムを実行すると，`usi`, `isready`, `usinewgame`, `position`, `go`と入力した場合には何も表示されず，`quit`でプログラムが終了するはずです．また，これら以外の文字列，例えば `aaaaa` を入力すると，`Uknown command: aaaaa` と出力されるはずです．

それでは，それぞれのコマンドに対応する処理を行う部分を実装していきます．
まずは， `usi` コマンドの処理を行う部分を実装します．
関数 `usi()` を作成し， `usi`コマンドを受け取ったときにこの関数を呼ぶようにします．
そして `usi()` 関数の中では， `id name <エンジンの名前>` および `id author <エンジンの作者>` を出力し，最後に `usiok` を出力するようにします．
本記事では，エンジンの名前は `simple-engine-rs`，そして私はハンドルネームが `nyashiki` なので，

```
id name simple-engine-rs
id author nyashiki
usiok
```

と出力するようにします．
関数 `usi()` の実装は以下のようになります．

```rust
fn usi() {
    println!("id name simple-engine-rs");
    println!("id author nyashiki");
    println!("usiok");
}
```
