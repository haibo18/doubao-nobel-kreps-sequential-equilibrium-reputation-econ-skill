# 戴维·M·克雷普斯：序贯均衡、KMRW 声誉模型与企业文化理论

- 日期 / date: 2026-12-12 11:12 (Asia/Shanghai)
- 学科 / field: Economics
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

戴维·马克·克雷普斯（David Marc Kreps，1950 年生）是美国博弈论与经济理论家。1972 年获达特茅斯学院数学学士，1975 年获斯坦福大学运筹学博士（导师 Evan Porteus），1975 年起执教于斯坦福大学商学院，1980 年任正教授，后为 Adams 管理学杰出讲席荣休教授；2000 至 2009 年任高级副教务长。

他的代表性贡献横跨非合作博弈论、动态选择、资产定价与组织经济学：

1. Kreps 与 Wilson（1982）《Sequential Equilibria》，Econometrica 50(4):863-894，提出序贯均衡：策略组合配以一组一致信念，在每个信息集上满足序贯理性，为不完美信息动态博弈精炼子博弈完美均衡。
2. Kreps 与 Wilson（1982）《Reputation and Imperfect Information》，Journal of Economic Theory 27(2):253-279，刻画在位垄断者以正概率为强硬型时，通过早期斗争建立斗争声誉以遏制进入。
3. Kreps、Milgrom、Roberts、Wilson（1982）《Rational Cooperation in the Finitely Repeated Prisoners' Dilemma》，Journal of Economic Theory 27(2):245-252，即 KMRW 声誉模型：当参与者有正概率为承诺合作型时，声誉机制可在有限重复博弈的大部分时段内维持理性合作。
4. Harrison 与 Kreps（1979）《Martingales and Arbitrage in Multiperiod Securities Markets》，Journal of Economic Theory 20(3):381-408，把无套利与风险中性概率测度下价格为鞅联系起来。
5. Kreps（1990）《Corporate Culture and Economic Theory》，把企业文化建模为应对未预见偶然事件的焦点原则，以及缓解敲竹杠与短期机会主义的可信雇主声誉。

认可（非诺奖）：1989 年美国经济学会约翰·贝茨·克拉克奖；2007 年 CME/MSRI 创新定量应用奖；2010 年 AEA 杰出会士；2018 年美国国家科学院 John J. Carty 科学进步奖（与 Milgrom、Wilson 共享）；2018 年西北大学 Erwin Plein Nemmers 经济学奖；美国国家科学院院士，美国艺术与科学院与计量经济学会会士；1989-90 古根海姆研究员、1983-85 斯隆研究员。其 1990 年 Clarendon 讲义《Game Theory and Economic Modelling》已译为至少八种语言。

## 待解命题

开放形式化命题追踪 KMRW 机制：在双人有限重复囚徒困境中，设参与者有正概率为承诺合作型、其余为理性策略型，在贴现因子足够高时，刻画使理性合作维持到有限最后若干轮的序贯均衡策略组合；Kreps-Wilson 的对应命题为：当在位者有正概率为强硬型时，在所有具有合理信念的序贯均衡中，在位者早期都会斗争，任何妥协都会暴露其软弱。

## 预期贡献

干净的形式化处理可把序贯理性、一致信念与声誉建立贯通，阐明何时重复互动与私有类型可替代外部强制来维持合作；该框架是现代长期关系、企业声誉、产业进入威慑与关系契约企业观分析的基础。

## 局限与风险

- 本仓为高影响力方向的跟踪仓库，不构成获奖预测；克雷普斯本人尚未获得诺贝尔经济学奖。
- Paul Milgrom 与 Robert Wilson 因拍卖设计获 2020 年诺奖，克雷普斯为 KMRW 论文合著者但不属于该奖，本仓聚焦序贯均衡、声誉与企业文化，而非拍卖。
- 均衡多重性与离均衡信念的选择仍是开放建模问题；此处形式化命题仅为 stub，未证明。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，sorry 不代表已完成证明。

## 关键资料 References

1. 斯坦福商学院官方主页 David M. Kreps（生平、奖项、论文）：https://www.gsb.stanford.edu/faculty-research/faculty/david-m-kreps
2. 斯坦福商学院《David Kreps: Master of Economic Modeling》（2017 年会纪念报道）：https://www.gsb.stanford.edu/experience/news-history/david-kreps-master-economic-modeling
3. 美国经济学会《Journal of Economic Perspectives》《In Honor of David Kreps, Winner of the John Bates Clark Medal》（1990，DOI 10.1257/jep.4.3.149）：https://pubs.aeaweb.org/doi/pdf/10.1257/jep.4.3.149
4. Kreps 与 Wilson《Reputation and Imperfect Information》（1982，JET 27(2):253-279）课程镜像 PDF：https://pages.ucsd.edu/~bslantchev/courses/pdf/kreps-jet1982v27n2.pdf
5. NobelPrize.org 经济学奖全部得主名单（用于核对克雷普斯未获奖）：https://www.nobelprize.org/prizes/lists/all-prizes-in-economic-sciences/all/

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：与中文逐条对齐的英文摘要。
- Topic.lean：`namespace NobelDaily` 开放命题 stub。
- lakefile.toml：Lake 构建文件；lean_lib 与 defaultTargets 名为 NobelDaily。
- lean-toolchain：leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 /.lake、*.olean、*.ilean、lake-manifest.json。
- CHANGELOG.md：中英双语 0.1.0 初始条目。

## 许可

Apache-2.0。

## 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，sorry 不代表已完成证明。
