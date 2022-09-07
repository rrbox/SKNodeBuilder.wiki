## Linked modifier

モディファイアを追加すると, ビルダーの型が変化します.

<img width="750" alt="スクリーンショット 2022-09-07 10 41 04" src="https://user-images.githubusercontent.com/87851278/188771407-711677e6-8fd5-413b-9da9-8dbfeaaf5b87.png">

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