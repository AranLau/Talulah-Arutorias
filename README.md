# Talulah Arutorias

基于 Next.js App Router、TypeScript 和 Tailwind CSS 的 Web 项目骨架。

## 本地运行

```bash
pnpm install
pnpm dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看应用。

## 构建

```bash
pnpm build    # 生产构建
pnpm start    # 启动生产构建
pnpm lint     # ESLint 检查
```

## 技术栈

| 组件 | 版本 |
| --- | --- |
| Next.js | 16.5.1（App Router + Turbopack） |
| React | 19.3.1 |
| Tailwind CSS | 4.3.3 |
| TypeScript | 5.9 |
| 包管理器 | pnpm 11.22 |

## 目录结构

```
src/app/          # App Router：layout.tsx / page.tsx / globals.css
public/           # 静态资源
```

## 备注

- 项目由 Orca 的 worktree 流程初始化：分支 `AranLau/bootstrap-next-app`，合并回 `master`。
- 仓库尚未配置 git remote，所以 `git push` 和 PR 还不可用。
- 下一步可以把 `src/app/page.tsx` 里的默认首页换掉，做成实际的小应用。
