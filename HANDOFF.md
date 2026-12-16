# 引き継ぎメモ：HPリニューアル（renewal.html）

最終更新：2026-12-15
新しいセッションでは、まずこのファイルを読んでから作業を始めてください。

## 状況

- 新デザインは **`renewal.html`** に作成済み。本番の `index.html` は旧デザインのまま（まだ入れ替えていない）。
- 作業ブランチ：`claude/happy-cerf-evb2t5`（すべて push 済み）
- 本番（b-core.space）の配信元ブランチ：`claude/press-share-feature-7rebih`（README 参照）
- プレビュー（Claude Artifact・リンクを知っていれば誰でも閲覧可）：
  https://claude.ai/artifact/B8sbdh33Fyjc34j5FQWCAi
  - slug：`5214c64a-2895-4391-b618-872818308977`
  - 公開設定が public なので、再公開時は `shared_live: "public"`、`artifact_title: "B-CORE | 一生懸命≠本気"` が必要
  - 公開しているファイル：`index.html`（中身は renewal.html）、`images/coach-*.jpg/.webp`、`images/product-spasub.jpg`、`images/ogp-renewal.jpg`
  - 再公開は publish_files で `{as: "index.html", path: renewal.html}` を送る。base_version は get_artifact で最新を確認

## 次にやること（優先順）

1. **LINE指導の Stripe 決済リンク**：本番リンク `https://buy.stripe.com/dRm28q71UcY87MPbNC5Vu09` を `STRIPE_LINKS.line_coaching` に設定済み（2026-12-15）。テスト用 `STRIPE_TEST_LINKS.line_coaching` は空（file:/localhost では LINE に飛ぶ）。残り：オーナー側の Stripe 設定（下記）が済んでいるかの確認。
   - 入れるとプランページの LINE指導ボタンが「申し込む（カード決済）」に変わり、下に「決済後、LINEの友だち追加画面に移ります／まず相談したい方は LINEで質問する」が出る（`data-stripe` / `data-stripe-only` の仕組み）。空のあいだは LINE に飛ぶ。
   - オーナー側の Stripe 設定（依頼済み）：
     - 商品「LINE指導」、継続・毎月・3,000円（税込）
     - Payment Link の「支払い後の動作 → リダイレクト」に `https://lin.ee/QpZQsAU`
     - カスタムフィールド「LINEの表示名」（任意）
     - カスタマーポータルで LINE指導を解約可能にする
     - 旧月額プラン（ONLINE / ONLINE α / デリバリーお得プラン）の決済リンクが有効なら停止
   - 申し込みの流れ（決定済み）：
     - 決めている人：HP → Stripe 決済 → LINE 友だち追加へ自動リダイレクト
     - 迷っている人：無料診断（LINE）→ 診断動画を返すときに同じ決済リンクを LINE で案内
2. **Zoomレッスンの Stripe 決済リンク**：`https://buy.stripe.com/cNi14m85Y1fq2svcRG5Vu0a` を設定済み。税込4,000円。返金ルール：日程確定前のキャンセル／日程が決まらない場合は全額返金、日程確定後は返金なし（プラン・FAQ・特商法に反映済み）。
3. **実績・証拠の掲載**（素材待ち）：分析動画の例、受講者の声、改善の前後比較。本物の素材のみ。作り話は載せない。
4. **本番への切り替え**（オーナーの OK 待ち）：`renewal.html` を `index.html` に入れ替えて、配信元ブランチに反映する。切り替え後に効くもの：OGP 画像 `images/ogp-renewal.jpg`、JSON-LD。
5. 未確定の情報（決まったら特定商取引法の表記などに反映）：
   - デリバリー個別指導の「県外は交通費別途」の扱い。現在は「神奈川県内は交通費無料、県外は別途」と表記している。オーナーが「神奈川県内のみ対応」の意味だった場合は直す。

## 決定済みの内容（勝手に変えないこと）

### 表紙
- 黒の全画面。「一生懸命」は白、「≠」は白い棒と金色の斜線、「本気」は光沢から現れる演出（炎は廃止）。
- 補足文は「課題を明確にして、本気の練習を。」のみ。（）付きの小文字は削除済み。

### トップの順番
1. 表紙
2. 無料診断の紹介
3. STORY（黒）
4. CONCEPT
5. MESSAGE（黒・署名なし）
6. SERVICE
7. 無料診断の流れ
8. コーチ
9. PHILOSOPHY
10. よくある質問
11. 申し込み

### プラン（この順）
1. **無料パーソナル動作診断**：¥0・お一人様1回限り・LINE から申し込み
2. **LINE指導**：¥3,000/月（税込）・相談/アドバイス無制限・動画分析/フィードバック・カード自動払い
3. **Zoomレッスン**：¥4,000/1回（税込）・1時間・申し込み時にカード決済→LINEで日程調整・日程確定後の返金なし
4. **デリバリー個別指導**：¥4,500/1時間（税込）・神奈川県内は交通費無料・当日現金・人数の記載なし（「最大3人」は削除）
5. **チーム指導・外部指導**：お問い合わせください

### その他
- スパサブはプランから削除済み。ストアページには残っている（Stripe で販売中）。
- 「B-COREについて」ページは削除済み（`#about` はトップへ転送）。
- 申し込みはすべて LINE（https://lin.ee/QpZQsAU）に統一。申し込み文面の小窓は削除済み。
- 全体は明るいデザイン（参考：aimokuyokai.com）。表紙・STORY・MESSAGE だけ黒＋金。
- 白い面（明るいセクション・各ページ）には、オーナー提供の試合写真8枚を背景にうっすら敷いている（`images/bg/photo-1〜8.webp`、白黒、薄い膜を重ねる `.has-photo`、`--photo` で各セクションに割り当て）。写真は目立たせない方針。

## 技術メモ

- 1ファイルの静的サイト。ハッシュでページを切り替える（`.vpage`、`PAGES` / `ALIASES`）。
- フォントは Google Fonts（Noto Sans JP、Noto Serif JP 500/700/900）。外部 CDN を使わない旧方針からは外れている。
- `file:` や localhost で開くと Stripe はテストモード（テストリンクを使い、画面下にテスト表示が出る）。
- 確認は Playwright（Chromium はインストール済み）で行う。デスクトップ 1440px と iPhone 13 で、スクロールして `.reveal` を表示させてから撮影する。
- gstack の `/design-review` の観点で点検済み：コントラスト、12px 未満の文字、タップ領域、見出しの段、エラー。
- コミットメッセージは日本語。末尾に Co-Authored-By と Claude-Session を付ける。

## LINE 公式アカウントとの連携（2026-12-16）

- ベーシックID：`@512tjvay`（友だち追加リンク https://lin.ee/QpZQsAU）
- HP のボタンは「最初の一言」が入った状態で LINE を開く（`https://line.me/R/oaMessage/@512tjvay/?<文>`）。
  - 無料診断の各ボタン → 「無料診断を申し込む」
  - デリバリーのボタン → 「デリバリー個別指導の相談」
  - 決済後のありがとうページ（`#thanks-line` / `#thanks-zoom`）→ 「LINE指導を申し込みました」／「Zoomレッスンを申し込みました」
- LINE 側の応答メッセージは、上の文と**完全に同じ文**をキーワードにする（オーナーが設定）。
- 本番切り替え後に、Stripe の決済リンク2本の「支払い後のリダイレクト先」を
  `https://b-core.space/#thanks-line` と `https://b-core.space/#thanks-zoom` に変える（それまでは lin.ee のまま）。
- タグ運用（オーナー）：無料診断済、LINE指導会員、Zoom、デリバリー、チーム。
