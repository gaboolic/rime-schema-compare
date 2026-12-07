# Rime 评测结果

- 生成时间: 2026-12-07 07:52:04 +00:00
- 来源文件: `benchmark_public_articles_2026-12-07_20261207T074845516612Z_report.txt`

## 自动采集与验证

- 语料日期（北京时间）：2026-12-07；采集：2026-12-07T15:47:37.174475+08:00。
- 来源：科技爱好者周刊（GitHub原始整期正文）；选择日期：2026-12-07。
- 源码最近更新时间：2026-12-04T01:54:44Z（不冒充当日发表；最多允许 14 天）。
- 固定源码提交：`6322c62b92d9304b1c7ccbc6683d2a3e300a5081`。
- 实际正文：1 期完整原始 Markdown；包含原刊自带的资讯摘编，不代表外链文章全文；摘要回退 0。
- 署名及使用声明：阮一峰《科技爱好者周刊》，原始Markdown未改写；非商业研究评测用途；版权及许可遵循原作者声明。
- 评测：11 个方案、每方案 208 句；解码失败 0。
- [正文语料](../data/corpus/public_articles_2026-12-07.txt) / [来源元数据](../data/corpus/public_articles_2026-12-07.meta.json)。
- 语料 SHA-256：`284a6f0ae607d156c051f374a203d42ae93d19140258fe7c6a928f82e1cd5e59`。

| 方案 | 整句正确率 | 文字正确率 |
|------|-----------:|-----------:|
| `mingyuepinyin` | 66.35% | 92.70% |
| `mingyuepinyin_with_gram` | 55.77% | 88.75% |
| `luna_pinyin_with_octagram` | 74.52% | 95.37% |
| `rime_ice` | 70.19% | 93.87% |
| `rime_ice_with_gram` | 77.88% | 95.91% |
| `rime_frost` | 73.56% | 95.23% |
| `rime_frost_with_gram` | 79.81% | 96.40% |
| `wanxiang` | 71.15% | 94.45% |
| `rime_wanxiang_with_gram` | 78.85% | 96.20% |
| `rime_wubi_sentens_wubi86` | 75.00% | 94.74% |
| `rime_wubi_sentens_wubi86_with_gram` | 86.06% | 97.86% |

### 已验证的语言模型

- `mingyuepinyin_with_gram`：`wanxiang-lts-zh-hans.gram`，382124076 字节，SHA-256 `9f521bdb673cd6b75d48c720955b4fdccc0dcdf746bde605b810026e54448a2f`。
- `luna_pinyin_with_octagram`：`zh-hant-t-essay-bgw.gram`，41415724 字节，SHA-256 `0488ebd6688f900a39200f2b794f2f99bcbf1e8fc27280ae4a2324b08b1559c1`。
- `rime_ice_with_gram`：`wanxiang-lts-zh-hans.gram`，382124076 字节，SHA-256 `9f521bdb673cd6b75d48c720955b4fdccc0dcdf746bde605b810026e54448a2f`。
- `rime_frost_with_gram`：`wanxiang-lts-zh-hans.gram`，382124076 字节，SHA-256 `9f521bdb673cd6b75d48c720955b4fdccc0dcdf746bde605b810026e54448a2f`。
- `rime_wanxiang_with_gram`：`wanxiang-lts-zh-hans.gram`，382124076 字节，SHA-256 `9f521bdb673cd6b75d48c720955b4fdccc0dcdf746bde605b810026e54448a2f`。
- `rime_wubi_sentens_wubi86_with_gram`：`wanxiang-lts-zh-hans.gram`，382124076 字节，SHA-256 `9f521bdb673cd6b75d48c720955b4fdccc0dcdf746bde605b810026e54448a2f`。

公开网页、上游方案和词库随时间变化；以本次保存的语料、来源和提交版本为准。

## Vendor 子模块版本

- `vendor/rime-frost`: `cd4398584ac15f97320d53f114a991e5b0e4ac12`
- `vendor/rime-ice`: `fbcc4a40e88062ec5924df7b302dc4c0e9f45359`
- `vendor/rime_wanxiang` (`wanxiang`): `833ca16417526bd2fd127d30285abdf86736bd2d`
- `vendor/rime-wubi-sentence`: `02b198185fd20cfb310f69f2c215c05f5163cc4c`
- `vendor/rime-frost_with_gram`: `cd4398584ac15f97320d53f114a991e5b0e4ac12`
- `vendor/rime_wanxiang_with_gram` (`wanxiang`): `833ca16417526bd2fd127d30285abdf86736bd2d`

## 评测摘要

```text
========================================================================
Rime 多方案整句评测 — 摘要报告
========================================================================
生成时间 (UTC): 20261207T074845516612Z
rime.dll: D:\a\rime-schema-compare\rime-schema-compare\lib\rime.dll
模式: 单语料 (public_articles_2026-12-07)

语料文件:
  - public_articles_2026-12-07: D:\a\rime-schema-compare\rime-schema-compare\data\corpus\public_articles_2026-12-07.txt

【上游版本: mingyuepinyin】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: mingyuepinyin_with_gram】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: luna_pinyin_with_octagram】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: cdda3e9a58eb8e980004c69daecd7692df48c02b
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48
  lotem/rime-octagram-data@master: 8ceef1b42eb77e86501382a52e85c309c0f2f04c
  lotem/rime-octagram-data@hant: 97bf55046aad163c3d1881abae5312040b1bbed9

【上游版本: rime_ice】
  iDvel/rime-ice@main: fbcc4a40e88062ec5924df7b302dc4c0e9f45359

【上游版本: rime_ice_with_gram】
  iDvel/rime-ice@main: fbcc4a40e88062ec5924df7b302dc4c0e9f45359

【上游版本: rime_frost】
  gaboolic/rime-frost@master: cd4398584ac15f97320d53f114a991e5b0e4ac12

【上游版本: rime_frost_with_gram】
  gaboolic/rime-frost@master: cd4398584ac15f97320d53f114a991e5b0e4ac12

【上游版本: wanxiang】
  amzxyz/rime_wanxiang@wanxiang: 833ca16417526bd2fd127d30285abdf86736bd2d

【上游版本: rime_wanxiang_with_gram】
  amzxyz/rime_wanxiang@wanxiang: 833ca16417526bd2fd127d30285abdf86736bd2d

【上游版本: rime_wubi_sentens_wubi86】
  gaboolic/rime-wubi-sentence@master: 02b198185fd20cfb310f69f2c215c05f5163cc4c

【上游版本: rime_wubi_sentens_wubi86_with_gram】
  gaboolic/rime-wubi-sentence@master: 02b198185fd20cfb310f69f2c215c05f5163cc4c

【总体】
  [mingyuepinyin]
    句子正确率: 66.35%  (138/208 句完全匹配)
    文字正确率: 92.7%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 92.26%

  [mingyuepinyin_with_gram]
    句子正确率: 55.77%  (116/208 句完全匹配)
    文字正确率: 88.75%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 88.83%

  [luna_pinyin_with_octagram]
    句子正确率: 74.52%  (155/208 句完全匹配)
    文字正确率: 95.37%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.89%

  [rime_ice]
    句子正确率: 70.19%  (146/208 句完全匹配)
    文字正确率: 93.87%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 93.33%

  [rime_ice_with_gram]
    句子正确率: 77.88%  (162/208 句完全匹配)
    文字正确率: 95.91%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 95.77%

  [rime_frost]
    句子正确率: 73.56%  (153/208 句完全匹配)
    文字正确率: 95.23%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.66%

  [rime_frost_with_gram]
    句子正确率: 79.81%  (166/208 句完全匹配)
    文字正确率: 96.4%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.27%

  [wanxiang]
    句子正确率: 71.15%  (148/208 句完全匹配)
    文字正确率: 94.45%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.35%

  [rime_wanxiang_with_gram]
    句子正确率: 78.85%  (164/208 句完全匹配)
    文字正确率: 96.2%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.05%

  [rime_wubi_sentens_wubi86]
    句子正确率: 75.0%  (156/208 句完全匹配)
    文字正确率: 94.74%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.83%

  [rime_wubi_sentens_wubi86_with_gram]
    句子正确率: 86.06%  (179/208 句完全匹配)
    文字正确率: 97.86%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 97.81%

========================================================================
【耗时】
  读取文件: 0.19 ms
  分句: 2.8 ms
  预过滤: 2.6 ms
  [luna_pinyin_with_octagram] 输入串: 18.18 ms, librime 加载: 6307.33 ms, 开会话+选方案: 21.49 ms, 逐句解码: 719.27 ms
  [mingyuepinyin] 输入串: 17.88 ms, librime 加载: 6286.39 ms, 开会话+选方案: 17.6 ms, 逐句解码: 660.68 ms
  [mingyuepinyin_with_gram] 输入串: 17.55 ms, librime 加载: 6278.59 ms, 开会话+选方案: 16.47 ms, 逐句解码: 760.74 ms
  [rime_frost] 输入串: 25.05 ms, librime 加载: 20285.45 ms, 开会话+选方案: 34.3 ms, 逐句解码: 2996.77 ms
  [rime_frost_with_gram] 输入串: 18.62 ms, librime 加载: 19222.74 ms, 开会话+选方案: 41.18 ms, 逐句解码: 3090.69 ms
  [rime_ice] 输入串: 18.28 ms, librime 加载: 20632.13 ms, 开会话+选方案: 32.68 ms, 逐句解码: 751.47 ms
  [rime_ice_with_gram] 输入串: 18.9 ms, librime 加载: 21504.51 ms, 开会话+选方案: 33.88 ms, 逐句解码: 1059.85 ms
  [rime_wanxiang_with_gram] 输入串: 18.27 ms, librime 加载: 18631.7 ms, 开会话+选方案: 662.75 ms, 逐句解码: 3682.01 ms
  [rime_wubi_sentens_wubi86] 输入串: 179.94 ms, librime 加载: 18719.86 ms, 开会话+选方案: 552.52 ms, 逐句解码: 1255.96 ms
  [rime_wubi_sentens_wubi86_with_gram] 输入串: 183.66 ms, librime 加载: 18947.39 ms, 开会话+选方案: 551.26 ms, 逐句解码: 1334.98 ms
  [wanxiang] 输入串: 18.88 ms, librime 加载: 18507.25 ms, 开会话+选方案: 632.38 ms, 逐句解码: 3642.9 ms
  写出结果文件: 48.98 ms

========================================================================
句子正确判定: Top 1 候选中任一项与 gold 完全一致即判对。

同义词归一化（句级完全匹配与 CER 计算前）: 其它→其他；他/她/它→他；的/地/得→的

说明: 分句后仅「纯汉字」且不含 ASCII 数字/英文字母、汉字不少于 5 字的片段参与评测；其它片段已过滤。句子正确率 = 归一化后预测与金句完全一致的比例；文字正确率 = 全语料 (归一化后总字数−总编辑距离)/归一化后总字数。输入串按各 vendor 自身配置生成，可能是连续拼音，也可能是形码前缀串。
```
