# 技術レッスン

## フェーズ1: 作業台 (環境セットアップ)

最初の切削の前に道具を揃える

> 職人は最初の作品を始める前に作業台を整える

- [T01: 環境セットアップ](lessons/t01.md) - VS Code、Node.js、Git、ブラウザをインストールする。ターミナルで検証する。hello.htmlを書いて実行する。

## フェーズ2: コマンドライン (ターミナル)

マシンへの直通回線 - 大量作業ではテキストがクリックに勝る

> ボタンは観光客向け。コマンドは住人向け

- [T02: ターミナルの基礎](lessons/t02.md) - ナビゲート、作成、削除。マニュアルを読む。PATHとスピード技。
- [T03: パイプ & パワーツール](lessons/t03.md) - stdin/stdout/stderr、パイプ、grep/find/sed/awk、チェイン、小さなシェルスクリプト。

## フェーズ3: 本 (HTML/CSS)

構造と装飾、JavaScriptなし

> 本を作るように: 骨格 (HTML) とデザイン (CSS)

- [T04: Hello World](lessons/t04.md) - 初めてのウェブページ。ファイルを作成し、ブラウザで開く。
- [T05: HTMLタグ](lessons/t05.md) - 基本要素: 見出し、段落、リスト、リンク、画像。
- [T06: HTMLフォームとブロック](lessons/t06.md) - インタラクティブなHTML: input, select, textarea, バリデーション, details/summary。
- [T07: CSS基礎](lessons/t07.md) - 見た目を整える: セレクタ、色、フォント、ボックスモデル。
- [T08: CSSレイアウト](lessons/t08.md) - ページの構成: flexbox, grid, レスポンシブデザイン, メディアクエリ。
- [T09: CSSの限界に挑む](lessons/t09.md) - CSSだけのインタラクティブ: アニメーション, トランジション, :target, アコーディオン/タブ。

## フェーズ4: 脳 (JavaScript)

ページに思考とインタラクションを加える

> 本に筋肉と脳を加える

- [T10: JavaScript入門](lessons/t10.md) - JSの第一歩: console.log, 変数, 型, 関数。
- [T11: DOM操作](lessons/t11.md) - ページの制御: querySelector, createElement, イベント。
- [T12: フォームとダイアログ](lessons/t12.md) - ユーザー入力の処理: JSフォームバリデーション, ダイアログ要素。
- [T13: データ構造](lessons/t13.md) - 情報の整理: 配列, オブジェクト, ループ, 動的リスト。
- [T14: データの永続化](lessons/t14.md) - データの記憶: localStorage, JSON parse/stringify。
- [T15: Fetch API](lessons/t15.md) - サーバーとの通信: HTTPリクエスト, async/await, Promise。
- [T16: 動的サイト: ルーティング](lessons/t16.md) - 1ページで複数のビュー: ハッシュルーティング, コンポーネント, 状態管理。
- [T17: 動的サイト: オフライン](lessons/t17.md) - インターネットなしで動作: サービスワーカー, PWA, キャッシュ。
- [T18: 動的サイト: 仕上げ](lessons/t18.md) - プロダクション品質: パフォーマンス, 遅延読み込み, エラー処理。

## フェーズ5: タイムマシン (GitとGitHub)

全ての変更を記録し、他の開発者と衝突せずに協働する

> Gitはあなたのタイムマシン。GitHubはタイムトラベラーが集まる共有工房

- [T19: Gitの基礎](lessons/t19.md) - タイムマシン: 3つの領域、コミット、ブランチ、恐れずに取り消す。
- [T20: GitHubとコラボレーション](lessons/t20.md) - 共有工房: リモート、push/pull、GitHub Flow、プルリクエスト。
- [T41: Your GitHub Account](lessons/t41.md) - The key to the shared workshop: sign up, pick a username, turn on two-factor, public vs private.
- [T42: Connect Your Computer to GitHub](lessons/t42.md) - The key for the door: the GitHub CLI, your name and email in git, SSH keys, fixing 'Permission denied'.
- [T43: Your First Repository](lessons/t43.md) - From a folder on your computer to GitHub: .gitignore first, one command to publish, secrets kept out, a README.
- [T48: Your First Website on GitHub Pages](lessons/t48.md) - Five steps from an empty folder to a live web address: create the repository, push a page, switch on Pages, check it, put the link in the description.

## フェーズ6: 厨房 (バックエンド)

サーバー、API、データベース

> 料理を準備するレストランの厨房を作る

- [T21: Node.jsサーバー](lessons/t21.md) - 厨房を作る: HTTPサーバー, ファイル配信, リクエスト処理。
- [T22: APIエンドポイント](lessons/t22.md) - メニュー: REST設計, JSONレスポンス, ルーティング。
- [T23: JSONデータベース](lessons/t23.md) - レシピブック: ファイルの読み書き, JSONでCRUD。
- [T24: SQLite](lessons/t24.md) - ファイリングキャビネット: SQL, テーブル, CRUD, スキーマ, 外部キー。
- [T25: 認証](lessons/t25.md) - ID確認: セッション, クッキー, パスワードハッシュ, ログイン/ログアウト。
- [T44: Putting a Server Online](lessons/t44.md) - Your kitchen needs a building: your own machine with Tailscale Funnel, a small VPS with Caddy, or a platform. Costs, trade-offs, what changes in production.
- [T45: A Python Server with FastAPI](lessons/t45.md) - The same kitchen in Python: uv, routes that return HTML and JSON, typed parameters, tests with TestClient.
- [T46: HTML over the Wire with htmx](lessons/t46.md) - The kitchen sends finished plates: the server returns HTML pieces, htmx swaps them into the page. A FastAPI list with add and delete.

## フェーズ7: ロボットシェフ (AI)

人工知能の統合

> 百万冊の本を読んだロボットを厨房に雇う

- [T26: Ollamaとチャット](lessons/t26.md) - ロボットシェフ: ローカルLLMのセットアップ, チャットAPI, チャットインターフェース。
- [T27: フルスタックAIアプリ](lessons/t27.md) - レストラン全体: フロントエンド, バックエンド, AI, データベースをつなぐ。

## フェーズ8: フランチャイズキット (フロントエンドフレームワーク)

コンポーネントベースUIと型安全なJavaScript

> 手書きメニューからプロのPOSシステムにアップグレード

- [T28: React基礎](lessons/t28.md) - コンポーネント思考: JSX、Props、イベントハンドリング、リスト描画。
- [T29: Reactの状態とエフェクト](lessons/t29.md) - インタラクティブUI: useStateで記憶、useEffectで副作用。
- [T30: TypeScript](lessons/t30.md) - 型安全性: 型注釈、インターフェース、Reactコンポーネントの型付け。
- [T31: Next.js: ルーティングとレンダリング](lessons/t31.md) - ファイルベースルーティング、サーバーvsクライアントコンポーネント、レイアウト。
- [T32: Next.js: データとAPI](lessons/t32.md) - サーバーコンポーネントでのデータ取得、APIルート、完全なページの構築。
- [T40: Case Study: Shipping kakkoi.dev](lessons/t40.md) - A real Next.js site in production: static export, two languages, GitHub Pages, a meta CSP, stale deploys.

## フェーズ9: 本部 (バックエンドフレームワーク)

Nest.jsによるエンタープライズ級のバックエンドアーキテクチャ

> 全フランチャイズ店を管理する本部キッチンを構築する

- [T33: Nest.js: アーキテクチャ](lessons/t33.md) - モジュール、コントローラ、サービス、依存性注入。
- [T34: Nest.js: データと認証](lessons/t34.md) - DTO、バリデーション、データベース連携、認証ガード。

## フェーズ10: レゴキット (Web Components)

自分のHTMLタグを発明する - どのフレームワークでも動くプラットフォームネイティブなコンポーネント

> ブラウザに組み込まれたレゴブロック。フレームワーク不要で組み合わせる

- [T35: Web Components I](lessons/t35.md) - 自分のタグを発明する: Custom Elements、Shadow DOM、:host と ::part。
- [T36: Web Components II](lessons/t36.md) - テンプレート、スロット、ライフサイクル、シュガーレイヤーとしてのLit。

## フェーズ11: 設計図 (システム設計)

大規模システムの設計: スケール、ストレージ、キャッシング、トレードオフ

> 建築家はコンクリートを流す前に設計図を描く

- [T37: システム設計: フレームワーク](lessons/t37.md) - 要件、エンティティ、API、高レベル設計、ディープダイブ、トレードオフ。
- [T38: システム設計: スケールとストレージ](lessons/t38.md) - 垂直 vs 水平、SQL vs NoSQL、レプリケーション、シャーディング、CAP定理。
- [T39: システム設計: キャッシュ、キュー、パターン](lessons/t39.md) - キャッシュアサイド、キュー、ロードバランサ、CDN、モノリス対マイクロサービス、押さえておくべき数字。
