# パラメータリファレンス

[English version](Parameters-en)

KawaiiPhysicsの全パラメータについて解説します。

---

## 目次

- [Modify Target](#modify-target)
- [Physics Settings](#physics-settings)
- [Curve Data](#curve-data)
- [Limits (コリジョン)](#limits)
- [Bone Constraint (実験的)](#bone-constraint-experimental)
- [External Force](#external-force)
- [World Collision](#world-collision)
- [External Force Presets](#external-force-presets)

---

## Modify Target

制御対象のボーンを設定します。

### Root Bone
指定ボーンとそれ以下のボーンを制御対象にします。

### Exclude Bones
指定したボーンとそれ以下のボーンを制御対象から除外します。

### Dummy Bone Length
0より大きい場合は、制御ボーンの末端にダミーボーンを追加します。ダミーボーンを追加することで、末端のボーンの物理制御が改善されます。

### Bone Forward Axis
ボーンの前方向を指定します。物理制御やダミーボーンの配置位置に影響します。

---

## Physics Settings

物理シミュレーションの基本パラメータです。

### Damping
減衰度。揺れの強さを制御します。値が小さいほど、加速度を物理挙動に反映します。
- **推奨値:** 0.1〜0.3

### Stiffness
剛性度。値が大きいほど、元の形状を維持します。
- **推奨値:** 0.05〜0.2

### World Damping Location
ワールド座標系におけるSkeletalMeshComponentの移動量の反映度。
- **推奨値:** 0.5〜0.8

### World Damping Rotation
ワールド座標系におけるSkeletalMeshComponentの回転量の反映度。
- **推奨値:** 0.5〜0.8

### Collision Radius
各ボーンのコリジョン半径。

### Limit Angle
物理挙動による回転制限。適切に設定することで荒ぶりを抑制できます。

### Target Frame Rate
ターゲットとなるフレームレート。

### Warm Up Frames
物理の空回し回数。物理処理が落ち着いてから開始・表示したい際に使用します。

### Teleport Distance Threshold
1フレームにおけるSkeletalMeshComponentの移動量が設定値を超えた場合、その移動量を物理制御に反映しません。瞬間移動時の荒ぶり防止に使用します。

### Teleport Rotation Threshold
1フレームにおけるSkeletalMeshComponentの回転量が設定値を超えた場合、その回転量を物理制御に反映しません。

### Planar Constraint
指定した軸に応じた平面上に各ボーンを固定します。

### Update Physics Settings In Game
各ボーンの物理パラメータを毎フレーム更新するフラグ。無効にするとパフォーマンスが僅かに改善しますが、実行中に物理パラメータを変更できなくなります。

### Reset Bone Transform When Bone Not Found
制御対象のボーンが見つからない場合にTransformをリセットするフラグ。基本的には無効を推奨します。

---

## Curve Data

各パラメータをボーン位置に応じて変化させるカーブデータです。

**計算式:**
```
RootBoneから特定のボーンまでの長さ / RootBoneから末端のボーンまでの長さ
```
この値（0.0〜1.0）におけるカーブの値を各パラメータに乗算します。

### Damping Curve Data
Dampingパラメータを補正します。

### Stiffness Curve Data
Stiffnessパラメータを補正します。

### World Damping Location Curve Data
World Damping Locationパラメータを補正します。

### World Damping Rotation Curve Data
World Damping Rotationパラメータを補正します。

### Radius Curve Data
Collision Radiusパラメータを補正します。

### Limit Angle Curve Data
Limit Angleパラメータを補正します。

---

## Limits

コリジョン設定です。

### Spherical Limits
球コリジョン。

### Capsule Limits
カプセルコリジョン。

### Planar Limits
平面コリジョン。

### Limits Data Asset
コリジョン設定（DataAsset版）。別AnimNode・ABPで設定を流用したい場合に使用します。

---

## Bone Constraint (Experimental)

ボーン間の距離を維持する実験的機能です。スカートなどに有効です。

### Global Compliance Type
Bone Constraintで用いる剛性タイプ。

### Constraint Iteration Count (Before Collision)
コリジョン処理前のBone Constraint処理回数。

### Constraint Iteration Count (After Collision)
コリジョン処理後のBone Constraint処理回数。

### Auto Add Child Dummy Bone Constraint
末端ボーンをBoneConstraint処理の対象にした場合、自動的にダミーボーンも処理対象にするフラグ。

### Bone Constraints
BoneConstraint処理の対象となるボーンのペアを設定します。スカートのように、ボーン間の距離を維持したい場合に使用します。

### Bone Constraints Data Asset
BoneConstraint設定（DataAsset版）。別AnimNode・ABPで設定を流用したい場合に推奨します。

---

## External Force

外力の設定です。

### Gravity
外力（重力など）。

### Enable Wind
WindDirectionalSourceによる風の影響を有効にします。ClothやSpeedTreeとの併用を目的としています。

### Wind Scale
WindDirectionalSourceによる風の影響度。

### External Forces
外力のプリセット。C++で独自のプリセットを追加可能です（Instanced Struct）。

### Custom External Forces
**注意: 非常に実験的な機能です**

BP・C++で独自のプリセットを追加可能です（Instanced Property）。

**重要:** AnimNodeをクリックするか、ABPをコンパイルしないと正常に動作しません。

---

## World Collision

レベル上のコリジョンとの判定設定です。

### Allow World Collision
レベル上の各コリジョンとの判定を行うフラグ。

**注意:** 有効にすると物理処理の負荷が大幅に上がります。

### Override Collision Params
SkeletalMeshComponentのコリジョン設定ではなく、独自のコリジョン設定をWorldCollisionで使用します。

### Ignore Self Component
WorldCollisionにて、SkeletalMeshComponentが持つコリジョン（PhysicsAsset）を無視するフラグ。

### Ignore Bones
WorldCollisionにて、指定したボーンのコリジョンを無視します。

### Ignore Bone Name Prefix
WorldCollisionにて、指定したプレフィックスを持つボーンのコリジョンを無視します。

---

## External Force Presets

外力プリセットの共通設定と各タイプの設定です。

### 共通設定

#### Apply Bone Filter
外力を適用するボーンを指定します。指定しなかったボーンには適用されません。

#### Ignore Bone Filter
外力を適用しないボーンを指定します。

#### External Force Space
外力の空間を指定します。

#### Random Force Scale
ランダムな外力スケールの範囲を指定します。

### Basic
基本的な外力プリセット。

- **Force Dir:** 外力の方向
- **Force Rate By Bone Length Rate:** 各ボーンに適用するForce Rateを補正
- **Interval:** 外力を適用する間隔

### Gravity
重力プリセット。

- **Force Rate By Bone Length Rate:** 各ボーンに適用するForce Rateを補正
- **Use Character Gravity Direction:** Character側で設定されたCustomGravityDirectionを使用
- **Use Character Gravity Scale:** Character側で設定されたGravityScaleを使用

### Curve
カーブベースの外力プリセット。

- **Force Curve:** 時間に応じて変化する外力をカーブで設定
- **Curve Evaluate Type:** カーブの評価方式
- **Substep Count:** 経過時間の分割数
- **Time Scale:** 時間のスケール
- **Force Rate By Bone Length Rate:** 各ボーンに適用するForce Rateを補正

---

## 関連リンク

- [クイックスタート](Quick-Start) - 基本的なセットアップ
- [FAQ](FAQ) - よくある質問
- [チュートリアル](Tutorials) - 用途別の設定ガイド
