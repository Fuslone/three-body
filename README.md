# 三体模拟器

一个基于 HTML5 Canvas 和原生 JavaScript 实现的 **N 体引力相互作用** 模拟系统

## ✨ 特性

- **零依赖** — 纯 HTML + CSS + JS，无需 npm、无需打包
- **N 体模拟** — 不仅是三体，可任意添加天体，实时计算相互引力
- **倒带功能** — 暂停后可拖动时间滑块回到过去任意时刻，再从那里继续运行
- **追踪视图** — 点击天体可将视野锁定到该天体上
- **轨迹可视化** — 支持完整轨迹或带淡入淡出的部分轨迹两种模式
- **附存档系统** — localStorage 自动保存，支持 JSON 导入/导出/批量删除
- **高度可配置** — 引力常数、模拟精度、软化因子、随机生成参数均可调
- **设置持久化** — 运行参数与随机参数自动保存在浏览器，下次打开自动恢复

## 🚀 开始

### 在线运行

点击打开：[fuslone.dpdns.org/three-body](https://fuslone.dpdns.org/three-body/)

### 本地运行

```bash
git clone https://github.com/Fuslone/three-body.git
```

运行以上命令后，进入 `three-body` 文件夹，打开 `index.html` 即可。

> 操作指南可点击页面右下角的按钮打开，这里不过多赘述；但是这个人很懒，所以只写了一些必要的说明

## 📁 结构

```
three-body/
├── index.html           # 入口页面，包含所有 DOM 和模态框
├── css/
│   ├── styles.css       # 全局样式与布局
│   ├── component.css    # 通用组件（按钮、开关、输入框）
│   ├── body-panel.css   # 天体列表面板样式
│   └── modal.css        # 模态框样式
├── js/
│   ├── state.js         # 全局状态对象 + 默认设置快照
│   ├── utils.js         # 工具函数（颜色、半径、克隆等）
│   ├── physics.js       # 引力计算 + 速度 Verlet 积分
│   ├── render.js        # Canvas 渲染（星空、轨迹、天体、箭头）
│   ├── saves.js         # 存档读写、导入导出、批量操作
│   ├── ui.js            # UI 逻辑（控件状态、弹窗、倒带、Toast）
│   ├── interactions.js  # 画布交互（拖拽、平移、缩放、触摸）
│   ├── events.js        # 事件绑定层（纯 addEventListener）
│   └── main.js          # 入口：动画循环 + 初始化
└── LICENSE              # GPL-3.0
```

## 📜 许可

本项目采用 [GNU General Public License v3.0](LICENSE) 开源许可证
