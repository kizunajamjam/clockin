# clockin（クロックイン）

小さなお店向けの、出退勤の打刻と勤怠管理を行う Web サービスです。企画から設計・実装まで一人で行いました。

- サイト: https://clockin-iota.vercel.app
- 使い方: [docs/05_manual/user-manual.md](docs/05_manual/user-manual.md)

## 主な機能

| 機能 | 内容 |
| --- | --- |
| 打刻 | お店の共有タブレット（スタッフを選んで暗証番号）か、自分のスマホ（位置情報で確認）で出退勤を記録 |
| 勤怠管理 | 出退勤の記録の確認・修正、CSV での出力 |
| スタッフ管理 | 招待リンクでスタッフを登録 |
| 店舗設定 | 店舗の情報、打刻のしかた、位置情報の範囲 |

いまは「最低限の勤怠管理」に絞って公開しています。シフト作成、給与計算、有料プラン（Stripe 決済）、プッシュ通知も実装済みですが、画面からは外しています。

## 技術

| 区分 | 使ったもの |
| --- | --- |
| フレームワーク | Next.js（App Router）/ React / TypeScript |
| スタイル | Tailwind CSS |
| DB・認証 | Supabase（PostgreSQL・Auth） |
| 決済 | Stripe |
| デプロイ | Vercel |

## 設計で意識したこと

- 管理用の権限でデータを操作する処理は、必ず共通の関数で「本人か・そのお店の所属か」を確かめてから実行する
- 要件定義・基本設計・詳細設計・DB 設計・レビュー記録を `docs/` に残してから実装した

## ドキュメント

```
docs/
├── 01_design/        要件定義・基本設計・詳細設計・法令の確認
├── 02_architecture/  DB 設計・サーバー処理
├── 03_development/   セットアップ・実装記録・ロードマップ
├── 04_review/        コードレビューの記録
└── 05_manual/        利用者向けの使い方
```

## 動かす

```bash
npm install
npm run dev   # http://localhost:3000
```

環境変数とデータベースの準備は [docs/03_development/setup.md](docs/03_development/setup.md) を参照してください。
