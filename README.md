# 📚 TETOMI

> 手から手へ、教科書とつながりを。

中央大学の学生どうしで、使い終わった教科書をキャンパスで手渡しする取引サービス。
大学メールで在籍を確かめた人だけが使えるので、知らない相手と取引する不安を減らせます。
送料はかからず、手数料は売れたときの 10% だけです。

- 本番: [tetomi.jp](https://tetomi.jp)
- 対象: 中央大学の学生（`@g.chuo-u.ac.jp` のメールで登録）

## 🚀 クイックスタート

Docker が動いている状態で、次を順に実行します。

```bash
pnpm install
```

```bash
cp .env.example .env.local
```

```bash
pnpm db:start
```

```bash
pnpm db:reset
```

```bash
pnpm dev:local
```

[http://localhost:3000](http://localhost:3000) でアプリが起動します。

パッケージの管理には pnpm を使います（版は `package.json` の `packageManager` に書いてあります）。
手元の DB には開発用のユーザーが入っています（パスワードは全員 `password123`）。

> ⚠️ `pnpm dev` は `.env.local` に書いた Supabase につながります。`.env.local` が本番を向いている場合、本番の DB を触ることになります。手元で試すときは必ず `pnpm dev:local` を使ってください。`dev:local` は接続先だけを手元の Supabase に差し替えて起動します。

## 🔄 取引の流れ

```
出品者: 出品する
   ↓
買い手: 購入希望を出す（受け渡し日の候補を選ぶ・カードを登録する）
   ↓          ※ この時点では請求されない
出品者: 承認する（または別の日を提案する）
   ↓
当日の昼休みにキャンパスで会う
   ↓
出品者: 買い手のQRを読み取る → このとき初めて決済される → 取引完了
```

お金が動くのは「実際に会って本を渡したとき」だけです。会えなかった取引で請求が起きないようにするためです。

## 🏗️ アーキテクチャ

```
ブラウザ ─→ Next.js（App Router / Vercel）─→ Supabase（Auth・DB・Storage）
                     │
                     ├─→ Stripe Connect（カード決済・出品者への入金）
                     └─→ Resend（メール送信）
```

- 画面は `app/` のページから `lib/` の関数を呼び、`lib/` が Supabase とやり取りします。
- 「誰が何を見られるか・書けるか」は DB 側の RLS（行ごとの権限）とトリガーで守ります。画面の制御は見た目の都合で、守りの本体は DB です。
- 決済・メール送信など秘密鍵が要る処理は `app/api/` のサーバー側だけで行います。

## 📁 ディレクトリ構造

```
app/                     # 画面と API（Next.js App Router）
├── page.tsx             # トップ
├── listings/            # 教科書一覧・詳細
├── sell/                # 出品（connect/ は出品者の入金口座登録）
├── checkout/            # 購入希望・カード登録
├── mypage/              # マイページ（出品・取引・メッセージ・設定）
├── admin/               # 運営向けの取引一覧
├── login/ signup/ ...   # 認証まわり
├── terms/ privacy/ legal/  # 利用規約・プライバシー・特商法表記
└── api/
    ├── payments/        # 決済・Stripe Connect・Webhook
    ├── reservations/    # 購入希望の作成・更新
    ├── listings/        # 画像アップロード
    ├── messages/        # 取引メッセージの送信
    ├── cron/            # 定時に呼ばれる処理（受け渡しリマインド）
    └── reverify/ recover/ recovery-email/  # 在籍の再確認・アカウント復旧

components/              # 共通の UI 部品（Navbar, ListingCard, PaymentQR など）

lib/                     # 画面から呼ぶ処理
├── supabase/            # Supabase クライアント（ブラウザ用・サーバー用・管理用）
├── operator.ts          # 運営アカウントの判定
├── payment-provider/    # 決済会社ごとの実装（Stripe / PAY.jp）
├── listings.ts reservations.ts messages.ts  # データの読み書き
├── reservation-flow.ts  # 取引の状態がどう移れるかの決まり
├── constants.ts         # 大学ドメイン・学部・手数料率などの定数
├── prerelease.ts        # 段階公開のフラグ
├── database.types.ts    # DB から自動生成した型（手で書き換えない）
└── __tests__/           # 単体テスト（vitest）

supabase/
├── schemas/             # DB の「今の姿」（テーブル・関数・ポリシー・ビュー・権限）
├── migrations/          # 本番に当てた変更の記録
├── tests/               # 権限の pgTAP テスト
└── seed.sql             # 手元用の開発データ

tests/e2e/               # 画面を実際に操作する E2E テスト
scripts/                 # シラバス取得・シード投入などの補助スクリプト
docs/                    # 設計判断・運用手順・テスト計画・画面モック
proxy.ts                 # リクエストの入口（ログイン状態の確認・段階公開の遮断）
```

## 🎯 ドメイン知識

### 出品のステータス

| ステータス | 意味 |
| --- | --- |
| 出品中 | 一覧に出ていて、購入希望を受け付けている |
| 予約済み | 取引が進んでいる |
| 完了 | 受け渡しと決済が済んだ |

### 取引（購入希望）のステータス

| ステータス | 意味 | 次に動かせる人 |
| --- | --- | --- |
| 申請中 | 買い手が購入希望を出した | 出品者（承認・別日の提案・お断り）／買い手（取り下げ） |
| 日程調整中 | 出品者が別の日を提案した | 買い手（承諾）／どちらか（取りやめ） |
| 承認済み | 受け渡し日が決まった | どちらか（取りやめ） |
| 完了 | QR を読み取り、決済が成立した | サーバーだけが書ける |
| キャンセル | 取りやめになった | ― |

この決まりは [lib/reservation-flow.ts](lib/reservation-flow.ts) と DB のトリガー（`supabase/schemas/03_functions/100_validate_reservation_update.sql`）の2か所で同じ内容を守っています。**変えるときは必ず両方を直してください。** 片方だけ直すと、画面と DB の判断が食い違います。

### 在籍の確認

- 登録できるのは `@g.chuo-u.ac.jp` のメールだけです。画面だけでなく、DB のトリガーでも弾きます。
- 在籍の確認には有効期限があり、期限が切れると出品と購入が止まります。大学メールで再確認すると戻ります。
- 卒業後も困らないように、ログイン用メールの切り替えと、復旧用アドレスの登録ができます。

### お金の決まり

| 項目 | 値 |
| --- | --- |
| サービス手数料 | 売れた価格の 10%（出品者の受取額は端数切り捨て） |
| 決済 | Stripe Connect。出品者ごとに入金口座を持つ |
| 請求のタイミング | 受け渡しの場で QR を読み取ったとき |

### 段階公開

環境変数 `NEXT_PUBLIC_RELEASE_PHASE` の数字で、使える機能を切り替えます。コードを変えずに、Vercel の環境変数を上げて再デプロイするだけで解禁できます。

| フェーズ | 使える機能 |
| --- | --- |
| 0 | 閲覧のみ（トップ・一覧・詳細） |
| 1 | 購入希望・決済 |
| 2 | 出品 |
| 3 以上 | すべて |

### データモデル（主なテーブル）

```
profiles             { id, name, university, faculty, grade, rating, enrollment_valid_until, ... }  # 公開してよいプロフィール
profiles_private     { id, university_email, recovery_email, recovery_email_verified, gender, ... }  # 本人だけが見る情報
listings             { id, title, subject, isbn, condition, price, image_urls, seller_id, status, faculties, ... }
reservations         { id, listing_id, buyer_id, seller_id, candidate_slots, status, ... }
messages             { id, reservation_id, sender_id, body, created_at }       # 1取引 = 1スレッド
message_reads        { ... }    # メッセージをどこまで読んだか
handover_reminders   { ... }    # 受け渡しリマインドを送った記録（二度送りの防止）
payment_customers    { ... }    # 買い手の決済情報（Stripe の顧客）
connect_accounts     { ... }    # 出品者の入金口座（Stripe Connect）
syllabus_courses     { ... }    # シラバスの授業
syllabus_textbooks   { ... }    # ISBN → 授業の逆引き
```

## ✨ 主な機能

- **出品**: バーコードを読み取ると ISBN から書名・著者・出版社を自動で入れる（OpenBD → Google Books の順に探す）。写真は複数枚。
- **シラバス照合**: ISBN から「その教科書を使う授業」を表示する。
- **検索・一覧**: 書名・授業名で検索し、状態や価格で絞り込む。
- **購入希望**: 受け渡し日を次の1週間から選ぶ（時間は昼休みで固定）。
- **取引メッセージ**: 取引の当事者2人だけが読めるやり取り。新しいメッセージはメールでも知らせる。
- **QR 決済**: 受け渡しの場で出品者が買い手の QR を読み取ると決済される。
- **メール通知**: 購入希望・承認などを Resend で知らせる。
- **受け渡しリマインド**: 受け渡しの2日前の朝と前日の夜にメールを送る。
- **カードの管理**: マイページでカードを登録・変更・削除できる。
- **運営画面**: 運営アカウントだけが、取引の状況を一覧で見られる（`/admin`）。
- **スマホ対応**: ホーム画面に追加してアプリのように使える。

## 🛠️ 技術スタック

| カテゴリ | 技術 |
| --- | --- |
| フレームワーク | Next.js 16（App Router）+ React 19 |
| 言語 | TypeScript |
| スタイリング | Tailwind CSS v4 |
| バックエンド | Supabase（Auth・PostgreSQL・Storage） |
| 決済 | Stripe Connect（PAY.jp の実装も切り替え用に残してある） |
| メール | Resend |
| バーコード読み取り | ZXing |
| テスト | vitest（単体）・pgTAP（DB の権限）・Puppeteer（E2E） |
| ホスティング | Vercel |
| CI・定時実行 | GitHub Actions |
| パッケージ管理 | pnpm |

## 🧪 テスト

| コマンド | 中身 |
| --- | --- |
| `pnpm test` | 単体テスト（手数料・状態の移り方・メール文面など） |
| `pnpm db:test` | DB の権限テスト。「見せてはいけないものが見えない」「見せるものは見える」を確かめる |
| `pnpm test:e2e` | 画面を実際に操作して、出品から決済までの流れを確かめる |
| `pnpm lint` | コードの書き方の検査 |

GitHub Actions には2つのワークフローがあります。

| ファイル | いつ動くか | 中身 |
| --- | --- | --- |
| [db.yml](.github/workflows/db.yml) | `develop` と `main` へのプルリクエストと push のたび | lint・型チェック・DB の権限テスト・型の生成漏れ・単体テスト。本番の DB には接続しない |
| [handover-reminder.yml](.github/workflows/handover-reminder.yml) | 毎日 日本時間 8:00 と 20:00 | アプリの API を呼び、受け渡しリマインドのメールを出させる |

## 🗄️ DB を変更する手順

DB の中身はすべて `supabase/` の中のファイルで管理します。ダッシュボードの SQL Editor で本番を直接変えることはしません。

1. `supabase/schemas/` の該当ファイルを直す
2. migration を作る
   ```bash
   pnpm db:sync add_listing_memo
   ```
3. できた migration ファイルを読み、権限まわりの順番などを確かめる
4. 手元で当て直してテストを通す
   ```bash
   pnpm db:reset
   ```
   ```bash
   pnpm db:test
   ```
5. 型を作り直す
   ```bash
   pnpm db:types
   ```
6. schemas・migration・型・テストをまとめてコミットする

本番への反映や注意点は [docs/operations/db-workflow.md](docs/operations/db-workflow.md) を読んでください。

## 🔐 環境変数

見本は [.env.example](.env.example) にあります。`.env.local` にコピーして値を入れます。

| 変数 | 用途 |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase への接続 |
| `SUPABASE_SERVICE_ROLE_KEY` | サーバー側だけで使う管理用キー |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` / `STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` | Stripe 決済 |
| `RESEND_API_KEY` / `MAIL_FROM` | メール送信 |
| `NEXT_PUBLIC_SITE_URL` | メール内リンクの戻り先 |
| `NEXT_PUBLIC_RELEASE_PHASE` | 段階公開のフェーズ |
| `CRON_SECRET` | 定時実行の API を呼ぶときの合言葉。GitHub の secrets にも同じ値を入れる |

秘密鍵（`NEXT_PUBLIC_` が付かないもの）はサーバー側だけで使います。`NEXT_PUBLIC_` を付けるとブラウザに渡ってしまうので、秘密鍵には付けないでください。

## 📖 ドキュメント

| 場所 | 中身 |
| --- | --- |
| [docs/decisions/](docs/decisions/) | 設計の判断とその理由（認証・セキュリティ・決済の法務確認など） |
| [docs/operations/](docs/operations/) | 運用手順（DB の変更・デプロイ前の確認・Stripe・メール設定） |
| [docs/testing/](docs/testing/) | テスト計画と見つかった問題 |
| [docs/mockups/](docs/mockups/) | 画面案のモック |

## 🤝 開発の進め方

- ブランチは `develop` を最新にしてから切り、`develop` へプルリクエストを出します。
- 本番への反映は `develop` → `main` のマージで行います。
- 大きな変更は小さく分けて、1つずつプルリクエストにします。
