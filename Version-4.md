現在開発中の最新情報です. Version 4 からは Generator, Processor という構造体が追加されます. さらに, Builder の実装が大幅に変更されます.

## Linked modifier

モディファイアを追加すると, ビルダーの型が変化します.

Modifier changes the type of the builder.

<img width="716" alt="linked-modifier-sample-code" src="https://user-images.githubusercontent.com/87851278/188772178-406ea243-7684-44d9-ab34-524b5ce7c85b.png">

### What's new?

 何が良くなった?

Version 3 との大きな違いは, ビルダーがノードのインスタンスを保持しないことです. Version 4 では, 上の写真でコメントアウトされている, `node()` メソッドを実行して, 初めてノードのインスタンスが作られます. ビルダーがノードを保持しないことで得られるメリットは以下の通りです.

- ビルダーオブジェクトが value semantics を持つことができる(ただし, modifier の実装による).
- ビルダーオブジェクトが参照を持たないため, メモリーリークをすることがなくなる(ただし, modifier の実装による).
- ビルダーオブジェクトのデータサイズが必要最低限で済む.

### What is a modifier that destroys the value semantics of a builder?

 ビルダーの value semantics を破壊する modifier とは?

先ほどの説明ではこんなことが書いてありました. 

> (ただし, modifier の実装による)

いったいどんな modifier を作ったら value semantics を破壊するのでしょう? 結論から言うと, **参照型のインスタンスを使用する modifier** が, **モディファイアをセットした Builder 全体**の value semantics を破壊します.

例えば, あなたがカスタムモディファイアとして以下のような参照を持つモディファイアを作ったとします.

```swift
struct YourMod<T: SKNode>: Modifier {
    var anotherNode: SKNode // ここが参照!

    func mod(node: T) {
        node.addChild(self.node)
    }
}
```

このモディファイアをビルダーにセットすると, そのビルダーは value semantics が破壊され, かつ循環参照を作ることが**できる**(この時点では循環参照になりません)ようになるため, メモリリークの危険もどこかで現れるかもしれません.

- tips: この場合, せめて `weak var` や `unowned let` を使うといいかもしれません. 循環参照だけでも回避できますので.

以下は悪影響の例です.

```swift
// 参照を持つモディファイアが Builder の value semantics を破壊する様子.
// 変数 builder_0 が 変数 builder_1 に影響を及ぼしている.

let node = SKNode()
let modifier = YourMod<SKNode>(anotherNode: node)

let builder_0 = Builder()
    .modifier(modifier)

let builder_1 = Builder()
    .modifier(modifier)

let node_0 = builder_0.node()

let node_1 = builder_1.node() // error! 同一のノードを別々のノードに接続してしまった!
```

## Custom modifier

`Modifier` プロトコルを使用してモディファイアを作成できます.

```swift
struct YourMod: Modifier {
    func mod(node: SKLabelNode) {
        node.text = "My modifier!!"
        node.fontColor = .red
    }
}

let builder = Builder<SKLabelNode>()
    .modifier(YourMod())
```

## Processor

定義済みのノードを編集する意図でビルダーを使えるようになりました.

## Generator

ついにノードの初期化を実現しました!

ノードの初期化を実現したオブジェクトは, `Generator` と名付けられました.

Generator は Processor とともに `Builder` に装備され, これにより Builder はさまざまなイニシャライザでノードを初期化することができるようになりました.

この画像は以前に[今後の予定]で掲載していた Builder の仕組みについての図です. Node make と書いてあるところが, Generator によって実装されます.

![今後の予定 001](https://user-images.githubusercontent.com/87851278/189312417-7738891e-9f13-4c07-bda3-c54552930514.png)

Generator の生成は, `Generators.make()` メソッドで作成できます.

## 今後の予定

![今後の予定 002](https://user-images.githubusercontent.com/87851278/189312447-bb646e1d-5b3f-49f1-9c93-70ed22cc1e5f.png)

図を書いて気づいたんですが, ModLinkProtocol は ProcessorProtocol にした方が分かりやすそうです.
