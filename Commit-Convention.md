# Commit Convention

All commits follow **Conventional Commits** format with Chinese descriptions.

## Format

```
<type>: <short English summary>

<Chinese detail — what changed and why>
```

## Types

| Type | When to Use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | CSS / visual changes, no logic change |
| `refactor` | Code restructure, no behavior change |
| `perf` | Performance improvement |
| `chore` | Build, config, dependency updates |

## Examples

```
feat: 实现添加记录功能

新增手动补录页面 /history/add：
- 日期 + 时长 + 动作 + 组数表单
- 保存至 IndexedDB，自动跳回记录页
```

```
fix: 拇指可达区 layout — 完成组按钮移至右侧主操作区

- 列宽从 28px/1fr/1fr/44px → 32px/1fr/1fr/76px
- 完成组按钮高度 40px → 54px
- 符合 WCAG 44px 最小触控目标
```

```
feat: 完成组触发屏幕震动动画（Impact Transition）

等效 Flutter AnimationController Offset shake：
- CSS @keyframes kShake：8帧横向偏移 + 微旋转
- 业务层零改动，startTime 时间戳未修改
```

## Commit History (v1.0)

| Hash | Type | Description |
|------|------|-------------|
| `2b8147f` | feat | 按键触觉反馈（Web Vibration API） |
| `1ac771d` | feat | 完成组触发屏幕震动动画 |
| `0a927fb` | fix | 拇指可达区 layout 修正 |
| `f8d3e48` | feat | 实现添加记录功能 |
| `94a4f34` | feat | Brutalist UI 全面改版 |
| `8df8812` | fix | Layout 对齐修复（inline styles） |
| `c6f9c45` | docs | README 使用说明重写 |
| `07c261a` | feat | Initial commit |
