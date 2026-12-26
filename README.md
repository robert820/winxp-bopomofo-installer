<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 微軟舊注音 (ㄅ半) 一鍵安裝器 (Classic Zhuyin)" width="300" />
</a>

<h1>微軟舊注音 (ㄅ半) 一鍵安裝器 (Classic Zhuyin)</h1>

<p>在 Windows 10 / 11 一鍵還原經典傳統舊注音（ㄅ半）輸入法體驗</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/winxp-bopomofo-installer/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/winxp-bopomofo-installer?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

## 主要功能

- **一鍵自動安裝，免重開機**：自動配置 Windows 輸入法元件與登錄檔，安裝完成即時載入，不需重開電腦。
- **完全離線運作**：本機獨立運行、零網路連線請求，不側錄或上傳任何按鍵內容。
- **透明化安裝日誌**：介面記錄每一步註冊流程，並可一鍵複製日誌，方便查核狀態。
- **一鍵乾淨解除安裝**：點擊「解除安裝」即可移除相關設定與機碼，還原乾淨系統。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/winxp-bopomofo-installer/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `ClassicZhuyin-v1.0.1.exe` | `6.59 MB` | [VirusTotal](https://www.virustotal.com/gui/file/b870fffeb445f4500181ce44d5b795a9fefe408bc2d0a26703a6fc73438ed1f9) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`b870fffeb445f4500181ce44d5b795a9fefe408bc2d0a26703a6fc73438ed1f9`

```powershell
certutil -hashfile ClassicZhuyin-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 完整支援 | 建議使用最新版本 |
| Windows 10 (32-bit) / Win7 SP1 | 完整支援 | 免安裝單一執行檔 |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/08/winxp-bopomofo-installer.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/winxp-bopomofo-installer/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/winxp-bopomofo-installer/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
