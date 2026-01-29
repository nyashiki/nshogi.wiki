# Section 4: モンテカルロ木探索 (MCTS) の実装

本節では，モンテカルロ木探索(Monte-Carlo Tree Search: MCTS) を実装します．
MCTSによって先読みをすることで，エンジンは，単純にニューラルネットワークで現在の局面を評価するよりも，遥かに強い指し手を選択できるようになります．

はじめに，MCTSの基本的なアルゴリズムを説明し，その後に具体的な実装方法を示します．
なお，MCTSは様々なバリエーションが存在しますが，ここではAlphaZeroで使用されている手法に基づいて説明します．

## MCTSのアルゴリズム

MCTSは，ゲーム木の探索アルゴリズムで，与えられた局面で最善の指し手を見つけることを目的としています．
ゲーム木とは，グラフの木構造を用いて，局面がノード，指し手がエッジとして表現されるものです．
MCTSは，先読みを進めるべき末端ノードを選択し，そのノードを展開することを繰り返すことで，ゲーム木を徐々に拡張します．

MCTSは，以下の4つのステップから構成される，シミュレーションと呼ばれる手順を繰り返します：

1. 選択 (selection): 根ノード（探索開始局面）から，pUCTという指標に基づいて子ノードを選択し，末端ノードまで到達します．
2. 展開 (expansion): 末端ノードが非終端ノードであれば，そのノードを展開（合法手を生成）し，子ノードを追加します．
3. 評価 (evaluation): 追加された末端ノードの評価をニューラルネットワークで行い，そのノードの `policy` と `value` を取得します．
4. 逆伝播 (backpropagation): シミュレーションで得られた勝率予測値を，選択の過程で選ばれたノードたちに逆伝播させ，それぞれのノードの統計情報を更新します．

それぞれのステップの詳細に入る前に，MCTSで使用されるノードの情報について説明します．
ノードは，以下の情報を持ちます：

- $N(s, a)$: ノード $s$ で指し手 $a$ を選択した回数
- $Q(s, a)$: ノード $s$ で指し手 $a$ を選択した際の，その部分木における平均勝率
- $P(a|s)$: ノード $s$ で指し手 $a$ を選択する事前確率（ニューラルネットワークの `policy` 出力から取得）
- $V(s)$: ノード $s$ の評価値（ニューラルネットワークの `value` 出力から取得）

なお，便宜上， $N(s)$ をノード $s$ での総訪問回数として以下のように定義します：

$$
N(s) = 1 + \sum_{a} N(s, a)
$$

ここで， $1$ が加算されているのは，ノード $s$ 自体の訪問回数をカウントするためです．

### 選択

選択ステップでは，根ノードから始めて，子ノードを順に選択していきます．
子ノードの選択には，pUCTという指標が使用されます．
pUCTは，以下の式で定義されます：

$$
\text{pUCT}(s, a) = Q(s, a) + C(s) P(a|s) \frac{\sqrt{N(s)}}{1 + N(s, a)}
$$

第1項は，ノード $s$ で指し手 $a$ を選択した際の平均勝率を表し，その部分木の `value` の値が大きいほど，この値も大きくなります．
第2項は，探索のバランスを取るための探索ボーナスで，まだあまり探索されていない手に対して高い値を与えます．
$C(s)$ というパラメータを用いて，これまでの評価が高い手を重視するのか，幅広い探索を重視するのかを調整します．
$C(s)$ が大きいほど，探索が優先され，小さいほど評価が優先されます．
$C(s)$ はノード $s$ に依存する探索定数で，以下のように定義されます：

$$
C(s) = \log\left(\frac{1 + N(s) + c_{\text{base}}}{c_{\text{base}}}\right) + c_{\text{init}}
$$

ここで， $c_{\text{base}}，c_{\text{init}}$ はハイパーパラメータで，
AlphaZeroでは $c_{\text{base}} = 19652，c_{\text{init}} = 1.25$ が使用されています．
なお， $N(s)$ の増加に伴う $C(s)$ の変化は下図のようになります：

<img width="504" height="504" alt="cpuct" src="https://github.com/user-attachments/assets/6878a226-ca59-446f-b1f1-f2e1be3f0305" />

探索が進むにつれて $C(s)$ は増加し，（幅広い探索を優先する）第２項の影響が大きくなることがわかります．

### 展開

展開ステップでは，選択ステップで到達した末端ノード $s_L$ が非終端ノードであれば，そのノードを展開します．
具体的には，ノード $s_L$ の合法手を生成し，それぞれの合法手に対応するエッジと遷移先の局面に対応する子ノードを追加します．

### 評価

評価ステップでは，展開された末端ノード $s_L$ の評価をニューラルネットワークで行います．
本記事の第3節では根ノードの評価を行いましたが，評価対象のノードを $s_L$ に変更するだけで，評価手順は同じです．
評価結果として，ノード $s_L$ の `policy` $P(\cdot|s_L)$ と `value` $V(s_L)$ を得ます．
ただし，もし末端ノードが終端ノードであれば，ニューラルネットワークによる評価は行わず，
ゲームのルールによって勝敗が決定されるため， $V(s_L)$ はその結果に基づいて設定されます
（終端ノードでは次の手が存在しないため， $P(\cdot|s)$ は不要です）．

### 逆伝播

評価のステップで得た $V(s_L)$ を，選択の過程で選ばれたノードたちに逆伝播させます．
具体的には，選択ステップで通過したノード $s$ と指し手 $a$ の組み合わせに対して，以下の更新を行います：

$$
Q(s, a) \leftarrow \frac{Q(s, a)N(s, a) + V(s_L; s)}{N(s, a) + 1}
$$

$$
N(s, a) \leftarrow N(s, a) + 1
$$

ここで， $V(s_L; s)$ は，ノード $s_L$ とノード $s$ の手番が同じであれば $V(s_L)$，異なれば $1 - V(s_L)$ を返す関数です．
これは， $V(s_L)$ は，現在の手番から見た勝率を表すため，手番が異なるノード間で伝播する際には，勝率を反転させる必要があるためです．
このように更新することで， $Q(s, a)$ は，ノード $s$ で指し手 $a$ を選択した際の部分木における平均勝率を正しく反映するようになります．

### 最終的な指し手の選択

上記のシミュレーションを十分な回数繰り返した後，その局面の探索結果の最善手として，
最も訪問回数 $N(s, a)$ が多い指し手を選択します．
具体的には，根ノード $s$ に対して，以下の式で指し手 $a^*$ を選択します：

$$
a^* = \arg\max_{a} N(s, a)
$$

## 実装

> [!TIP]
> ここからは実装が続くので，本ページの末尾にある完成形のコードも参考にすると理解しやすいかもしれません．

実装をしながら都度 `use` 文を導入すると，説明したい事柄から逸する可能性があるため，
天下り的ですが，予め使用する `use` 文をまとめて示しておきます．

```rust
use std::io::{self, BufRead};
use std::rc::{Rc, Weak};
use std::cell::RefCell;
use std::cmp::Ordering;

use nshogi::state::State;
use nshogi::state_config::StateConfig;
use nshogi::types::{PieceType, Move, Repetition};
use nshogi::io::ToSfen;
use nshogi::ml::FeatureType;

use ort::session::Session;
use ort::value::Value;
use ndarray::{Array, Dim, Ix4, IxDynImpl};
```

それでは，実際にこれまで作成したエンジンにMCTSを実装していきます．

まずはじめに，MCTSのノードを表現する `Node` 構造体を定義します．

```rust
struct Node {
    // 親ノード．
    parent: Option<Weak<RefCell<Node>>>,
    // 親ノードからこのノードに到達するための指し手．
    move_from_parent: Move,
    // 子ノードたち．
    children: Vec<Rc<RefCell<Node>>>,
    // このノードに対応する局面の繰り返し情報．
    repetition: Repetition,

    // シミュレーションでのこのノードの訪問回数．
    visit_count: u64,
    // このノード以下の勝率の平均．
    win_rate: f64,

    // ニューラルネットワークからの出力を保持する変数．
    // 親ノードからの方策確率．
    policy_from_parent_nn: f32,
    // ニューラルネットワークによる局面評価値．
    value_nn: f32,
}
```

- `Node::parent` は親ノードへの弱参照を保持します．部分木が更新された際に，新たに評価した末端ノードの結果を逆伝播するために使用します．
- `Node::move_from_parent` は親ノードからこのノードに到達するための指し手を保持します． 指し手の保持に関してはいくつかの方法が考えられますが（例えば親ノードで全ての子ノードの手を保持するなど），ここでは子ノードで保持することにします．
- `Node::children` は合法手で遷移可能な子ノードたちを保持します．
- `Node::repetition` はこのノードに対応する局面の繰り返し情報を保持します．千日手判定のために使用します．
- `Node::visit_count` はシミュレーションでのこのノードの訪問回数を保持します．AlphaZero論文中の $N(s)$ に該当します．
- `Node::win_rate` はこのノード以下の勝率の平均を保持します．AlphaZero論文中の $Q(s, a)$ に対応します．
ここでは，ノード単位で保持し，ノード $s$ で指し手 $a$ を選択した際に $s'$ に遷移するとき，
$Q(s, a)$ はノード $s'$ の `win_rate` （の符号を，手番が異なるため，反転したもの）として保持することにします．
- `Node::policy_from_parent_nn` は親ノードからの方策確率を保持します．AlphaZero論文中の $P(a|s)$ に対応します．
こちらも， $Q(s, a)$ と同様に，ノード単位で保持し，ノード $s$ で指し手 $a$ を選択した際に $s'$ に遷移するとき，
$P(a|s)$ はノード $s'$ の `policy_from_parent_nn` として保持することにします．
- `Node::value_nn` はニューラルネットワークによる局面評価値を保持します．AlphaZero論文中の $V(s)$ に該当します．

`Node` 構造体のコンストラクタも定義します．

```rust
impl Node {
    fn new(
        parent: Option<Weak<RefCell<Node>>>,
        move_from_parent: Move,
        policy_from_parent_nn: f32,
    ) -> Self {
        Self {
            parent,
            move_from_parent: move_from_parent,
            children: Vec::new(),
            repetition: Repetition::NO_REPETITION,
            visit_count: 0,
            win_rate: 0.0,
            policy_from_parent_nn: policy_from_parent_nn,
            value_nn: 0.0,
        }
    }
}
```

次に，実際にMCTSを行う `MCTS` 構造体を定義します．
メンバ変数としては，ニューラルネットワークによる局面評価を行うためのONNX Runtimeのセッションのみを保持します．
探索開始局面などは，探索開始時に引数として渡す方針で実装します．

```rust
struct MCTS {
    session: Option<Session>,
}
```

`MCTS` 構造体のコンストラクタを定義します．
コンストラクタでは，ONNX Runtimeのセッションはまだ準備せず， `None` のままにしておきます．

```rust
impl MCTS {
    fn new() -> Self {
        Self {
            session: None,
        }
    }
}
```

そして， `prepare_session` メソッドを定義し，このメソッドでONNXモデルを読み込み，セッションを準備します．

```rust
impl MCTS {
    fn prepare_session(&mut self) {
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
    }
}
```

次に，ニューラルネットワークの入力特徴量の型を定義するための `feature_types` メソッドを実装します．

```rust
impl MCTS {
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

次に，（今回使用する学習済みモデルでは）正規化されていないニューラルネットワークの `value` を正規化するための `sigmoid` メソッドを実装します．

```rust
impl MCTS {
    fn sigmoid(x: f32) -> f32 {
        1.0 / (1.0 + (-x).exp())
    }
}
```

そして，ニューラルネットワークの `policy` 出力を確率分布に変換するための `softmax` メソッドを実装します．

```rust
impl MCTS {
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
}
```

前回実装した部分でもありますが，局面をニューラルネットワークで評価するための `evaluate_state_by_neural_networks` メソッドを実装します．

```rust
impl MCTS {
    fn evaluate_state_by_neural_networks(&mut self, state: &State, config: &StateConfig) -> (Array<f32, Dim<IxDynImpl>>, Array<f32, Dim<IxDynImpl>>) {
        let input: Array<f32, Ix4> =
            Array::from_shape_vec(
                (1, 93, 9, 9),
                nshogi::ml::make_feature_vector(
                    &state,
                    &config,
                    Self::feature_types()
                )
            ).unwrap();
        let input = Value::from_array(input).unwrap();

        let session = self.session.as_mut().unwrap();
        let outputs = session.run(ort::inputs!["input" => input]).unwrap();
        let policy = outputs
            .get("policy").unwrap()
            .try_extract_array::<f32>().unwrap()
            .to_owned();

        let value = outputs
            .get("value").unwrap()
            .try_extract_array::<f32>().unwrap()
            .to_owned();

        (policy, value)
    }
}
```

ここまでで，MCTSの4つのステップを行う準備が整ったため，実際にシミュレーションを行うためのメソッドを実装していきます．

1つ目は，選択（根ノードからpUCTに従って子ノードを選択し，末端ノードまで到達する）を行う `select_leaf` メソッドです．
再帰的に実装します．
末端ノード，つまり訪問回数が $0$ のノードに到達した場合，そのノードが次に評価されるべきノードのため，そのノードを返します．
終端ノードに到達した場合，そのノードは次に評価すべきノードではないですが，このノードを返します．
終端ノードを返すことにより，再び逆伝播のステップでこの手順が（終端ノードの手番から見て）負けという結果が
逆伝播されるため，次回のシミュレーションの際にpUCTが変わり，この手順が選択されにくくなります．

```rust
impl MCTS {
    fn select_leaf(&self, state: &mut State, node_rc: Rc<RefCell<Node>>) -> Rc<RefCell<Node>> {
        let node = node_rc.borrow();

        // 末端ノード．
        if node.visit_count == 0 {
            return node_rc.clone();
        }

        // 終端ノード．
        if node.children.is_empty() {
            return node_rc.clone();
        }

        let c_init: f64 = 1.25;
        let c_base: f64 = 19652.0;
        let c_puct = (((1 + node.visit_count) as f64 + c_base) / c_base).ln() + c_init;
        let c = c_puct * (node.visit_count as f64).sqrt();

        let mut best_child: Option<Rc<RefCell<Node>>> = None;
        let mut best_uct: f64 = f64::NEG_INFINITY;

        for child_rc in node.children.iter() {
            let child = child_rc.borrow();

            let puct = if child.visit_count == 0 {
                0.0 + // N(s') == 0 のとき，Q(s, a) = 0 とする．
                c * child.policy_from_parent_nn as f64 /
                (1 + child.visit_count) as f64
            } else {
                (1.0 - child.win_rate) + // Q(s, a).
                c * child.policy_from_parent_nn as f64 /
                (1 + child.visit_count) as f64
            };

            if puct > best_uct {
                best_uct = puct;
                best_child = Some(child_rc.clone());
            }
        }

        assert!(best_child.is_some());
        let best_move = best_child.as_ref().unwrap().borrow().move_from_parent.clone();

        state.do_move(best_move);
        return self.select_leaf(state, best_child.unwrap());
    }
}
```

2つ目のステップである展開と，3つ目のステップである評価を行う `expand_and_evaluate` メソッドを実装します．

はじめに，宣言勝ちが可能な場合は，宣言勝ちを選択し，終端ノードとして扱います．

次に，合法手を列挙します．合法手が1つも存在しない場合（つまり詰まれている場合）は手番の負けの終端ノードとして扱います．
ただし，最後の一手が打ち歩詰めの場合は，相手の反則負けとなるため，手番の勝ちとして扱います．

次に，（厳密な4回以上の同一局面ではなく，1回以上の同一局面の）千日手判定を行います．
この際に，根ノードで引き分け判定を行うと，
探索開始局面と同じ局面がこれまでの手順で表れている局面が渡されたときに，
子ノードが展開されずに次の指し手選択ができないため，根ノード以外で千日手判定を行います．

千日手の局面でもなければ，ニューラルネットワークで評価を行い，`policy` と `value` を取得します．

```rust
impl MCTS {
    expand_and_evaluate(&mut self, state: &State, config: &StateConfig, leaf: Rc<RefCell<Node>>) {
        // 宣言勝ちが可能の場合は，宣言勝ちを選択する．
        // その場合，終端ノードのため，子ノードの展開は不要．
        if state.can_declare() {
            let mut leaf = leaf.borrow_mut();
            leaf.value_nn = 1.0;
            return;
        }

        // 合法手を列挙．
        let legal_moves = state.generate_legal_moves();
        let repetition = state.get_repetition();

        if legal_moves.is_empty() {
            // 合法手がない = 終端ノードの場合．
            let mut leaf = leaf.borrow_mut();

            let last_move = state.get_last_move();
            // 打ち歩詰めの場合は，相手の反則負けなので，手番の勝ち．
            leaf.value_nn = match last_move {
                Ok(m) if m.is_dropping() && m.piece_type() == PieceType::PAWN => 1.0,
                _ => 0.0,
            };
        } else if leaf.borrow().parent.is_some() && repetition != Repetition::NO_REPETITION {
            let mut leaf = leaf.borrow_mut();
            leaf.repetition = repetition;

            // 根ノードで引き分け判定を行うと，子ノードが展開されずに次の指し手選択が
            // できないため，根ノード以外で千日手判定を行う．
            // 根ノードかどうかの判定は，親ノードがNoneかどうかで行う．
            leaf.value_nn = match repetition {
                Repetition::LOSS_REPETITION | Repetition::INFERIOR_REPETITION => {
                    // 連続王手をかけている，または劣等局面．
                    0.0
                }
                Repetition::WIN_REPETITION | Repetition::SUPERIOR_REPETITION => {
                    // 連続王手をかけられている，または優越局面．
                    1.0
                }
                _ => {
                    // 千日手．
                    0.5
                }
            };
        } else {
            let (policy, value) = self.evaluate_state_by_neural_networks(state, config);

            // 合法手のlogitを取り出し，softmaxで確率分布に変換．
            let legal_policy = {
                let probs: Vec<f32> = legal_moves
                    .iter()
                    .map(|m| policy[[0, nshogi::ml::move_to_index(&state, m)]])
                    .collect();
                Self::softmax(&probs)
            };

            let win_rate = Self::sigmoid(value[[0, 0]]);

            {
                let leaf_weak = Rc::downgrade(&leaf);
                let mut leaf = leaf.borrow_mut();

                // 末端ノードの展開．
                for (m, &p) in legal_moves.iter().zip(legal_policy.iter()) {
                    let child_rc = Rc::new(RefCell::new(Node::new(
                                Some(leaf_weak.clone()), m.clone(), p)));
                    leaf.children.push(child_rc);
                }

                // 末端ノードの価値を設定．
                leaf.value_nn = win_rate;
            }
        }
    }
}
```

そして，最後の4つ目のステップである逆伝播を行う `backpropagate` メソッドを実装します．
末端ノードの評価結果である `value` を受け取り，末端ノードから根ノードに向かって伝播させます．

```rust
impl MCTS {
    fn backpropagate(&self, state: &mut State, node: Rc<RefCell<Node>>, value: f32) {
        { // ノードの訪問回数と勝率を更新．
            let mut node = node.borrow_mut();
            node.win_rate =
                (node.win_rate * node.visit_count as f64 + value as f64) /
                (node.visit_count as f64 + 1.0);
            node.visit_count += 1;
        }

        // 勝率を反転させて親ノードに伝播．
        if let Some(parent) = &node.borrow().parent.as_ref() {
            let parent = parent.upgrade().unwrap();
            state.undo_move();
            self.backpropagate(state, parent, 1.0 - value);
        }
    }
}
```

次に，探索終了時に，最善の子ノードを選択するための `best_child` メソッドを実装します．

```rust
impl MCTS {
    fn best_child(&self, node: Rc<RefCell<Node>>) -> Option<Rc<RefCell<Node>>> {
        let node = node.borrow();

        if node.children.is_empty() {
            return None;
        }

        node.children
            .iter()
            .max_by(|a_rc, b_rc| {
                let a = a_rc.borrow();
                let b = b_rc.borrow();

                // 訪問回数が多い方を優先．
                // 訪問回数が同じ場合は，親ノードからの方策確率が高い方を優先．
                match a.visit_count.cmp(&b.visit_count) {
                    Ordering::Equal => {
                        a.policy_from_parent_nn
                            .partial_cmp(&b.policy_from_parent_nn)
                            .unwrap_or(Ordering::Equal)
                    }
                    other => other,
                }
            })
        .cloned()
    }
}
```

ログ出力のため，勝率を評価値に変換する `convert_win_rate_to_cp` メソッドと，PV (Principal Variation：思考した結果の双方最善の手順) をログ出力する `print_pv_log` メソッドを実装します．

```rust
impl MCTS {
    fn convert_win_rate_to_cp(x: f32) -> f32 {
        -600.0 * (1.0 / x - 1.0).ln()
    }

    fn print_pv_log(&self, root: Rc<RefCell<Node>>) {
        // 評価値の出力．
        let score_cp = {
            let r = root.borrow();
            Self::convert_win_rate_to_cp(r.win_rate as f32) as i32
        };
        print!("info score cp {}", score_cp);

        // 読み筋の出力．
        print!(" pv");
        let mut current = self.best_child(root.clone());
        while let Some(node_rc) = current { // ゲーム木の末端に到達するまで繰り返す．
            // `current` での最善手を出力．
            {
                let node = node_rc.borrow();
                print!(" {}", node.move_from_parent.to_sfen());
            }

            // 1手進める．
            current = self.best_child(node_rc.clone());
        }

        println!();
    }
```

実際に局面を受け取ってMCTSを実行するための， `search` メソッドを実装します．
この関数は，局面（と局面設定の `StateConfig` ）と，シミュレーション回数 `num_simulations` を引数として受け取り，
指定されたシミュレーション回数のMCTSを実行します．
シミュレーション回数が多いほど，より良い指し手が選択される傾向がありますが，計算時間も増加します．

```rust
impl MCTS {
    fn search(
        &mut self,
        state: &State,
        config: &StateConfig,
        num_siamulations: u64,
    ) -> Move {
        // 宣言勝ちのみ例外的に扱う．
        if state.can_declare() {
            return Move::win();
        }

        //  根ノードを作成．
        let root = Rc::new(RefCell::new(Node::new(None, Move::none(), 0.0)));
        let mut state = state.clone();

        while root.borrow().visit_count < num_siamulations {
            // 根ノードから末端ノードまで選択を繰り返す．
            let leaf = self.select_leaf(&mut state, root.clone());

            if leaf.borrow().visit_count == 0 {
                // 評価と展開．
                self.expand_and_evaluate(&state, config, leaf.clone());
            }

            // 逆伝播．
            let win_rate = leaf.borrow().value_nn;
            self.backpropagate(&mut state, leaf.clone(), win_rate);
        }

        // ログ出力．
        self.print_pv_log(root.clone());

        // 最も訪問回数の多い手を選択．
        // 子ノードが存在しない場合はMove::none()を返す．
        self.best_child(root.clone())
            .map(|child_rc| child_rc.borrow().move_from_parent.clone())
            .unwrap_or_else(|| Move::none())
    }
}
```

これでMCTSの実装は完了です．

後は，これを前節までに作成したエンジンに組み込むだけです．
`Engine` 構造体の `go` メソッドから，今回実装した `MCTS::search` メソッドを呼び出すようにします．
`go` メソッドの実装を以下に示します．

```rust
impl Engine {
    fn go(&mut self) -> Move {
        self.mcts.search(
            self.state.as_ref().expect("State is not set."),
            &self.config,
            200, // num_siamulations
        )
    }
}
```

以上で実装は終わりです．
USIプロトコルを利用して局面を受け取り，MCTSを用いて次の一手を考えるエンジンが完成しました．

ぜひ，GUIなどと連携し，実際に動作させてみてください．

なお，このエンジンを $800$ 回のシミュレーション回数でfloodgateに参加したところ，おおよそ $3300$ のレーティングが付きました．

<img width="903" height="276" alt="image" src="https://github.com/user-attachments/assets/24a7b392-6fdf-4422-995e-f84b4333b6b4" />

本節で実装したコードの全体は以下です．

```rust
use std::io::{self, BufRead};
use std::rc::{Rc, Weak};
use std::cell::RefCell;
use std::cmp::Ordering;

use nshogi::state::State;
use nshogi::state_config::StateConfig;
use nshogi::types::{PieceType, Move, Repetition};
use nshogi::io::ToSfen;
use nshogi::ml::FeatureType;

use ort::session::Session;
use ort::value::Value;
use ndarray::{Array, Dim, Ix4, IxDynImpl};

struct Node {
    // 親ノード．
    parent: Option<Weak<RefCell<Node>>>,
    // 親ノードからこのノードに到達するための指し手．
    move_from_parent: Move,
    // 子ノードたち．
    children: Vec<Rc<RefCell<Node>>>,
    // このノードに対応する局面の繰り返し情報．
    repetition: Repetition,

    // シミュレーションでのこのノードの訪問回数．
    visit_count: u64,
    // このノード以下の勝率の平均．
    win_rate: f64,

    // ニューラルネットワークからの出力を保持する変数．
    // 親ノードからの方策確率．
    policy_from_parent_nn: f32,
    // ニューラルネットワークによる局面評価値．
    value_nn: f32,
}

impl Node {
    fn new(
        parent: Option<Weak<RefCell<Node>>>,
        move_from_parent: Move,
        policy_from_parent_nn: f32,
    ) -> Self {
        Self {
            parent,
            move_from_parent: move_from_parent,
            children: Vec::new(),
            repetition: Repetition::NO_REPETITION,
            visit_count: 0,
            win_rate: 0.0,
            policy_from_parent_nn: policy_from_parent_nn,
            value_nn: 0.0,
        }
    }
}

struct MCTS {
    session: Option<Session>,
}

impl MCTS {
    fn new() -> Self {
        Self {
            session: None,
        }
    }

    fn prepare_session(&mut self) {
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

    fn evaluate_state_by_neural_networks(&mut self, state: &State, config: &StateConfig) -> (Array<f32, Dim<IxDynImpl>>, Array<f32, Dim<IxDynImpl>>) {
        let input: Array<f32, Ix4> =
            Array::from_shape_vec(
                (1, 93, 9, 9),
                nshogi::ml::make_feature_vector(
                    &state,
                    &config,
                    Self::feature_types()
                )
            ).unwrap();
        let input = Value::from_array(input).unwrap();

        let session = self.session.as_mut().unwrap();
        let outputs = session.run(ort::inputs!["input" => input]).unwrap();
        let policy = outputs
            .get("policy").unwrap()
            .try_extract_array::<f32>().unwrap()
            .to_owned();

        let value = outputs
            .get("value").unwrap()
            .try_extract_array::<f32>().unwrap()
            .to_owned();

        (policy, value)
    }

    fn select_leaf(&self, state: &mut State, node_rc: Rc<RefCell<Node>>) -> Rc<RefCell<Node>> {
        let node = node_rc.borrow();

        // 末端ノード．
        if node.visit_count == 0 {
            return node_rc.clone();
        }

        // 終端ノード．
        if node.children.is_empty() {
            return node_rc.clone();
        }

        let c_init: f64 = 1.25;
        let c_base: f64 = 19652.0;
        let c_puct = (((1 + node.visit_count) as f64 + c_base) / c_base).ln() + c_init;
        let c = c_puct * (node.visit_count as f64).sqrt();

        let mut best_child: Option<Rc<RefCell<Node>>> = None;
        let mut best_uct: f64 = f64::NEG_INFINITY;

        for child_rc in node.children.iter() {
            let child = child_rc.borrow();

            let puct = if child.visit_count == 0 {
                0.0 + // N(s') == 0 のとき，Q(s, a) = 0 とする．
                c * child.policy_from_parent_nn as f64 /
                (1 + child.visit_count) as f64
            } else {
                (1.0 - child.win_rate) + // Q(s, a).
                c * child.policy_from_parent_nn as f64 /
                (1 + child.visit_count) as f64
            };

            if puct > best_uct {
                best_uct = puct;
                best_child = Some(child_rc.clone());
            }
        }

        assert!(best_child.is_some());
        let best_move = best_child.as_ref().unwrap().borrow().move_from_parent.clone();

        state.do_move(best_move);
        return self.select_leaf(state, best_child.unwrap());
    }

    fn expand_and_evaluate(&mut self, state: &State, config: &StateConfig, leaf: Rc<RefCell<Node>>) {
        // 宣言勝ちが可能の場合は，宣言勝ちを選択する．
        // その場合，終端ノードのため，子ノードの展開は不要．
        if state.can_declare() {
            let mut leaf = leaf.borrow_mut();
            leaf.value_nn = 1.0;
            return;
        }

        // 合法手を列挙．
        let legal_moves = state.generate_legal_moves();
        let repetition = state.get_repetition();

        if legal_moves.is_empty() {
            // 合法手がない = 終端ノードの場合．
            let mut leaf = leaf.borrow_mut();

            let last_move = state.get_last_move();
            // 打ち歩詰めの場合は，相手の反則負けなので，手番の勝ち．
            leaf.value_nn = match last_move {
                Ok(m) if m.is_dropping() && m.piece_type() == PieceType::PAWN => 1.0,
                _ => 0.0,
            };
        } else if leaf.borrow().parent.is_some() && repetition != Repetition::NO_REPETITION {
            let mut leaf = leaf.borrow_mut();
            leaf.repetition = repetition;

            // 根ノードで引き分け判定を行うと，子ノードが展開されずに次の指し手選択が
            // できないため，根ノード以外で千日手判定を行う．
            // 根ノードかどうかの判定は，親ノードがNoneかどうかで行う．
            leaf.value_nn = match repetition {
                Repetition::LOSS_REPETITION | Repetition::INFERIOR_REPETITION => {
                    // 連続王手をかけている，または劣等局面．
                    0.0
                }
                Repetition::WIN_REPETITION | Repetition::SUPERIOR_REPETITION => {
                    // 連続王手をかけられている，または優越局面．
                    1.0
                }
                _ => {
                    // 千日手．
                    0.5
                }
            };
        } else {
            let (policy, value) = self.evaluate_state_by_neural_networks(state, config);

            // 合法手のlogitを取り出し，softmaxで確率分布に変換．
            let legal_policy = {
                let probs: Vec<f32> = legal_moves
                    .iter()
                    .map(|m| policy[[0, nshogi::ml::move_to_index(&state, m)]])
                    .collect();
                Self::softmax(&probs)
            };

            let win_rate = Self::sigmoid(value[[0, 0]]);

            {
                let leaf_weak = Rc::downgrade(&leaf);
                let mut leaf = leaf.borrow_mut();

                // 末端ノードの展開．
                for (m, &p) in legal_moves.iter().zip(legal_policy.iter()) {
                    let child_rc = Rc::new(RefCell::new(Node::new(
                                Some(leaf_weak.clone()), m.clone(), p)));
                    leaf.children.push(child_rc);
                }

                // 末端ノードの価値を設定．
                leaf.value_nn = win_rate;
            }
        }
    }

    fn backpropagate(&self, state: &mut State, node: Rc<RefCell<Node>>, value: f32) {
        { // ノードの訪問回数と勝率を更新．
            let mut node = node.borrow_mut();
            node.win_rate =
                (node.win_rate * node.visit_count as f64 + value as f64) /
                (node.visit_count as f64 + 1.0);
            node.visit_count += 1;
        }

        // 勝率を反転させて親ノードに伝播．
        if let Some(parent) = &node.borrow().parent.as_ref() {
            let parent = parent.upgrade().unwrap();
            state.undo_move();
            self.backpropagate(state, parent, 1.0 - value);
        }
    }

    fn best_child(&self, node: Rc<RefCell<Node>>) -> Option<Rc<RefCell<Node>>> {
        let node = node.borrow();

        if node.children.is_empty() {
            return None;
        }

        node.children
            .iter()
            .max_by(|a_rc, b_rc| {
                let a = a_rc.borrow();
                let b = b_rc.borrow();

                // 訪問回数が多い方を優先．
                // 訪問回数が同じ場合は，親ノードからの方策確率が高い方を優先．
                match a.visit_count.cmp(&b.visit_count) {
                    Ordering::Equal => {
                        a.policy_from_parent_nn
                            .partial_cmp(&b.policy_from_parent_nn)
                            .unwrap_or(Ordering::Equal)
                    }
                    other => other,
                }
            })
        .cloned()
    }

    fn convert_win_rate_to_cp(x: f32) -> f32 {
        -600.0 * (1.0 / x - 1.0).ln()
    }

    fn print_pv_log(&self, root: Rc<RefCell<Node>>) {
        // 評価値の出力．
        let score_cp = {
            let r = root.borrow();
            Self::convert_win_rate_to_cp(r.win_rate as f32) as i32
        };
        print!("info score cp {}", score_cp);

        // 読み筋の出力．
        print!(" pv");
        let mut current = self.best_child(root.clone());
        while let Some(node_rc) = current { // ゲーム木の末端に到達するまで繰り返す．
            // `current` での最善手を出力．
            {
                let node = node_rc.borrow();
                print!(" {}", node.move_from_parent.to_sfen());
            }

            // 1手進める．
            current = self.best_child(node_rc.clone());
        }

        println!();
    }

    fn search(
        &mut self,
        state: &State,
        config: &StateConfig,
        num_siamulations: u64,
    ) -> Move {
        // 宣言勝ちのみ例外的に扱う．
        if state.can_declare() {
            return Move::win();
        }

        //  根ノードを作成．
        let root = Rc::new(RefCell::new(Node::new(None, Move::none(), 0.0)));
        let mut state = state.clone();

        while root.borrow().visit_count < num_siamulations {
            // 根ノードから末端ノードまで選択を繰り返す．
            let leaf = self.select_leaf(&mut state, root.clone());

            if leaf.borrow().visit_count == 0 {
                // 評価と展開．
                self.expand_and_evaluate(&state, config, leaf.clone());
            }

            // 逆伝播．
            let win_rate = leaf.borrow().value_nn;
            self.backpropagate(&mut state, leaf.clone(), win_rate);
        }

        // ログ出力．
        self.print_pv_log(root.clone());

        // 最も訪問回数の多い手を選択．
        // 子ノードが存在しない場合はMove::none()を返す．
        self.best_child(root.clone())
            .map(|child_rc| child_rc.borrow().move_from_parent.clone())
            .unwrap_or_else(|| Move::none())
    }
}

struct Engine {
    // 現在の局面を保持する変数．
    state: Option<State>,

    // 対局の設定を保持する変数．
    config: StateConfig,

    // MCTS.
    mcts: MCTS,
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
            mcts: MCTS::new(),
        }
    }

    fn usi(&self) {
        println!("id name simple-engine-rs");
        println!("id author nyashiki");
        println!("usiok");
    }

    fn isready(&mut self) {
        self.mcts.prepare_session();
        println!("readyok");
    }

    fn usinewgame(&self) {
    }

    fn position(&mut self, sfen: &str) {
        self.state = Some(State::from_sfen(sfen).expect("invalid sfen string."))
    }

    fn go(&mut self) -> Move {
        self.mcts.search(
            self.state.as_ref().expect("State is not set."),
            &self.config,
            200, // num_siamulations
        )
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
