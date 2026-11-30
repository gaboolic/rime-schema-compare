# Rime 评测结果

- 生成时间: 2026-11-30 07:56:13 +00:00
- 来源文件: `benchmark_public_articles_2026-11-30_20261130T075331455647Z_report.txt`

## 自动采集与验证

- 语料日期（北京时间）：2026-11-30；采集：2026-11-30T15:52:45.095876+08:00。
- 来源：科技爱好者周刊（GitHub原始整期正文）；选择日期：2026-11-30。
- 源码最近更新时间：2026-11-27T02:02:59Z（不冒充当日发表；最多允许 14 天）。
- 固定源码提交：`c6b0c3077df1dc8c79a558657aa6af372e96fde9`。
- 实际正文：1 期完整原始 Markdown；包含原刊自带的资讯摘编，不代表外链文章全文；摘要回退 0。
- 署名及使用声明：阮一峰《科技爱好者周刊》，原始Markdown未改写；非商业研究评测用途；版权及许可遵循原作者声明。
- 评测：11 个方案、每方案 176 句；解码失败 0。
- [正文语料](../data/corpus/public_articles_2026-11-30.txt) / [来源元数据](../data/corpus/public_articles_2026-11-30.meta.json)。
- 语料 SHA-256：`921f52bcefa59e6c364f5446ca58dcf5ca69f8c5079685ecee631b40bfa1675e`。

| 方案 | 整句正确率 | 文字正确率 |
|------|-----------:|-----------:|
| `mingyuepinyin` | 68.18% | 92.80% |
| `mingyuepinyin_with_gram` | 57.39% | 88.51% |
| `luna_pinyin_with_octagram` | 68.75% | 93.77% |
| `rime_ice` | 67.05% | 94.23% |
| `rime_ice_with_gram` | 78.98% | 95.83% |
| `rime_frost` | 75.00% | 95.54% |
| `rime_frost_with_gram` | 82.95% | 97.09% |
| `wanxiang` | 69.32% | 94.34% |
| `rime_wanxiang_with_gram` | 81.82% | 96.97% |
| `rime_wubi_sentens_wubi86` | 69.89% | 94.23% |
| `rime_wubi_sentens_wubi86_with_gram` | 81.82% | 96.97% |

### 已验证的语言模型

- `mingyuepinyin_with_gram`：`wanxiang-lts-zh-hans.gram`，390786092 字节，SHA-256 `e9ddd501b7d536bc5ea1346f8f900ae49a719a05be349e0a17cb27e717143ca5`。
- `luna_pinyin_with_octagram`：`zh-hant-t-essay-bgw.gram`，41415724 字节，SHA-256 `0488ebd6688f900a39200f2b794f2f99bcbf1e8fc27280ae4a2324b08b1559c1`。
- `rime_ice_with_gram`：`wanxiang-lts-zh-hans.gram`，390786092 字节，SHA-256 `e9ddd501b7d536bc5ea1346f8f900ae49a719a05be349e0a17cb27e717143ca5`。
- `rime_frost_with_gram`：`wanxiang-lts-zh-hans.gram`，390786092 字节，SHA-256 `e9ddd501b7d536bc5ea1346f8f900ae49a719a05be349e0a17cb27e717143ca5`。
- `rime_wanxiang_with_gram`：`wanxiang-lts-zh-hans.gram`，390786092 字节，SHA-256 `e9ddd501b7d536bc5ea1346f8f900ae49a719a05be349e0a17cb27e717143ca5`。
- `rime_wubi_sentens_wubi86_with_gram`：`wanxiang-lts-zh-hans.gram`，390786092 字节，SHA-256 `e9ddd501b7d536bc5ea1346f8f900ae49a719a05be349e0a17cb27e717143ca5`。

公开网页、上游方案和词库随时间变化；以本次保存的语料、来源和提交版本为准。

## Vendor 子模块版本

- `vendor/rime-frost`: `1632e815aee51afccd35d32945dc85b5c06704cf`
- `vendor/rime-ice`: `927e1cf1d3eeb9bf4be85e3f684dba4dd485b6f6`
- `vendor/rime_wanxiang` (`wanxiang`): `7931868d0102d74f14007dbd0c19dfc21c077e1c`
- `vendor/rime-wubi-sentence`: `04d86ab91f6532a3ebb651c2e83a7446bfbf2a73`
- `vendor/rime-frost_with_gram`: `1632e815aee51afccd35d32945dc85b5c06704cf`
- `vendor/rime_wanxiang_with_gram` (`wanxiang`): `7931868d0102d74f14007dbd0c19dfc21c077e1c`

## 评测摘要

```text
========================================================================
Rime 多方案整句评测 — 摘要报告
========================================================================
生成时间 (UTC): 20261130T075331455647Z
rime.dll: D:\a\rime-schema-compare\rime-schema-compare\lib\rime.dll
模式: 单语料 (public_articles_2026-11-30)

语料文件:
  - public_articles_2026-11-30: D:\a\rime-schema-compare\rime-schema-compare\data\corpus\public_articles_2026-11-30.txt

【上游版本: mingyuepinyin】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: 082425ea0684bca36474415d4a0e8db9b016487e
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: mingyuepinyin_with_gram】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: 082425ea0684bca36474415d4a0e8db9b016487e
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48

【上游版本: luna_pinyin_with_octagram】
  rime/rime-luna-pinyin@master: 84685a7e7793e43278ca29368977b79d74d37a03
  rime/rime-prelude@master: 082425ea0684bca36474415d4a0e8db9b016487e
  rime/rime-essay@master: d95eeae056df429ecf993038c325a216f0b28c5b
  rime/rime-stroke@master: 1e8fff9b9494ddec23b0cbc526bcfd8171a6fd48
  lotem/rime-octagram-data@master: 8ceef1b42eb77e86501382a52e85c309c0f2f04c
  lotem/rime-octagram-data@hant: 97bf55046aad163c3d1881abae5312040b1bbed9

【上游版本: rime_ice】
  iDvel/rime-ice@main: 927e1cf1d3eeb9bf4be85e3f684dba4dd485b6f6

【上游版本: rime_ice_with_gram】
  iDvel/rime-ice@main: 927e1cf1d3eeb9bf4be85e3f684dba4dd485b6f6

【上游版本: rime_frost】
  gaboolic/rime-frost@master: 1632e815aee51afccd35d32945dc85b5c06704cf

【上游版本: rime_frost_with_gram】
  gaboolic/rime-frost@master: 1632e815aee51afccd35d32945dc85b5c06704cf

【上游版本: wanxiang】
  amzxyz/rime_wanxiang@wanxiang: 7931868d0102d74f14007dbd0c19dfc21c077e1c

【上游版本: rime_wanxiang_with_gram】
  amzxyz/rime_wanxiang@wanxiang: 7931868d0102d74f14007dbd0c19dfc21c077e1c

【上游版本: rime_wubi_sentens_wubi86】
  gaboolic/rime-wubi-sentence@master: 04d86ab91f6532a3ebb651c2e83a7446bfbf2a73

【上游版本: rime_wubi_sentens_wubi86_with_gram】
  gaboolic/rime-wubi-sentence@master: 04d86ab91f6532a3ebb651c2e83a7446bfbf2a73

【总体】
  [mingyuepinyin]
    句子正确率: 68.18%  (120/176 句完全匹配)
    文字正确率: 92.8%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 93.56%

  [mingyuepinyin_with_gram]
    句子正确率: 57.39%  (101/176 句完全匹配)
    文字正确率: 88.51%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 88.9%

  [luna_pinyin_with_octagram]
    句子正确率: 68.75%  (121/176 句完全匹配)
    文字正确率: 93.77%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.03%

  [rime_ice]
    句子正确率: 67.05%  (118/176 句完全匹配)
    文字正确率: 94.23%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.49%

  [rime_ice_with_gram]
    句子正确率: 78.98%  (139/176 句完全匹配)
    文字正确率: 95.83%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 95.39%

  [rime_frost]
    句子正确率: 75.0%  (132/176 句完全匹配)
    文字正确率: 95.54%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 95.72%

  [rime_frost_with_gram]
    句子正确率: 82.95%  (146/176 句完全匹配)
    文字正确率: 97.09%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 97.01%

  [wanxiang]
    句子正确率: 69.32%  (122/176 句完全匹配)
    文字正确率: 94.34%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.54%

  [rime_wanxiang_with_gram]
    句子正确率: 81.82%  (144/176 句完全匹配)
    文字正确率: 96.97%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.83%

  [rime_wubi_sentens_wubi86]
    句子正确率: 69.89%  (123/176 句完全匹配)
    文字正确率: 94.23%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 94.4%

  [rime_wubi_sentens_wubi86_with_gram]
    句子正确率: 81.82%  (144/176 句完全匹配)
    文字正确率: 96.97%  (全语料金文加权，基于 Levenshtein)
    文字正确率(逐句平均): 96.99%

========================================================================
【耗时】
  读取文件: 0.15 ms
  分句: 2.43 ms
  预过滤: 3.25 ms
  [luna_pinyin_with_octagram] 输入串: 20.11 ms, librime 加载: 5204.13 ms, 开会话+选方案: 15.53 ms, 逐句解码: 523.58 ms
  [mingyuepinyin] 输入串: 11.93 ms, librime 加载: 5279.76 ms, 开会话+选方案: 13.13 ms, 逐句解码: 484.56 ms
  [mingyuepinyin_with_gram] 输入串: 12.04 ms, librime 加载: 5190.45 ms, 开会话+选方案: 13.07 ms, 逐句解码: 594.55 ms
  [rime_frost] 输入串: 12.81 ms, librime 加载: 16236.33 ms, 开会话+选方案: 24.96 ms, 逐句解码: 2691.21 ms
  [rime_frost_with_gram] 输入串: 19.73 ms, librime 加载: 16277.32 ms, 开会话+选方案: 25.84 ms, 逐句解码: 2524.02 ms
  [rime_ice] 输入串: 12.42 ms, librime 加载: 17419.3 ms, 开会话+选方案: 24.98 ms, 逐句解码: 538.15 ms
  [rime_ice_with_gram] 输入串: 17.94 ms, librime 加载: 17409.8 ms, 开会话+选方案: 25.75 ms, 逐句解码: 616.98 ms
  [rime_wanxiang_with_gram] 输入串: 11.97 ms, librime 加载: 15250.97 ms, 开会话+选方案: 531.33 ms, 逐句解码: 2982.86 ms
  [rime_wubi_sentens_wubi86] 输入串: 142.4 ms, librime 加载: 14704.52 ms, 开会话+选方案: 436.0 ms, 逐句解码: 863.56 ms
  [rime_wubi_sentens_wubi86_with_gram] 输入串: 147.08 ms, librime 加载: 14805.27 ms, 开会话+选方案: 426.64 ms, 逐句解码: 857.53 ms
  [wanxiang] 输入串: 11.9 ms, librime 加载: 15451.85 ms, 开会话+选方案: 531.24 ms, 逐句解码: 2900.53 ms
  写出结果文件: 30.28 ms

========================================================================
句子正确判定: Top 1 候选中任一项与 gold 完全一致即判对。

同义词归一化（句级完全匹配与 CER 计算前）: 其它→其他；他/她/它→他；的/地/得→的

说明: 分句后仅「纯汉字」且不含 ASCII 数字/英文字母、汉字不少于 5 字的片段参与评测；其它片段已过滤。句子正确率 = 归一化后预测与金句完全一致的比例；文字正确率 = 全语料 (归一化后总字数−总编辑距离)/归一化后总字数。输入串按各 vendor 自身配置生成，可能是连续拼音，也可能是形码前缀串。
```
