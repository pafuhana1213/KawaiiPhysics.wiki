# KawaiiPhysics Wiki 更新ルール

## 情報収集手順

1. **GitHubリポジトリから最新情報を取得**
   - メインリポジトリ: https://github.com/pafuhana1213/KawaiiPhysics
   - READMEから対応UEバージョンを確認
   - ソースコード（AnimNode_KawaiiPhysics.h）からUPROPERTYを確認

2. **Discussionsのアナウンスメントを確認**
   - URL: https://github.com/pafuhana1213/KawaiiPhysics/discussions/categories/announcements-%E3%82%A2%E3%83%8A%E3%82%A6%E3%83%B3%E3%82%B9
   - 各バージョンのリリースノートはDiscussionに投稿される
   - 例: v1.20.0 → #185, v1.19.0 → #170

3. **リリースページから詳細を取得**
   - https://github.com/pafuhana1213/KawaiiPhysics/releases
   - 各リリースにはDiscussion番号が記載されている

## ドキュメント構成

### 日本語版
- Home.md - トップページ、対応バージョン
- Parameters.md - 全パラメータリファレンス
- Tips.md - オススメ機能紹介
- Tutorial-Skirt.md - スカートチュートリアル
- Tutorial-Hair.md - 髪チュートリアル
- Tutorial-Accessories.md - アクセサリーチュートリアル
- FAQ.md - よくある質問
- Quick-Start.md - クイックスタート

### 英語版
- 各ファイルに`-en`サフィックスを付与
- 日本語版と同期して更新すること

### 採用実績ページ
- 日本語版: 採用実績-Adoption.md
- 英語版: Showcase-en.md

## 採用実績の更新ルール

### 並び順
- **各年内の作品は発売日順（新しいものから）で掲載**
- 同日発売の場合は任意の順序でOK

### 追加時に必要な情報
1. ゲームタイトル（日本語/英語）
2. YouTubeトレーラーURL（ビデオID）
3. 開発会社/パブリッシャー
4. 発売日（並び順の決定に必要）
5. 著作権表記（クレジットセクション用）

### 追加時のチェックリスト
1. 該当年のテーブルにゲーム情報を追加（発売日順を維持）
2. クレジットセクション（`<details>`内）に著作権表記を追加
3. 日本語版と英語版の両方を更新

### テーブル構造
- 3列×N行のテーブル形式
- YouTubeサムネイル: `https://img.youtube.com/vi/{VIDEO_ID}/mqdefault.jpg`
- 空セルには透明画像を使用（レイアウト維持のため）

### エントリ形式
```html
<td align="center" width="33%">
<a href="https://www.youtube.com/watch?v={VIDEO_ID}">
<img src="https://img.youtube.com/vi/{VIDEO_ID}/mqdefault.jpg" width="280"><br>
<b>ゲームタイトル</b></a><br>
<sub>開発会社 / パブリッシャー</sub>
</td>
```

## 更新時の注意点

### バージョン表記
- 新機能には `*v1.XX で追加*` を明記
- Production Ready昇格時は `*v1.XX で追加、v1.YY で Production Ready に昇格*`

### 新機能追加時のチェックリスト
1. Parameters.md の目次に追加
2. 該当するチュートリアルに使用例を追加
3. FAQ.md に関連Q&Aを追加
4. 英語版にも同様の更新を適用

### 対応バージョン情報
- 最新: v1.20.0 (2026年1月) - UE 5.3〜5.7対応
- レガシー: v1.11.1 - UE 4.27対応

### 配布方法（重要）
**注意: Unreal MarketplaceはFabに移行済み**

| 方法 | 種別 | URL |
|------|------|-----|
| Fab | 有料・優先サポート | https://www.fab.com/ja/listings/41c7f04b-7fce-44ef-ab72-b29869354b26 |
| GitHub | 無料 | https://github.com/pafuhana1213/KawaiiPhysics |
| GitHub Releases | 無料 | https://github.com/pafuhana1213/KawaiiPhysics/releases |
| Booth | 無料 | https://pafuhana1213.booth.pm/items/6275096 |

**表示順序:** Fab → GitHub → GitHub Releases → Booth

## 主要な機能と追加バージョン

| 機能 | 追加バージョン | 状態 |
|------|---------------|------|
| Bone Constraint | v1.14 | Production Ready (v1.19) |
| コンソール変数 | v1.16 | Production Ready |
| Limitsエクスポート | v1.16 | Production Ready |
| 複数Root Bone | v1.17 | Production Ready |
| コリジョン自動生成 | v1.17 | Production Ready |
| Simulation Space | v1.19 | Production Ready |
| Wind Direction Noise | v1.19 | Production Ready |
| Skeletal Component Movement Scale | v1.19 | Production Ready |
| Sync Bone | v1.20 | Production Ready |
| 重力処理改善 | v1.20 | Production Ready |
| AnimNotifyState: Set Alpha | v1.20 | Production Ready |
| Box/Plane可視化 | v1.20 | Production Ready |

## コミットメッセージ規則

```
[機能概要]: [詳細]

- 変更点1
- 変更点2
...

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
```

例:
```
v1.19/v1.20の新機能を反映: Sync Bone・Simulation Space・重力改善など
```

## GitHub Wikiについて

- このリポジトリはGitHub Wikiのクローン
- `.md`ファイルがWikiページとして表示される
- ファイル名がURLスラッグになる（スペースはハイフンに変換）
