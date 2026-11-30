# 方圆扩展市场（marketplace 分支）

这个分支与 `main` 没有共同历史，只放扩展市场的内容。桌面端默认从这里读取市场：

```
https://raw.githubusercontent.com/FPAwakening/cirqua/marketplace/index.json
```

设计说明见 `main` 分支的 `docs/adr/0006-extension-market.md`。

## 目录

| 路径 | 内容 |
| --- | --- |
| `packages/<名称>/` | 扩展的源文件：`extension.json`（清单的可编辑部分）、入口文件和资源 |
| `extensions/<id>/<version>/` | 发布产物：签好名的 `manifest.json` 和包内文件，**不要手改** |
| `index.json` | 市场索引：每个扩展的最新版本、清单路径、清单的 SHA-256 |
| `schemas/` | 清单、索引和各类入口文件的 JSON Schema |
| `keys/<keyId>.pub` | 签名公钥（十六进制 Ed25519 原始公钥） |

现有扩展：

- `cirqua.hero-card` 英雄卡 1.0.0：从桌面端内置功能拆出的首页英雄卡（7 张立绘、配色、文案）。
- `cirqua.theme-celadon` 青瓷 1.0.0：示例主题，只含设计 token。

## 新增或更新扩展

1. 在 `packages/` 下新建或修改目录，写好 `extension.json`。只需写 `id`、`name`、`version`、`type`、`description`、`author`、`engines`、`permissions`、`entry` 等字段；`files` 和 `signature` 由发布脚本生成。更新时必须提高 `version`。
2. 在 `main` 分支的仓库里运行发布脚本，参数指向本分支的工作目录：

   ```
   CIRQUA_MARKET_KEY_FILE=/安全位置/cirqua-official-2026.key \
     node scripts/market/publish.mjs /path/to/marketplace --name 方圆官方市场 --key-id cirqua-official-2026
   ```

   脚本会校验每个包、计算哈希、签名，重写 `extensions/`、`index.json`、`schemas/` 和 `keys/`。
3. 提交并推送本分支。桌面端下次打开扩展市场时就能看到。

## 密钥

- 私钥**永远不进任何仓库**。只通过 `CIRQUA_MARKET_KEY`（十六进制）或 `CIRQUA_MARKET_KEY_FILE` 传给发布脚本。
- 公钥 `cirqua-official-2026` 内置在桌面端（`packages/extensions/src/sources.ts` 的 `OFFICIAL_KEYS`）。换密钥时要先发一版带新公钥的桌面端。
- 组织自建市场可以用自己的密钥，在组织策略的 `extensions.sources[].keys` 里写上公钥。

## 换文件时注意

`.gitattributes` 设为 `* -text`，Git 不会转换换行符，否则文件哈希会变，安装时会校验失败。

## 仓库是私有的时候

raw.githubusercontent.com 对私有仓库需要凭据，桌面端读不到默认地址。可以任选一种：

- 把这个分支的内容推到一个公开仓库（例如 `FPAwakening/cirqua-marketplace`），并把桌面端的 `OFFICIAL_SOURCE` 改到那里；
- 部署时用环境变量 `CIRQUA_MARKET_SOURCES` 指向内网镜像；
- 在组织策略里配置 `extensions.sources`。

签名与哈希保证镜像和传输通道不必可信，只要公钥可信。
