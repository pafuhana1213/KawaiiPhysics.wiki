> 📢 **最新ドキュメントは [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/docs/faq) へ移行しました。このページの内容は古い可能性があります。**

# FAQ / よくある質問

[English version](FAQ-en)

---

## 一般的な質問

### Q: KawaiiPhysicsとPhysicsAssetの違いは？

**A:** KawaiiPhysicsはPhysicsAssetを使わない軽量な物理シミュレーションです。

| 項目 | KawaiiPhysics | PhysicsAsset |
|------|---------------|--------------|
| セットアップ | 簡単（AnimBPのみ） | 複雑（PhysicsAsset作成が必要） |
| パフォーマンス | 軽量 | 重い |
| 精度 | シンプル | 物理的に正確 |
| 用途 | 髪、スカート、アクセサリー | 剛体シミュレーション、衝突 |

### Q: 商用利用は可能ですか？

**A:** はい。MIT Licenseですので、商用利用可能です。

### Q: 対応しているUnreal Engineのバージョンは？

**A:**
- **UE 5.3〜5.7:** フルサポート（v1.20.0）
- **UE 4.27:** レガシー対応（v1.11.1）

---

## セットアップの問題

### Q: 揺れが全く動かない

**A:** 以下を確認してください：

1. **Root Boneが正しく設定されているか**
   - 存在するボーン名を指定しているか確認
   - スペルミスがないか確認

2. **ノードが正しく接続されているか**
   - Final Animation Poseに繋がっているか確認

3. **プラグインが有効か**
   - Edit > Pluginsで確認

4. **パラメータが極端な値になっていないか**
   - Damping, Stiffnessを0.1程度にして確認

### Q: プレビューでは動くがゲーム中は動かない

**A:** 以下を確認してください：

1. **Animation Blueprintが正しいか**
   - 実際にゲームで使用されているAnimBPを編集しているか確認

2. **Tick設定を確認**
   - AnimBPの詳細設定でTickが有効になっているか確認

---

## パラメータ調整

### Q: 揺れが暴れる（荒ぶる）

**A:** 以下のパラメータを調整してください：

1. **World Damping Location/Rotation を上げる**
   - 0.8〜1.0程度に設定

2. **Teleport Distance Threshold を下げる**
   - 瞬間移動時のリセットが頻繁に起きている可能性

3. **Target Frame Rate を確認**
   - 実際のフレームレートと大きく乖離していないか確認

### Q: 揺れが硬すぎる

**A:** 以下を試してください：

1. **Stiffness を下げる** (0.01〜0.05)
2. **Damping を下げる** (0.05〜0.1)

### Q: 揺れが柔らかすぎる / 収まらない

**A:** 以下を試してください：

1. **Damping を上げる** (0.3〜0.5)
2. **Stiffness を上げる** (0.1〜0.3)

---

## コリジョンの問題

### Q: ボーンが体を貫通する

**A:** コリジョンを設定してください：

1. **Spherical Limits** または **Capsule Limits** を追加
2. 体との干渉部分にコリジョンを配置
3. **Collision Radius** を適切に設定

### Q: コリジョンが効かない

**A:** 以下を確認してください：

1. **Driving Bone が正しく設定されているか**
2. **Radius が小さすぎないか**
3. **Offset の位置が正しいか**

---

## パフォーマンス

### Q: 処理負荷を下げたい

**A:** 以下を試してください：

1. **Update Physics Settings In Game を無効にする**
   - ゲーム中にパラメータを変更しない場合は無効に

2. **World Collision を無効にする**
   - 必要ない場合は `Allow World Collision` をオフに

3. **Exclude Bones で不要なボーンを除外**
   - 揺らす必要のないボーンを除外

4. **ボーンチェーンを短くする**
   - 可能であれば揺らすボーンの数を減らす

### Q: LODごとに設定を変えたい

**A:** 現時点では直接的なLOD対応はありません。BlueprintでLODレベルに応じてパラメータを変更するか、AnimBPのロジックで制御してください。

---

## その他

### Q: 風の影響を追加したい

**A:** External Forces セクションで設定できます：

1. **Gravity** で重力方向を調整
2. **External Forces** でワールド空間の力を追加
3. カスタム実装は **Custom External Forces**（実験的機能）を使用

### Q: 複数の揺れ物を連携させたい

**A:** 以下の方法があります：

1. **Bone Constraint** を使用（v1.19でProduction Readyに昇格）
2. 複数のKawaiiPhysicsノードを直列に配置

### Q: スカートが足を貫通する

**A:** v1.20で追加された **Sync Bone** 機能を使用してください。参照ボーン（足）の動きに応じてスカートボーンを同期させることで、貫通問題を軽減できます。従来のControlRigやPoseDriverでの実装が不要になります。

コリジョン（Capsule Limits）と併用するとより効果的です。

### Q: 特定のアニメーション中だけ物理を無効にしたい

**A:** v1.20で追加された **AnimNotifyState: Set Alpha** を使用してください。アニメーションの特定区間でKawaiiPhysicsのAlpha値をオーバーライドできます。

### Q: Curveデータの使い方がわからない

**A:** Curveデータは、Root Boneから末端までの位置に応じてパラメータを変化させます。

- X軸: 0.0（Root Bone）〜 1.0（末端ボーン）
- Y軸: パラメータの乗数

例: Damping Curveで末端ほど減衰を弱くする場合、X=0で Y=1、X=1で Y=0.5 に設定。

### Q: エレベーターや移動プラットフォームで揺れが荒ぶる

**A:** v1.19で追加された以下の機能を使用してください：

1. **Simulation Space** を World Space または Base Bone Space に変更
2. **Skeletal Component Movement Scale** で移動量の影響度を調整

### Q: キャラクターが急に180度回転すると揺れがおかしくなる

**A:** **Simulation Space** を World Space または Base Bone Space に変更してください。従来のComponent Spaceでは1フレーム内での大きな回転に対応できませんでした。

---

## 解決しない場合

- [GitHub Discussions](https://github.com/pafuhana1213/KawaiiPhysics/discussions) で質問・相談
- [GitHub Issues](https://github.com/pafuhana1213/KawaiiPhysics/issues) でバグ報告
- [#KawaiiPhysics](https://twitter.com/search?q=%23kawaiiphysics) で情報共有
