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
また，（本記事では学習については扱いませんが）学習の効率が良くなるため，ニューラルネットワークにとって扱いやすい数値的な表現が好ましいです．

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
AlphaZeroは，この方法で局面を３次元の数値表現に変換し，これをニューラルネットワークの入力としています．

## ニューラルネットワークの出力

AlphaZeroは，局面の探索にモンテカルロ木探索 (Monte-Carlo Tree Search; MCTS) を用いています．
MCTSには様々な派生形がありますが，AlphaZeroのMCTSを行うためには，ある局面が与えられたときの，ある合法手が次の一手として選択される確率  (これをpolicyと呼びます) と，その局面の勝率 (これをvalueと呼びます) が得られることを前提としています．
そして，それらは，ニューラルネットワークによって予測されています．
つまり，AlphaZeroのMCTSを行うためには，ニューラルネットワークは，与えられた局面での次の一手の確率分布と，その局面の勝率予測を出力することが必須です．

![main](https://github.com/user-attachments/assets/5d2e60f9-c265-4813-8f41-1af8c941b34c)


## ortクレート，ndarrayクレートの導入

本記事では，訓練済みのニューラルネットワークの評価のために，[ortクレート](https://crates.io/crates/ort)を用います．
ortクレートを用いることで，ONNX形式で保存されたニューラルネットワークの実行を簡単に行うことができます．
また，ニューラルネットワークへの入力を作成するために，[ndarrayクレート](https://crates.io/crates/ndarray)を用います．

```bash
cargo add ortort@2.0.0-rc.10 ndarray
```

なお，本記事では (執筆時点で最新の) 2.0.0-rc.10を使いますが，より安定的なバージョンがリリースされていたら，そちらを使用した方が良いかもしれません．

## Engine構造体の作成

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

```rust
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
本記事では，訓練済みのニューラルネットワークとして，nshogiが[第35回世界コンピュータ将棋選手権に使用したモデル](https://github.com/nyashiki/nshogi-engine/releases/tag/competition%2Fwcsc35)を用います．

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
    let model = include_bytes!("../model.onnx");
    let session_result = Session::builder()
        .and_then(|builder| builder.commit_from_memory(model.as_ref()));

    match session_result {
        Ok(session) => {
            self.session = Some(session);
        }
        Err(e) => {
            // モデルを正常に読み込めなかった．
            panic!("Error: {}", e);
        }
    }

    println!("readyok");
}
```

ここまでで，エンジンを起動し， `usi` 送信 => `usiok` 受信 => `isready` 送信 => `readyok` 受信ができていれば，正常にモデルを読み込むことができています．

```bash
usi
id name simple-engine-rs
id author nyashiki
usiok
isready
readyok
```

## ニューラルネットワークへの入力の作成

先述のように，局面をニューラルネットワークで評価するためには，局面を数値表現に変換する必要があります．
局面から，その数値表現を得るためには，nshogiライブラリの `nshogi::ml::make_feature_vector()` 関数を利用することができます．
この関数は，第１引数に現在の局面，第２引数に現在の対局に関する設定（最大手数など），第３引数に抽出する特徴量 (e.g., 盤上の手番の歩) のリストを指定します．

まずは，第３引数に指定する特徴量のリストを定義します．
先程ダウンロードした訓練済みモデルは，先述のAlphaZeroと多少異なった方法で３次元の数値表現に変換しています．
１つ１つの解説を記すと煩雑になってしまうので，それぞれの要素がどのような特徴量を抽出しているかはrustdocをご参照ください．


```rust
use nshogi::ml::FeatureType;

impl Engine {
    // (snip)

    fn feature_types() -> &'static [FeatureType; 93] {
        &[
            FeatureType::MY_PAWN, // 盤上の手番の歩．
            FeatureType::MY_LANCE,
            FeatureType::MY_KNIGHT,
            FeatureType::MY_SILVER,
            FeatureType::MY_GOLD,
            FeatureType::MY_KING,
            FeatureType::MY_BISHOP,
            FeatureType::MY_ROOK,
            FeatureType::MY_PRO_PAWN,
            FeatureType::MY_PRO_LANCE,
            FeatureType::MY_PRO_KNIGHT,
            FeatureType::MY_PRO_SILVER,
            FeatureType::MY_PRO_BISHOP,
            FeatureType::MY_PRO_ROOK,
            FeatureType::OP_PAWN, // 盤上の相手の歩．
            FeatureType::OP_LANCE,
            FeatureType::OP_KNIGHT,
            FeatureType::OP_SILVER,
            FeatureType::OP_GOLD,
            FeatureType::OP_KING,
            FeatureType::OP_BISHOP,
            FeatureType::OP_ROOK,
            FeatureType::OP_PRO_PAWN,
            FeatureType::OP_PRO_LANCE,
            FeatureType::OP_PRO_KNIGHT,
            FeatureType::OP_PRO_SILVER,
            FeatureType::OP_PRO_BISHOP,
            FeatureType::OP_PRO_ROOK,
            FeatureType::MY_STAND_PAWN1, // 手番の持ち駒の歩が1枚以上か．
            FeatureType::MY_STAND_PAWN2,
            FeatureType::MY_STAND_PAWN3,
            FeatureType::MY_STAND_PAWN4,
            FeatureType::MY_STAND_PAWN5,
            FeatureType::MY_STAND_PAWN6,
            FeatureType::MY_STAND_LANCE1,
            FeatureType::MY_STAND_LANCE2,
            FeatureType::MY_STAND_LANCE3,
            FeatureType::MY_STAND_LANCE4,
            FeatureType::MY_STAND_KNIGHT1,
            FeatureType::MY_STAND_KNIGHT2,
            FeatureType::MY_STAND_KNIGHT3,
            FeatureType::MY_STAND_KNIGHT4,
            FeatureType::MY_STAND_SILVER1,
            FeatureType::MY_STAND_SILVER2,
            FeatureType::MY_STAND_SILVER3,
            FeatureType::MY_STAND_SILVER4,
            FeatureType::MY_STAND_GOLD1,
            FeatureType::MY_STAND_GOLD2,
            FeatureType::MY_STAND_GOLD3,
            FeatureType::MY_STAND_GOLD4,
            FeatureType::MY_STAND_BISHOP1,
            FeatureType::MY_STAND_BISHOP2,
            FeatureType::MY_STAND_ROOK1,
            FeatureType::MY_STAND_ROOK2,
            FeatureType::OP_STAND_PAWN1,
            FeatureType::OP_STAND_PAWN2,
            FeatureType::OP_STAND_PAWN3,
            FeatureType::OP_STAND_PAWN4,
            FeatureType::OP_STAND_PAWN5,
            FeatureType::OP_STAND_PAWN6,
            FeatureType::OP_STAND_LANCE1,
            FeatureType::OP_STAND_LANCE2,
            FeatureType::OP_STAND_LANCE3,
            FeatureType::OP_STAND_LANCE4,
            FeatureType::OP_STAND_KNIGHT1,
            FeatureType::OP_STAND_KNIGHT2,
            FeatureType::OP_STAND_KNIGHT3,
            FeatureType::OP_STAND_KNIGHT4,
            FeatureType::OP_STAND_SILVER1,
            FeatureType::OP_STAND_SILVER2,
            FeatureType::OP_STAND_SILVER3,
            FeatureType::OP_STAND_SILVER4,
            FeatureType::OP_STAND_GOLD1,
            FeatureType::OP_STAND_GOLD2,
            FeatureType::OP_STAND_GOLD3,
            FeatureType::OP_STAND_GOLD4,
            FeatureType::OP_STAND_BISHOP1,
            FeatureType::OP_STAND_BISHOP2,
            FeatureType::OP_STAND_ROOK1,
            FeatureType::OP_STAND_ROOK2,
            FeatureType::BLACK, // 先手番か．
            FeatureType::WHITE,
            FeatureType::CHECK, // 王手されているか．
            FeatureType::NO_MY_PAWN_FILE, // 手番の歩がない列はどこか．
            FeatureType::NO_OP_PAWN_FILE,
            FeatureType::PROGRESS,
            FeatureType::PROGRESS_UNIT,
            FeatureType::MY_DRAW_VALUE,
            FeatureType::OP_DRAW_VALUE,
            FeatureType::MY_DECLARATION_SCORE,
            FeatureType::OP_DECLARATION_SCORE,
            FeatureType::MY_PIECE_SCORE,
            FeatureType::OP_PIECE_SCORE
        ]
    }
}
```

この関数を用いて，後述する `config` を用意すれば，入力は次のように作れます．

```rust
let input: Array<f32, Ix4> =
    Array::from_shape_vec(
        (1, 93, 9, 9),
        nshogi::ml::make_feature_vector(
            &state,
            &config,
            Engine::feature_types()
        )
    ).unwrap();
```

次に，対局の設定を管理する `StateConfig` を `Engine` 構造体に保持します．

```rust
use nshogi::state_config::StateConfig;

struct Engine {
    // 現在の局面を保持する変数．
    state: Option<State>,

    // 対局の設定を保持する変数．
    config: StateConfig,

    // 局面評価のニューラルネットワーク．
    session: Option<Session>,
}

impl Engine {
    fn new() -> Self {
        let mut config = StateConfig::new();
        config
            .set_max_ply(512) // 最大手数．
            .set_black_draw_value(0.5) // 引き分け点数．
            .set_white_draw_value(0.5);

        Self {
            state: None,
            config: config,
            session: None,
        }
    }

    // (snip)
}
```

最後に， `go()` 関数の中で局面からニューラルネットワークの入力に変換を実行しましょう．

```rust
impl Engine {
    // (snip)

    fn go(&self) -> Move {
        if let Some(ref state) = self.state {
            let input: Array<f32, Ix4> =
                Array::from_shape_vec(
                    (1, 93, 9, 9),
                    nshogi::ml::make_feature_vector(
                        &state,
                        &self.config,
                        Engine::feature_types()
                    )
                ).unwrap();

            // 試しに`input`をデバッグ出力．
            println!("{:?}", input);

            // (snip)
    }
}
```

次のようなものが出力されたら成功です．

```bash
[[[[0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]],

  [[1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]],

  [[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]],

  ...,

  [[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
   [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]],

  [[0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5]],

  [[0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
   [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5]]]], shape=[1, 93, 9, 9], strides=[7533, 81, 9, 1], layout=Cc (0x5), const ndim=4
```

確認ができたら，デバッグ用の出力は削除しておきましょう．


## 訓練済みニューラルネットワークによる局面の評価

本節の最後に，このニューラルネットワークの出力のpolicy (だけ，valueはまだ不使用) を用い， policyが最大の手を指すエンジンを作成します．これまでに作成した，訓練済みニューラルネットワークを読み込んだortのSessionと，ニューラルネットワークの入力により，実現することができます．

まずは，ort Sessionに局面の数値表現であるinputを入力し，出力を得ます．

```rust
fn go(&mut self) -> Move {
    if let Some(ref state) = self.state {
        let input: Array<f32, Ix4> =
            Array::from_shape_vec(
                (1, 93, 9, 9),
                nshogi::ml::make_feature_vector(
                    &state,
                    &self.config,
                    Engine::feature_types()
                )
            ).unwrap();
        if let Some(session) = &mut self.session {
            // inputをort Sessionの入力用に変換．
            let input = Value::from_array(input).unwrap();
            // inputを与えて推論実行．
            let outputs = session.run(ort::inputs!["input" => input]).unwrap();
            
            // 出力のpolicyを取得．
            let policy = outputs.get("policy").unwrap()
                .try_extract_array::<f32>().unwrap();
            // 出力のvalueを取得．
            let value = outputs.get("value").unwrap()
                .try_extract_array::<f32>().unwrap();

        // (snip)
    }
}
```

このニューラルネットワークで得られる `policy` は，非合法手も含めた $2187$個 <sup>[<a href="#ref1">1</a>]</sup> のlogitsを出力しています．
そのため，このpolicyの出力を適切に利用するためには，合法手のlogitsを集め，それらをsoftmax関数によって確率分布に変換することが必要です．
これは，次のように実現可能です．

```rust
impl Engine {
    // (snip)

    fn go(&mut self) -> Move {
        // (snip)
        
        // 合法手を列挙．
        let legal_moves = state.generate_legal_moves();
        // 合法手のlogitを取り出し，softmaxで確率分布に変換．
        let legal_policy = {
            let probs: Vec<f32> = legal_moves
                .iter()
                .map(|m| policy[[0, nshogi::ml::move_to_index(&state, m)]])
                .collect();
            Engine::softmax(&probs)
        };

        // (snip)
    }

    fn softmax(input: &[f32]) -> Vec<f32> {
        let max = input
            .iter()
            .cloned()
            .fold(f32::NEG_INFINITY, f32::max);

        let exp_values: Vec<f32> = input
            .iter()
            .map(|&x| (x - max).exp())
            .collect();

        let sum: f32 = exp_values.iter().sum();

        exp_values
            .iter()
            .map(|&x| x / sum)
            .collect()
    }

    // (snip)
}
```

`move_to_index()` 関数は，現在の局面 `state` と指し手 `m` を受け取り，対応する (0以上2187未満の) インデックスに変換を行います．

最後に， `legal_policy` の中から値が最大のもの指し手を出力することで， `policy` が最大の指し手を出力するエンジンの完成です．

```rust
let best_move = legal_moves
    .iter()
    .zip(legal_policy.iter())
    .max_by(|(_, p1), (_, p2)| p1.partial_cmp(p2).unwrap()) // 最大の確率を持つ手を選ぶ．
    .map(|(m, _)| m.clone())
    .unwrap_or_else(Move::none); // 合法手がない場合は，`Move::none()`を返す．
```

> [!NOTE]
> `policy` が最大の手を出力するだけならば，softmax関数による確率分布への変換は不要ですが，続く節で `policy` を確率分布として扱う必要があるため，ここで実装しました．

指し手選択にはまだ利用しませんが，ニューラルネットワークによる現在の局面の勝率予測も出力するため， `policy` だけではなく `value` の出力も取得します．

```rust
// 出力のpolicyを取得．
let policy = outputs.get("policy").unwrap()
    .try_extract_array::<f32>().unwrap();
// 出力のvalueを取得．
let value = outputs.get("value").unwrap()
    .try_extract_array::<f32>().unwrap();
```

この出力もlogitを出力しているため， sigmoid関数で0以上1以下の値に変換します．

```rust
impl Engine {
    // (snip)

    fn go(&mut self) -> Move {
        // (snip)

        let win_rate = Engine::sigmoid(value[[0, 0]]);

        // (snip)
    }

    fn sigmoid(x: f32) -> f32 {
        1.0 / (1.0 + (-x).exp())
    }

    // (snip)
}
```

> [!NOTE]
> Q. AlphaZeroの論文ではvalueの出力にtanhが使われています．Tanhだと値域が $(-1, 1)$ で，sigmoidの値域の $(0, 1)$ と異なりますが大丈夫ですか？
>
> A. AlphaZeroのニューラルネットワークの出力自体は $v = \text{tanh}(v_{logits})$ で正規化したvalue $v$ を用いていますが，探索の際には， $(v + 1) / 2$ として $(0, 1)$ に変換してから利用しています．そのため，問題ありません．
>
> 以下，https://talkchess.com/viewtopic.php?p=781765#p781765 より引用．
>
> *All the values in the search are [0, 1]. We store them as [-1, 1] only for network training, to have training targets centered around 0. At play time, when network evaluations come back, we shift them to [0, 1] before doing anything with them.*

将棋エンジンにおける評価値は，centipawnと呼ばれる，歩を $+100$ としたときにその局面がどのくらい自分によって有利か（不利か）を表す数値を用います．
勝率からcentipawnへの変換は，歩の価値は局面によって変動があったり（一歩千金の局面では，非常に価値が高い駒になります）するため，一律に変換することは難しいですが，しばしばPonanza定数 <sup>[<a href="#ref2">2</a>]</sup> というものが用いられます．本記事では，このPonanza定数を使って，勝率を評価値に変換します．
具体的には，次のような実装です．

```rust
impl Engine {
    // (snip)

    fn convert_win_rate_to_cp(x: f32) -> f32 {
        -600.0 * (1.0 / x - 1.0).ln()
    }

    // (snip)
}
```

最後に，USIプロトコルを使って，思考した手とその評価値を出力します．
そのためには，USIプロトコルの， `info` コマンドが利用できます．

```rust
println!(
    "info score cp {} pv {}",
    Engine::convert_win_rate_to_cp(win_rate) as i32,
    best_move.to_sfen()
);
```

コードを綺麗に保つため，もう使用していない乱数生成のための `rand` クレートのuseを削除します．

```rust
// これらを削除
use rand::seq::IndexedRandom;
use rand::rng;
```

本節で実装したコードの全体は以下です．

```rust
use std::io::{self, BufRead};

use nshogi::state::State;
use nshogi::state_config::StateConfig;
use nshogi::types::Move;
use nshogi::io::ToSfen;
use nshogi::ml::FeatureType;

use ort::session::Session;
use ort::value::Value;
use ndarray::{Array, Ix4};

struct Engine {
    // 現在の局面を保持する変数．
    state: Option<State>,

    // 対局の設定を保持する変数．
    config: StateConfig,

    // 局面評価のニューラルネットワーク．
    session: Option<Session>,
}

impl Engine {
    fn new() -> Self {
        let mut config = StateConfig::new();
        config
            .set_max_ply(512) // 最大手数．
            .set_black_draw_value(0.5) // 引き分け点数．
            .set_white_draw_value(0.5);

        Self {
            state: None,
            config: config,
            session: None,
        }
    }

    fn usi(&self) {
        println!("id name simple-engine-rs");
        println!("id author nyashiki");
        println!("usiok");
    }

    fn isready(&mut self) {
        // モデルの読み込み．
        let model = include_bytes!("../model.onnx");
        let session_result = Session::builder()
            .and_then(|builder| builder.commit_from_memory(model.as_ref()));

        match session_result {
            Ok(session) => {
                self.session = Some(session);
            }
            Err(e) => {
                // モデルを正常に読み込めなかった．
                panic!("Error: {}", e);
            }
        }

        println!("readyok");
    }

    fn usinewgame(&self) {
    }

    fn position(&mut self, sfen: &str) {
        self.state = Some(State::from_sfen(sfen).expect("invalid sfen string."))
    }

    fn go(&mut self) -> Move {
        if let Some(ref state) = self.state {
            let input: Array<f32, Ix4> =
                Array::from_shape_vec(
                    (1, 93, 9, 9),
                    nshogi::ml::make_feature_vector(
                        &state,
                        &self.config,
                        Engine::feature_types()
                    )
                ).unwrap();
            if let Some(session) = &mut self.session {
                // inputをort Sessionの入力用に変換．
                let input = Value::from_array(input).unwrap();
                // inputを与えて推論実行．
                let outputs = session.run(ort::inputs!["input" => input]).unwrap();

                // 出力のpolicyを取得．
                let policy = outputs.get("policy").unwrap()
                    .try_extract_array::<f32>().unwrap();
                // 出力のvalueを取得．
                let value = outputs.get("value").unwrap()
                    .try_extract_array::<f32>().unwrap();

                // 合法手を列挙．
                let legal_moves = state.generate_legal_moves();
                // 合法手のlogitを取り出し，softmaxで確率分布に変換．
                let legal_policy = {
                    let probs: Vec<f32> = legal_moves
                        .iter()
                        .map(|m| policy[[0, nshogi::ml::move_to_index(&state, m)]])
                        .collect();
                    Engine::softmax(&probs)
                };

                let best_move = legal_moves
                    .iter()
                    .zip(legal_policy.iter())
                    .max_by(|(_, p1), (_, p2)| p1.partial_cmp(p2).unwrap()) // 最大の確率を持つ手を選ぶ．
                    .map(|(m, _)| m.clone())
                    .unwrap_or_else(Move::none); // 合法手がない場合は，`Move::none()`を返す．

                let win_rate = Engine::sigmoid(value[[0, 0]]);

                println!(
                    "info score cp {} pv {}",
                    Engine::convert_win_rate_to_cp(win_rate) as i32,
                    best_move.to_sfen()
                );
                best_move
            } else {
                Move::none()
            }
        } else {
            // state変数がまだ設定されていない
            // (`position`関数が呼ばれていない)．
            Move::none()
        }
    }

    fn sigmoid(x: f32) -> f32 {
        1.0 / (1.0 + (-x).exp())
    }

    fn softmax(input: &[f32]) -> Vec<f32> {
        let max = input
            .iter()
            .cloned()
            .fold(f32::NEG_INFINITY, f32::max);

        let exp_values: Vec<f32> = input
            .iter()
            .map(|&x| (x - max).exp())
            .collect();

        let sum: f32 = exp_values.iter().sum();

        exp_values
            .iter()
            .map(|&x| x / sum)
            .collect()
    }

    fn convert_win_rate_to_cp(x: f32) -> f32 {
        -600.0 * (1.0 / x - 1.0).ln()
    }

    fn feature_types() -> &'static [FeatureType; 93] {
        &[
            FeatureType::MY_PAWN, // 盤上の手番の歩．
            FeatureType::MY_LANCE,
            FeatureType::MY_KNIGHT,
            FeatureType::MY_SILVER,
            FeatureType::MY_GOLD,
            FeatureType::MY_KING,
            FeatureType::MY_BISHOP,
            FeatureType::MY_ROOK,
            FeatureType::MY_PRO_PAWN,
            FeatureType::MY_PRO_LANCE,
            FeatureType::MY_PRO_KNIGHT,
            FeatureType::MY_PRO_SILVER,
            FeatureType::MY_PRO_BISHOP,
            FeatureType::MY_PRO_ROOK,
            FeatureType::OP_PAWN, // 盤上の相手の歩．
            FeatureType::OP_LANCE,
            FeatureType::OP_KNIGHT,
            FeatureType::OP_SILVER,
            FeatureType::OP_GOLD,
            FeatureType::OP_KING,
            FeatureType::OP_BISHOP,
            FeatureType::OP_ROOK,
            FeatureType::OP_PRO_PAWN,
            FeatureType::OP_PRO_LANCE,
            FeatureType::OP_PRO_KNIGHT,
            FeatureType::OP_PRO_SILVER,
            FeatureType::OP_PRO_BISHOP,
            FeatureType::OP_PRO_ROOK,
            FeatureType::MY_STAND_PAWN1, // 手番の持ち駒の歩が1枚以上か．
            FeatureType::MY_STAND_PAWN2,
            FeatureType::MY_STAND_PAWN3,
            FeatureType::MY_STAND_PAWN4,
            FeatureType::MY_STAND_PAWN5,
            FeatureType::MY_STAND_PAWN6,
            FeatureType::MY_STAND_LANCE1,
            FeatureType::MY_STAND_LANCE2,
            FeatureType::MY_STAND_LANCE3,
            FeatureType::MY_STAND_LANCE4,
            FeatureType::MY_STAND_KNIGHT1,
            FeatureType::MY_STAND_KNIGHT2,
            FeatureType::MY_STAND_KNIGHT3,
            FeatureType::MY_STAND_KNIGHT4,
            FeatureType::MY_STAND_SILVER1,
            FeatureType::MY_STAND_SILVER2,
            FeatureType::MY_STAND_SILVER3,
            FeatureType::MY_STAND_SILVER4,
            FeatureType::MY_STAND_GOLD1,
            FeatureType::MY_STAND_GOLD2,
            FeatureType::MY_STAND_GOLD3,
            FeatureType::MY_STAND_GOLD4,
            FeatureType::MY_STAND_BISHOP1,
            FeatureType::MY_STAND_BISHOP2,
            FeatureType::MY_STAND_ROOK1,
            FeatureType::MY_STAND_ROOK2,
            FeatureType::OP_STAND_PAWN1,
            FeatureType::OP_STAND_PAWN2,
            FeatureType::OP_STAND_PAWN3,
            FeatureType::OP_STAND_PAWN4,
            FeatureType::OP_STAND_PAWN5,
            FeatureType::OP_STAND_PAWN6,
            FeatureType::OP_STAND_LANCE1,
            FeatureType::OP_STAND_LANCE2,
            FeatureType::OP_STAND_LANCE3,
            FeatureType::OP_STAND_LANCE4,
            FeatureType::OP_STAND_KNIGHT1,
            FeatureType::OP_STAND_KNIGHT2,
            FeatureType::OP_STAND_KNIGHT3,
            FeatureType::OP_STAND_KNIGHT4,
            FeatureType::OP_STAND_SILVER1,
            FeatureType::OP_STAND_SILVER2,
            FeatureType::OP_STAND_SILVER3,
            FeatureType::OP_STAND_SILVER4,
            FeatureType::OP_STAND_GOLD1,
            FeatureType::OP_STAND_GOLD2,
            FeatureType::OP_STAND_GOLD3,
            FeatureType::OP_STAND_GOLD4,
            FeatureType::OP_STAND_BISHOP1,
            FeatureType::OP_STAND_BISHOP2,
            FeatureType::OP_STAND_ROOK1,
            FeatureType::OP_STAND_ROOK2,
            FeatureType::BLACK, // 先手番か．
            FeatureType::WHITE,
            FeatureType::CHECK, // 王手されているか．
            FeatureType::NO_MY_PAWN_FILE, // 手番の歩がない列はどこか．
            FeatureType::NO_OP_PAWN_FILE,
            FeatureType::PROGRESS,
            FeatureType::PROGRESS_UNIT,
            FeatureType::MY_DRAW_VALUE,
            FeatureType::OP_DRAW_VALUE,
            FeatureType::MY_DECLARATION_SCORE,
            FeatureType::OP_DECLARATION_SCORE,
            FeatureType::MY_PIECE_SCORE,
            FeatureType::OP_PIECE_SCORE
        ]
    }
}

fn main() -> io::Result<()> {
    let stdin = io::stdin();

    let mut engine: Engine = Engine::new();

    for line in stdin.lock().lines() {
        let line = line?;
        let line = line.trim();

        match line {
            "usi" => engine.usi(),
            "isready" => engine.isready(),
            "usinewgame" => engine.usinewgame(),
            _ if line.starts_with("position") => {
                // line変数の先頭9文字は，`position ` (空白を含む) のため，
                // sfen文字列は，line変数の9文字目以降から始まる．
                if line[9..].starts_with("startpos") {
                    // `startpos` から始まる場合は，そのまま渡す．
                    engine.position(&line[9..]);
                } else if line[9..].starts_with("sfen") {
                    // `sfen` から始まる場合は， `sfen `以降のものを渡す．
                    engine.position(&line[14..]);
                }
            }
            _ if line.starts_with("go") => {
                println!("bestmove {}", engine.go().to_sfen());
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

<a id="ref1"></a>[1]: [TadaoYamaokaの開発日記 将棋でディープラーニングする その46(出力ラベルの表現方法)](https://tadaoyamaoka.hatenablog.com/entry/2017/11/18/001726) こちらの記事と同じ形式の出力フォーマットを使用しています．

<a id="ref2"></a>[2]: [やねうら王 機械学習エンジニアのための将棋AI開発入門その1](https://yaneuraou.yaneu.com/2020/05/03/%E6%A9%9F%E6%A2%B0%E5%AD%A6%E7%BF%92%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%8B%E3%82%A2%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E5%B0%86%E6%A3%8Bai%E9%96%8B%E7%99%BA%E5%85%A5%E9%96%80%E3%81%9D%E3%81%AE1/)