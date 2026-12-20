# 混沌逻辑的形式系统：分层后承、投影语义与元理论

**The Formal System of Chaos Logic: Layered Consequence, Projection Semantics, and Metatheory**

本仓库包含工作论文《混沌逻辑的形式系统：分层后承、投影语义与元理论》的 LaTeX 源码。

## 摘要

本文给出混沌逻辑的一个分层形式系统。混沌逻辑回应两类情形：辩证逻辑在等概率、证据稀少时无法先验分辨主要矛盾与次要矛盾；经典逻辑中矛盾触发爆炸，常见策略是隔离爆炸域。本文的立场是在爆炸域中选择容纳矛盾并照常运行。

系统包含爆炸生成层 L1、三值操作层 L2、协议控制层 L3 与元审计层 L4。文章定义 L1 爆炸生成演算、L2 证明系统与投影语义、显化判定、投影算子类 \(\pi_C\)、响应强度语义 \(r(A,C)\) 与概率冲突模块，并证明八条元理论结果。

## 核心结构

- **A1–A5 公理层**：悖论公理、全域公理、约束公理、收敛公理、响应真值公理
- **L0–L4 分层**：唯一真理域、爆炸生成域、三值操作域、协议控制层、元审计层
- **L1 爆炸生成演算**：生成元矛盾、爆炸规则、候选生成
- **L2 证明系统与投影语义**：纯投影句法、纯投影语义、显化判定
- **概率兼容模块**：先验、条件概率、频率、区间概率、证据质量；可插拔模块

## 八条元理论结果

1. 一致性归约检验（正确性校验）
2. 撤回单调性与非单调性刻画
3. 可操作性保持定理
4. 暂态收敛定理
5. 爆炸容纳-如常定理
6. 冲突标记保守性
7. 概率桥相容性（在假设 H7 下）
8. 可靠性与有限完备性（限于稳定显化情形）

## 编译说明

建议使用 **XeLaTeX** 编译：

```bash
xelatex chaos-logic.tex
xelatex chaos-logic.tex
## License

- LaTeX source code and build files: MIT License (see `LICENSE`).
- Paper text, figures, and PDF: Creative Commons Attribution 4.0 International (CC BY 4.0) (see `LICENSE-CC-BY-4.0.txt`).
