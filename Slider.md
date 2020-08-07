基本的な使い方は以下の通り。

```swift
Slider(value: $threshold,
    n: 100 ... 200,
    step: 1,
    onEditingChanged: { pressed in
    },
    minimumValueLabel: Text("0"),
    maximumValueLabel: Text("200"),
    label: { EmptyView() }
)
```

maximumValuelabelは定数以外も使える。

なにかの条件によってテキストを変えたいのであれば以下のフォーマットを使うべし。

`maximumValueLabel: { if is_valid { return Text("VALID") } else { return Text("INVALID")} }()`