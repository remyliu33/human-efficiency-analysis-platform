# 人效分析平台 - 完整架构设计文档 (V2)

## 1. 总体架构概述
本平台采用 **前后端分离** 和 **数据与应用分离** 的现代化架构。核心思想是将前端应用与后台数据源完全解耦，通过 **云数据库** 作为中间桥梁实现。  

- **后台 (Data Engine "Plugin")**  
  - 独立的 Python 脚本  
  - 负责通过网络爬虫采集、处理和计算数据  
  - 初期为“未插入”状态  

- **数据中台 (Database & API Layer)**  
  - 使用 **Supabase** 作为核心  
  - 数据最终存储库 & 前后端解耦关键  
  - MVP 阶段通过手动上传模拟数据驱动前端  

- **前端 (Presentation Layer)**  
  - 基于 **Bolt.new 生成的 React 应用**  
  - 负责数据可视化与交互  
  - 只从 Supabase 获取数据，不关心数据来源  

---

## 2. 文件与文件夹结构

### 后台数据引擎 (`backend_scraper/`)

backend_scraper/
│
├── scraper/
│ ├── scraper_core.py # 核心爬虫逻辑
│ ├── data_processor.py # 数据清洗与人效指标计算
│ └── db_manager.py # Supabase 数据库连接与写入
│
├── config.py # 配置文件（对标公司、数据库密钥等）
├── main.py # 主入口，协调调用各模块
└── requirements.txt # Python 依赖库

### 前端看板应用 (`frontend_dashboard/`)

此结构由 **Bolt.new** 自动生成，基于 React + Vite 模板。

frontend_dashboard/
│
├── public/ # 静态资源
│
├── src/
│ ├── components/ # 可复用 UI 组件
│ │ ├── charts/ # 图表组件 (BarChart, BubbleChart, LineChart)
│ │ ├── layout/ # 布局组件 (Sidebar, Navbar, PageWrapper)
│ │ └── ui/ # 基础组件 (Button, Selector, Card)
│ │
│ ├── hooks/ # 自定义 Hooks (如 useFinancialData)
│ │
│ ├── lib/
│ │ └── supabaseClient.ts # Supabase 客户端初始化
│ │
│ ├── pages/ # 页面组件
│ │ ├── CompanyComparison.tsx # 公司对比
│ │ ├── TrendAnalysis.tsx # 趋势分析
│ │ └── DataManagement.tsx # 数据管理
│ │
│ ├── types/
│ │ └── index.ts # TypeScript 类型定义
│ │
│ └── main.tsx # 应用入口
│
├── .env.local # 环境变量 (Supabase URL & anon key)
├── MOCK_DATA.csv # 【MVP关键】模拟数据文件
├── package.json # 依赖与脚本配置
└── vite.config.ts # Vite 配置

---

## 3. 各部分作用详解

- **MOCK_DATA.csv**  
  - MVP 阶段临时数据源  
  - 包含前端图表所需的数据列  
  - 手动上传至 Supabase 驱动前端开发  

- **后台 (backend_scraper/)**  
  - 可插拔的数据引擎  
  - 唯一职责：填充 & 更新 Supabase  
  - 后期取代手动上传流程，成为系统数据“心脏”  

- **前端 (frontend_dashboard/)**  
  - 展示与交互层  
  - 完全依赖 Supabase 提供的数据  
  - 无论数据来源（模拟/真实），前端逻辑保持不变  

---

## 4. 状态存储位置

- **应用核心状态 (Persistent State)**  
  - 唯一数据源：**Supabase PostgreSQL**  
  - 存储内容：财务/人力数据、人效指标、公司列表、数据校准队列  

- **前端 UI 状态 (Client-Side State)**  
  - **React Hooks (useState)** 存储临时状态  
  - 示例：  
    - 当前筛选的公司、年份、分位值  
    - 数据加载状态 (`isLoading`)  
    - 从 Supabase 获取的数据副本  

---

## 5. 服务之间如何连接 (数据流)

### MVP阶段 (框架先行)

1. **手动上传**：将 `MOCK_DATA.csv` 导入 Supabase  
2. **前端请求**：React 应用向 Supabase API 拉取数据  
3. **渲染展示**：返回模拟数据 → 渲染为图表  

### 完整阶段 (接入数据插件)

1. **自动抓取**：`main.py` 定时运行爬虫，采集数据  
2. **写入数据库**：处理结果写入 Supabase  
3. **前端请求**：React 应用向 Supabase API 拉取数据  
4. **渲染展示**：返回最新数据 → 渲染为交互式图表  
