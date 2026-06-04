# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# 贪吃蛇小游戏 🐍

## 项目简介

一个基于 HTML5 Canvas 的贪吃蛇小游戏，纯前端实现，单文件 (`index.html`) 包含所有 HTML/CSS/JS 代码。

## 技术栈

- **HTML5 Canvas** — 游戏渲染
- **原生 CSS** — 样式与响应式布局，CSS 变量实现主题切换
- **原生 JavaScript (ES6+)** — 游戏逻辑，IIFE 封装，无框架依赖
- **Web Audio API** — 合成音效（无需外部音频文件）

## 项目结构

```
tanchishe/
├── index.html    # 游戏主文件（包含 HTML + CSS + JS）
└── CLAUDE.md     # 项目说明文档
```

## 核心配置常量

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `GRID` | 20 | 每格像素大小 |
| `COLS` / `ROWS` | 25 | 网格列数/行数 |
| `BASE_SPEED` | 220 | 初始移动间隔 (ms) |
| `MIN_SPEED` | 100 | 最小移动间隔 (ms) |
| `SPEED_STEP` | 3 | 每吃一个食物加速量 (ms) |
| `SPECIAL_FOOD_LIFETIME` | 8000 | 特殊食物存在时间 (ms) |

## 游戏功能模块

### 游戏模式 (`GAME_MODES`)
- **经典模式**：传统玩法，等级系统，障碍物/AI蛇/炸弹/传送门
- **无尽模式**：穿墙无障碍，追求高分
- **计时挑战**：60秒限时得分
- **竞速模式**：吃15个食物比拼速度

### 特殊食物 (`FOOD_TYPES`)
辣椒(加速)、冰块(减速)、星星(双倍得分)、剪刀(缩短)、幽灵(穿墙)、毒药(反向)、盾牌、磁铁

### 主题系统 (`THEMES`)
- `dark`：深色（默认）
- `light`：浅色
- `neon`：霓虹
- `retro`：复古

每个主题包含：`bg`, `canvasBg`, `accent`, `border`, `text`, `grid`, `isDark`

### 皮肤系统
通过 `getSnakeColor(index, total)` 函数实现：`default`(经典红)、`rainbow`(彩虹)、`fire`(火焰)、`ice`(冰霜)

### 音效系统 (`playSound`)
使用 Web Audio API 合成：`eat`, `special`, `levelup`, `gameover`, `combo`, `dash`

### 粒子系统 (`Particle` 类)
吃食物、升级、死亡时的视觉特效

## 数据持久化 (localStorage)

| 键名 | 内容 |
|------|------|
| `snakeHighScore` | 最高分 |
| `snakeAchievements` | 已解锁成就 ID 数组 |
| `snakeSettings` | 设置对象（音量、难度、主题、皮肤） |

## 开发注意事项

- **单文件架构**：所有代码在 `index.html` 中
- **IIFE 封装**：避免全局变量污染
- **switch case 作用域**：case 内使用 `const`/`let` 需加 `{}` 块级作用域
- **测试方式**：直接在浏览器中打开 `index.html`
- **主题切换**：通过 CSS 变量 `--bg-color` 等实现，调用 `applyTheme()` 更新

## Git 信息

- **GitHub 仓库**: `git@github.com:ikun200424/tanchishe.git`
- **主分支**: `main`
