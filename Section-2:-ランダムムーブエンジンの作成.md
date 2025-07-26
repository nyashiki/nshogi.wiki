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

> [!CAUTION]
> 思考中に`stop`コマンドが渡された場合は，即座に思考を中止し，その時点での`bestmove`を出力すべきですが，本記事ではAlphaZero型の思考エンジンを実装するところに注目するため，`stop`コマンドは取り扱いません．なお、`stop`コマンド対応の際には、当然ですがエンジンが思考中に`stop`コマンドを受け取れる必要があるため、`stop`コマンドを受け取るメインスレッドと思考用のスレッドを分けるマルチスレッド化が必須になると思われます。

エンジンの起動から，初手２六歩 (sfen表記で2g2f) を指すまでのシーケンス図は以下の通りです．

```mermaid
sequenceDiagram
    participant GUI as GUIなど
    participant Engine

    GUI->>Engine: usi
    Engine-->>GUI: id name <エンジンの名前>
    Engine-->>GUI: id author <エンジンの作者>
    Engine-->>GUI: (オプションがあればoptionで出力する)
    Engine-->>GUI: usiok

    GUI->>Engine: (設定されるオプションがあればsetoptionが入力される)

    GUI->>Engine: isready
    Engine-->>GUI: readyok

    GUI->>Engine: usinewgame

    GUI->>Engine: position startpos
    GUI->>Engine: go

    Engine-->>GUI: bestmove 2g2f
```

### USIコマンドの受け取り

まずは先述のコマンドを受け取るだけの処理を実装します．
