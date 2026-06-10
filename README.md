# medical-imaging-literature-ppt

## 简介

这是一个用于 Claude 的技能，专门用于解读医学影像论文并生成专业的文献汇报 PPT。该技能从国内顶级影像专家视角出发，融合了 Action Title 系统、严格设计纪律和工程化代码生成，输出可直接用于影像科文献学习、Journal Club、学术汇报的 PPTX 文件。

## 功能特点

- **7层深度论文解读**：从研究概览到未来展望的系统性分析
- **Action Title 系统**：每张幻灯片标题都是完整结论句，通过"幽灵测试"
- **严格设计规范**：统一配色、字体、布局，全白背景无装饰
- **工程化生成**：支持 PDF 预处理、设计锁防漂移、演讲备注生成
- **v2.1 新增功能**：
  - PDF 预处理（pdf_to_md.py）
  - 设计锁防漂移机制（spec_lock.md）
  - 演讲备注系统（generate_notes.py）

## 使用方法

### 1. PDF 预处理（推荐）

```bash
python3 scripts/pdf_to_md.py paper.pdf -o paper.md
```

### 2. 生成图表

```bash
python3 gen_charts.py
```

### 3. 生成设计锁

```bash
python3 scripts/generate_spec_lock.py --plan slides_plan.json
```

### 4. 生成 PPT

```bash
node create_ppt.js
```

### 5. 生成演讲备注

```bash
python3 scripts/generate_notes.py --plan slides_plan.json -o notes/total.md
```

### 6. 自动验证

```bash
python3 scripts/validate_layout.py output.pptx --spec spec_lock.md
```

## 设计规范

### 配色方案

| 角色 | 色值 | 用途 |
|------|------|------|
| Primary | `#1F4E79` | 标题、章节编号、表头背景 |
| Accent | `#2E75B6` | 图表主色、次要强调 |
| Alert | `#C0392B` | 关键数据高亮、风险提示 |
| Text | `#2D3748` | 正文文字 |
| Muted | `#718096` | 参考文献、辅助说明 |

### 字体规范

- 统一使用 Microsoft YaHei
- 行动标题：20pt Bold
- 章节标题：28pt Bold
- 正文：20pt Regular

### 布局规范

- 画幅：16:9
- 背景：全白
- 边距：最小 0.5 英寸
- 结果页：图表左（55%），文字右（45%）

## PPT 结构

1. 封面页
2. 目录页
3. 章节分隔页
4. 研究背景（2-3页）
5. 研究目的（1页）
6. 研究方法（3-5页）
7. 研究结果（4-6页）
8. 讨论与解读（2-3页）
9. 专家点评（1-2页）
10. 总结与启示（1页）
11. 参考文献汇总页
12. 致谢页

## 质量检查清单

每页必须通过以下检查：

- [ ] 标题是完整结论句（Action Title）
- [ ] 幽灵测试通过
- [ ] 正文 ≤ 40 字
- [ ] 本页只传达一个核心洞察
- [ ] 正文字号 ≥ 20pt
- [ ] 参考文献脚注完整
- [ ] 全白背景，无装饰元素
- [ ] 所有字体为 Microsoft YaHei
- [ ] 图表配色一致
- [ ] spec_lock.md 验证通过

## 系统要求

- Python 3.7+
- Node.js 14+
- matplotlib
- pptxgenjs

## 版本历史

### v2.1 (2026-05-01)
- 新增 PDF 预处理（pdf_to_md.py）
- 新增设计锁防漂移机制（spec_lock.md）
- 新增演讲备注系统（generate_notes.py）
- 新增备注嵌入功能（addSpeakerNotes）

### v2.0
- 完整的 Action Title 系统
- 严格设计规范
- 工程化代码生成

## 许可证

MIT License

## 作者

Tysonzhang

## 贡献

欢迎提交 Issue 和 Pull Request！
