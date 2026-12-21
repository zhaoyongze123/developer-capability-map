# 前端产品工程

以能力分类组织技术选型，不以框架数量作为目标。

| 能力主题 | 代表方案 | 主要选型判断 |
|---|---|---|
| [前端框架](前端框架.md) | React、Vue、Next.js、Vite | 内部 SPA 优先 React/Vue + Vite；有 SSR/SEO、服务端路由需求再评估 Next.js。 |
| [基础组件](基础组件.md) | shadcn/ui、Radix UI、React Aria、Tailwind CSS、Lucide | 先确定设计变量和交互底座；shadcn 可与 Radix 配合，避免两套同职责控件。 |
| [后台管理模板](后台管理模板.md) | shadcn-admin、Refine、React Admin | 模板适合快速起步；CRUD 密集且数据模型规整时评估框架。 |
| [设计系统](设计系统.md) | Storybook、Apple HIG、Carbon、Fluent 2、WAI-ARIA APG | 先定义信息层次、布局、Token、组件、交互模式，再实现业务页面；指南不是运行时依赖。 |
| [动效系统](动效系统.md) | Motion、Motion Primitives、Animate UI | CSS 满足简单反馈时保持轻量；复杂共享布局、空间变形优先成熟原语。 |
| [AI对话交互](AI对话交互.md) | assistant-ui、AI Elements | 区分聊天运行时与视觉组件，不维护两套消息事实来源。 |
| [Markdown渲染](Markdown渲染.md) | Streamdown、react-markdown | 流式消息优先验证增量渲染；普通文档使用轻量解析渲染。 |
| [富文本编辑](富文本编辑.md) | Tiptap、Lexical | 富文本编辑优先评估结构化文档模型、插件和协作需求。 |
| [代码编辑](代码编辑.md) | Monaco Editor、CodeMirror | 完整 IDE 体验考虑 Monaco；嵌入式轻量编辑考虑 CodeMirror。 |
| [数据表格](数据表格.md) | TanStack Table、AG Grid | 一般后台采用 TanStack Table + UI；复杂企业网格需要核查 AG Grid 版本与授权。 |
| [动态表单](动态表单.md) | RJSF、Formily | Schema 驱动可选 RJSF；复杂跨字段联动评估 Formily。 |
| [表单状态](表单状态.md) | React Hook Form、Zod | 表单状态归一，Zod 适合契约校验，不能替代服务端授权。 |
| [流程画布](流程画布.md) | FlowGram、React Flow、ELK | React Flow 偏通用节点图，FlowGram 偏工作流；ELK 负责布局，不负责业务执行。 |
| [数据可视化](数据可视化.md) | ECharts、Recharts | 复杂可视化评估 ECharts；普通 React 图表考虑 Recharts。 |
| [文件上传](文件上传.md) | Uppy | 大文件、断点续传与多来源上传时评估 Uppy；简单表单可保留原生上传。 |
| [文件预览](文件预览.md) | PDF.js、SheetJS | 按格式选择解析器；不要自行解析成熟复杂文件格式。 |
| [拖拽交互](拖拽交互.md) | dnd kit | 列表排序、跨区域拖拽使用成熟交互，业务层维护实际顺序。 |
| [服务端状态](服务端状态.md) | TanStack Query | 服务端事实不复制到独立客户端 store，明确 query key 与变更失效策略。 |
| [客户端状态](客户端状态.md) | Zustand、Redux Toolkit | 局部用组件状态；跨模块共享 UI 状态按复杂度选择。 |
| [高性能列表](高性能列表.md) | TanStack Virtual | 仅在长列表实际有性能压力时引入虚拟化。 |
| [前端架构](前端架构.md) | Feature-Sliced Design、Steiger | 目录服务于高内聚、单向依赖和公共出口；避免为了目录迁移而迁移。 |

[返回能力地图](../README.md)
