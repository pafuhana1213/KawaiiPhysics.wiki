> 📢 **最新ドキュメントは [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/docs/guides) へ移行しました。このページの内容は古い可能性があります。**

# スカートの物理設定

[English version](Tutorial-Skirt-en)

このチュートリアルでは、スカートの物理設定方法を解説します。

---

## 前提条件

- [クイックスタート](Quick-Start)を完了していること
- スカートのボーンが設定されたSkeletalMesh

---

## スカートの課題

スカートは髪と比べて以下の課題があります：

1. **複数のボーンチェーン** - 前後左右に複数のチェーンがある
2. **足との干渉** - 歩行時に足がスカートを貫通しやすい
3. **ボーン間の距離** - 隣接するチェーン同士が離れすぎる

---

## 基本的なスカート設定

### 単一チェーンの設定

まず、1つのボーンチェーンを設定します。

#### 参考パラメータ

| パラメータ | 参考値 | 説明 |
|-----------|--------|------|
| Damping | 0.2〜0.3 | 適度な減衰 |
| Stiffness | 0.1〜0.2 | 形状維持 |
| World Damping Location | 0.7〜0.9 | 移動時の安定性 |
| World Damping Rotation | 0.7〜0.9 | 回転時の安定性 |
| Limit Angle | 45〜90 | 大きな揺れを許容 |
| Gravity | (0, 0, -0.3) | 軽めの重力 |

### 複数チェーンの設定

スカートに複数のボーンチェーンがある場合：

1. **方法1: 複数のKawaiiPhysicsノード**
   - 各チェーンに別々のノードを使用
   - 設定を個別に調整可能

2. **方法2: 単一ノードで複数チェーン**
   - 共通の親ボーンを **Root Bone** に設定
   - 全チェーンが同じ設定で動作

---

## Bone Constraint（ボーン間距離の維持）

隣接するボーンチェーン同士が離れすぎるのを防ぐには、**Bone Constraint** を使用します。

**注:** v1.19でProduction Readyに昇格しました。

### 設定方法

1. **Bone Constraints** セクションを開く
2. ボーンのペアを追加
   - **Bone1:** 左側のボーン（例: `skirt_L_01`）
   - **Bone2:** 右側のボーン（例: `skirt_R_01`）
3. 同様に、隣接するボーンのペアを追加

### 参考設定

| パラメータ | 参考値 |
|-----------|--------|
| Global Compliance Type | Soft |
| Constraint Iteration Count (Before) | 1〜2 |
| Constraint Iteration Count (After) | 1〜2 |

### 注意事項

- 処理負荷が増加する場合があります
- DataAssetを使用すると、複数のAnimBPで設定を共有できます
- 正規表現ベースのボーン設定にも対応しています

---

## Sync Bone（足貫通対策）

*v1.20で追加*

**Sync Bone** は、参照ボーン（足など）の動きに応じてスカートボーンを同期させる機能です。従来はControlRigやPoseDriverで実装していた貫通対策を、KawaiiPhysicsノード単体で実現できます。

### 仕組み

参照ボーン（Source Bone）のリファレンスポーズからの移動量を、対象ボーン（Target Bones）に反映します。

### 設定方法

1. **Sync Bones** セクションを開く
2. **Source Bone:** 参照ボーン（例: `thigh_L`）を設定
3. **Target Bones:** 影響を受けるスカートボーンを設定
4. **Distance / Ratio / Amount:** 移動量の調整パラメータを設定

### 使用例

- 足を上げた時にスカートも一緒に持ち上がる
- 歩行時の足の動きにスカートが追従する

### メリット

- ControlRigやPoseDriverの追加設定が不要
- KawaiiPhysicsノード内で完結
- 物理シミュレーションと自然に統合

---

## 足との干渉防止（コリジョン）

歩行時に足がスカートを貫通するのを防ぎます。

**ヒント:** v1.20で追加された **Sync Bone** 機能も併用すると、より自然な結果が得られます。

### Capsule Limitsの使用

足には **Capsule Limits** が適しています。

#### 設定手順

1. **Capsule Limits** を追加
2. **Driving Bone** を太もものボーン（例: `thigh_L`）に設定
3. **Offset** でカプセルの位置を調整
4. **Radius** でカプセルの太さを調整
5. **Length** でカプセルの長さを調整
6. 反対側の足にも同様に設定

### 複数のコリジョン

足全体をカバーするには：

- 太もも用カプセル（左右）
- 膝〜ふくらはぎ用カプセル（左右）

---

## プリーツスカート vs フレアスカート

### プリーツスカート

ひだのあるスカートは、形状を維持する必要があります。

- **Stiffness** を高めに（0.2〜0.3）
- **Limit Angle** を小さめに（30〜45）

### フレアスカート

広がりのあるスカートは、柔らかい動きを表現します。

- **Stiffness** を低めに（0.05〜0.1）
- **Damping** を低めに（0.1〜0.2）
- **Limit Angle** を大きめに（60〜90）

---

## Curve Dataの活用

スカートの上部と裾で異なる動きを表現します。

### 例: 裾を柔らかくする

**Stiffness Curve Data:**
- X=0.0（腰）: Y=1.0
- X=1.0（裾）: Y=0.3

### 例: 裾の当たり判定を小さくする

**Radius Curve Data:**
- X=0.0（腰）: Y=1.0
- X=1.0（裾）: Y=0.5

---

## トラブルシューティング

### スカートが暴れる

- **World Damping** を上げる
- **Limit Angle** を小さくする
- **Teleport Distance Threshold** を確認

### 足がスカートを貫通する

- **Capsule Limits** を追加
- コリジョンの **Radius** を大きくする
- 複数のコリジョンで足全体をカバー

### ボーンチェーン同士が離れる

- **Bone Constraint** を設定
- 隣接するボーンのペアを追加

### パフォーマンスが悪い

- **Constraint Iteration Count** を下げる
- コリジョンの数を減らす
- **Update Physics Settings In Game** を無効にする

---

## 関連リンク

- [パラメータリファレンス](Parameters) - 全パラメータの詳細
- [FAQ](FAQ) - よくある質問
- [髪の設定](Tutorial-Hair)
- [アクセサリーの設定](Tutorial-Accessories)
