# Figma-Driven Next.js 技能

基于 Figma 设计驱动的 Next.js 开发技能，结合 Vercel React 最佳实践和 Web 设计指南，以 Figma 设计文件为核心设计来源。

## 功能特性

- **设计令牌自动生成** - 从 Figma 自动提取颜色、字体、间距、阴影等设计令牌
- **Dark 模式智能推导** - 基于 Light 模式自动生成符合 WCAG 标准的 Dark 模式颜色
- **组件库架构** - 基于原子设计方法论的组件库结构
- **响应式布局** - 智能推荐断点，支持自适应布局
- **图标处理** - 支持 Figma 自定义图标和 Lucide 图标库
- **动画支持** - 集成 Motion 动画库
- **无障碍支持** - 符合 WCAG AA 标准
- **主题切换** - 支持系统偏好检测和手动切换

## 技术栈

| 类别 | 技术选型 |
|------|----------|
| **前端框架** | Next.js (App Router) |
| **后端服务** | Supabase |
| **样式方案** | Tailwind CSS |
| **图标库** | Lucide |
| **动画库** | Motion |
| **工作流** | Figma MCP → Trae IDE |

## 安装

### 使用 npx 安装（推荐）

```bash
npx skills add Zekiwest/figma-driven-nextjs
```

### 手动安装

1. 克隆仓库：
```bash
git clone https://github.com/Zekiwest/figma-driven-nextjs.git
```

2. 复制到技能目录：
```bash
cp -r figma-driven-nextjs ~/.trae/skills/
```

## 使用方法

### 触发条件

当以下情况发生时，技能会自动触发：

- 用户请求从 Figma 设计创建页面/组件
- 用户提到 "根据 Figma..." 或 "按照设计稿..."
- 用户提供 Figma 文件链接或 MCP 数据
- 用户请求创建设计令牌

### 示例用法

```
用户: 根据这个 Figma 链接创建登录页面
用户: 按照 Figma 设计稿实现这个组件
用户: 从 Figma 提取设计令牌
```

## 输出文件

技能会自动生成以下文件：

```
/styles/tokens/
  ├── colors.ts          # 颜色令牌（含 Light/Dark）
  ├── typography.ts      # 字体令牌
  ├── spacing.ts         # 间距令牌
  ├── shadows.ts         # 阴影令牌
  └── index.ts           # 统一导出
/styles/globals.css      # 全局样式
/docs/component-mapping.md  # 组件命名映射
/components/ThemeProvider.tsx  # 主题提供者
/tailwind.config.ts      # Tailwind 配置
```

## 设计令牌系统

### 颜色规范

- 严格遵循 Figma 文件中的颜色定义
- 自动推导 Dark 模式颜色
- 符合 WCAG 对比度标准（≥ 4.5:1）

### 字体规范

- 从 Figma 提取字体族、字号、字重、行高、字间距
- 支持响应式字体大小

### 间距规范

- 遵循 Figma 文件中的间距定义
- 支持合理优化（需明确告知用户）

## 组件库架构

基于原子设计方法论：

```
/components
  /atoms          # 原子组件（Button, Input, Icon...）
  /molecules      # 分子组件（SearchBar, Card...）
  /organisms      # 有机体组件（Header, Footer...）
  /templates      # 模板组件
  /pages          # 页面组件
```

## 依赖技能

- `vercel-react-best-practices` - Vercel React 最佳实践
- `web-design-guidelines` - Web 设计指南

## 注意事项

1. **颜色来源** - 所有颜色必须从 Figma 提取，不使用技能内置颜色
2. **间距优化** - 如需优化间距，必须告知用户优化内容和原因
3. **Dark 模式** - 即使 Figma 没有 Dark 模式设计，也必须自动生成
4. **组件映射** - 必须创建组件命名映射文件，保持 Figma 与代码的一致性
5. **无障碍** - 所有组件必须符合 WCAG AA 标准

## 许可证

MIT

## 作者

Zekiwest

## 贡献

欢迎提交 Issue 和 Pull Request！
