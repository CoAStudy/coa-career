# CoA Career LP

添付デザイン（LP_素案）をそのまま再現した静的サイトです。HTML / CSS / JS のみで構成されており、ビルド不要でそのまま公開できます。

```
coa-career-lp/
├── index.html
├── css/style.css
├── js/main.js
├── assets/images/
│   ├── hero-photo.jpg          ← TOP画像（PC用）
│   ├── hero-photo-mobile.jpg   ← TOP画像（画面幅900px以下用）
│   ├── advisors/
│   │   ├── advisor-endo.png
│   │   ├── advisor-shibatani.png
│   │   └── advisor-ogata.png
│   └── logos/
│       ├── preferred-networks.png
│       ├── elephantech.png
│       ├── quantinuum.png
│       ├── vrain-solution.png
│       ├── renesas.png
│       └── orbital-lasers.png
└── README.md
```

## 差し替えが必要な素材

コード側の実装は完了していますが、以下の画像は仮素材（プレースホルダー）です。実際の写真・ロゴに差し替えてください。ファイル名を変えなければ、画像を上書きするだけで反映されます。

| ファイル | 内容 | 推奨サイズ |
|---|---|---|
| `assets/images/hero-photo.jpg` | TOP画像（PC用） | 2880×1308px（人物は右半分） |
| `assets/images/hero-photo-mobile.jpg` | TOP画像（画面幅900px以下用） | 1800×1244px（顔は上半分） |
| `assets/images/advisors/advisor-endo.png` | 遠藤美歌さんの顔写真 | 正方形 440px角以上 |
| `assets/images/advisors/advisor-shibatani.png` | 芝谷勇貴さんの顔写真 | 正方形 440px角以上 |
| `assets/images/advisors/advisor-ogata.png` | 雄賀多暁光さんの顔写真 | 正方形 440px角以上 |
| `assets/images/logos/*.png` | 導入企業ロゴ（Preferred Networks / Elephantech / QUANTINUUM / VRAIN Solution / RENESAS / Orbital Lasers） | 高さ80px程度、背景透過PNG |

**注意（ロゴ画像について）：** 各社ロゴは商標であるため、今回はダミーのテキストロゴを仮置きしています。実際の公開前に、各社から使用許諾を得た正式なロゴデータ（PNG/SVG、背景透過）に差し替えてください。既に許諾を得ている場合は、上表のファイル名のまま上書きすればレイアウト調整は不要です。

## そのまま動く箇所

- 配色・文言・レイアウト・レスポンシブ対応・求人カードの横スクロール矢印・スムーズスクロールは実装済みです。
- フォントは Google Fonts の Noto Sans JP を CDN 経由で読み込んでいます（インターネット接続が必要）。社内オフラインで確認する場合は表示が代替フォントになります。

## ローカルでの確認方法

ビルド不要です。`index.html` をブラウザで直接開くか、簡易サーバーを立てて確認してください。

```bash
# Python がある場合
cd coa-career-lp
python3 -m http.server 8000
# → http://localhost:8000 をブラウザで開く
```

---

## 公開手順

公開先は2か所あり、反映のしかたが異なります。

| 公開先 | 反映方法 |
|---|---|
| https://coanexus.com/coacareer/ （本番） | GitHub Actions を**手動で実行**する |
| https://coa-career.coastudy.workers.dev/ | `main` に反映すると Cloudflare が**自動で公開**する |

### 1. 変更を main に反映する
1. 作業用ブランチを作って変更し、「ローカルでの確認方法」の手順で表示を確認する
2. 確認が済んだら `main` に反映する（この時点で workers.dev 側は自動で更新されます）

### 2. 本番（coanexus.com）に反映する
1. GitHub のリポジトリページで「Actions」タブを開く
2. 左の一覧から「Manual FTPS Deploy」を選ぶ
3. 「Run workflow」を押し、ブランチが `main` になっていることを確認して実行する
4. 緑のチェックが付いたら、本番ページを開いて確認する

設定ファイルは `.github/workflows/deploy.yml` です。FTP の接続情報は GitHub の Secrets に登録されています。

### 登録フォームについて
どちらの公開先のフォームも、送信先は Cloudflare Worker（`src/worker.js`）の `https://coa-career.coastudy.workers.dev/api/submit` です。内容は Slack に通知されます。**workers.dev 側を停止すると、本番のフォームも送信できなくなります。**

### 注意
このリポジトリは一般公開（Public）です。非公開の求人情報、個人情報、パスワードや Webhook URL などは、ブランチも含めてアップロードしないでください。
