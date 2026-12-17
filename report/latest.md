# Rime 评测结果

- 生成时间: 2026-12-14 13:53:13 +00:00
- 来源文件: `benchmark_public_articles_2026-12-14_20261214T134945145617Z_report.txt`

## 自动采集与验证

- 语料日期（北京时间）：2026-12-14；采集：2026-12-14T21:48:29.524076+08:00。
- 来源：科技爱好者周刊（GitHub原始整期正文）；选择日期：2026-12-14。
- 源码最近更新时间：2026-12-11T00:03:47Z（不冒充当日发表；最多允许 14 天）。
- 固定源码提交：`2343e724bfd1b93a3867ac35316e0ce8b892fb44`。
- 实际正文：1 期完整原始 Markdown；包含原刊自带的资讯摘编，不代表外链文章全文；摘要回退 0。
- 署名及使用声明：阮一峰《科技爱好者周刊》，原始Markdown未改写；非商业研究评测用途；版权及许可遵循原作者声明。
- 评测：11 个方案、每方案 311 句；解码失败 0。
- [正文语料](../data/corpus/public_articles_2026-12-14.txt) / [来源元数据](../data/corpus/public_articles_2026-12-14.meta.json)。
- 语料 SHA-256：`8e4fdbc4547dc9bb50290170bc31c8df30b47fd1b3b91d897ba16271637d72cf`。

| 方案 | 整句正确率 | 文字正确率 |
|------|-----------:|-----------:|
| `mingyuepinyin` | 64.95% | 92.81% |
| `mingyuepinyin_with_gram` | 53.38% | 88.64% |
| `luna_pinyin_with_octagram` | 70.42% | 94.38% |
| `rime_ice` | 68.49% | 93.63% |
| `rime_ice_with_gram` | 76.21% | 95.52% |
| `rime_frost` | 77.49% | 95.49% |
| `rime_frost_with_gram` | 79.74% | 96.34% |
| `wanxiang` | 70.42% | 94.35% |
| `rime_wanxiang_with_gram` | 79.42% | 96.56% |
| `rime_wubi_sentens_wubi86` | 70.10% | 94.48% |
| `rime_wubi_sentens_wubi86_with_gram` | 84.24% | 97.76% |

### 已验证的语言模型

- `mingyuepinyin_with_gram`：`wanxiang-lts-zh-hans.gram`，383924268 字节，SHA-256 `8faf066988a00fdd31e0d80f231e0b8db8ea78f3412b3214c700fd3ebb53af0e`。
- `luna_pinyin_with_octagram`：`zh-hant-t-essay-bgw.gram`，41415724 字节，SHA-256 `0488ebd6688f900a39200f2b794f2f99bcbf1e8fc27280ae4a2324b08b1559c1`。
- `rime_ice_with_gram`：`wanxiang-lts-zh-hans.gram`，383924268 字节，SHA-256 `8faf066988a00fdd31e0d80f231e0b8db8ea78f3412b3214c700fd3ebb53af0e`。
- `rime_frost_with_gram`：`wanxiang-lts-zh-hans.gram`，383924268 字节，SHA-256 `8faf066988a00fdd31e0d80f231e0b8db8ea78f3412b3214c700fd3ebb53af0e`。
- `rime_wanxiang_with_gram`：`wanxiang-lts-zh-hans.gram`，383924268 字节，SHA-256 `8faf066988a00fdd31e0d80f231e0b8db8ea78f3412b3214c700fd3ebb53af0e`。
- `rime_wubi_sentens_wubi86_with_gram`：`wanxiang-lts-zh-hans.gram`，383924268 字节，SHA-256 `8faf066988a00fdd31e0d80f231e0b8db8ea78f3412b3214c700fd3ebb53af0e`。

公开网页、上游方案和词库随时间变化；以本次保存的语料、来源和提交版本为准。

## Vendor 子模块版本

- `vendor/rime-frost`: `fa324e58fc2df99e19c903c33b37c98ab6cc0132`
- `vendor/rime-ice`: `a324536f15d62f0f46315c4ee93f58d01d294342`
- `vendor/rime_wanxiang` (`wanxiang`): `0ea19e29e4d6db65727bb934376adb6ca90e7246`
- `vendor/rime-wubi-sentence`: `c80389812953183e1ad464f7b3d8cb9223d3dd25`
- `vendor/rime-frost_with_gram`: `fa324e58fc2df99e19c903c33b37c98ab6cc0132`
- `vendor/rime_wanxiang_with_gram` (`wanxiang`): `0ea19e29e4d6db65727bb934376adb6ca90e7246`

## 评测摘要

```text
========================================================================
Rime 多方案整句评测 — 摘要报告
========================================================================
生成时间 (UTC): 20261214T134945145617Z
rime.dll: D:\a\rime-schema-compare\rime-schema-compare\lib\rime.dll
模式: 单语料 (public_articles_2026-12-14)

语料文件:
  - public_articles_2026-12-14: D:\a\rime-schema-compare\rime-schema-compare\data\corpus\public_articles_2026-12-14.txt

【上游版本: mingyuepinyin】
  rime/rime-luna-pinyin@master: 0eeea1a5e3cdb5b5367c0d3befa602cb73fa987f
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: aacf6d4b09294574231b56630584b62707c5aa27
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: mingyuepinyin_with_gram】
  rime/rime-luna-pinyin@master: 0eeea1a5e3cdb5b5367c0d3befa602cb73fa987f
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: aacf6d4b09294574231b56630584b62707c5aa27
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: luna_pinyin_with_octagram】
  rime/rime-luna-pinyin@master: 0eeea1a5e3cdb5b5367c0d3befa602cb73fa987f
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: aacf6d4b09294574231b56630584b62707c5aa27
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48
  lotem/rime-octagram-data@master: 8ceef1b42eb77e86501382a52e85c309c0f2f04c
  lotem/rime-octagram-data@hant: 97bf55046aad163c3d1881abae5312040b1bbed9

【上游版本: rime_ice】
  iDvel/rime-ice@main: a324536f15d62f0f46315c4ee93f58d01d294342

【上游版本: rime_ice_with_gram】
  iDvel/rime-ice@main: a324536f15d62f0f46315c4ee93f58d01d294342

【上游版本: rime_frost】
  gaboolic/rime-frost@master: fa324e58fc2df99e19c903c33b37c98ab6cc0132

【上游版本: rime_frost_with_gram】
  gaboolic/rime-frost@master: fa324e58fc2df99e19c903c33b37c98ab6cc0132

【上游版本: wanxiang】
  amzxyz/rime_wanxiang@wanxiang: 0ea19e29e4d6db65727bb934376adb6ca90e7246

【上游版本: rime_wanxiang_with_gram】
  amzxyz/rime_wanxiang@wanxiang: 0ea19e29e4d6db65727bb934376adb6ca90e7246

【上游版本: rime_wubi_sentens_wubi86】
  gaboolic/rime-wubi-sentence@master: c80389812953183e1ad464f7b3d8cb9223d3dd25

【上游版本: rime_wubi_sentens_wubi86_with_gram】
  gaboolic/rime-wubi-sentence@master: c80389812953183e1ad464f7b3d8cb9223d3dd25

【总体】
  [mingyuepinyin]
    句子正确率: 64.95%  (202/311 句完全匹配)
    文字正确率: 92.81%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 92.7%

  [mingyuepinyin_with_gram]
    句子正确率: 53.38%  (166/311 句完全匹配)
    文字正确率: 88.64%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 88.33%

  [luna_pinyin_with_octagram]
    句子正确率: 70.42%  (219/311 句完全匹配)
    文字正确率: 94.38%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.02%

  [rime_ice]
    句子正确率: 68.49%  (213/311 句完全匹配)
    文字正确率: 93.63%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 93.55%

  [rime_ice_with_gram]
    句子正确率: 76.21%  (237/311 句完全匹配)
    文字正确率: 95.52%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 95.18%

  [rime_frost]
    句子正确率: 77.49%  (241/311 句完全匹配)
    文字正确率: 95.49%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 95.28%

  [rime_frost_with_gram]
    句子正确率: 79.74%  (248/311 句完全匹配)
    文字正确率: 96.34%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.11%

  [wanxiang]
    句子正确率: 70.42%  (219/311 句完全匹配)
    文字正确率: 94.35%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.34%

  [rime_wanxiang_with_gram]
    句子正确率: 79.42%  (247/311 句完全匹配)
    文字正确率: 96.56%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.33%

  [rime_wubi_sentens_wubi86]
    句子正确率: 70.1%  (218/311 句完全匹配)
    文字正确率: 94.48%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.6%

  [rime_wubi_sentens_wubi86_with_gram]
    句子正确率: 84.24%  (262/311 句完全匹配)
    文字正确率: 97.76%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 97.69%

========================================================================
【耗时】
  读取文件: 0.19 ms
  分句: 3.31 ms
  预过滤: 2.98 ms
  [luna_pinyin_with_octagram] 输入串: 27.74 ms, librime 加载: 6158.41 ms, 开会话+选方案: 20.44 ms, 逐句解码: 1205.92 ms
  [mingyuepinyin] 输入串: 27.22 ms, librime 加载: 6223.75 ms, 开会话+选方案: 17.98 ms, 逐句解码: 1091.49 ms
  [mingyuepinyin_with_gram] 输入串: 27.32 ms, librime 加载: 6166.5 ms, 开会话+选方案: 16.11 ms, 逐句解码: 1202.66 ms
  [rime_frost] 输入串: 26.96 ms, librime 加载: 18881.1 ms, 开会话+选方案: 31.31 ms, 逐句解码: 5078.17 ms
  [rime_frost_with_gram] 输入串: 32.45 ms, librime 加载: 18780.66 ms, 开会话+选方案: 32.03 ms, 逐句解码: 5236.1 ms
  [rime_ice] 输入串: 37.32 ms, librime 加载: 20412.96 ms, 开会话+选方案: 33.58 ms, 逐句解码: 1172.45 ms
  [rime_ice_with_gram] 输入串: 35.13 ms, librime 加载: 20527.05 ms, 开会话+选方案: 32.94 ms, 逐句解码: 1363.06 ms
  [rime_wanxiang_with_gram] 输入串: 28.56 ms, librime 加载: 18581.4 ms, 开会话+选方案: 583.97 ms, 逐句解码: 5941.62 ms
  [rime_wubi_sentens_wubi86] 输入串: 216.91 ms, librime 加载: 18690.74 ms, 开会话+选方案: 581.49 ms, 逐句解码: 1929.4 ms
  [rime_wubi_sentens_wubi86_with_gram] 输入串: 256.9 ms, librime 加载: 19622.35 ms, 开会话+选方案: 575.48 ms, 逐句解码: 2026.01 ms
  [wanxiang] 输入串: 28.78 ms, librime 加载: 18422.67 ms, 开会话+选方案: 590.41 ms, 逐句解码: 5842.47 ms
  写出结果文件: 72.01 ms

========================================================================
句子正确判定: Top 1 候选中任一项与 gold 完全一致即判对。

同义词归一化（句级完全匹配与 CER 计算前）: 其它→其他；他/她/它→他；的/地/得→的

说明: 分句后仅「纯汉字」且不含 ASCII 数字/英文字母、汉字不少于 5 字的片段参与评测；其它片段已过滤。句子正确率 = 归一化后预测与金句完全一致的比例；文字正确率 = 全语料 (归一化后总字数−总编辑距离)/归一化后总字数。输入串按各 vendor 自身配置生成，可能是连续拼音，也可能是形码前缀串。
```
