# Section 2: ランダムムーブエンジンの作成

本節では，USIプロトコルに則ってコマンドを受け取り，思考開始の合図でランダムな指し手を１つ返す，ランダムムーブのUSIエンジンを作成します．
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

`quit` コマンドが入力されたら，コマンドを受け取るルーブを終え，プログラムを終了します．

ここまでの実装で，`cargo run`でプログラムを実行すると，`usi`, `isready`, `usinewgame`, `position`, `go`と入力した場合には何も表示されず，`quit`でプログラムが終了するはずです．また，これら以外の文字列，例えば `aaaaa` を入力すると，`Uknown command: aaaaa` と出力されるはずです．

### コマンドに対応する処理の実装

それでは，それぞれのコマンドに対応する処理を行う部分を実装していきます．
まずは， `usi` コマンドの処理を行う部分を実装します．
関数 `usi()` を作成し， `usi`コマンドを受け取ったときにこの関数を呼ぶようにします．
そして `usi()` 関数の中では， `id name <エンジンの名前>` および `id author <エンジンの作者>` を出力し，最後に `usiok` を出力するようにします．
本記事では，エンジンの名前は `simple-engine-rs`，そして著者はGitHub idが `nyashiki` なので，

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

次に， `isready` コマンドに対応する関数 `isready()` も用意します．
現時点では特に準備するものがないため，処理が空で良いですが，準備完了の `readyok` は出力するようにします．


```rust
fn isready() {
    println!("readyok");
}

```

同様に，関数 `usinewgame()` も用意します．

```rust
fn usinewgame() {
}
```

次に，現在の局面を受け取る `position` コマンドに対応する処理を実装します．
こちらもこれまでと同様， `position()` 関数を用意します．
この関数は，局面を表すsfen文字列を受け取り，対応する局面を表現するnshogiライブラリの`State`構造体を出力します．

ファイルの先頭で `use nshogi::state::State` とし， `State` と簡潔に書けるようにしておきます．

```rust
use nshogi::state::State;
```

nshogiライブラリの `State` では， `from_sfen()` 関数でsfen文字列から `State` 構造体を構築することができます．
`from_sfen()` 関数は `Result` 型を出力し，無効なsfen文字列が渡されたときにはエラーを発生させるため， `expect()` 関数でエラーがないことを確認しておきます．

```rust
fn position(sfen: &str) -> State {
    State::from_sfen(sfen).expect("invalid sfen string.")
}
```

ここまでの全体のコードは以下の通りです．

```rust
use std::io::{self, BufRead};
use nshogi::state::State;

fn usi() {
    println!("id name simple-engine-rs");
    println!("id author nyashiki");
    println!("usiok");
}

fn isready() {
    println!("readyok");
}

fn usinewgame() {
}

fn position(sfen: &str) -> State {
    State::from_sfen(sfen).expect("invalid sfen string.")
}

fn main() -> io::Result<()> {
    let stdin = io::stdin();

    // 現在の局面を保持する変数．
    let mut state: Option<State> = None;

    for line in stdin.lock().lines() {
        let line = line?;
        let line = line.trim();

        match line {
            "usi" => usi(),
            "isready" => isready(),
            "usinewgame" => usinewgame(),
            _ if line.starts_with("position") => {
                // line変数の先頭9文字は，`position ` (空白を含む) のため，
                // sfen文字列は，line変数の9文字目以降から始まる．
                if line[9..].starts_with("startpos") {
                    // `startpos` から始まる場合は，そのまま渡す．
                    state = Some(position(&line[9..]));
                } else if line[9..].starts_with("sfen") {
                    // `sfen` から始まる場合は， `sfen `以降のものを渡す．
                    state = Some(position(&line[14..]));
                }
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

最後に， `go` コマンドに対応する処理を実装します．
こちらも，関数 `go()` を用意し，その関数で対応します．

`go` コマンドに対しては， `position` コマンドで受け取った現在の局面に対して，次の一手をsfen表記で出力する必要があります．
そこで，関数 `go()` は，現在の局面を受け取り，次の一手を返す関数とします．

本節では，ルールに違反しない手 (合法手) をランダムで１つ出力することを目標としています．
そこで，次の手順で，その目標を達成します．

1. 合法手を全て列挙する．
2. 手順1. で列挙した中から，ランダムで１つ選ぶ．

合法手の列挙には， `State` 構造体に実装されている， `generate_legal_moves()` 関数を利用できます．

```rust
let legal_moves = state.generate_legal_moves();
```

この `legal_moves` からランダムに一つ選ぶために， `rand` crateを利用します．

`cargo add rand` で追加し，ファイルの先頭に以下を追加します．

```rust
use rand::seq::IndexedRandom;
use rand::rng;
```

`rand` crateを利用し， 合法手のリストである `legal_moves: Vec<Move>` 変数から1つ取り出すには，

```rust
let mut rng = rng();
legal_moves.choose(&mut rng);
```

とすることで実現できます．

合法手が1つもない場合などのエラーハンドリングなども実装すると， `go()` 関数は次のようになります．

```rust
fn go(state: &State) -> Move {
    let mut rng = rng();

    // 合法手を列挙．
    let legal_moves = state.generate_legal_moves();

    // ランダムに1手選択．
    if let Some(random_move) = legal_moves.choose(&mut rng) {
        random_move.clone()
    } else {
        // 合法手がない．
        Move::none()
    }
}
```

これで， `go()` 関数を呼ぶことでランダムに１手選択することができます．

USIプロトコルでは，これをsfen表記で表示し， `bestmove` コマンドで出力する必要があります．
nshogiライブラリの `Move` 構造体は， `nshogi::io::ToSfen` トレイトを用いて， `Move::to_sfen()` 関数でsfen表記にすることができます．

以上のことから，ランダムムーブで動作するエンジン全体のコードは以下のようになります．

```rust
use std::io::{self, BufRead};

use rand::seq::IndexedRandom;
use rand::rng;

use nshogi::state::State;
use nshogi::types::Move;
use nshogi::io::ToSfen;

fn usi() {
    println!("id name simple-engine-rs");
    println!("id author nyashiki");
    println!("usiok");
}

fn isready() {
    println!("readyok");
}

fn usinewgame() {
}

fn position(sfen: &str) -> State {
    State::from_sfen(sfen).expect("invalid sfen string.")
}

fn go(state: &State) -> Move {
    let mut rng = rng();

    // 合法手を列挙．
    let legal_moves = state.generate_legal_moves();

    // ランダムに1手選択．
    if let Some(random_move) = legal_moves.choose(&mut rng) {
        random_move.clone()
    } else {
        // 合法手がない．
        Move::none()
    }
}

fn main() -> io::Result<()> {
    let stdin = io::stdin();

    // 現在の局面を保持する変数．
    let mut state: Option<State> = None;

    for line in stdin.lock().lines() {
        let line = line?;
        let line = line.trim();

        match line {
            "usi" => usi(),
            "isready" => isready(),
            "usinewgame" => usinewgame(),
            _ if line.starts_with("position") => {
                // line変数の先頭9文字は，`position ` (空白を含む) のため，
                // sfen文字列は，line変数の9文字目以降から始まる．
                if line[9..].starts_with("startpos") {
                    // `startpos` から始まる場合は，そのまま渡す．
                    state = Some(position(&line[9..]));
                } else if line[9..].starts_with("sfen") {
                    // `sfen` から始まる場合は， `sfen `以降のものを渡す．
                    state = Some(position(&line[14..]));
                }
            }
            _ if line.starts_with("go") => {
                if let Some(ref s) = state {
                    let next_move = go(&s);
                    println!("bestmove {}", next_move.to_sfen());
                } else {
                    // state変数がまだ設定されていない
                    // (`position`コマンドが呼ばれていない)．
                    println!("state is not set yet.");
                }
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

ここまで実装したエンジンの実行バイナリを，将棋エンジンのGUIとして公開してくださっている [将棋所](https://shogidokoro2.stars.ne.jp/index.html) 様や [ShogiHome](https://sunfish-shogi.github.io/shogihome/) 様の思考エンジンとして登録することで，ランダムムーブのエンジンとして動作するはずです．