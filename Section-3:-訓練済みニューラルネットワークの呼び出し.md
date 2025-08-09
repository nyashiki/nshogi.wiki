# Section 3: 訓練済みニューラルネットワークの呼び出し

本節では，訓練済みのニューラルネットワークを用いて，局面を評価します．
局面評価を行うことで，思考エンジンが，その局面が有利なのか不利なのか，といった判断を行います．

> [!TIP]
> 思考エンジンにおける局面の評価は，人が将棋を指すときの大局観にあたるものです．
> いくら先読みができても，局面評価が正しくできなければ，先読みの意味がありません．
> そのため，局面の評価は思考エンジンにとって (または人が将棋を指すときも) とても重要な要素です．

はじめに，将棋の局面をニューラルネットワークに入力する方法について説明します．
次に，AlphaZero型の思考エンジンを実装する際に必要となるニューラルネットワークの出力について説明します．
最後に，実際に訓練済みのニューラルネットワークを用いて，局面評価を行います．

## 局面をニューラルネットワークの入力に変換する手法

局面をニューラルネットワークで評価するためには，局面をなんらかの方法で，数値的に表現する必要があります．
また，（本記事では扱いませんが）学習の効率が良くなるため，ニューラルネットワークにとって扱いやすい数値的な表現が好ましいです．

AlphaZeroは， $9\times9$ の盤面の升に対応するplaneに， $C$ 個のチャネルを用いて，盤上の駒，持ち駒，手番を数値的に表現します．

盤上の駒を表現する方法を具体的に説明します．
盤上の先手番の歩を数値的に表現する方法について説明します．
局面は以下のような初期局面とします．

<img width="307" height="310" alt="image" src="https://github.com/user-attachments/assets/6d2d47c2-4057-4ce9-9958-e659386463c8" />

先手番の歩を表現するために，先手番の歩があるところが $1$ ，それ以外が $0$ である次の表現を用います．

<table>
  <tbody>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
  </tbody>
</table>

上記は歩の場合でしたが，この表現を，先手番，後手番それぞれ，駒種ごとに行います．
駒種は，歩，角，飛，香，桂，銀，金，玉，と金，馬，龍，成香，成桂，成銀の１４種類であるため，盤上の駒を表現するために， 先手後手の区別を考慮して， $28$ 個の $9\times 9$ のplaneを使います．

次に持ち駒の表現について説明します．
持ち駒となりうる駒種は，歩，角，飛，香，桂，銀，金の７種類です．
これらと先手後手の区別を考慮した14種類に対して，対応する $9\times 9$ のplaneをそれぞれ１つ用意します．
そして，その駒を $n$ 枚持っているとき， $9\times 9$ のplaneの全ての値が $n$ となるようにします．
例えば，先手が持ち駒の金を $3$ 枚持っているとき，先手の持ち駒の金に対応するplaneは次のようになります．
<table>
  <tbody>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
    <tr><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
  </tbody>
</table>

次に，千日手に対応するため，その局面が何回繰り替えされたかを表示するplaneを $3$ 個用います．
その局面が $1$ 回繰り替えされていたときに，全ての値が $1$ となるplaneが１つ，
$2$ 回繰り返されていたときに，全ての値が $1$ となるplaneが１つ，
$3$ 回繰り返されていたときに，全ての値が $1$ となるplaneが１つの計３つを用います．
なお， $4$ 回繰り返されたとき，ルールから千日手が成立しているため，そのような局面をニューラルネットワークで表現する必要はないゆえ， $4$ 回 (以上) 繰り返されたときの表現は用意されていません．

最後に，現在の手数が $n$ のときに $9\times 9$ のplaneの全ての値が $n$ となるplaneを１つと，現在の手番が先手番のときに $9\times 9$ のplaneの全ての値が $0$ ，後手番のｔきには $9\times 9$ のplaneの全ての値が $1$ となるplaneを１つ用います．

次の表は，以上の内容をまとめたものです．

| 特徴 | planeの数 |
| :-- | --: |
| 手番の盤上の駒 | 14 |
| 相手番の盤上の駒 | 14 |
| 手番の持ち駒 | 7 |
| 相手番の持ち駒 | 7 |
| 局面の繰り返し | 3 |
| 現在の手数 | 1 |
| 現在の手番 | 1 |

現在の手数，相手の手番以外は，過去 $8$ 局面分 (現在の局面も含む) を表現するため，最終的なplaneの数は，
 $(14 + 14 + 7 + 7 + 3) \times 8 + 1 + 1 = 362$ planeです．

## ニューラルネットワークの出力

AlphaZeroは，局面の探索にモンテカルロ木探索 (Monte-Carlo Tree Search; MCTS) を用いています．
MCTSには様々な派生形がありますが，AlphaZeroのMCTSを行うためには，ある局面が与えられたときの，ある合法手が次の一手として選択される確率  (これをPolicyと呼びます) と，その局面の勝率 (これをValueと呼びます) が得られることを前提としています．
そして，それらは，ニューラルネットワークによって予測されています．
つまり，AlphaZeroのMCTSを行うためには，ニューラルネットワークは，与えられた局面での次の一手の確率分布と，その局面の勝率予測を出力することが必須です．

![figure](https://github.com/user-attachments/assets/4f889a73-e4df-4a36-af4e-efc7682bc66b)

## ortクレート，ndarrayクレートの導入

本記事では，訓練済みのニューラルネットワークの評価のために，[ortクレート](https://crates.io/crates/ort)を用います．
ortクレートを用いることで，ONNX形式で保存されたニューラルネットワークの実行を簡単に行うことができます．
そして，ortクレートによってニューラルネットワークを評価する入力を作成するために，[ndarrayクレート](https://crates.io/crates/ndarray)を用います．

```bash
cargo add ortort@2.0.0-rc.10 ndarray
```

なお，本記事では (執筆時点で最新の) 2.0.0-rc.10を使いますが，より安定的なバージョンがリリースされていたら，そちらを使用した方が良いかもしれません．

## Engine構造体の作成．

ニューラルネットワークによる局面の評価を行う前に，思考などを管理する `Engine` 構造体を作成してコードを整理したいと思います．
そして，これまで実装した `usi()`, `isready()`, `usinewgame()`, `position()`, `go()` 関数の実装を `Engine` 構造体に移動します．

```rust
struct Engine {
}

impl Engine {
    fn new() -> Self {
        Self {
        }
    }

    fn usi(&self) {
        println!("id name simple-engine-rs");
        println!("id author nyashiki");
        println!("usiok");
    }

    fn isready(&self) {
        println!("readyok");
    }

    fn usinewgame(&self) {
    }

    fn position(&self, sfen: &str) -> State {
        State::from_sfen(sfen).expect("invalid sfen string.")
    }

    fn go(&self, state: &State) -> Move {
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
}
```

そして，現局面を保持する `state` 変数は， `Engine` 構造体で保持することにします．

```
struct Engine {
    // 現在の局面を保持する変数．
    state: Option<State>,
}

impl Engine {
    fn new() -> Self {
        Self {
            state: None
        }
    }

    fn usi(&self) {
        println!("id name simple-engine-rs");
        println!("id author nyashiki");
        println!("usiok");
    }

    fn isready(&self) {
        println!("readyok");
    }

    fn usinewgame(&self) {
    }

    fn position(&mut self, sfen: &str) {
        self.state = Some(State::from_sfen(sfen).expect("invalid sfen string."))
    }

    fn go(&self) -> Move {
        if let Some(ref state) = self.state {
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
        } else {
            // state変数がまだ設定されていない
            // (`position`関数が呼ばれていない)．
            Move::none()
        }
    }
}
```

## 訓練済みニューラルネットワークの読み込み

まずは訓練済みのニューラルネットワークをダウンロードします．
本記事では，訓練済みのニューラルネットワークとして，nshogiが[世界コンピュータ将棋選手権第35回に使用したモデル](https://github.com/nyashiki/nshogi-engine/releases/tag/competition%2Fwcsc35)を用います．

まずは，モデルをダウンロード (ここでは`wget` コマンドを使いますが，各自が好きな方法でダウンロードしていただいて構いません) し， `simple-engine-rs` に配置します．

```bash
wget https://github.com/nyashiki/nshogi-engine/releases/download/competition%2Fwcsc35/model.onnx
```

それでは実際に訓練済みモデルを読み込んでいきます．
まず，次のuse宣言します．

```rust
use ort::session::Session;
use ort::value::Value;
use ndarray::{Array, Ix4};
```

そして，`Engine`構造体にモデルを保持します．

```rust
struct Engine {
    // 現在の局面を保持する変数．
    state: Option<State>,

    // 局面評価のニューラルネットワーク．
    session: Option<Session>,
}
```

`isready()` 関数でモデルを読み込みます．

```rust
    fn isready(&mut self) {
        // モデルの読み込み．
        let session_result = Session::builder()
            .and_then(|builder| builder.commit_from_file("model.onnx"));

        match session_result {
            Ok(session) => {
                self.session = Some(session);
            }
            Err(e) => {
                // モデルが正常に読み込めなかった．
                panic!("Error: {}", e);
            }
        }

        println!("readyok");
    }
```

ここまでで，エンジンを起動し， `usi` 送信 => `usiok` 受信 => `isready` 送信 => `readyok` 受信ができてれば，正常にモデルを読み込むことができています．

```bash
usi
id name simple-engine-rs
id author nyashiki
usiok
isready
readyok
```

## 訓練済みニューラルネットワークによる局面の評価
