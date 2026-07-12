# 旅游攻略网站 — 完整实现方案

## 一、项目文件结构

```
travel-planner/
|-- index.html              # SPA 主入口（首页 / 旅行详情 / 日详情 通过 hash 路由切换）
|-- share.html              # 分享预览/接收页（独立轻量页面，仅渲染展示）
|
|-- css/
|   |-- reset.css           # CSS Reset（消除浏览器默认样式）
|   |-- variables.css       # 全局设计变量（颜色、字号、间距、圆角、阴影）
|   |-- base.css            # 基础排版、布局公用样式
|   |-- home.css            # 首页样式（封面卡片、旅行列表）
|   |-- trip.css            # 旅行详情页样式（方案面板、折叠日行程）
|   |-- day.css             # 日行程详情样式（时间线、费用饼图）
|   |-- share.css           # 分享页样式
|   |-- modal.css           # 弹窗/面板公用样式（照片上传、感受编辑）
|   |-- responsive.css      # 响应式断点覆盖
|
|-- js/
|   |-- app.js              # 应用入口（路由、初始化、全局事件绑定）
|   |-- store.js            # 数据层（localStorage 读写、CRUD 操作、导出/导入）
|   |-- models.js           # 数据模型定义（Trip、Plan、Day、Activity、Memory）
|   |-- photo-utils.js      # 照片压缩工具（canvas 缩放 + JPEG 质量压缩）
|   |-- share-engine.js     # 分享引擎（lz-string 压缩 + URL 编码/解码）
|   |-- home.js             # 首页逻辑（旅行列表渲染、新建旅行）
|   |-- trip.js             # 旅行详情逻辑（方案定制、日行程折叠/展开）
|   |-- day.js              # 日行程详情逻辑（活动 CRUD、费用汇总）
|   |-- modal.js            # 弹窗/面板逻辑（照片上传、感受编辑、封面更换）
|
|-- assets/
|   |-- icons/              # SVG 图标（活动类型、导航等）
|   |-- covers/             # 预设封面图（6-8 张旅游主题图，已压缩的 JPEG）
|   |-- favicon.ico
|
|-- lib/
|   |-- lz-string.min.js    # lz-string 1.4.4（MIT，用于 URL 压缩分享）
|
|-- README.md               # （可选）项目说明
```

**文件职责说明：**
- `index.html`：单页面应用入口，通过 JS 路由在同一页面内切换视图（首页 / 旅行详情 / 日详情），避免多 HTML 文件间数据传递的复杂性
- `share.html`：独立页面，供接收方解析分享链接后展示行程，不需要完整应用功能
- `css/variables.css`：集中管理所有设计 Token（Airbnb 风格），一处修改全局生效
- `js/store.js`：所有 localStorage 操作的唯一入口，包含容量监控和溢出保护
- `js/share-engine.js`：核心分享机制，处理数据压缩、分段、URL 构造和解析

---

## 二、数据模型设计

所有数据存储在 localStorage 中，以 JSON 序列化。使用分层 key 结构：

```
localStorage keys:
  "tp_trips"         → Trip[]       (所有旅行列表)
  "tp_trip_{id}"     → TripDetail   (单个旅行的完整数据，含 plans、days)
  "tp_settings"      → Settings     (全局偏好：默认封面等)
  "tp_photos_{id}"   → PhotoStore   (单独存储照片，避免主数据过大)
```

### 2.1 Trip（旅行）

```js
{
  id: "trip_1701234567890",      // 前缀+时间戳，唯一标识
  title: "东京7日深度游",          // 旅行标题
  country: "日本",                // 国家
  city: "东京",                   // 城市（可多个，用逗号分隔）
  coverImage: "covers/tokyo.jpg", // 封面图路径（预设）或 "photo_xxx"（自定义）
  startDate: "2026-04-01",       // 开始日期 ISO 格式
  endDate: "2026-04-07",         // 结束日期
  totalBudget: 15000,            // 总预算（元）
  currency: "CNY",               // 货币单位
  createdAt: 1701234567890,      // 创建时间戳
  updatedAt: 1701234567890       // 更新时间戳
}
```

### 2.2 Plan（定制方案）

```js
{
  id: "plan_001",
  travelerName: "小明",           // 旅行者姓名
  flightPreference: "morning",   // 航班偏好：morning / afternoon / evening / flexible
  foodPreference: ["local", "seafood"],  // 饮食偏好标签列表
  interests: ["culture", "shopping", "nature"],  // 想参观的类型
  pace: "relaxed",               // 节奏：relaxed / moderate / intensive
  notes: "不喜欢太早起",          // 个人备注
  customDays: {                  // 可选：覆盖某天的特殊安排
    "2026-04-03": { pace: "intensive", notes: "这一天想去迪士尼" }
  }
}
```

一个 Trip 可包含多个 Plan（多人出行各取所需）。

### 2.3 Day（日行程）

```js
{
  date: "2026-04-01",           // 日期
  dayNumber: 1,                  // 第几天
  collapsed: true,               // 折叠状态（UI 状态，不持久化到分享数据中）
  theme: "抵达与初探",           // 当日主题/标题
  activities: [                  // Activity 列表
    { ... }                      // 见下方 Activity 模型
  ],
  dailyBudget: 2000,            // 当日预算
  notes: "飞机上要注意休息"      // 当日备注
}
```

### 2.4 Activity（活动）

```js
{
  id: "act_001",
  time: "09:00",                 // 开始时间 HH:MM
  endTime: "11:00",              // 结束时间（可选）
  title: "浅草寺参观",           // 活动标题
  location: "浅草寺，台东区",    // 地点
  description: "感受传统氛围",   // 描述
  type: "visit",                 // 类型枚举：visit / food / transport / rest / shopping / entertainment
  cost: 0,                       // 费用（元）
  costCurrency: "CNY",           // 费用货币（可不同于主货币）
  tags: ["culture", "temple"],   // 标签
  completed: false               // 是否已完成（行程后勾选）
}
```

活动类型与图标映射：
- `visit` → 地标/景点图标
- `food` → 餐饮图标
- `transport` → 交通图标
- `rest` → 休息/酒店图标
- `shopping` → 购物图标
- `entertainment` → 娱乐图标

### 2.5 Memory（照片与感受）

```js
{
  id: "mem_001",
  tripId: "trip_1701234567890",
  dayDate: "2026-04-01",        // 关联的日期（可选）
  activityId: "act_001",        // 关联的活动（可选）
  photos: [                     // 照片数组（引用 photoStore 中的 ID）
    "photo_001",
    "photo_002"
  ],
  text: "浅草寺的雷门太震撼了",  // 文字感受
  mood: "amazing",              // 心情标签：amazing / happy / relaxed / tired / disappointed
  createdAt: 1701234567890
}
```

### 2.6 PhotoStore（照片独立存储）

```js
// key: "tp_photos_{tripId}"
{
  "photo_001": {
    id: "photo_001",
    data: "/9j/4AAQ...",         // JPEG base64（已压缩，目标 < 50KB/张）
    width: 800,                  // 显示宽度
    height: 600,                 // 显示高度
    originalName: "雷门.jpg",
    uploadedAt: 1701234567890
  }
}
```

**设计说明：照片单独存储的原因**
1. 照片 base64 数据体积大，与主行程数据混存会导致 localStorage 快速溢出
2. 分享时可以选择不含照片（仅分享行程结构），大幅减小分享链接体积
3. 删除照片时只需操作 photoStore，不影响行程数据完整性

---

## 三、页面/功能模块设计

### 3.1 首页（Home View）

**功能：**
- 展示所有旅行卡片列表
- 每张卡片显示：封面图、标题、国家/城市、日期范围、总预算
- "新建旅行"按钮 → 弹出创建面板
- 点击卡片 → 进入旅行详情页
- 空状态提示："还没有旅行计划，开始创建你的第一个旅程吧"

**布局：**
```
┌─────────────────────────────────────────┐
│ [Logo] 旅行攻略规划器      [+ 新建旅行] │  ← 顶部导航栏
├─────────────────────────────────────────┤
│                                         │
│  ┌──────┐  ┌──────┐  ┌──────┐          │  ← 3列卡片网格
│  │ 封面 │  │ 封面 │  │ 封面 │          │    (响应式: 2列/1列)
│  │ 图   │  │ 图   │  │ 图   │          │
│  ├──────┤  ├──────┤  ├──────┤          │
│  │标题  │  │标题  │  │标题  │          │
│  │日期  │  │日期  │  │日期  │          │
│  │预算  │  │预算  │  │预算  │          │
│  └──────┘  └──────┘  └──────┘          │
│                                         │
└─────────────────────────────────────────┘
```

### 3.2 旅行详情页（Trip Detail View）

**功能：**
- 顶部：大封面图（可点击更换）+ 旅行标题 + 基本信息
- 方案定制区：添加/编辑每个旅行者的偏好方案
- 日行程列表：所有天的概览，每行可折叠/展开
- 底部操作：添加新一天、分享旅行、删除旅行

**折叠/展开的日行程行：**
```
┌─────────────────────────────────────────┐
│ Day 1 · 4月1日 · 抵达与初探     [▼展开] │  ← 折叠状态
├─────────────────────────────────────────┤
│ Day 1 · 4月1日 · 抵达与初探     [▲收起] │  ← 展开状态
│                                         │
│  09:00  ── 浅草寺参观      ¥0    [visit]│
│  12:00  ── 仲见世通午餐    ¥200  [food] │
│  14:00  ── 晴空塔          ¥150  [visit]│
│  18:00  ── 晚餐·寿司      ¥300  [food] │
│                                         │
│  当日花费: ¥650  / 预算: ¥2000          │
│  [+添加活动] [+添加感受]                 │
└─────────────────────────────────────────┘
```

### 3.3 日行程详情页（Day Detail View）

**功能：**
- 时间线视图：左侧时间轴 + 右侧活动卡片
- 每个活动卡片：时间、标题、地点、描述、费用、类型图标
- 费用统计：当日总花费 + 分类饼图/条形图
- 添加活动按钮
- 添加照片/感受按钮

**时间线布局：**
```
│ 09:00 ──┬─────────────────────────────┐
│         │ 浅草寺参观                   │
│         │ 地点: 台东区浅草寺            │
│         │ 感受传统文化氛围              │
│         │ ¥0  [地标图标]               │
│         └─────────────────────────────┘
│
│ 12:00 ──┬─────────────────────────────┐
│         │ 仲见世通午餐                  │
│         │ ¥200  [餐饮图标]             │
│         └─────────────────────────────┘
│
│ ─── 费用统计 ──────────────────────────│
│ 餐饮 ¥500  交通 ¥200  景点 ¥150       │
│ 总计 ¥850 / 预算 ¥2000                │
└─────────────────────────────────────────┘
```

### 3.4 照片/感受面板（Memory Panel）

**功能：**
- 作为弹窗/侧面板，从日行程或活动详情触发
- 上传照片：支持多张，拖拽或点击上传
- 编写文字感受
- 选择心情标签
- 关联到具体日期或活动
- 照片预览网格

**交互流程：**
1. 点击"添加感受"按钮 → 打开侧面板
2. 选择/上传照片 → 即时压缩并预览
3. 输入文字感受 → 选择心情标签
4. 点击保存 → 存入 photoStore + memories

### 3.5 分享功能（Share Feature）

**功能：**
- 点击"分享旅行" → 弹出分享面板
- 可选择：含照片 / 不含照片（不含照片时链接更短）
- 生成分享链接 → 一键复制
- 分享链接打开 share.html → 解码数据 → 渲染完整行程

**详细机制见第五节。**

### 3.6 封面图更换

**方式一：选择预设封面**
- 弹出封面选择面板，显示 6-8 张预设旅游主题图
- 点击即可应用

**方式二：上传自定义封面**
- 上传照片 → 自动压缩为封面尺寸（1200x600）→ 存入 photoStore
- 封面图引用 photoStore 中的 ID

---

## 四、UI 交互设计

### 4.1 设计系统（Airbnb 风格）

**CSS 变量定义（variables.css）：**

```css
:root {
  /* 颜色 */
  --color-bg:           #ffffff;
  --color-bg-soft:      #f7f7f7;
  --color-text:         #222222;     /* Airbnb 近黑，不是纯黑 */
  --color-text-soft:    #6a6a6a;
  --color-text-muted:   #999999;
  --color-brand:        #ff385c;     /* Airbnb Rausch 红 */
  --color-brand-hover:  #e0304e;
  --color-border:       #dddddd;
  --color-success:      #008a05;
  --color-warning:      #c77800;

  /* 字号 */
  --font-display:       28px;
  --font-heading:       20px;
  --font-subheading:    16px;
  --font-body:          14px;
  --font-caption:       12px;
  --font-tag:           10px;

  /* 字重 */
  --weight-display:     700;
  --weight-heading:     600;
  --weight-body:        400;

  /* 字体族 */
  --font-family:        'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

  /* 间距（4px 递增） */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;

  /* 圆角 */
  --radius-sm:   8px;
  --radius-md:   14px;
  --radius-lg:   20px;
  --radius-pill:  9999px;
  --radius-circle: 50%;

  /* 阴影（三层叠加，Airbnb 特色） */
  --shadow-card:  0 0 0 1px rgba(0,0,0,0.02),
                   0 2px 6px rgba(0,0,0,0.04),
                   0 4px 8px rgba(0,0,0,0.1);
  --shadow-hover: 0 4px 12px rgba(0,0,0,0.08);
  --shadow-modal: 0 0 0 1px rgba(0,0,0,0.02),
                   0 2px 8px rgba(0,0,0,0.04),
                   0 8px 24px rgba(0,0,0,0.12);

  /* 动效 */
  --duration-fast:   100ms;
  --duration-normal: 250ms;
  --duration-slow:   400ms;
  --easing:          cubic-bezier(0.2, 0, 0, 1);  /* Airbnb 标准缓动 */
}
```

### 4.2 折叠/展开动画

**CSS 动画方案：**

```css
/* 日行程折叠容器 */
.day-collapse-wrapper {
  overflow: hidden;
  transition: max-height var(--duration-slow) var(--easing);
}

.day-collapse-wrapper.collapsed {
  max-height: 56px;  /* 仅显示标题行高度 */
}

.day-collapse-wrapper.expanded {
  max-height: 2000px; /* 足够大的值，让内容自然展开 */
}

/* 标题行右侧箭头旋转 */
.day-toggle-icon {
  transition: transform var(--duration-normal) var(--easing);
}

.day-collapse-wrapper.expanded .day-toggle-icon {
  transform: rotate(180deg);
}
```

**JS 辅助（精确 max-height 计算）：**

为避免 `max-height: 2000px` 造成的动画速度不均匀问题，在展开时动态计算实际内容高度：

```js
function expandDay(dayEl) {
  const content = dayEl.querySelector('.day-content');
  const actualHeight = content.scrollHeight;
  dayEl.style.maxHeight = actualHeight + 'px';
  dayEl.classList.remove('collapsed');
  dayEl.classList.add('expanded');
}

function collapseDay(dayEl) {
  // 先设置当前高度，再切换到 collapsed
  dayEl.style.maxHeight = dayEl.scrollHeight + 'px';
  requestAnimationFrame(() => {
    dayEl.classList.remove('expanded');
    dayEl.classList.add('collapsed');
    dayEl.style.maxHeight = '56px';
  });
}
```

### 4.3 封面图更换交互

**流程：**
1. 封面图区域右上角显示"更换"按钮（半透明圆形，hover 时明显）
2. 点击 → 弹出模态框，分两个 Tab：
   - **预设封面**：网格展示 6-8 张预设图（城市风光、海滩、山林等），点击即选中
   - **上传封面**：拖拽区域 + 点击上传按钮
3. 上传后自动压缩为 1200x600 JPEG（quality=0.7）
4. 选中/上传后即时更新封面预览，保存到 store

### 4.4 照片上传交互

**流程：**
1. 感受面板中的"添加照片"区域
2. 支持两种方式：
   - **点击上传**：点击区域触发文件选择器（accept="image/*"，multiple）
   - **拖拽上传**：拖拽文件到指定区域
3. 上传后即时处理：
   - Canvas 缩放至 max 800px 宽度
   - JPEG 质量 0.6，目标 < 50KB/张
   - 显示缩略图预览
4. 上传进度：显示压缩处理状态（"正在处理..." → "完成"）
5. 删除照片：缩略图右上角 X 按钮

### 4.5 费用统计展示

**当日费用：**
- 日行程底部显示汇总条：`当日花费 ¥650 / 预算 ¥2000`
- 进度条样式：花费/预算比例，超过预算时变红色

**分类统计：**
- 使用简单的水平条形图（纯 CSS 实现，不需要图表库）
- 每个类型一行：类型图标 + 名称 + 金额 + 占比条

```
餐饮  ¥500  ████████████░░░░  59%
交通  ¥200  ████░░░░░░░░░░░░  24%
景点  ¥150  ███░░░░░░░░░░░░░  18%
```

**全旅行汇总：**
- 旅行详情页底部：总花费 / 总预算 + 各日花费趋势

---

## 五、分享链接实现方案

### 5.1 核心流程

```
[行程数据 JSON] → [过滤照片选项] → [JSON.stringify] → [lz-string 压缩]
→ [compressToEncodedURIComponent] → [拼接到 URL hash] → [生成完整链接]

[接收方打开链接] → [提取 URL hash] → [lz-string 解压]
→ [JSON.parse] → [渲染行程视图]
```

### 5.2 分享数据结构

分享时从完整数据中提取精简版，去除不必要的字段：

```js
function buildShareData(tripId, includePhotos) {
  const trip = store.getTrip(tripId);
  const sharePayload = {
    v: 1,                          // 版本号，方便未来格式升级
    trip: {
      title: trip.title,
      country: trip.country,
      city: trip.city,
      startDate: trip.startDate,
      endDate: trip.endDate,
      totalBudget: trip.totalBudget,
      currency: trip.currency,
      coverImage: trip.coverImage.startsWith('covers/')
        ? trip.coverImage           // 预设封面：传路径名
        : null                      // 自定义封面：不含照片时跳过
    },
    plans: trip.plans || [],
    days: trip.days.map(day => ({
      date: day.date,
      dayNumber: day.dayNumber,
      theme: day.theme,
      notes: day.notes,
      dailyBudget: day.dailyBudget,
      activities: day.activities
    })),
    memories: includePhotos
      ? trip.memories.map(m => ({
          ...m,
          photos: m.photos.map(pid => {
            const photo = store.getPhoto(tripId, pid);
            return photo ? { id: photo.id, data: photo.data, width: photo.width, height: photo.height } : null;
          }).filter(Boolean)
        }))
      : trip.memories.map(m => ({ ...m, photos: [] }))  // 不含照片：仅传文字感受
  };

  if (includePhotos && trip.coverImage.startsWith('photo_')) {
    const coverPhoto = store.getPhoto(tripId, trip.coverImage);
    if (coverPhoto) {
      sharePayload.trip.coverImageData = coverPhoto.data;
    }
  }

  return sharePayload;
}
```

### 5.3 URL 编码与压缩

```js
function generateShareLink(tripId, includePhotos) {
  const data = buildShareData(tripId, includePhotos);
  const jsonStr = JSON.stringify(data);
  const compressed = LZString.compressToEncodedURIComponent(jsonStr);
  const baseUrl = window.location.origin + window.location.pathname;
  // 使用 # (hash) 而非 ? (query)，避免浏览器对 query 长度限制
  return baseUrl + '#share=' + compressed;
}
```

### 5.4 数据过大问题的分层处理策略

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| **默认不含照片** | 分享时默认选项不含照片，仅传行程结构和文字感受 | 绝大多数情况，链接约 2-5KB |
| **含照片（压缩）** | 照片已压缩至 < 50KB/张，lz-string 进一步压缩约 40-50% | 1-3 张照片，链接约 5-15KB |
| **照片数量限制** | 含照片分享时限制最多 5 张，超出提示"请选择重点照片" | 防止链接过长 |
| **分段编码（后备）** | 若压缩后仍超过 8000 字符，自动分段：`#s1=xxx&s2=xxx&s3=xxx` | 大量文字数据 |
| **纯结构 + 照片链接** | 极端情况：仅传行程结构，照片改为占位描述（"用户上传了3张照片"） | 数据极大时 |

**URL 长度限制参考：**
- Chrome：理论无限制，实际约 2MB 可用
- Firefox：无硬限制
- Safari：约 80KB
- IE（不考虑）
- 实际建议：控制在 8000 字符以内，确保所有浏览器安全

### 5.5 接收方解析流程

```js
// share.html 页面加载时
function parseShareLink() {
  const hash = window.location.hash;
  if (!hash.startsWith('#share=')) return null;

  const compressed = hash.substring(8); // 去掉 '#share='

  // 检查是否为分段格式
  if (compressed.includes('&s2=')) {
    // 分段合并
    const segments = [];
    const params = new URLSearchParams(hash.substring(1));
    for (let i = 1; params.has('s' + i); i++) {
      segments.push(params.get('s' + i));
    }
    const fullCompressed = segments.join('');
    const jsonStr = LZString.decompressFromEncodedURIComponent(fullCompressed);
    return JSON.parse(jsonStr);
  }

  const jsonStr = LZString.decompressFromEncodedURIComponent(compressed);
  return JSON.parse(jsonStr);
}
```

### 5.6 share.html 页面设计

- 独立轻量页面，不需要完整应用逻辑
- 解析数据后渲染：
  - 封面图（预设封面用本地 assets，自定义封面用 base64）
  - 旅行基本信息
  - 方案概览
  - 日行程列表（同样可折叠/展开）
  - 照片和感受展示
- 底部提示："由旅行攻略规划器生成 · [开始规划你的旅行]"（链接到主页）
- 预设封面图映射：分享数据中 `coverImage: "covers/tokyo.jpg"` → share.html 中对应 `assets/covers/tokyo.jpg`

---

## 六、关键技术点

### 6.1 localStorage 容量限制及应对

**限制：** 约 5MB（Chrome/Edge/Firefox），所有 key+value 合计。

**应对策略：**

1. **数据分层存储**
   - 行程核心数据（文字、数字）：`tp_trip_{id}`，通常 < 50KB
   - 照片数据独立：`tp_photos_{tripId}`，每张 < 50KB
   - 分层存储，删除照片不影响行程

2. **容量监控**
   ```js
   function getStorageUsage() {
     let total = 0;
     for (let i = 0; i < localStorage.length; i++) {
       const key = localStorage.key(i);
       if (key.startsWith('tp_')) {
         total += key.length + localStorage.getItem(key).length;
       }
     }
     return total; // 字符数（每字符 2 bytes for UTF-16）
   }

   function checkBeforeSave(key, value) {
     const estimatedSize = (key.length + value.length) * 2; // bytes
     const currentUsage = getStorageUsage() * 2;
     if (currentUsage + estimatedSize > 4.5 * 1024 * 1024) { // 4.5MB 安全线
       alert('存储空间不足，请删除一些旧旅行或照片后再试');
       return false;
     }
     return true;
   }
   ```

3. **安全写入**
   ```js
   function safeSetItem(key, value) {
     try {
       localStorage.setItem(key, value);
     } catch (e) {
       if (e.name === 'QuotaExceededError') {
         alert('存储空间已满。建议：1) 删除旧旅行 2) 减少照片数量');
         return false;
       }
       throw e;
     }
     return true;
   }
   ```

4. **照片总量限制**
   - 单次旅行最多 20 张照片
   - 超出提示："已达到照片上限，请删除旧照片或创建新旅行"
   - 最多同时存储 3-4 个旅行

5. **数据导出功能（后备）**
   - 提供"导出 JSON"按钮，下载完整数据文件
   - 提供"导入 JSON"按钮，从文件恢复
   - 当 localStorage 满时，用户可导出旧旅行 → 删除 → 导入新旅行

### 6.2 照片压缩方案

**压缩流程：**

```js
function compressImage(file, maxWidth = 800, quality = 0.6, maxSizeKB = 50) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = (e) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');

        // 计算缩放尺寸
        let width = img.width;
        let height = img.height;
        if (width > maxWidth) {
          height = (height * maxWidth) / width;
          width = maxWidth;
        }

        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, width, height);

        // 尝试不同质量等级，确保不超过 maxSizeKB
        let currentQuality = quality;
        let dataUrl = canvas.toDataURL('image/jpeg', currentQuality);
        let sizeKB = (dataUrl.length - 'data:image/jpeg;base64,'.length) * 3 / 4 / 1024;

        // 如果仍太大，逐步降低质量
        while (sizeKB > maxSizeKB && currentQuality > 0.1) {
          currentQuality -= 0.1;
          dataUrl = canvas.toDataURL('image/jpeg', currentQuality);
          sizeKB = (dataUrl.length - 'data:image/jpeg;base64,'.length) * 3 / 4 / 1024;
        }

        // 如果降低质量还不够，进一步缩小尺寸
        if (sizeKB > maxSizeKB) {
          const scale = Math.sqrt(maxSizeKB / sizeKB);
          canvas.width = Math.floor(width * scale);
          canvas.height = Math.floor(height * scale);
          const ctx2 = canvas.getContext('2d');
          ctx2.drawImage(img, 0, 0, canvas.width, canvas.height);
          dataUrl = canvas.toDataURL('image/jpeg', 0.5);
        }

        resolve({
          data: dataUrl,
          width: canvas.width,
          height: canvas.height,
          sizeKB: Math.round(sizeKB)
        });
      };
      img.onerror = reject;
      img.src = e.target.result;
    };
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}
```

**封面图压缩参数：** maxWidth=1200, quality=0.7, maxSizeKB=80
**感受照片压缩参数：** maxWidth=800, quality=0.6, maxSizeKB=50

### 6.3 响应式设计考虑

**断点定义（参照 Airbnb 体系）：**

| 断点名称 | 宽度范围 | 关键变化 |
|----------|----------|----------|
| Mobile | < 550px | 1列卡片，导航简化，感受面板全屏 |
| Tablet | 550-799px | 2列卡片，日行程宽度适应 |
| Small Desktop | 800-1023px | 3列卡片，侧面板可覆盖1/3宽 |
| Desktop | 1024-1439px | 3列卡片，舒适布局 |
| Large Desktop | >= 1440px | 最多4列卡片，最大内容宽度1200px |

**关键响应式调整：**
- 卡片网格：`grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))`，自然适配
- 封面图：移动端高度降低（400px → 250px）
- 导航栏：移动端简化为图标导航
- 感受面板：移动端变为全屏覆盖而非侧面板
- 时间线：移动端简化为列表视图，去掉左侧时间轴线
- 按钮/触控区域：移动端最小 44px 触控尺寸

### 6.4 路由方案

由于是单页面应用（SPA），使用 hash 路由：

```js
// 路由定义
const routes = {
  '#home':       renderHome,
  '#trip/{id}':  renderTripDetail,
  '#day/{id}/{date}': renderDayDetail,
};

function navigate(hash) {
  window.location.hash = hash;
}

function handleRouteChange() {
  const hash = window.location.hash || '#home';

  // 匹配路由
  if (hash === '#home') {
    renderHome();
  } else if (hash.startsWith('#trip/')) {
    const tripId = hash.substring(6);
    renderTripDetail(tripId);
  } else if (hash.startsWith('#day/')) {
    const parts = hash.substring(5).split('/');
    renderDayDetail(parts[0], parts[1]);
  } else if (hash.startsWith('#share=')) {
    // 分享链接，由 share.html 处理
  }
}

window.addEventListener('hashchange', handleRouteChange);
```

### 6.5 其他技术要点

1. **新增旅行流程**
   - 点击"新建旅行" → 弹出创建面板
   - 填写：标题、国家、城市、日期范围、预算
   - 自动根据日期范围生成空的日行程框架
   - 可选：选择预设封面

2. **方案定制交互**
   - 旅行详情页顶部 Tab："行程" | "方案" | "感受"
   - 方案 Tab：每个旅行者一个卡片，含偏好设置
   - 偏好设置用标签选择器（chip selection），而非文本输入
   - 航班偏好：4 个 chip（早上/下午/晚上/灵活）
   - 饮食偏好：多选 chip（本地菜/海鲜/素食/快餐/甜点/...）
   - 景点兴趣：多选 chip（文化/购物/自然/历史/娱乐/...）
   - 节奏：3 个 chip（轻松/适中/充实）

3. **活动类型图标**
   - 使用 SVG inline 图标，无需图标库依赖
   - 约 6-8 个简单图标，内嵌在 HTML 或 CSS 中

4. **无障碍基础**
   - 所有交互元素有 aria-label
   - 折叠/展开按钮有 aria-expanded 属性
   - 模态框有 aria-modal 和焦点管理
   - 颜色对比度满足 WCAG AA（#222222 on #ffffff = 16.75:1）

---

## 七、实施顺序建议

按以下顺序分步实施，每步完成后可独立验证：

| 步骤 | 内容 | 预估工时 |
|------|------|----------|
| 1 | 项目骨架：index.html + CSS 变量 + reset + 基础布局 | 2h |
| 2 | 数据层：models.js + store.js（localStorage CRUD） | 3h |
| 3 | 首页：旅行列表渲染 + 新建旅行面板 | 3h |
| 4 | 旅行详情页：方案定制 + 日行程折叠列表 | 4h |
| 5 | 日行程详情：时间线 + 活动管理 + 费用统计 | 3h |
| 6 | 照片/感受：photo-utils.js + 上传面板 + 感受编辑 | 3h |
| 7 | 封面更换：预设选择 + 自定义上传 | 1.5h |
| 8 | 分享功能：share-engine.js + share.html | 3h |
| 9 | 响应式适配 + 交互细节打磨 | 2h |
| 10 | 容量监控 + 导出/导入 + 错误处理 | 1.5h |

**总计预估：约 27 小时**

---

## 八、关键文件清单（实施时需创建/修改）

所有文件均位于 `travel-planner/` 目录下：

- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\index.html`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\share.html`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\reset.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\variables.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\base.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\home.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\trip.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\day.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\share.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\modal.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\css\responsive.css`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\app.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\store.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\models.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\photo-utils.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\share-engine.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\home.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\trip.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\day.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\js\modal.js`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\assets\icons\*.svg`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\assets\covers\*.jpg`
- `c:\Users\ASUS\WorkBuddy\2026-07-10-15-11-14\travel-planner\lib\lz-string.min.js`
