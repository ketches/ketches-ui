# AGENTS.md - Ketches UI

Ketches UI 前端服务指南，供 AI 编程代理使用。

## 技术栈

- **框架**: React 19.2 + TypeScript 5.9
- **构建工具**: Vite 7
- **样式**: Tailwind CSS v4 (使用 `@tailwindcss/vite` 插件)
- **UI 组件**: shadcn/ui (base-mira 风格) + @base-ui/react 基础组件
- **图标**: lucide-react
- **工具库**: clsx, tailwind-merge, class-variance-authority (cva)

---

## 项目结构

```
ketches-ui/
├── public/                   # 静态资源
├── src/
│   ├── components/
│   │   └── ui/               # UI 基础组件 (shadcn/ui)
│   ├── lib/
│   │   └── utils.ts          # 工具函数 (cn 等)
│   ├── hooks/                # 自定义 Hooks
│   ├── App.tsx               # 应用根组件
│   ├── main.tsx              # 应用入口
│   └── index.css             # 全局样式 + 主题变量
├── components.json           # shadcn/ui 配置
├── tsconfig.json             # TypeScript 配置
├── vite.config.ts            # Vite 配置
└── package.json
```

---

## 构建命令

```bash
# 安装依赖
npm install

# 运行开发服务器 (热更新)
npm run dev

# 生产构建 (类型检查 + 打包)
npm run build

# 代码检查
npm run lint

# 预览生产构建
npm run preview

# 添加 shadcn 组件
npx shadcn@latest add <component>
```

---

## 代码规范

### SOLID 原则

1. **单一职责 (SRP)**: 每个组件只做一件事
2. **开闭原则 (OCP)**: 通过 props 扩展，而非修改组件内部
3. **接口隔离 (ISP)**: Props 接口小而专一
4. **依赖倒置 (DIP)**: 依赖抽象 (Props 接口) 而非具体实现

```tsx
// Good - 单一职责，可组合
function UserAvatar({ src, size }: UserAvatarProps) { ... }
function UserName({ name }: UserNameProps) { ... }
function UserCard({ user }: UserCardProps) {
  return (
    <Card>
      <UserAvatar src={user.avatar} />
      <UserName name={user.name} />
    </Card>
  )
}

// Bad - 职责过多
function UserCard({ user, showAvatar, showName, showEmail, ... }) { ... }
```

### KISS 原则

- 代码简洁直接，避免过度抽象
- 优先使用现有组件库，不重复造轮子
- 命名清晰自解释
- 组件不超过 150 行，超过则拆分

---

## TypeScript 规范

### 严格模式

- **启用 strict 模式** - 禁止隐式 any，未使用变量报错
- **禁止类型抑制**: 不使用 `as any`、`@ts-ignore`、`@ts-expect-error`

```tsx
// Good - 正确的类型定义
function Button({
  className,
  variant = "default",
  ...props
}: React.ComponentProps<"button"> & VariantProps<typeof buttonVariants>) {
  return <button className={cn(buttonVariants({ variant }), className)} {...props} />
}

// Bad - 禁止使用 any
function Button(props: any) { ... }
```

### 类型定义

```tsx
// 使用 React.ComponentProps 扩展原生元素
type ButtonProps = React.ComponentProps<"button"> & {
  variant?: "default" | "outline"
}

// 使用 VariantProps 配合 cva
type ButtonProps = VariantProps<typeof buttonVariants>

// ID 使用 string 类型 (后端雪花 ID 精度问题)
interface User {
  id: string  // 非 number
  username: string
}
```

---

## 组件规范

### 函数声明式

```tsx
// Good - 使用 function 声明
function Button({ className, ...props }: ButtonProps) {
  return <button {...props} />
}

// Bad - 避免顶层箭头函数组件
const Button = ({ className, ...props }: ButtonProps) => { ... }
```

### 命名导出

```tsx
// Good - 命名导出用于 UI 组件
export { Button, buttonVariants }

// Default 导出仅用于页面/应用入口
export default App
```

### data-slot 属性

```tsx
// 使用 data-slot 标识组件部分
<div data-slot="card" className={...} />
<div data-slot="card-header" className={...} />
<div data-slot="card-content" className={...} />
```

### Props 展开模式

```tsx
// 提取已知 props，展开其余
function Card({ className, size = "default", ...props }: CardProps) {
  return (
    <div
      data-slot="card"
      data-size={size}
      className={cn(cardStyles, className)}
      {...props}
    />
  )
}
```

---

## 样式规范

### cn() 工具函数

```tsx
import { cn } from "@/lib/utils"

// 安全合并类名
className={cn("base-classes", condition && "conditional", className)}
```

### class-variance-authority (cva)

```tsx
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva("基础样式类", {
  variants: {
    variant: {
      default: "bg-primary text-primary-foreground",
      outline: "border border-input bg-background",
    },
    size: {
      default: "h-7 px-2",
      sm: "h-6 px-2",
    },
  },
  defaultVariants: {
    variant: "default",
    size: "default",
  },
})
```

### CSS 变量 (oklch 色彩空间)

```css
/* 主题使用 oklch 颜色 - 定义在 src/index.css */
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
}
```

---

## 路径别名

```tsx
// 使用 @/* 导入 src 目录
import { Button } from "@/components/ui/button"
import { cn } from "@/lib/utils"
```

---

## 导入顺序

```tsx
// 1. React/外部库
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"

// 2. 内部别名 (@/*)
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"

// 3. 相对导入 (./*)
import { Example } from "./example"
```

---

## 文件结构

```tsx
// 1. 导入
import * as React from "react"
import { cn } from "@/lib/utils"

// 2. 样式变体 (如使用 cva)
const cardVariants = cva(...)

// 3. 组件定义
function Card({ className, ...props }: CardProps) { ... }
function CardHeader({ className, ...props }: CardHeaderProps) { ... }

// 4. 导出
export { Card, CardHeader, cardVariants }
```

---

## 错误处理

```tsx
// 禁止空 catch 块
try {
  await fetchData()
} catch (e) {}  // Bad

// 显式处理错误
try {
  await fetchData()
} catch (error) {
  console.error("Failed to fetch data:", error)
  setError(error instanceof Error ? error.message : "Unknown error")
}
```

---

## 测试规范

尚未配置测试框架。添加测试时：

- 使用 **Vitest** 进行单元/组件测试 (Vite 原生支持)
- 使用 **React Testing Library** 进行组件测试

```tsx
// 测试文件命名: xxx.test.tsx
import { render, screen } from "@testing-library/react"
import { Button } from "./button"

describe("Button", () => {
  it("renders correctly", () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText("Click me")).toBeInTheDocument()
  })
})
```

---

## 快速参考

| 任务 | 命令 |
|------|------|
| 启动开发服务器 | `npm run dev` |
| 生产构建 | `npm run build` |
| 代码检查 | `npm run lint` |
| 预览构建 | `npm run preview` |
| 添加组件 | `npx shadcn@latest add <component>` |
