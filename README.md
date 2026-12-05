# Anthropic Serif CJK Rebuild

[![Binaries](https://img.shields.io/badge/Font%20binaries-1%20standard%20TTF-A62E26)](docs/COMPLIANCE.md) [![Updated](https://img.shields.io/badge/Updated-2026--11--24-222118)](FONTLOG.txt) [![Presets](https://img.shields.io/badge/Build%20presets-4-222118)](docs/BUILD.md) [![Max glyphs](https://img.shields.io/badge/Max%20glyphs-47097-222118)](docs/CHARACTER-SET.md) [![UPM](https://img.shields.io/badge/UPM-2000-222118)](docs/BUILD.md) [![Outlines](https://img.shields.io/badge/Outlines-SIL%20OFL%201.1-222118)](OFL.txt) [![Upstream](https://img.shields.io/badge/Upstream-BYOSF-746F64)](docs/COMPLIANCE.md)

从源码**重新制作**一套多文种衬线字体的完整工程，最近整理于 **2026-11-24**。主体仍是**方法、参数与可复现流程**：你自备一份合法取得的上游西文字体与两个 SIL OFL 字族，运行脚本即可在本机生成成品。构建出的字体默认使用全新的内部家族名 `Serif CJK Extension`，不含上游品牌字样。

本轮按维护者要求，额外收录了**唯一一份**正式版字体 [`fonts/SerifCJKExtension-Standard.ttf`](fonts/SerifCJKExtension-Standard.ttf)，并补进 6 张 REV.3 校样预览图；其余产物仍全部留在本地。这一例外及其授权风险见下一节。

---

## 先读这一节：字体文件只有一份，为什么

自 **2026-11-24** 起，本仓库按维护者决定收录**唯一一份**字体：[`fonts/SerifCJKExtension-Standard.ttf`](fonts/SerifCJKExtension-Standard.ttf)。它是 `cjk` 预设本地构建的**正式版**，31,729 字形 / 31,596 码位、2000 UPM，720 个西文轮廓与 19 个 GSUB / 2 个 GPOS 特性保持原样。四项规整度验收中，未改动的 `cjk` 原版被判定为正式版，实测与根因见 [docs/L3.md](docs/L3.md)。

**必须说清的风险**：这份文件含有上游 Anthropic Serif Web Text Regular 的全部 720 个西文轮廓。该字体是 Anthropic, PBC 的专有品牌字体，官方未公开字体授权；把它放进公开仓库属于对专有轮廓的公开再分发，**权利状态不清晰**。改写 `name` 表只是命名措施，不是许可。本仓库不对这份文件给出任何授权结论，也不代表权利人授予许可；下载、镜像或商用前请自行核实上游权利。完整论证见 [docs/COMPLIANCE.md](docs/COMPLIANCE.md)。

**其余产物仍不收录**：`cjk-bold`、`multilingual`、`full`、WOFF2 转换结果、L3 实验产物以及上游字体本身，全部留在本地 `build/` 与 `inputs/`，由 [`.gitignore`](.gitignore) 排除。脚本**不读取也不依赖** `fonts/` 下的文件；若你希望完全不接触这份二进制，直接按「快速开始」用自备材料本地生成即可。

如果你只是想下载更多现成版本，同一维护者另有 [Anthropic-Serif-CJK-Extension](https://github.com/Moirania/Anthropic-Serif-CJK-Extension)。那个仓库的公开分发风险由其自身说明承担，使用前同样请自行核实授权。

---

## 相关资源与权利边界

社区里有第三方仓库提供 Anthropic 字体的可变与静态实例，例如 [matthieuhuguet/anthropic-fonts](https://github.com/matthieuhuguet/anthropic-fonts)。此处仅作事实说明，便于读者分辨，不构成推荐或链接背书：

| 项目 | 该第三方仓库 | 本工程所需的基座 |
| --- | --- | --- |
| 内容 | AnthropicSans / AnthropicSerif / AnthropicMono 的可变 woff2，以及由可变字体导出的 300–800 字重静态 TTF（含 Romans 与 Italics） | `Anthropic Serif Web Text Regular` 单一份静态 TTF |
| 用途 | 网页 `@font-face` 与跨机器取用 | 提供 720 个西文原始轮廓与 19 个 GSUB / 2 个 GPOS 特性，供本工程追加字形 |
| 关系 | 与本工程流水线无关；Sans、Mono、Italic 及多字重实例都不是本工程的输入 | 唯一必需的专有输入 |

该仓库 README 自述为 `personal use only`、`not my IP`，并明确「权利归 Anthropic」「若 Anthropic 要求下架即可联系」。**公开可见不等于可再分发**；在衍生仓库里标注版权归属、来源与免责，也无法代替权利人的授权。因此本仓库：

- **不收录、不镜像、不转存**该仓库的任何字体文件，一个字节都不放；
- **不依赖**它，构建脚本与校验脚本均不读取其中任何路径；
- 不在 Release 附件、样张或 `assets/` 中嵌入其字体轮廓；
- 不对其可用性、授权状态或后续存续作任何判断。

需要基座时，请走正当路径：从 Anthropic 官方提供的渠道取得你有权使用的副本，放到本地 `inputs/`，由 `.gitignore` 排除；脚本只读取、不上传。若日后 Anthropic 给出明确的可再分发字体许可，或改用开源衬线基座（Noto Serif、Source Serif、EB Garamond 等），收录范围可重新评估——届时应以许可文本而非第三方镜像为依据。

上一节提到的 `fonts/SerifCJKExtension-Standard.ttf` 是本工程自行构建的衍生产物，与上述第三方文件无关；它的风险说明见 [docs/COMPLIANCE.md](docs/COMPLIANCE.md)。贡献时请勿在 Issue 或 PR 中上传任何上游字体或第三方镜像文件，红线见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 这套字体做了什么

原西文字体只有 628 个码位、720 个字形，中文、假名、韩文、希腊文、西里尔文全部缺失，中英混排时中文会退化为缺字方框。本工程在**不改动任何西文字形、不改动原有 OpenType 排版特性、不改动原有字形编号顺序**的前提下追加字形：

- 新增轮廓统一到 2000 UPM，中文与假名全宽 1em，韩文音节 1932 单位；
- 「A」「文」「あ」「한」「α」「Ж」落在同一条基线与同一套垂直度量上；
- 原字体的 19 个 GSUB 特性（连字 `fi`/`ffi`、小型大写、旧式数字、分数、样式集等）与 2 个 GPOS 特性全部保留，因为新字形只追加在字形表末尾，原 glyph id 未变；
- 四类预设对应四种覆盖级别，从「只补中文」到「中日韩加希腊西里尔全覆盖」。

**为什么叫「重新制作」**：默认输出会重写 `name` 表，家族名改为 `Serif CJK Extension`，PostScript 名改为 `SerifCJKExtension-Regular`，版本串按预设重设。它是一份按公开工程重新生成、独立命名的新字体，而不是把某个现成二进制另存一份。想完全复刻原命名，加 `--keep-upstream-name` 即可。

---

## 四档预设

| 预设 | 中文轮廓 | 追加码位 | 字形 | 可用码位 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `cjk` | Noto Serif CJK SC Medium | 31,005 | 31,729 | 31,596 | 只要中文，体积最小 |
| `cjk-bold` | Noto Serif CJK SC Bold | 31,005 | 31,729 | 31,596 | 觉得中文偏细偏淡 |
| `multilingual` | Medium | 33,178 | 33,902 | 33,769 | 中英希俄、IPA、polytonic 希腊 |
| `full` | Medium | 46,373 | 47,097 | 46,964 | 再加假名、韩文与 CJK 符号 |

`cjk` 与 `cjk-bold` 的码位完全一致，只有中文轮廓字重不同。实测同一段文字墨色从 21,178 px 增至 28,082 px（+32.6%），中文「中」竖干从 54.5 px 增至 70.7 px，而西文 `H` 竖干 61.4 px 纹丝不动。七档字重的实测表见 [docs/BUILD.md](docs/BUILD.md)。


---

## 快速开始

### 1. 准备材料

| 材料 | 用途 | 获取 |
| --- | --- | --- |
| 上游西文 TTF | 基座，只有它能提供原始西文轮廓 | 你自行合法取得的副本，放到 `inputs/` |
| Noto Serif CJK TTC | 中文、假名、韩文、CJK 符号 | `apt install fonts-noto-cjk`，或 [notofonts/noto-cjk](https://github.com/notofonts/noto-cjk) |
| Noto Serif 可变字体 | 拉丁扩展、希腊、西里尔 | `fonts-noto` 系列，或 [notofonts/latin-greek-cyrillic](https://github.com/notofonts/latin-greek-cyrillic) |

后两者均为 [SIL Open Font License 1.1](OFL.txt)。上游西文字体是专有字体，**不随本仓库提供**。

### 2. 安装依赖

```bash
python3 -m pip install fonttools brotli
```

Debian / Ubuntu 上可直接 `apt install python3-fonttools fonts-noto-cjk fonts-noto`。

### 3. 一行构建

```bash
python3 scripts/build_cjk.py \
  --latin inputs/AnthropicSerifWebText.ttf \
  --source-dir /usr/share/fonts/opentype/noto \
  --preset cjk
```

把 `--preset` 换成 `cjk-bold`、`multilingual` 或 `full` 即可得到另外三版。成品默认写到 `build/SerifCJKExtension-CJK.ttf` 等路径。若 Noto 字体分散在不同目录，用 `--cjk-ttc` 与 `--lgc-font` 分别指定绝对路径。

### 4. 转换与校验

```bash
python3 scripts/make_woff2.py build/SerifCJKExtension-CJK.ttf
python3 scripts/verify.py build/SerifCJKExtension-CJK.ttf --preset cjk
```

`verify.py` 会打印家族名、版本号、UPM、垂直度量、字形数、码位数、cmap 子表、GSUB/GPOS 数量，并逐个检查拉丁、中文、希腊、假名、韩文与符号的样例码位。四档预设的期望数值已内置。

---

## 用法示例（构建产物）

网页使用，把 WOFF2 放进静态目录：

```css
@font-face {
  font-family: "Serif CJK Extension";
  src: url("/fonts/SerifCJKExtension-Full.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Serif CJK Extension", Georgia, serif;
  font-feature-settings: "liga" 1, "kern" 1;
}
```

桌面安装：双击 TTF（Windows 选「安装」，macOS 用「字体册」，Linux 复制到 `~/.local/share/fonts/` 后执行 `fc-cache -fv`）。四档预设内部家族名相同，**同一台机器只装一版**；`cjk` 与 `cjk-bold` 的子族名也都是 Regular，尤其不能并存。

更多排版示例、子集化命令、渲染注意事项与故障排查见 [docs/USAGE.md](docs/USAGE.md)。

---

## 效果预览

样张图片由本地构建产物渲染，随仓库公开，方便在动手前判断风格。沿用印刷校样的视觉语言：米白纸底、墨黑字、朱红只作标记、1px 硬线分隔、四角裁切标记、左对齐、大留白，没有圆角玻璃拟态、渐变大按钮和三栏功能介绍。共 **13 张样张**与 2 份报告。

**补全前后**：同一段文字，原字体的中文显示为缺字方框。

![补全前后同文对照](assets/specimens/before-after.png)

**中文字重对照**：Medium 与 Bold 两档，末节并列西文 `H` 与中文「中」的竖干。

![中文字重对照](assets/specimens/cjk-weight-comparison.png)

**假名预览**：五十音、浊音拗音、带圈方块符号与日文样句。

![假名字体预览](assets/specimens/kana-preview.png)

**韩文预览**：兼容 Jamo、音节抽样、带圈韩文、韩文句段与六文混排。

![韩文字体预览](assets/specimens/hangul-preview.png)

**多文种样张**与**双语排版样张**：

![多文种混排样张](assets/specimens/multilingual-specimen.png)

![中英混排样张](assets/specimens/type-specimen-sheet.png)

**L3 后处理对照**：左为已撤回的坏版（可见飞线），中为原版，右为逐字审计后的 L3。

![L3 笔画骨架后处理对照](assets/specimens/l3-comparison.png)

**标准版字体校样 REV.3**（2026-11-24，对应上面那份 `Standard.ttf`）：`A` 与「文」同朱红基线、六档字号含 10 / 12 px 小字、行距按字号 ×1.45、400 px 字腔与收笔引线、200 px 对照带、反白区、深底 10 / 12 px 真实渲染 ×4 放大块，千字文 40 字区已做到零竖网格。

![标准版字体校样 REV.3](assets/specimens/standard-specimen-REV3.png)

![校样手机缩略版 800x2112](assets/specimens/standard-specimen-REV3-mobile.jpg)

![深底 10/12px 小字放大单图](assets/specimens/standard-specimen-REV3-dark-small.jpg)

<details>
<summary>三段原尺寸分图（1600 px 宽，展开查看）</summary>

![校样分段 1/3](assets/specimens/standard-specimen-REV3-part1.jpg)

![校样分段 2/3](assets/specimens/standard-specimen-REV3-part2.jpg)

![校样分段 3/3](assets/specimens/standard-specimen-REV3-part3.jpg)

</details>


**稀有姓氏补字**：U+2A00B 𪀋（nià）已按 SIL OFL 1.1 补入。

![U+2A00B 补字前后](assets/specimens/rare-cjk-2A00B-specimen.png)
---

## 实验性：L3 笔画骨架后处理（未通过四项规整度验收）

**结论：日常请使用 `cjk` 原版（样张中间那列），不要使用这一管线。** 按「笔画粗细一致、字腔留白均匀、重心同一条线、中宫大小统一」四项实测，L3 相对原版四项全部没有改善，横画粗细 CV 从 0.0098 升到 0.0409、质心还系统性下移；根因是改动点里有 18.37% 落在内轮廓，把字腔边界一起压了。

这一节不是第五档预设，只是保留下来供复现与继续研究的实验。它引入汉字笔画骨架，只对独立横画末端做有限压平，并对每个改动过的字重新渲染、逐像素审计，任何飞线、断笔、字怀异常单独回滚；四档强度合并后 6,624 字改动、结构复审零缺陷、720 个西文字形逐字节不变。**但「零结构缺陷」不等于「规整」**——像素级审计管的是不损坏，四项标准管的是整套字的一致性，后者没过。

`scripts/verify_norm.py` 把四项标准固化成可复现的验收门槛，任何后续改版都要四项全过才算达标。实测数据见 `assets/reports/norm-report.json`，完整方法、参数表与未达成部分见 [docs/L3.md](docs/L3.md)，样张见 `assets/specimens/l3-comparison.png`。实验命令链：

```bash
python3 scripts/experimental/l3_pipeline.py fetch
python3 scripts/experimental/l3_pipeline.py build --tag p55 --pull 0.55
python3 scripts/experimental/l3_pipeline.py audit --tag p55
python3 scripts/experimental/l3_pipeline.py merge --tags p55
```

---

## 构建原理

脚本分九步：读取基座并记录字形顺序与垂直度量 → 按预设筛选来源码位 → CFF 三次曲线用 `cu2qu` 转二次并缩放 2000 UPM → Noto Serif 可变字体实例化到 `wght=500` → 展开复合字形并缩放 → 设定中文全宽与其余字形的推进宽度 → **只追加**新字形 → 更新四张 cmap 子表并生成 format 12 → 重算 `maxp`/`hhea`/`head`/`OS/2` 与 `name` 表。

「只追加」是关键：原有 720 个 glyph id 全部保持有效，所以不需要重写任何 GSUB/GPOS 查找表。`full` 模式会取 CJK 来源里所有尚未覆盖的码位，但排除集用的是 LGC 来源**实际**的 cmap，而不是名义 Unicode 范围——像 U+2160 罗马数字一这类 Noto Serif 没有、思源宋体却有的字符，才不会被误排除而留下缺口。

完整步骤、参数表、七档字重实测、验证清单、改名与已知取舍见 [docs/BUILD.md](docs/BUILD.md)。

---

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [docs/L3.md](docs/L3.md) | 实验 L3：笔画骨架、四项验收未通过的实测数据与根因 |
| [docs/COMPLIANCE.md](docs/COMPLIANCE.md) | 唯一一份字体的授权风险、上游授权、OFL 义务、商标与再分发自查 |
| [docs/BUILD.md](docs/BUILD.md) | 依赖、目录布局、四档构建命令、参数表、字重实测、验证与改名 |
| [docs/CHARACTER-SET.md](docs/CHARACTER-SET.md) | 按 Unicode 分区的逐段覆盖明细与刻意不收录的范围 |
| [docs/USAGE.md](docs/USAGE.md) | 安装、CSS、多语言示例、OpenType 特性、子集化、渲染注意事项 |
| [FONTLOG.txt](FONTLOG.txt) | 逐项修改记录与版本历史，遵循 OFL 惯例 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献方式与二进制红线 |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | 社区行为准则 |
| [assets/reports/](assets/reports/) | L3 审计报告与四项规整度实测报告 |
| [SOURCE-MANIFEST.txt](SOURCE-MANIFEST.txt) | 仓库内全部文件（含唯一一份 TTF）的 SHA-256，便于校验完整性 |

## 项目结构

```
.
├── scripts/
│   ├── build_cjk.py          构建脚本，四档预设
│   ├── add_rare_cjk.py       稀有扩展区汉字注入（U+2A00B 等）
│   ├── make_woff2.py         TTF 转 WOFF2
│   ├── verify.py             产物结构与字符覆盖校验
│   ├── verify_norm.py        四项规整度验收（正式门槛）
│   └── experimental/
│       └── l3_pipeline.py    实验 L3：fetch / build / audit / merge
├── docs/                     合规、L3、构建、字符集、使用五篇文档
├── assets/
│   ├── specimens/           15 张样张图（含 REV.3 六图、拼音修复与 U+2A00B 对照）
│   ├── reports/             L3 审计报告与四项规整度报告
│   └── rare-cjk-glyphs.json U+2A00B 轮廓数据与来源授权
├── fonts/
│   └── SerifCJKExtension-Standard.ttf   唯一收录的字体二进制
├── inputs/                   本地放上游字体，被 .gitignore 排除
├── build/                    本地产物，被 .gitignore 排除
├── data/                     L3 运行时笔画索引，被 .gitignore 排除
├── README.md                 本文件
├── LICENSE                   仓库材料许可与分层授权说明
├── OFL.txt                   SIL Open Font License 1.1 全文
├── FONTLOG.txt               修改记录与版本历史
├── CITATION.cff              引用信息
├── SOURCE-MANIFEST.txt       文件校验清单
└── .gitignore                排除其余字体二进制、输入产物与凭证
```

## 获取帮助

- 构建报错：先对照 [docs/BUILD.md](docs/BUILD.md) 的「材料目录布局」一节，确认三个输入路径都存在且可读。
- 缺字、字形错位、行高异常：到 [Issues](https://github.com/Moirania/Anthropic-Serif-CJK-Rebuild/issues) 附上**所用预设**、字符码位、操作系统与渲染引擎版本，以及截图。**不要**在 issue 里上传字体二进制或上游字体文件。
- 授权问题：先读 [docs/COMPLIANCE.md](docs/COMPLIANCE.md)；本仓库无法代替权利人给出授权结论。

## 贡献与维护

欢迎提交缺字报告、构建脚本改进、文档修正与样张优化，流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。红线：除已收录的那一份 `Standard.ttf` 外，任何 PR 都**不得**新增或替换字体二进制，也不得提交上游字体文件或凭证；涉及新增轮廓来源的改动必须写明来源与许可。仓库由 [Moirania](https://github.com/Moirania) 维护。

## 许可证

- 仓库中的文档、脚本与样张图：见 [LICENSE](LICENSE)。
- 你本地生成字体里的新增轮廓（中文、假名、韩文、拉丁扩展、希腊、西里尔）：[SIL Open Font License 1.1](OFL.txt)，版权与条件见 [LICENSE](LICENSE) 与 [FONTLOG.txt](FONTLOG.txt)。
- 上游西文轮廓：专有字体，权利归 Anthropic, PBC 所有，**不适用**上述任何开源许可。`fonts/SerifCJKExtension-Standard.ttf` 含这部分轮廓，其公开再分发的权利状态不清晰，本仓库不提供授权结论；完整说明见 [docs/COMPLIANCE.md](docs/COMPLIANCE.md)。

## 致谢

- 基座：Anthropic Serif Web Text Regular（专有，需自备合法副本）。
- 中文、假名、韩文与 CJK 符号轮廓：Noto Serif CJK SC / 思源宋体，Adobe 与 Google 等贡献者，SIL OFL 1.1。
- 拉丁扩展、希腊、西里尔轮廓：Noto Serif（latin-greek-cyrillic），The Noto Project Authors，SIL OFL 1.1。
- 构建工具：fontTools（`cu2qu`、`varLib.instancer`、`ttLib`、`DecomposingRecordingPen`）。

本项目与 Anthropic、Adobe、Google 均无 affiliation。仓库名仅用于描述被重建的对象，不代表任何一方的赞助、背书或参与。
