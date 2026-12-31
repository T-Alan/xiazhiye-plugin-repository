# 本地签名插件仓库

目录结构：

```text
packages/<plugin_id>/<version>/
  manifest.json
  manifest.sig.json
  package.sig.json
  ...
repository.index.json
repository.index.sig.json
repository.revocations.json
repository.revocations.sig.json
```

仓库索引列出签名有效的插件版本、包哈希、Manifest 哈希和公开签名 key。
索引本身也由 Ed25519 签名。同一个静态目录可发布到远程 HTTP(S)，但远程客户端
必须重新验签、校验逐文件哈希并执行证书 pin 与缓存时限。

构建和安装：

```powershell
python deploy/plugin_repository_admin.py build
python deploy/plugin_repository_admin.py list
python deploy/plugin_repository_admin.py install --plugin-id demo --version 1.0.0
python deploy/plugin_repository_admin.py plan --plugin-id demo --version 1.0.0
python deploy/plugin_repository_admin.py install --plugin-id demo --version 1.0.0 --with-dependencies
python deploy/plugin_repository_admin.py upgrade --plugin-id demo --version 2.0.0
python deploy/plugin_repository_admin.py rollback --plugin-id demo
python deploy/plugin_repository_admin.py federation-plan `
  --roots "D:\repo-a" "D:\repo-b" --plugin-id demo --version 1.0.0
```

联邦模式会逐个验证索引，重复版本只有哈希、Manifest、权限和依赖完全一致时才
合并；否则报告跨仓库冲突。

远程仓库由同一静态目录直接提供，客户端先验证签名索引，再按索引文件清单逐项
下载并校验大小和 SHA-256。远程 URL 必须通过 `XIAZHIYE_EGRESS_ALLOWLIST`。
外部 HTTPS 还必须提供 `--spki-sha256` 证书 pin；`--allowed-key-id` 可限制
允许的 Manifest/包签名 key。`--spki-sha256` 可重复传入，用于证书轮换期同时
信任当前证书和下一张证书。
`--cache-root` 可保存成功下载内容；只有 `--offline-fallback` 显式开启时，
网络不可达才读取缓存，缓存仍会重新验签和校验文件哈希。缓存元数据绑定来源、
写入时间、大小和 SHA-256，默认离线回退上限为 24 小时，可通过
`--max-offline-cache-age-seconds` 调整；缺失、过期或损坏的缓存一律拒绝。

撤销清单由独立撤销签名根验证，并使用单调递增 `sequence`。远程客户端会把
最新已验清单写入 `--revocation-state`，再次使用前重新验签并核对有效期和防回滚
状态。离线回退只接受未超过缓存时限的已验撤销状态。

发布密钥轮换采用重叠信任：先把新公钥加入信任根并发布新序列，再发布更高序列
撤销旧公钥。当前仓库撤销清单为序列 `3`，已撤销
`xiazhiye-revocation-v1`，有效发布者为 `xiazhiye-revocation-v2`。

远程静态发布先构建签名发布包：

```powershell
python deploy/plugin_release_bundle.py build `
  --output-root "conversation_files\releases\plugin-repository-2026-12-07"
python deploy/plugin_release_bundle.py verify `
  --bundle-root "conversation_files\releases\plugin-repository-2026-12-07"
```

发布清单绑定逐文件 SHA-256、仓库索引、撤销清单和 AIBOM。上传后只需把目录映射
到远程静态站点，客户端继续使用本地信任根验签，不信任远端下发的新信任根。

当前仓库包含 `clock@1.0.0` 和 `echo@1.0.0`。执行
`python deploy/plugin_remote_install_acceptance.py` 会临时构建发布包并通过回环
HTTP 完成索引读取、插件下载、原子安装和安装后复验。
增加 `--tls` 会临时生成自签 CA 和服务器证书，验证 HTTPS、SPKI pin 和错误 pin
拒绝路径。
