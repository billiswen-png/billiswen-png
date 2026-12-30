<h1 align="center">BillisWen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Quant%20Tooling-0F766E?style=flat" alt="Quant Tooling" />
  <img src="https://img.shields.io/badge/Futures%20Market%20Data-0F766E?style=flat" alt="Futures Market Data" />
  <img src="https://img.shields.io/badge/AI%20%C3%97%20Teaching-0F766E?style=flat" alt="AI × Teaching" />
  <img src="https://img.shields.io/badge/Taiwan-0F766E?style=flat" alt="Taiwan" />
</p>

<p align="center">
  <b>把期貨行情變成可以驗證、可以教、可以拿在手上的工具。</b><br />
  <i>Turning futures market data into tools you can verify, teach, and hold in your hand.</i>
</p>

---

### 我在做的事

我在師大研究所教「AI × 量化交易」，課堂外做的事都跟它互相餵養：把券商 API 寫成別人看得懂的手冊、把看盤工具做成手機 App、和夥伴一起做會在會議裡開口的 AI 主席。

| 專案 | 內容 | 技術 |
|------|------|------|
| [**sor-mdc-guide**](https://github.com/billiswen-png/sor-mdc-guide) | 永豐期貨 SOR／MDC 非官方繁體中文技術手冊。從登入、行情訂閱、分 K 建立、SQLite 儲存，到本機回測與即時模擬，附 `sormdc` 套件，Windows 與 Apple Silicon 都能跑。[閱讀教學網站 →](https://billiswen-png.github.io/sor-mdc-guide/) | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) ![Release](https://img.shields.io/github/v/release/billiswen-png/sor-mdc-guide?style=flat&color=0F766E) |
| [**ai-quant-course**](https://github.com/billiswen-png/ai-quant-course) | 我在師大研究所授課的「AI × 量化交易」課程網站。七週帶學生做出 Paper Trading 原型，第八週成果發表；含課程地圖、每週教材、作業與專題規範。 | ![Astro](https://img.shields.io/badge/-Astro-BC52EE?style=flat&logo=astro&logoColor=white) ![Cloudflare Pages](https://img.shields.io/badge/-Cloudflare%20Pages-F38020?style=flat&logo=cloudflare&logoColor=white) |
| [**Smile 當沖**](https://github.com/billiswen-png/Smile-Downloads) | Android 看盤 App：行情資訊、市場分析與模擬操作。會員邀請制，每版附 SHA-256 校驗值與發行憑證指紋。 | ![Android](https://img.shields.io/badge/-Android-3DDC84?style=flat&logo=android&logoColor=white) |
| [**ahem**](https://github.com/Chuanyin1202/ahem) | 咳咳。會議裡那個敢插嘴的 AI 主席：即時聆聽 Discord 會議，該開口時就開口。共同主事者之一。 | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) ![Discord](https://img.shields.io/badge/-Discord-5865F2?style=flat&logo=discord&logoColor=white) |

### 我怎麼做事

- **唯讀優先**　我公開的工具只查詢、不下單。研究和教學用的程式，不應該有機會送出一筆真的委託。
- **數字要對得起來**　一根 K 線不是畫出來就算數。券商歷史、逐筆成交、期交所公開成交檔三方比對，差一口量都要找到原因。
- **寫給下一個人**　文件用繁體中文、從第一步寫起；踩過的坑（斷線回補、訂閱起始分鐘、Apple Silicon 相容）都留在手冊裡。
- **教材即產品**　課程網站有測試、有版本、有發布流程，教材改版留下紀錄而不是覆蓋。

### 目前專注

- 持續擴充 `sormdc`：日盤監測、夜盤逐筆紀錄、收盤後核對
- 把「AI × 量化交易」課程從講義推進到學生能跑起來的 Paper Trading 原型
- Smile 當沖 Android 版的穩定更新
- 與夥伴推進 ahem，讓 AI 在會議裡不只記錄、也能主持

### 工具箱

<p>
  <img src="https://skillicons.dev/icons?i=python,sqlite,astro,ts,nodejs,androidstudio,cloudflare,git&theme=dark" alt="Tech stack" />
</p>

**資料與市場** &nbsp;
![TAIFEX](https://img.shields.io/badge/TAIFEX%20%E6%9C%9F%E4%BA%A4%E6%89%80-1F2937?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

---

<p align="center">
  <sub>這裡的內容僅供教學與研究使用，不構成投資建議。期貨交易具槓桿特性，可能產生重大損失。</sub>
</p>
