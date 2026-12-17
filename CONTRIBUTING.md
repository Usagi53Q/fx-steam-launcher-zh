# Contributing to fx-steam-launcher-zh

Thank you for helping improve Traditional Chinese (`zh-Hant`) localization and macOS language-switching tooling for [FX Steam Launcher](https://github.com/fxgl/steamac).

## Scope

- **Traditional Chinese (`zh-Hant`) resources** (`resources/zh-Hant.lproj/`): aligned with upstream `fxgl/steamac` releases (`v1.11.1`, 693 entries).
- **Install / uninstall scripts** (`install.sh`, `uninstall.sh`): explicit `zh-Hans` / `zh-Hant` language selection, safe backup/restore of official signatures and notarization tickets, and legacy `≤1.8` fallback protection.
- For **Simplified Chinese (`zh-Hans`)** translation fixes on v1.9+, please contribute directly to upstream [fxgl/steamac](https://github.com/fxgl/steamac).

## Translation Guidelines (`zh-Hant`)

1. Follow standard macOS Traditional Chinese terminology: `設定`、`預設`、`資料夾`、`檔案`、`磁碟`、`滑鼠`、`全螢幕`、`解析度`、`著色器`、`快取`、`虛擬機器`、`進階`、`結束`.
2. Preserve all format specifiers (`%@`, `%1$@`, `%lld`, `%llu`, `%%`), escape sequences, and newlines (`\n`) verbatim.
3. Keep technical terms and product names untranslated (`SteamOS`, `Proton`, `DXMT`, `Metal`, `MetalFX`, `KosmicKrisp`, `MoltenVK`, `APFS`, `GPTK`, `Moonlight`, `DualSense`, etc.).

## Verification Before Opening a PR

```bash
# Validate XML plist syntax
plutil -lint resources/zh-Hant.lproj/Localizable.strings
plutil -lint resources/zh-Hant.lproj/InfoPlist.strings
```

When modifying `install.sh` or `uninstall.sh`, verify on the latest upstream FX Steam Launcher release that:
- `--zh-hans` does not modify files inside the signed `.app` bundle.
- `--zh-hant` backs up official signatures/tickets outside the bundle and passes `codesign --verify --deep --strict`.
- `uninstall.sh` restores the original Notarized Developer ID state (`spctl -a -vv`).

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

## 中文简要说明

欢迎通过 Issue 或 Pull Request 提交繁體中文错译修正、上游新版本词条同步或安装脚本改进：
- 繁體中文请遵循台湾/港澳 macOS 惯用术语，严格保留全部占位符与换行符，提交前请运行 `plutil -lint` 校验。
- 上游 v1.9+ 的简体中文（`zh-Hans`）由官方维护，简体文本改进建议直接向上游 [fxgl/steamac](https://github.com/fxgl/steamac) 提交。
