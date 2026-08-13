> 📢 **最新ドキュメントは [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/docs/optimization) へ移行しました。このページの内容は古い可能性があります。**

# Tips

[English version](Tips-en)

KawaiiPhysicsの便利な機能やテクニックを紹介します。

---

## Dummy Bone

末端ボーンの物理制御を改善する機能です。

### こんな時に使う

- 前髪やイヤリングなど、ボーンチェーンが短い場合
- 末端ボーンの動きが不自然な場合
- 1本のボーンだけで揺らしたい場合

### 設定方法

1. **Dummy Bone Length** に0より大きい値を設定
2. 値はボーンの長さに応じて調整（5〜10程度から開始）

### ポイント

- Dummy Bone Lengthを設定すると、末端に仮想のボーンが追加される
- これにより末端ボーンも物理シミュレーションの影響を受けるようになる

---

## Curve Data

ボーンの位置（根元〜先端）に応じてパラメータを変化させる機能です。

### こんな時に使う

- 根元は硬く、先端は柔らかくしたい
- 先端ほど大きく揺らしたい
- 位置によってコリジョン半径を変えたい

### オススメのCurve

| Curve | 効果 |
|-------|------|
| **Stiffness Curve** | 先端を柔らかくする |
| **Damping Curve** | 先端の揺れを大きくする |
| **Radius Curve** | 先端のコリジョンを小さくする |

### 設定例：先端を柔らかくする

**Stiffness Curve Data:**
- X=0.0（根元）: Y=1.0
- X=1.0（先端）: Y=0.3

これにより、Stiffnessパラメータに0.3〜1.0の係数が掛かります。

---

## Bone Constraint

隣接するボーンチェーン同士の距離を維持する機能です。XPBD（Extended Position-Based Dynamics）を使用しています。

### こんな時に使う

- スカートのボーンチェーン同士が離れすぎる
- マントが広がりすぎる
- 複数のチェーンを連携させたい

### 設定方法

1. **Bone Constraints** セクションでボーンペアを追加
2. 隣接するボーン同士をペアに設定
3. **Global Compliance Type** で硬さを調整

### DataAssetで共有

**Bone Constraints Data Asset** を使うと、複数のAnimBPで設定を共有できます。正規表現ベースのボーン指定にも対応しています。

---

## Sync Bone

*v1.20で追加*

参照ボーンの動きに応じて対象ボーンを同期させる機能です。

### こんな時に使う

- スカートが足を貫通する問題を解決したい
- マントが体を貫通する問題を解決したい
- ControlRigやPoseDriverを使わずに貫通対策したい

### 従来の方法との比較

| 方法 | 特徴 |
|------|------|
| ControlRig | 高機能だが設定が複雑 |
| PoseDriver | ポーズベースで柔軟だが別途設定が必要 |
| **Sync Bone** | KawaiiPhysicsノード内で完結、シンプル |

### 設定方法

1. **Sync Bones** セクションを開く
2. **Source Bone:** 参照ボーン（例: 足のボーン）を設定
3. **Target Bones:** 影響を受けるボーン（例: スカートのボーン）を設定
4. パラメータで移動量を調整

---

## External Forces

外力のプリセットを適用する機能です。

### プリセットの種類

| プリセット | 用途 |
|-----------|------|
| **Basic** | 一定方向の力を適用 |
| **Gravity** | キャラクターの重力設定に連動 |
| **Curve** | 時間経過で変化する力 |

### 風の表現

1. **Enable Wind** を有効にする
2. レベルに **WindDirectionalSource** を配置
3. **Wind Scale** で影響度を調整
4. **Wind Direction Noise** でランダム性を追加（v1.19）

### ボーンフィルター

**Apply Bone Filter** / **Ignore Bone Filter** で、外力を適用するボーンを制限できます。

---

## 関連リンク

- [クイックスタート](Quick-Start) - 基本的なセットアップ
- [パラメータリファレンス](Parameters) - 全パラメータの詳細解説
- [チュートリアル](Tutorials) - 用途別の設定ガイド
- [FAQ](FAQ) - よくある質問
