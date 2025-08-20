# 人效分析平台：MVP原子化构建计划 (V2)

本计划采用 **“框架先行”** 策略，优先构建完整的前端应用，并将后台数据抓取视为后续接入的独立模块。

---

## 阶段一：地基搭建 (数据库与模拟数据)

**目标**：创建一个有数据、有结构的云数据库，为前端开发做好一切准备。

### 任务 1/20: 创建 Supabase 项目与数据表
**目标**: 初始化云数据库并设计核心表结构。  
**Prompt for Cursor**:

为我的 Supabase 项目编写一个 SQL 脚本，用于创建一张名为 `human_efficiency_data` 的表。该表需要包含以下列：  

- `company_name` (text)  
- `ticker` (text)  
- `year` (integer)  
- `revenue` (bigint)  
- `net_profit` (bigint)  
- `compensation_cost` (bigint)  
- `employee_count` (integer)  
- `revenue_per_employee` (float)  
- `profit_per_employee` (float)  
- `compensation_per_employee` (float)  
- `revenue_per_compensation` (float)  
- `profit_per_compensation` (float)  

将 `(ticker, year)` 设为联合主键。  

**测试**: 在 Supabase 的 SQL 编辑器中运行此脚本，确认 `human_efficiency_data` 表已成功创建。

---

### 任务 2/20: 生成模拟数据文件
**目标**: 创建一个本地的、符合表结构的 CSV 文件作为临时数据源。  

**Prompt for Cursor**:

在 `frontend_dashboard` 文件夹的根目录下，创建一个名为 `MOCK_DATA.csv` 的文件。文件需要包含与 Supabase `human_efficiency_data` 表完全一致的列标题。  

请为 **“腾讯控股”** 和 **“吉比特”** 这两家公司，生成 2022 年和 2023 年共 4 行的模拟数据，数值可以随机但要合理。  

**测试**: 打开 `MOCK_DATA.csv` 文件，确认其结构和内容符合预期。

---

### 任务 3/20: 手动填充数据库
**目标**: 将模拟数据导入云数据库，完成数据准备。  

**操作 (手动执行)**:
1. 登录 Supabase 后台，导航到 `human_efficiency_data` 表。
2. 使用 **“Import data from CSV”** 功能，上传并导入 `MOCK_DATA.csv` 文件。

**测试**: 在 Supabase 的表编辑器中，确认 4 行模拟数据已成功导入。

---

## 阶段二：前端框架生成与数据连接

**目标**：生成前端应用，并验证其能成功从 Supabase 拉取并显示模拟数据。

### 任务 4/20: 使用 Bolt.new 生成前端应用
**目标**: 利用 AI 快速生成前端项目的基础框架。  

**操作 (手动执行)**:
1. 访问 [https://bolt.new/](https://bolt.new/)。  
2. 在输入框中，粘贴以下详细提示：  

创建一个响应式的金融分析仪表盘，使用React, TypeScript和Tailwind CSS，并连接到Supabase。
应用需要一个左侧导航栏和顶部筛选栏。主内容区用于展示图表。
包含一个数据管理页面，可以增删改查公司列表。

3. 按照 Bolt 的指引，连接到您的 Supabase 项目，然后导出生成的代码压缩包。  

**测试**: 解压代码包，确认其中包含了 `package.json` 和 `src` 等标准 React 项目文件。

---

### 任务 5/20: 初始化并配置前端项目
**目标**: 准备好本地开发环境。  

**操作 (在 Cursor 中)**:
1. 在 Cursor 中打开解压后的 `frontend_dashboard` 文件夹。  
2. 打开内置终端，运行 `npm install`。  
3. 创建一个 `.env.local` 文件，并填入您的 Supabase Project URL 和 anon public key。  

**测试**: 运行 `npm run dev`，应用应能成功启动。

---

### 任务 6/20: 创建 Supabase 客户端实例
**目标**: 在前端代码中初始化一个可复用的 Supabase 客户端。  

**Prompt for Cursor**:

在 `src/lib/` 目录下，创建一个名为 `supabaseClient.ts` 的文件。在此文件中，使用 `supabase-js` 库，读取 `.env.local` 中的环境变量，并创建一个导出的 Supabase 客户端单例。  

**测试**: 代码审查，确认客户端已正确初始化。

---

### 任务 7/20: 在主页显示原始数据
**目标**: 验证前后端数据链路是否完全通畅。  

**Prompt for Cursor**:

修改 `src/pages/Dashboard.tsx` 文件（或 Bolt 生成的主页面文件）。在该组件中，使用 `useEffect` Hook，在组件加载时调用 `supabaseClient` 从 `human_efficiency_data` 表中获取所有数据，并使用 `JSON.stringify` 将返回的数据直接渲染在页面上。  

**测试**: 运行应用 (`npm run dev`)，在浏览器中打开页面。应能清晰地看到从 Supabase 中导入的 4 行模拟数据的 JSON 格式。  

这是 **MVP 的关键里程碑**。

---

## 阶段三：前端核心功能开发 (模块一：公司对比)

**目标**：基于模拟数据，完整实现“公司对比”模块的所有功能。

### 任务 8/20: 创建静态指标卡片 UI
**目标**: 构建核心指标卡片的视觉框架。  

**Prompt for Cursor**:

在 `Dashboard.tsx` 页面中，创建一个包含 5 个卡片的横向 flex 布局。每个卡片内包含指标名称（如 **“人均营业收入”**）和数值占位符。使用 Tailwind CSS 进行样式设计。  

**测试**: 刷新页面，确认 5 个静态指标卡片已按要求显示。

---

### 任务 9/20: 实现分位值计算逻辑
**目标**: 在前端动态计算所选公司群体的分位值。  

**Prompt for Cursor**:

在 `Dashboard.tsx` 中，编写一个 JavaScript 辅助函数，该函数接收一个公司数据数组和一个分位值（如 0.75），能够计算出该数组中所有核心指标（如 `revenue_per_employee`）的对应分位值。  

**测试**: 使用模拟数据数组调用此函数，并打印结果以验证计算是否正确。

---

### 任务 10/20: 将指标卡片与数据联动
**目标**: 使指标卡片能够显示真实的分位值数据。  

**Prompt for Cursor**:

修改 `Dashboard.tsx`，将上一步计算出的分位值结果，动态渲染到 5 个核心指标卡片中。将分位值选择器（P50, P75, P90）的状态与计算逻辑关联，当用户切换分位值时，卡片上的数据应实时更新。  

**测试**: 在页面上切换分位值选择器，观察卡片上的数字是否相应变化。

---

### 任务 11/20: 添加图表库并创建气泡图组件
**目标**: 集成图表库并构建可复用的气泡图组件。  

**Prompt for Cursor**:

1. 在终端运行 `npm install recharts`。  
2. 在 `src/components/charts/` 目录下创建 `BubbleChartComponent.tsx` 文件。  

配置如下：  
- X 轴: `compensation_per_employee`  
- Y 轴: `revenue_per_employee`  
- 气泡大小: `employee_count`  
- 气泡颜色: `company_name`  

**测试**: 在 `Dashboard.tsx` 中引入并使用此组件，传入模拟数据，确认页面上出现了一个基本的气泡图。

---

### 任务 12/20: 实现气泡图 Y 轴切换功能
**目标**: 增加气泡图的交互性。  

**Prompt for Cursor**:

在 `Dashboard.tsx` 中，添加一个状态来控制气泡图的 Y 轴指标（`revenue_per_employee` 或 `profit_per_employee`）。添加一个切换按钮。  

将这个状态传递给 `BubbleChartComponent.tsx`，并修改该组件，使其能根据传入的 prop 动态改变其 Y 轴的数据源。  

**测试**: 点击页面上的切换按钮，观察气泡图的 Y 轴是否在 **人均营收** 和 **人均利润** 之间切换。

---

## 阶段四：前端核心功能开发 (模块二与管理页)

**目标**：完成剩余的前端模块，使整个应用框架功能完整。

### 任务 13/20: 创建趋势分析模块页面
**目标**: 搭建第二个核心分析模块的框架。  

**Prompt for Cursor**:

创建一个新的页面组件 `src/pages/TrendAnalysis.tsx`。复制 `Dashboard.tsx` 的基本布局（侧边栏、顶部筛选栏）。在顶部筛选栏中，添加一个年份范围选择器。  

**测试**: 在应用中添加导航，确保可以成功跳转到这个新页面。

---

### 任务 14/20: 创建并集成折线图组件
**目标**: 实现趋势分析的可视化。  

**Prompt for Cursor**:

在 `src/components/charts/` 目录下创建 `LineChartComponent.tsx` 文件，使用 `recharts` 渲染折线图。  

展示：所选公司在所选年份范围内的 **人均净利润趋势**（每家公司一条线）。  

**测试**: 访问趋势分析页面，应能看到一个基于模拟数据的折线图。

---

### 任务 15/20: 创建数据管理页面
**目标**: 搭建用于公司管理和数据校准的后台页面。  

**Prompt for Cursor**:

创建一个新的页面组件 `src/pages/DataManagement.tsx`。页面包含两个模块标题：  
- “对标公司管理”  
- “数据校准队列”  

**测试**: 添加导航，确保可以成功访问管理页面。

---

### 任务 16/20: 实现公司管理功能
**目标**: 允许用户动态管理对标公司列表。  

**Prompt for Cursor**:

在 Supabase 中创建 `companies` 表，包含 `company_name` 和 `ticker` 列。  

在 `DataManagement.tsx` 页面的“对标公司管理”模块下，实现完整的 CRUD 功能：  
- 显示公司列表  
- 新增公司  
- 删除公司  

**测试**: 新增一家公司后，去 Supabase 后台确认写入成功。删除公司后，确认数据已移除。

---

## 阶段五：后台数据引擎“插件”接入

**目标**：开发自动化的数据抓取脚本，使其能独立运行并填充数据库，最终取代手动上传的模拟数据。

### 任务 17/20: 编写后台主执行流程
**目标**: 在 `main.py` 中串联所有后台模块。  

**Prompt for Cursor**:

重构 `backend_scraper/main.py`：  
1. 从 Supabase 读取 `companies` 表公司列表。  
2. 遍历公司列表，执行数据抓取与处理。  
3. 合并所有公司数据成一个 DataFrame。  
4. 存入 `human_efficiency_data` 表。  

**测试**: 运行 `python main.py`，确认数据写入成功。

---

### 任务 18/20: 实现数据抓取失败标记
**目标**: 增加抓取失败状态。  

**Prompt for Cursor**:

1. 在 Supabase 的 `human_efficiency_data` 表新增 `status` 列。  
2. 修改脚本：当抓取失败时，写入 `FETCH_FAILED`。  

**测试**: 添加无效股票代码运行 `main.py`，确认 `status` 被标记为 `FETCH_FAILED`。

---

### 任务 19/20: 实现数据校准队列写入
**目标**: 将抓取失败的任务自动写入人工校准队列。  

**Prompt for Cursor**:

在 Supabase 创建 `manual_review_queue` 表，包含：  
- 公司名称  
- 年份  
- 指标名称  
- 状态  
- 原始财报链接  

修改 `main.py`：失败时将记录写入该表。  

**测试**: 再次运行 `main.py`，确认失败记录写入 `manual_review_queue`。

---

### 任务 20/20: 实现数据校准功能
**目标**: 在前端管理页面完成数据闭环。  

**Prompt for Cursor**:

在 `DataManagement.tsx` 页面的“数据校准队列”模块下：  
1. 从 `manual_review_queue` 表读取并显示待办。  
2. 每行提供输入框和“保存”按钮。  
3. 点击保存时：  
   - 更新 `human_efficiency_data` 表  
   - 将 `status` 更新为 `MANUALLY_VERIFIED`  
   - 从 `manual_review_queue` 删除记录  

**测试**: 运行脚本产生失败记录 → 打开前端校准 → 修正数据并保存 → 仪表盘更新 → 待办消失。  

---

✅ **MVP 构建完成！**