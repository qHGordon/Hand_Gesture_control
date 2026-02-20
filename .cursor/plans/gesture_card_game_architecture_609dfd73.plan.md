---
name: Gesture Card Game Architecture
overview: 基于 MediaPipe 与 React Three Fiber 的手势抽卡游戏架构设计，采用 Zustand 解耦手势与 3D 渲染，配置驱动的全息星阵布局，以及 IDLE/HOVERING/PICKING/REVEALING 状态机。
todos: []
isProject: false
---

# 手势交互抽卡游戏 - 架构与项目骨架计划

## 一、技术栈与依赖说明


| 技术                        | 用途        | 备注                                                                          |
| ------------------------- | --------- | --------------------------------------------------------------------------- |
| React + TypeScript        | 应用框架      | 沿用现有                                                                        |
| @react-three/fiber + drei | 3D 场景与粒子  | 已有                                                                          |
| @mediapipe/tasks-vision   | 手部关键点检测   | 已有                                                                          |
| Zustand                   | 全局状态与手势桥接 | 新增                                                                          |
| Framer Motion 3D          | 3D 动画     | `framer-motion-3d` 已弃用，建议用 `@react-spring/three` 或 R3F 原生 `useFrame` + lerp |


**动画替代方案**：优先使用 `@react-spring/three` 实现卡牌翻转、悬浮等；或沿用现有项目的 `lerp` 插值模式（[Scene.tsx](components/Scene.tsx) 118-121 行）。

---

## 二、完整文件树结构

```
src/
├── main.tsx                          # 入口，挂载 App
├── App.tsx                            # 根组件，组装 Experience + HandTracker + UI
│
├── configs/
│   └── constants.ts                  # 卡牌半径、旋转弧度、灵敏度、星阵参数
│
├── store/
│   └── useGameStore.ts               # Zustand 状态中心：手势坐标、选中卡牌、游戏阶段
│
├── hooks/
│   ├── useHandBridge.ts              # 坐标转换（屏幕→3D）+ 平滑滤波
│   └── useGestureLogic.ts           # 手势判定：抓取、挥动、悬停
│
├── components/
│   ├── Experience/
│   │   ├── Experience.tsx            # R3F Canvas 容器，仅订阅 Zustand
│   │   ├── Scene3D.tsx               # 场景灯光、相机、环境
│   │   └── index.ts
│   │
│   ├── Cards/
│   │   ├── CardContainer.tsx         # 全息星阵布局逻辑，根据 config 生成卡位
│   │   ├── Card.tsx                  # 单卡 3D 表现（翻转、悬浮、高亮）
│   │   └── index.ts
│   │
│   └── HandTracker/
│       └── HandTracker.tsx           # MediaPipe 检测，仅写入 Zustand（不直接通知 R3F）
│
├── types/
│   └── index.ts                      # GamePhase、CardData、HandState 等类型
│
└── utils/
    └── layout.ts                     # 星阵布局算法：根据半径、数量计算 (x,y,z)
```

**根目录保留**：`index.html`、`vite.config.ts`、`tsconfig.json`、`package.json`；`@` 别名指向 `src/`。

---

## 三、模块职责说明

### 3.1 configs/constants.ts

- **职责**：配置驱动，所有可调参数集中管理
- **内容**：
  - `CARD_COUNT`：卡牌数量
  - `STAR_RADIUS`：星阵半径（卡牌到中心的距离）
  - `CARD_ROTATION_RAD`：卡牌面向中心的旋转弧度
  - `SENSITIVITY`：手势灵敏度（捏合阈值、挥动速度阈值）
  - `SMOOTHING_FACTOR`：坐标平滑系数
  - MediaPipe WASM/模型 URL（可选）

### 3.2 store/useGameStore.ts

- **职责**：单一状态源，R3F 与 HandTracker 解耦的桥梁
- **状态**：
  - `handPosition`：归一化后的手部位置 `{ x, y, z }`（3D 世界坐标或 NDC）
  - `handPinchStrength`：捏合强度 0–1
  - `selectedCardId`：当前选中/悬停的卡牌 ID
  - `gamePhase`：`IDLE | HOVERING | PICKING | REVEALING`
  - `revealedCard`：已翻开卡牌数据（REVEALING 阶段）
- **Actions**：`setHandState`、`setGamePhase`、`selectCard`、`revealCard`、`reset`
- **原则**：R3F 组件只通过 `useGameStore` 读取，绝不直接订阅 MediaPipe

### 3.3 hooks/useHandBridge.ts

- **职责**：坐标转换与平滑
- **输入**：MediaPipe 原始 2D 坐标（0–1 视口）
- **输出**：写入 Zustand 的 `handPosition`（3D 射线或 NDC）
- **逻辑**：
  - 屏幕坐标 → Three.js 射线/NDC（需 `Raycaster` 或 `Vector2` 映射）
  - 指数移动平均（EMA）平滑，避免抖动
- **依赖**：`@react-three/fiber` 的 `useThree` 获取 camera/gl，或通过 ref 传入

### 3.4 hooks/useGestureLogic.ts

- **职责**：手势语义判定
- **输入**：从 Zustand 读取 `handPosition`、`handPinchStrength`，以及历史帧（用于挥动检测）
- **输出**：调用 store 的 `setGamePhase`、`selectCard` 等
- **逻辑**：
  - **HOVERING**：手部射线与某卡牌相交，且未捏合
  - **PICKING**：捏合强度超过阈值 + 与卡牌相交
  - **REVEALING**：从 PICKING 释放后，触发翻牌动画
  - **挥动**：可选，通过位置变化率判定
- **注意**：与 R3F 的射线检测可分离——`useGestureLogic` 负责「何时切换阶段」，射线相交可由 `CardContainer` 或 `Card` 在 `useFrame` 中计算并写入 store

### 3.5 components/Experience/


| 文件                 | 职责                                                                            |
| ------------------ | ----------------------------------------------------------------------------- |
| **Experience.tsx** | R3F `<Canvas>` 容器，挂载 `Scene3D`，可订阅 `useGameStore` 的 `gamePhase` 做全局效果（如背景、光效） |
| **Scene3D.tsx**    | 场景内容：`ambientLight`、`pointLight`、`CardContainer`、`OrbitControls`（可选禁用）        |


**原则**：不直接引用 MediaPipe 或 `HandTracker` 内部状态，仅通过 Zustand 获取 `handPosition`、`gamePhase`、`selectedCardId`。

### 3.6 components/Cards/


| 文件                    | 职责                                                                                                                   |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **CardContainer.tsx** | 根据 `constants.ts` 的 `CARD_COUNT`、`STAR_RADIUS` 计算每张卡的位置；使用 `utils/layout.ts` 的星阵算法；在 `useFrame` 中做射线检测，将相交结果写入 store |
| **Card.tsx**          | 单卡 3D 实体（`mesh` 或 `plane`），接收 `position`、`rotation`、`isSelected`、`isRevealed`；根据 store 状态驱动翻转、缩放、高亮                  |


**星阵布局**：参考 [constants.ts](constants.ts) 中 Galaxy 的径向分布，改为确定性环形——`angle = (i / n) * 2π`，`(x, z) = (r * cos(angle), r * sin(angle))`，`y` 可微调形成弧面。

### 3.7 components/HandTracker/

- **职责**：MediaPipe 初始化、摄像头、逐帧检测
- **输出**：仅调用 `useGameStore.getState().setHandState(rawLandmarks)` 或通过 `useHandBridge` 写入归一化坐标
- **原则**：不向任何 R3F 组件传递 props 或事件，完全通过 Zustand 间接通信

### 3.8 types/index.ts

- `GamePhase`: `'IDLE' | 'HOVERING' | 'PICKING' | 'REVEALING'`
- `CardData`: `{ id: string; position: [number, number, number]; ... }`
- `HandState`: `{ position: { x, y, z }; pinchStrength: number }`

### 3.9 utils/layout.ts

- **职责**：纯函数，根据 `count`、`radius`、`tilt` 等返回 `Array<[x, y, z]>`
- **用途**：`CardContainer` 调用，生成星阵卡位

---

## 四、数据流架构

```mermaid
flowchart TB
    subgraph Input [输入层]
        Webcam[Webcam]
        MediaPipe[MediaPipe HandLandmarker]
    end

    subgraph Bridge [桥接层]
        useHandBridge[useHandBridge]
        useGestureLogic[useGestureLogic]
    end

    subgraph Store [状态层]
        useGameStore[useGameStore]
    end

    subgraph Render [渲染层]
        Experience[Experience]
        CardContainer[CardContainer]
        Card[Card]
    end

    Webcam --> MediaPipe
    MediaPipe -->|"raw landmarks"| useHandBridge
    useHandBridge -->|"normalized coords"| useGameStore
    useGestureLogic -->|"phase/select"| useGameStore
    useGestureLogic -.->|"reads"| useGameStore

    useGameStore -->|"handPosition, gamePhase, selectedCardId"| Experience
    useGameStore -->|"handPosition"| CardContainer
    CardContainer -->|"raycast result"| useGameStore
    useGameStore -->|"isSelected, isRevealed"| Card
```



**关键约束**：MediaPipe → useHandBridge → Zustand → R3F，单向流动；R3F 不直接监听 MediaPipe。

---

## 五、状态机定义

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> HOVERING: hand intersects card
    HOVERING --> IDLE: hand leaves
    HOVERING --> PICKING: pinch > threshold
    PICKING --> REVEALING: release pinch
    REVEALING --> IDLE: animation done
```




| 阶段        | 含义      | 卡牌表现    |
| --------- | ------- | ------- |
| IDLE      | 无交互     | 默认姿态    |
| HOVERING  | 手悬停在某卡上 | 高亮/轻微上浮 |
| PICKING   | 捏合选中    | 跟随手/放大  |
| REVEALING | 翻牌动画中   | 翻转展示内容  |


---

## 六、实施顺序建议

1. **骨架搭建**：创建目录、空文件、`types`、`configs/constants.ts`
2. **Zustand Store**：实现 `useGameStore` 及基础 actions
3. **布局与卡牌**：`utils/layout.ts`、`CardContainer`、`Card`（静态星阵）
4. **HandTracker 迁移**：复用现有 [HandTracker.tsx](components/HandTracker.tsx)，改为写入 Zustand
5. **useHandBridge**：坐标转换 + 平滑，连接 MediaPipe 与 Store
6. **useGestureLogic**：阶段切换逻辑，射线检测集成
7. **动画与打磨**：卡牌翻转、悬浮、REVEALING 过渡

---

## 七、与现有项目的衔接

- 复用 [HandTracker.tsx](components/HandTracker.tsx) 的 MediaPipe 初始化与 `detectForVideo` 循环
- 复用 [手势控制实现方法论](docs/手势控制实现方法论.md) 中的关键点索引（0, 4, 8, 9）与捏合算法
- 将 `vite.config` 的 `@` 别名扩展为 `src/`，便于 `@/store`、`@/hooks` 等导入

