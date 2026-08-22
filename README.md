# 软件设计 (中文翻译与扩写)

Stanford CS190「Software Design Studio」(Winter 2024, John Ousterhout) 的中文翻译与设计逻辑推导扩展版。以《A Philosophy of Software Design》(APOSD) 为核心，在忠实还原课程要点的基础上，把每个设计原则背后的推理过程推导清楚。

## 原课程

- 主讲：John Ousterhout（Tcl/Tk 与 Raft 作者，《A Philosophy of Software Design》作者）
- 课程主页：https://web.stanford.edu/~ouster/cs190-winter24
- 形式：工作室式（课堂讨论 + 代码评审 + 动手练习 + 项目）

## 内容

15 章，覆盖软件设计的完整原则体系：

1. **导言** — 工作室与复杂性命题
2. **复杂性的本质** — 依赖、晦涩性、增量式复杂性、零容忍
3. **战术与战略编程** — 好的设计是投资
4. **深模块** — 接口小、实现深
5. **信息隐藏与抽象** — 接口不泄露实现
6. **通用模块** — 复杂性下沉、专用性上移
7. **分层与抽象** — 不同层不同抽象、透传方法
8. **复杂性下沉与错误定义** — 定义错误使其不存在、例外层次
9. **拆分还是合并** — 模块粒度、设计两次
10. **注释** — 描述代码不显而易见之事
11. **命名** — 命名很重要
12. **修改现有代码与一致性** — 修根不叠层
13. **代码应显而易见** — 明显性
14. **案例研究：Raft 共识算法的设计** — 好 vs 坏实现对照
15. **课程实践与总结** — 14 条原则 + 13 个坏味道清单

## 特色

- 每个设计原则给出完整因果链：为什么坏、为什么成立、怎么改
- 大量好/坏代码对照（Text Editor、透传链、时间分解、Raft 好/坏实现等）
- 所有公式使用 LaTeX (`$$...$$`)，在 GitHub Pages 上通过 MathJax 正确渲染
- 中英术语对照表 (`docs/glossary.md`)
- 每章附有前后导航

## 本地验证

```bash
cd docs
python scripts/promote_inline_math.py --apply
python scripts/fix_math_pipes.py --apply
GEM_HOME=/tmp/ghp-gems gem install --no-document 'kramdown:2.4.0' kramdown-parser-gfm rexml
GEM_HOME=/tmp/ghp-gems ruby scripts/verify_math_kramdown.rb
```

## 许可证

课程讲义版权归 John Ousterhout / Stanford University 所有。本中文翻译与扩写仅供学习参考。
