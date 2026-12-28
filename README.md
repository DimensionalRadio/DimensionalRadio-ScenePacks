# 次元电台在线场景套装 · DimensionalRadio-ScenePacks

次元电台（Dimensional Radio）的官方场景套装（`.drpack` / `.json`）分发仓库，供主程序「场景库 → 在线演出」在线拉取与一键导入。

主程序仓库：https://github.com/DimensionalRadio/DimensionalRadio

## 目录结构

```text
DimensionalRadio-ScenePacks/
├── packs.json      # 在线场景套装清单
├── packs.json.sig  # 清单签名文件
├── covers/         # 套装预览封面（推荐 16:9）
└── packages/       # .drpack / .json 套装文件
```

## `packs.json` 格式

```json
{
  "items": [
    {
      "id": "demo-pack",
      "name": "示例场景套装",
      "description": "一句话说明。",
      "author": "作者名",
      "version": "1.0.0",
      "date": "2026-12-27",
      "cover": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-ScenePacks/main/covers/demo-pack.jpg",
      "download": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-ScenePacks/main/packages/demo-pack.drpack",
      "size": 123456,
      "sha256": "小写 64 位 SHA-256（主校验字段）",
      "md5": "小写 32 位 MD5（兼容保留）",
      "workCount": 1,
      "sceneCount": 2,
      "tags": ["推荐"]
    }
  ]
}
```

## 投稿

通过本仓库 Issues 提交 `.drpack` / `.json` 下载链接、封面与简介，或直接发起 PR 更新 `packs.json`。
