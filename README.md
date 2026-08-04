# STRIX Core Updates

STRIX 的公开内核更新源。应用只接受由 STRIX Ed25519 公钥验证通过的更新清单，
并在安装前校验文件大小、SHA-256 和核心健康状态；失败时继续使用旧核心。

## 当前稳定版

- Gopeed Core 1.9.3
- libtorrent Core 2.1.0
- macOS Universal 2（arm64 + x86_64）

更新入口为 `stable/signed-manifest.json`。`stable/manifest.json` 是便于审阅的未封装清单，
应用不会直接信任它。

## 对应源代码

Gopeed 采用 GPL-3.0。本仓库同时提供用于构建当前二进制的对应源代码和依赖源码。
由于 GitHub 单文件大小限制，归档被无损拆为两个分卷。下载 `source/` 下所有分卷后执行：

```sh
cat STRIX-corresponding-source.tar.gz.part-* > STRIX-corresponding-source.tar.gz
tar -xzf STRIX-corresponding-source.tar.gz
```

分卷内容与 STRIX 发布脚本生成的 `STRIX-corresponding-source.tar.gz` 完全一致。

## 安全说明

仓库只包含公开更新文件、公钥和对应源代码。签名私钥不在仓库中，也不应提交到仓库。
