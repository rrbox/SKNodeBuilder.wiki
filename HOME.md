![SKNodeBuilder-logo 001](https://user-images.githubusercontent.com/87851278/165222503-1eb01554-9361-4033-a7ab-1f5bce79584f.jpeg)

## Overview

2Dゲーム制作フレームワーク SpriteKit の SKNode を Builder パターンで設計できるようにするライブラリです。

SwiftPM that allows you to design SKNode of 2D game production framework SpriteKit with Builder pattern.

## DEMO

### Builder

`Builder` オブジェクトをインスタンス化すると, イニシャライザに応じて内部に `SKNode` インスタンスが作成されます.

Instantiating a `Builder` object creates an internal `SKNode` instance according to the initializer.

``` Swift
let rect = SKSpriteNode(color: .white, size: CGSize(width: 32, height: 32)
Builder<SKNode>()
    .position(CGPoint(x: 32, y: 100)) // 座標を設定
    .add(// 子ノードを追加(既に変数に保持されている場合)
        child: rect,
        build: { builder in
            builder
                .position(CGPoint(x: 0, y: 32)) // rect の座標が変更されます
        }
    )
    .add(// 子ノードを追加
        child: Builder<SKLabelNode>(text: "Rect")
            .vertivalAlignment(.center)
            .horizontalAlignment(.center)
            .fontColor(.black)
            .position(x: -32, y: -32)
    )
```

### NodeBuilder

`Builder` の機能をアトリビュートで実装できます。

`Builder` functions can be implemented with attributes.

``` Swift
@NodeBuilder var node = SKNode()
func anyMethod() {
    // プロパティに $ をつけることで変数 node をビルダーパターンで編集できます.
    self.$node
        .add(child: SKSpriteNode(color: .white, size: CGSize(width: 32, height: 32)))
        .add(child: SKLabelNode(text: "Rect"), build: { builder in
            builder
                .position(x: -32, y: -32)
        })
}
```
## List of SKNodes editable in Builder

- SKNode
- SKSpriteNode
- SKLabelNode
- SKShapeNode
