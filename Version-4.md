## Linked modifier

モディファイアを追加すると, ビルダーの型が変化します.

<img width="716" alt="linked-modifier-sample-code" src="https://user-images.githubusercontent.com/87851278/188772178-406ea243-7684-44d9-ab34-524b5ce7c85b.png">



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