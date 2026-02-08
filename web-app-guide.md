# Web/App 开发指南

## 项目类型路由

| 类型 | 前端 | 后端 | 部署 |
|------|------|------|------|
| 静态站点/博客 | HTML+CSS / Astro | 无 | Vercel/Netlify |
| SPA 应用 | React/Next.js | FastAPI/Express | Vercel + Railway |
| 全栈应用 | Next.js | Next.js API Routes | Vercel |
| API 服务 | 无 | FastAPI/Express | Railway/Fly.io |
| 数据仪表板 | React + Recharts/Plotly | FastAPI | Vercel + Railway |
| 移动优先 | React Native / Flutter | FastAPI | App Store/Google Play |

## 前端开发标准

### 项目结构 (React/Next.js)
```
src/
├── app/          # 页面路由 (Next.js App Router)
├── components/   # 可复用组件
│   ├── ui/       # 基础 UI 组件
│   └── features/ # 业务功能组件
├── hooks/        # 自定义 hooks
├── lib/          # 工具函数
├── types/        # TypeScript 类型定义
└── styles/       # 全局样式
```

### 核心原则
- 组件保持小而专注（< 150 行）
- 状态管理：简单用 useState/useContext，复杂用 Zustand
- 样式：Tailwind CSS 优先
- 表单：React Hook Form + Zod 验证
- 数据获取：SWR / TanStack Query

### 响应式设计
- Mobile-first 设计
- 断点：sm(640) → md(768) → lg(1024) → xl(1280)
- 测试：至少覆盖手机、平板、桌面三种宽度

## 后端开发标准

### API 设计 (REST)
- 资源导向的 URL（/users, /users/{id}）
- 正确使用 HTTP 方法（GET/POST/PUT/DELETE）
- 统一错误响应格式
- 分页、过滤、排序参数标准化
- API 版本管理（/api/v1/）

### FastAPI 模板
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="API Name", version="0.1.0")

class ItemCreate(BaseModel):
    name: str
    description: str | None = None

@app.post("/items", status_code=201)
async def create_item(item: ItemCreate):
    # 业务逻辑
    return {"id": 1, **item.model_dump()}
```

### 数据库
- ORM: SQLAlchemy (Python) / Prisma (TypeScript)
- 迁移: Alembic / Prisma Migrate
- 连接池: 生产环境必须配置
- 索引: 查询频繁的字段添加索引

## 安全清单

- [ ] CORS 配置正确（不要用 *）
- [ ] 认证: JWT / Session（根据场景选择）
- [ ] 授权: 基于角色的访问控制
- [ ] 输入验证: Pydantic / Zod
- [ ] Rate limiting: 防止滥用
- [ ] HTTPS: 生产环境必须
- [ ] 环境变量: 敏感信息不进代码库

## 部署检查清单

- [ ] 环境变量已配置
- [ ] 数据库已迁移
- [ ] 静态资源已构建
- [ ] 健康检查端点可用
- [ ] 日志配置正确
- [ ] 错误监控已设置（Sentry 等）
- [ ] SSL 证书有效

## 常见陷阱

1. **CORS 问题**: 开发时 localhost:3000 → localhost:8000 跨域 → 配置 CORS 中间件
2. **N+1 查询**: ORM 懒加载导致 → 使用 eager loading / join
3. **状态管理混乱**: 什么都放全局状态 → 区分服务端状态和客户端状态
4. **构建体积过大**: 未做代码分割 → 动态导入 + Tree shaking
5. **SEO 问题**: 纯 SPA 不利于 SEO → 用 SSR/SSG (Next.js)
