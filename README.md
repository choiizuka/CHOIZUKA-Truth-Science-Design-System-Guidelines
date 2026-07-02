# CHOIZUKA-Truth-Science-Design-System-Guidelines
CHOIIZUKA『Truth-Science』共通UI/UX設計仕様書 (Design System Guidelines) 1. デザイン哲学（Core Aesthetic Philosophy）

[🇺🇸 for English - Google Translate →](https://translate.google.co.jp/?hl=ja&sl=ja&tl=en&text=https://github.com/choiizuka/CHOIZUKA-Truth-Science-Design-System-Guidelines&op=translate)

---

# 📑 CHOIIZUKA『Truth-Science』共通UI/UX設計仕様書 (Design System Guidelines)

## 1. デザイン哲学（Core Aesthetic Philosophy）

- 1. ジョブズ・クオリティ（ノイズの全廃）: ユーザーに対して、無骨な進捗率（％）や生のシステムエラー（赤文字コード）などの「メカニカルなノイズ」を一切見せない。
- 2. 引き算の美学: 装飾のための余計なボーダー、過度なグラデーション、不要なエフェクトはすべて削ぎ落とし、コンテンツ（知見・思想）が最も際立つミニマルな美しさを追求する。
- 3. 宇宙・科学・真理のトーン: 静寂でありながら知的、未来志向でありながら人間のぬくもりを感じさせる空気感をフォントの余白と配色で表現する。

---

## 2. カラーパレット・テーマ制御（Color & Theme Strategy）

すべてのコンポーネントは、「OS設定による完全自動切り替え」を基本とし、手動トグル時は <html> または :root の data-theme 属性を書き換えることでCSS変数（Custom Properties）を一斉制御する。

🌓 2-1. ライトモード (Light Theme)

自然な紙とインクのコントラストを意識し、眩しすぎない白と、純黒ではない深みのあるグレーを使用。

* 主要背景色 (--bg): #ffffff (ピュアホワイト)
* ボックス・チャット背景色 (--chat-bg): #f8f9fa (薄い寒色系のグレー)
* メイン文字色 (--text): #212529 (墨色に近い黒)
* 境界線・アクセント線 (--border): #dee2e6 (主張しない薄いグレー)
* ブランドアクセント色 (--accent): #007bff (知的でクリアなデジタルブルー)
* 
🌌 2-2. ダークモード (Dark Theme)

深淵な宇宙をイメージし、有機ELディスプレイでも焼き付きが起きにくく、夜間の読書でも目が疲れないダークグレーを基調とする。

* 主要背景色 (--bg): #111111 (漆黒の一歩手前)
* ボックス・チャット背景色 (--chat-bg): #1a1a1a (奥深いグレー)
* メイン文字色 (--text): #ffffff (ピュアホワイト)
* 境界線・アクセント線 (--border): #333333 (闇に溶け込むグレー)
* ブランドアクセント色 (--accent): #007bff (暗闇に鋭く光るインテリジェンスブルー)

---

## 3. タイポグラフィ・余白（Typography & Spatial Layout）

* フォント指定: システム標準の最も美しいサンセリフ（ゴシック体）を継承。 font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
* ヘッダーデザイン: タイトル（CHOIIZUKA-AI など）は中央配置、または両端。文字間隔（letter-spacing: 0.1em;）を広く取り、格式高い佇まいを演出する。
* 余白（Padding / Margin）: 画面端に窮屈に要素を配置せず、最低でも 1.5rem 〜 2rem の広大な余白（思考の余白）を確保する。

---

## 4. ユーザー体験・状態遷移（UX & Interaction States）

⏳ 4-1. 接続中および「エラー発生時」の振る舞い（誠実な美学）

* 【原則：機械的ノイズの禁止】: 45%といった生の進捗率や、「あと10秒で再試行」のようなカウントダウンなどの機械的ノイズは、ユーザーに焦燥感を与えるため一切の表示を禁止する。
* 【原則：無限サイレントリトライの禁止】: 通信が失敗しているのに、それをユーザーに隠して裏で永久にリトライを回し続け、ユーザーを放置状態（ブラックボックス）に陥らせてはならない。
* 【OK：一度だけの誠実な通知】: 実際に処理が失敗・タイムアウトした場合は、その瞬間に一度だけ、Truth-Scienceのトーンに沿った静かで優しいメッセージを表示し、ユーザーに「今何が起きているか」を誠実に開示する。
    * エラー表示の推奨例: 「接続がうまくいかなかったみたい。少し時間を置いてもう一度試してみてね。🍵」
    * デザインルール: 赤文字や警告マークは使わず、通常のメッセージ（--textカラー）または落ち着いたグレーで静かに表示すること。

🍵 4-2. サーバー混雑時の切り返し（お茶タイム・哲学の余白）

サーバー側の最大並列処理数を超えてユーザーを待たせる（あるいは429でお断りする）場合、拒絶を明るいホスピタリティへと変換する。

* メッセージの固定化: 「ごめんね！今他のユーザーの対応中なんだ！お茶でも飲んで少し待ってくれるかな？🍵✨」
* 哲学的な問いの挿入（必須仕様）: メッセージの直下に、30年の知見をベースとした「心が落ち着く哲学的な問い」を Math.random() で1つランダムにパッと出力する。
    * スタイル：フォントを斜体（italic）にし、文字色を少し薄め（#888）に設定。左側に太さ 3px のアクセントライン（--accent）を通した専用の引用ボックス（.philosophy-box）内に配置すること。

---

## 5. コンポーネント実装の絶対ルール（AI軍団コード規約・開発段階）

* この仕様は原則開発時、実装確定後は正規的にファイルを分割整理する
* また必要性があれば最小限ライブラリなどは採用することがある

1. 1ファイル完結（カプセル化）: 原則としてHTML、CSS、JavaScriptは、いつでも別のリポジトリや固定ページへコピペして独立動作（確定）できるよう、1つの .html ファイルに内包して記述すること。
2. ノー・ライブラリ: Tailwind CSSやBootstrapなどの外部フレームワークは、将来の仕様変更や読み込み遅延のトラブル元になるため一切禁止する。CSSはすべてピュアなネイティブコードで記述すること。
3. レスポンシブの義務: PCの大画面から、iPad、iPhone（スマホ）の縦画面まで、一切レイアウトが崩れず、縦に美しくスクロールして収まるよう、フレックスボックス（display: flex; flex-direction: column;）をベースに構築すること。

---

## Contact / Links

- Web Site: https://choiizuka.com/
- Web Media EN: https://choiizuka.wordpress.com/
- GitHub: https://github.com/choiizuka?tab=repositories
- Homepage: https://choiizuka.com/
- CHOIIZUKAPEDIA: https://choiizuka.com/pedia/

---

## SNS

- X (Choapp CEO): https://x.com/choappceo
- X (CHOIIZUKA): https://x.com/choiizuka
- X (CHOIIZUKAWORLD): https://x.com/CHOIIZUKAWORLD
- Instagram (activity): https://www.instagram.com/choiizuka/
- Instagram (photography): https://www.instagram.com/toshihide.choiizuka/
- Threads: https://www.threads.com/toshihide.choiizuka/
- YouTube (live coding / work log): https://youtube.com/@choiizuka/

- Search "CHOIIZUKA" on the web.

---
(C) 2026 CHOIIZUKA.COM


