# YZHD 页面生成器

基于 Claude Code 的智能页面生成工具，用于快速生成 YZHD 技术栈的标准业务页面。

## 功能特性

- 智能问答收集需求
- 自动生成完整页面代码
- 遵循 YZHD 编码规范
- 完整的 TypeScript 类型支持

## 支持的页面类型

| 页面类型 | 说明 | 状态 |
|----------|------|------|
| 列表页 | CRUD 列表、搜索、分页 | ✅ |
| 表单页 | 新增/编辑表单 | ✅ |
| 详情页 | 数据详情展示 | ✅ |

## 项目结构

```
yzhd-page-generator/
├── prompt/
│   ├── plan-template.md    # 开发计划模板
│   ├── questionnaire.md    # 需求问卷
│   ├── conventions.md      # 代码规范
│   ├── patterns.md         # 业务模式
│   └── components/         # 组件文档
├── examples/
│   └── list-page.json      # 列表页示例
├── skill.json              # Skill 配置
└── README.md
```

## 快速开始

```bash
/skill yzhd-page-generator
```

## 组件知识库

- [基础组件](prompt/components/basic.md)
- [数据展示](prompt/components/data-display.md)
- [数据录入](prompt/components/data-entry.md)
- [布局组件](prompt/components/layout.md)
- [业务组件](prompt/components/business.md)

## 使用流程

1. 回答需求问卷
2. 查看生成的开发计划
3. 确认后生成代码
4. 复制到项目中使用

---

**YZHD Team** - 让页面开发更高效
