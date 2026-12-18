# WorldName Studio
[English](#english) | [日本語](#%E6%97%A5%E6%9C%AC%E8%AA%9E)

---

## English
**WorldName Studio** is a lightweight, single-file multilingual random name generator that runs directly in your browser. Generate culturally aware names across **86 countries and regions**—with balanced distribution, row locking, initials filtering, and local favorites—without any installation, backend server, or account.

<img width="1612" height="908" alt="image" src="https://github.com/user-attachments/assets/17f12e5f-da48-4582-a217-834eb0151fee" />

### Features
* **Global Coverage & Presets:** Covers **86 countries and regions** across 5 continents and 19 subregions, plus **18 cultural and linguistic presets** (e.g., Nordic, Scandinavia, Latin America, MENA, Anglosphere, Francophone, Slavic, Sinosphere).
* **Culturally Aware Generation:**
  * Respects local name order (family-name-first for Japan, China, Taiwan, Hong Kong, South Korea, Vietnam, and Hungary; given-name-first elsewhere).
  * Handles gendered surnames where applicable (e.g., Iceland, Russia, Poland, Czechia, Slovakia, Bulgaria, Greece, Latvia, Lithuania).
  * Configurable middle name probability: culture-aware default (`Realistic Low`), global 15%, custom 0–50%, or off.
* **Dual-Language Script Display:** Shows native script alongside parenthetical readings when they differ (romanization in English UI; katakana/hiragana reading in Japanese UI).
* **Smart Filtering & Balanced Output:**
  * Choose **10–30** names per generation (slider, stepper, or quick buttons).
  * Filter by **Gender** (Any / Male / Female / Neutral) and **Initials (A–Z)** for given and family names, with diacritic/special-letter normalization (e.g., `Ł→L`, `Ø→O`, `Å→A`, `ß→S`).
  * Uses stratified equal distribution across selected countries and avoids duplicate combinations before falling back with a warning banner.
* **Lock & Regenerate:** Pin favorite rows individually (or use **Lock All / Unlock All**) so they are kept in place when regenerating the rest of the list.
* **Flexible Views & Copy Options:** Switch between **Table** and **Card** views, copy individual names, or bulk-copy as Displayed, Native only, CSV (with headers), TSV (Excel / Sheets), or Locked only.
* **Saved Names & Notes:** Star names (or **Save Locked / Save All**) to keep them locally in your browser. Search, filter by country or gender, add notes, and export as CSV (UTF-8 BOM), TXT, or JSON—or import JSON backups.
* **Theme & Bilingual UI:** Supports **Light / Dark / System** themes and **English / Japanese** UI (automatically follows your system language: `ja*` → Japanese, all others → English; can be manually overridden in Settings).

### Usage
1. Get the file using **either** method:
   * **Download ZIP:** Click the green **<> Code** button near the top of this repository page, select **Download ZIP**, and extract the archive.
   * **Clone via Git:**
```bash
git clone https://github.com/shiro-qube/worldname-studio.git
```
2. Open **`worldname_studio.html`** directly in any modern web browser (Chrome, Edge, Firefox, Safari, etc.).
3. Select countries or a preset on the left panel, adjust filters if needed, and click **Generate / Regenerate** (or press `Ctrl + Enter` / `R`).

**Note on Network Access:** No backend server or build step is required, and all name generation and saved data stay strictly on your device. However, the page loads **Tailwind CSS** (`cdn.tailwindcss.com`) and **Google Fonts** (`Inter`, `Noto Sans JP`) via CDN, so an internet connection is needed for full styling and web fonts.

### Keyboard Shortcuts
| Shortcut | Action |
| --- | --- |
| `Ctrl + Enter` (`Cmd + Enter` on macOS) | Generate / Regenerate names (Generator tab) |
| `R` | Generate / Regenerate names (Generator tab, when not typing in an input) |
| `Esc` | Close the Settings modal |

### Specification & Data Storage
| Item | Detail |
| --- | --- |
| **Coverage** | 86 countries & regions (5 continents / 19 subregions) / 18 presets |
| **Output Count** | 10–30 names per run (default: 10) |
| **Default Selection** | 7 countries (UK, US, France, Germany, Russia, Japan, Sweden) |
| **Settings Storage Key** | `localStorage` → `worldname_studio_settings_v1` |
| **Saved Names Storage Key** | `localStorage` → `worldname_studio_saved_v1` |
| **Export Formats (Saved)** | CSV (`worldname-saved.csv`, UTF-8 BOM), TXT (`worldname-saved.txt`), JSON (`worldname-saved.json`) |
| **External CDNs** | Tailwind CSS Play CDN, Google Fonts (`Inter`, `Noto Sans JP`) |

**Note on Local Data:** Saved names and settings are stored in your browser's `localStorage` (scoped to the browser/profile and file origin). Clearing site data will erase them, so use **Export JSON** in **Settings** or the **Saved** tab to keep a backup.

**Note on Duplicate Fallback & Skipped Countries:** If your current gender/initials filters match no names in a selected country, that country is skipped and listed in a warning banner. If the total number of unique combinations is smaller than the requested output count, balanced duplicates are added with a warning. If locked rows exceed the target count, all locked rows are preserved.

### Project Structure
```text
worldname-studio/
├── README.md
├── LICENSE
└── worldname_studio.html
```

### Contributing
Issues and Pull Requests are welcome!
* **Expanding name pools or countries:** You can add entries to the `COUNTRIES` array (or shared pools such as `POOL_ANGLO`, `POOL_SPANISH`, `POOL_ARAB`, `POOL_PORTUGUESE`) in `worldname_studio.html`. Please keep native script, English romanization, and Japanese reading paired together.
* **Adding a UI language:** Extend the `I18N` dictionary and localized labels in `CONTINENTS`, `SUBREGIONS`, `PRESETS`, and `COUNTRIES`.
* **Bug reports:** Please include your browser name, UI language, selected filters (countries, gender, initials), and steps to reproduce.

### License
[MIT License](LICENSE)

---

## 日本語
**WorldName Studio（世界人名ジェネレーター）** は、ブラウザ上でそのまま開くだけで使える単一HTMLファイルの多言語人名ランダム生成ツールです。インストールやサーバー、アカウント登録は一切不要で、**86か国・地域**に対応した人名を均等排出・ロック維持・イニシャル絞り込み・ローカル保存付きで生成できます。

### 特徴
* **世界86か国・地域＆広域プリセット:** 5大陸・19サブリージョンにまたがる **86か国・地域** を収録し、**18種類の広域・言語圏プリセット**（北欧、スカンディナヴィア、ラテンアメリカ、中東・北アフリカ、英語圏、フランス語圏、スラブ語圏、中華圏など）で一括選択できます。
* **文化圏を考慮した名前生成:**
  * 姓名の語順に対応（日本・中国・台湾・香港・韓国・ベトナム・ハンガリーは「姓→名」、その他の地域は「名→姓」）。
  * 性別で姓が変化する国・地域に対応（アイスランド、ロシア、ポーランド、チェコ、スロバキア、ブルガリア、ギリシャ、ラトビア、リトアニアなど）。
  * ミドルネーム生成率を設定可能（文化圏考慮の低確率 / 全地域で15% / カスタム0〜50% / オフ）。
* **原語＆読みの併記表示:** 原語表記と表示言語の読みが異なる場合のみ括弧付きで併記します（日本語UIでは海外名にカタカナ読み・日本名にひらがな読み、英語UIでは非ラテン文字の名前にローマ字表記を併記）。
* **絞り込み＆均等排出:**
  * 出力数は **10〜30件** から選択可能（スライダー / 数値入力 / クイックボタン）。
  * **性別**（指定なし / 男性 / 女性 / 中性的）および **イニシャル（A〜Z）** による姓・名それぞれの絞り込みに対応（`Ł→L`、`Ø→O`、`Å→A`、`ß→S` などの特殊文字・ダイアクリティカルマーク正規化済み）。
  * 選択した国から均等に排出し、重複を避けたユニークな組み合わせを優先して生成します。
* **ロック＆再生成:** 気に入った行を個別にロック（または **全ロック / 全ロック解除**）し、そのまま保持した状態で残りを再生成できます。
* **表示切替＆多彩なコピー:** **テーブル表示 / カード表示** の切り替えに対応。個別コピーに加え、表示形式のまま・原語表記のみ・CSV（見出し付き）・TSV（Excel / スプレッドシート向け）・ロック中のみの一括コピーが可能です。
* **保存済みリスト＆メモ機能:** 星ボタン（または **ロック中を保存 / 全件保存**）でブラウザ内に保存できます。名前・メモでの検索、国・性別での絞り込み、メモ記入のほか、CSV（UTF-8 BOM付き）・TXT・JSON形式での書き出し、JSONバックアップの読み込みに対応しています。
* **テーマ＆バイリンガルUI:** **システム / ライト / ダーク** のテーマ切替と、**日本語 / 英語** の表示言語切替に対応（初期状態はブラウザのシステム言語を自動判定：`ja*` → 日本語、その他 → 英語。設定から手動切替・自動追従への復元が可能）。

### 使い方
1. 以下の **どちらか** の方法でファイルを入手します。
   * **ZIPでダウンロード:** このページ上部にある緑色の **<> Code** ボタンをクリックし、**Download ZIP** を選択してダウンロード後、ZIPファイルを解凍します。
   * **Gitでクローン:**
```bash
git clone https://github.com/shiro-qube/worldname-studio.git
```
2. **`worldname_studio.html`** をモダンブラウザ（Chrome・Edge・Firefox・Safariなど）で開きます。
3. 左パネルで国・地域またはプリセットを選び、必要に応じて条件を調整して **「生成 / 再生成」** をクリックします（`Ctrl + Enter` / `R` キーでも実行可能）。

**ネットワーク接続について:** バックエンドサーバーやビルド手順は不要で、生成処理や保存データはすべてお使いの端末内で完結します。ただし、スタイル適用とWebフォント読み込みに **Tailwind CSS**（`cdn.tailwindcss.com`）と **Google Fonts**（`Inter`、`Noto Sans JP`）のCDNを利用しているため、本来のレイアウト・フォントで表示するにはインターネット接続が必要です。

### キーボードショートカット
| ショートカット | 操作 |
| --- | --- |
| `Ctrl + Enter`（macOSは `Cmd + Enter`） | 生成 / 再生成（生成結果タブ） |
| `R` | 生成 / 再生成（生成結果タブ・入力欄にフォーカスがないとき） |
| `Esc` | 設定モーダルを閉じる |

### 仕様・データ保存について
| 項目 | 内容 |
| --- | --- |
| **対応地域** | 86か国・地域（5大陸 / 19サブリージョン） / 18プリセット |
| **出力数** | 10〜30件（初期値: 10件） |
| **初期選択国** | 7か国（イギリス、アメリカ合衆国、フランス、ドイツ、ロシア、日本、スウェーデン） |
| **設定保存キー** | `localStorage` → `worldname_studio_settings_v1` |
| **保存データキー** | `localStorage` → `worldname_studio_saved_v1` |
| **書き出し形式（保存済み）** | CSV（`worldname-saved.csv`・UTF-8 BOM付き）、TXT（`worldname-saved.txt`）、JSON（`worldname-saved.json`） |
| **外部CDN** | Tailwind CSS Play CDN、Google Fonts（`Inter`、`Noto Sans JP`） |

**ローカルデータについての注意:** 保存済みの名前や設定はお使いのブラウザの `localStorage` に保存されます。閲覧データの削除などで消去される可能性があるため、必要に応じて **設定** または **保存済み** タブの **JSON書き出し** でバックアップを取ってください。

**重複補完・スキップ時の仕様について:** 選択した国に現在の性別・イニシャル条件へ一致する名前が存在しない場合、その国はスキップされ警告バナーに表示されます。また、条件で作成できるユニークな組み合わせが出力数に満たない場合は、警告を表示したうえで極力重複を抑えつつ補完出力します。ロック中の行が出力数を超えている場合は、すべてのロック行を保持します。

### ディレクトリ構造
```text
worldname-studio/
├── README.md
├── LICENSE
└── worldname_studio.html
```

### コントリビュート
バグ報告・改善提案・Pull Requestを歓迎します！
* **名前データや対応国の追加:** `worldname_studio.html` 内の `COUNTRIES` 配列（または `POOL_ANGLO`・`POOL_SPANISH`・`POOL_ARAB`・`POOL_PORTUGUESE` の共通プール）に追加できます。原語表記・英語表記（ローマ字）・日本語読みをセットで記載してください。
* **表示言語の追加:** `I18N` 辞書および `CONTINENTS`・`SUBREGIONS`・`PRESETS`・`COUNTRIES` 内の各ラベルを拡張することで対応できます。
* **不具合報告:** ご利用のブラウザ、表示言語、選択していた条件（国・性別・イニシャル）、再現手順を添えてIssueでお知らせください。

### ライセンス
[MIT License](LICENSE)
