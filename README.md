# datasets-mix（私有数据仓库）

本仓库只用来存放数据包，数据文件都在 Release **`data-2026-12-01`** 里，不在 git 历史中（不需要 git lfs）。

> ⚠️ 本仓库必须保持**私有**。数据包含 GPQA / MMLU-Pro 评测集，**只能用于评测，禁止训练**；GPQA 作者要求不要明文公开发布。

## 文件

| 文件 | 大小 | 内容 |
|---|---|---|
| `datasets-verl.tar.gz` | 约 394 MB | verl RL 用的 parquet（train / val / eval），解压到 `datasets/verl/` |
| `datasets-mix.tar.gz` | 约 0.93 GB | 通用混合数据（ms-swift SFT 格式，`datasets/mix/`）+ 评测集（`datasets/eval/`，EVAL ONLY）+ 工具脚本 |
| `SHA256SUMS` | - | 上面两个压缩包的 sha256 |
| `README_datasets.md` | - | 数据详细说明（条数、来源、许可、格式） |

## 下载

需要先安装 [gh](https://cli.github.com/) 并 `gh auth login`（账号要能访问本私有仓库）：

```bash
gh release download data-2026-12-01 -R ElcarimQAQ/datasets-mix
```

只下某一个文件：

```bash
gh release download data-2026-12-01 -R ElcarimQAQ/datasets-mix -p 'datasets-verl.tar.gz' -p SHA256SUMS
```

## 校验

```bash
sha256sum -c SHA256SUMS
# 只下了一个包时：sha256sum -c SHA256SUMS --ignore-missing
```

## 解压

```bash
tar xzf datasets-verl.tar.gz   # -> datasets/verl/
tar xzf datasets-mix.tar.gz    # -> datasets/{mix,eval,tools}/
```

两个包解压到同一个目录即可，都会落在 `datasets/` 下。多模态图片路径相对 `datasets/`，详见 `README_datasets.md`。
