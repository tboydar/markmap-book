# markmap-book · 用 Markdown 建立心智圖網站

用 Markdown 撰寫心智圖，透過 [markmap-cli](https://github.com/markmap/markmap) 批次轉換成可獨立瀏覽的 HTML，並搭配 [Hugo](https://gohugo.io/) 與 [Anatole](https://github.com/lxndrblz/anatole) 主題建立文章索引、說明頁與嵌入預覽。內容保留為純 Markdown，不依賴特定線上心智圖平台。

## 先讀兩張範例

| 心智圖來源 | Hugo 文章 |
| --- | --- |
| [向上管理](mindmap/articles/sample.md) | [向上管理（Manage up）](content/english/post/2022-01-24-markmapbook.md) |
| [心智圖工具比較](mindmap/articles/sample-2.md) | [markmap + GitHub Pages](content/english/post/2022-01-17-manage-up.md) |

只想閱讀內容，可直接開啟上表的 Markdown。若需要展開與收合節點的互動效果，再依下方步驟產生 HTML。

## 功能亮點

- **Markdown 即來源**：心智圖內容放在 `mindmap/articles/`，可直接用 Git 管理版本。
- **批次轉換 HTML**：`convertHtml.sh` 會把心智圖 Markdown 轉成 `_book/mindmap/articles/*.html`。
- **文章嵌入預覽**：Hugo 文章可用 iframe 嵌入已產生的心智圖頁面。
- **GitHub Pages 部署**：GitHub Actions 會先建立 Hugo 靜態網站，再產生心智圖 HTML，最後發佈到 `gh-pages` 分支。
- **主題可替換**：Hugo 主題以 git submodule 放在 `themes/`。

## 專案結構

```text
.
├── .github/workflows/blank.yml   # 手動觸發的建置與部署 workflow
├── config/_default/              # Hugo 網站、語言、選單與主題參數
├── content/english/              # Hugo 文章與頁面內容
├── data/portfolio.yml            # Anatole portfolio 範例資料
├── mindmap/articles/             # 心智圖 Markdown 來源
├── static/                       # Hugo 原樣複製的靜態資源
├── themes/anatole                # Anatole 主題（git submodule）
├── convertHtml.sh                # Markdown → markmap HTML 批次轉換腳本
└── go.mod                        # Go module 檔
```

## 環境需求

- Git
- Node.js 與 npm（用來安裝 `markmap-cli`）
- Hugo extended（CI 目前使用 `0.89.4`）

macOS 可參考：

```bash
brew install hugo
npm install -g markmap-cli
```

若要與 CI 完全一致，請安裝 Hugo `0.89.4` extended 版本。

## 初始設定

```bash
git clone https://github.com/tboydar/markmap-book.git
cd markmap-book
git submodule update --init --recursive
npm install -g markmap-cli
```

`themes/anatole` 是 submodule；如果第一次開啟專案時該目錄是空的，通常是尚未執行上面的 submodule 初始化指令。

## 使用方式

### 1. 撰寫心智圖

在 `mindmap/articles/` 新增 Markdown 檔，例如：

```text
mindmap/articles/my-topic.md
```

可先用 [markmap 線上編輯器](https://markmap.js.org/) 預覽階層是否符合預期。現有範例：[`mindmap/articles/sample.md`](mindmap/articles/sample.md)。

### 2. 建立 Hugo 靜態網站

```bash
hugo --destination _book
```

### 3. 轉換心智圖

```bash
bash ./convertHtml.sh
```

[轉換腳本](convertHtml.sh) 會依空白拆分檔案清單。專案路徑和 Markdown 檔名請避免空格。上述範例的輸出位置為

```text
_book/mindmap/articles/my-topic.html
```

建議順序為「先 Hugo、後轉換心智圖」，與 CI 相同；完成後 `_book` 會同時包含網站與心智圖輸出。

### 4. 建立介紹或嵌入頁

可在 `content/english/post/` 新增 Hugo 文章，並參考現有文章的 iframe 寫法：

- [`content/english/post/2022-01-17-manage-up.md`](content/english/post/2022-01-17-manage-up.md)
- [`content/english/post/2022-01-24-markmapbook.md`](content/english/post/2022-01-24-markmapbook.md)

### 5. 部署到 GitHub Pages

`.github/workflows/blank.yml` 目前只支援手動觸發：

1. 到 GitHub 的 **Actions** 頁面選擇 `build-and-deploy`。
2. 執行 **Run workflow**。
3. [工作流程](.github/workflows/blank.yml) 會建置 `_book` 並強制推送至 `gh-pages`。執行前先確認該分支只存放可再生成的檔案。
4. 在 GitHub Pages 設定使用 `gh-pages` 分支後，即可透過 GitHub Pages 網址瀏覽。

此 workflow 使用 repository secret `PERSONAL_TOKEN` 推送部署分支；若 secret 不存在，部署步驟會失敗。

## 網站設定

主要設定都在 `config/_default/`：

- `config.toml`：網站基本設定、`baseURL`、Hugo markup 與分類法。
- `languages.toml`：語言與內容目錄。
- `menus.en.toml`：英文選單。
- `params.toml`：作者、描述、大頭照、favicon、社群連結與 Anatole 主題參數。

[config.toml](config/_default/config.toml) 目前沿用原始範例的 `csongs.github.io` 網址。部署前請將 `baseURL` 改為自己的 Pages 網址，並同步核對文章中的 iframe 路徑。

## 文章有載入，心智圖卻是空白？

從專案根目錄執行以下兩行，逐段比對來源和建置結果。第二行須在轉換完成後執行。

```sh
find mindmap -maxdepth 3 -type f -name '*.md' ! -name '._*' -print
test -s _book/mindmap/articles/sample.html && echo 'sample.html OK'
```

1. 清單應含 `mindmap/articles/sample.md` 和 `mindmap/articles/sample-2.md`。若額外多套兩層目錄，例如 `mindmap/articles/2026/notes/day.md`，檔案深度為 4，會超過[轉換腳本](convertHtml.sh)的掃描上限。
2. 找得到來源卻沒有輸出時，檢查完整路徑是否含空白。[ShellCheck 的字詞分割範例](https://www.shellcheck.net/wiki/SC2086)解釋了 `for filename in $filelist` 可能如何拆開檔名。
3. 輸出正常時，直接開啟[範例文章](content/english/post/2022-01-24-markmapbook.md)指定的 `/markmap-book/mindmap/articles/sample.html`。若只有公開網址回傳 404，檢查 Pages 的專案路徑前綴是否還叫 `/markmap-book/`。

## 常見問題

### 為什麼 `themes/anatole` 是空的？

因為它是 git submodule。請執行：

```bash
git submodule update --init --recursive
```

### 為什麼本機 `hugo server` 看不到心智圖 iframe？

範例文章中的心智圖連結是依 GitHub Pages 路徑 `/markmap-book/mindmap/articles/...` 寫死的，而心智圖 HTML 也是建置時才產生到 `_book`。本機用 `hugo server` 預覽時，Hugo 文章本身可以看到，但 iframe 不一定能對應到已產生的 `_book` 檔案。若只要檢查心智圖轉換結果，可直接開啟 `_book/mindmap/articles/*.html`。

### 為什麼推送文章後網站沒有自動更新？

目前 workflow 只設定 `workflow_dispatch`，不會在 push 後自動執行；需要到 GitHub Actions 手動執行。

### Markdown 編碼有要求嗎？

請使用 UTF-8，避免中文內容在編輯器、CI 或瀏覽器中出現亂碼。

## 更換 Hugo 主題

目前使用 [Anatole](https://github.com/lxndrblz/anatole)，來源記錄在 [.gitmodules](.gitmodules)。更換時請為新主題建立獨立目錄，先在另一份工作目錄比較範例設定，再合併需要的選單、語言和文章 front matter。直接將 `exampleSite` 複製到根目錄可能覆蓋已編輯的文章。

## 授權

見 [`LICENSE`](LICENSE)。
