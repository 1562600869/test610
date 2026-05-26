## 1. 架构设计

这是一个纯前端单页应用，数据存储在浏览器localStorage中，无需后端服务。

```mermaid
graph TD
    A["浏览器"] --> B["HTML页面"]
    B --> C["CSS样式"]
    B --> D["JavaScript逻辑"]
    D --> E["localStorage数据存储"]
    D --> F["Canvas图表绘制"]
    D --> G["UI交互"]
```

## 2. 技术描述

- **前端技术栈**：原生 HTML5 + CSS3 + JavaScript (ES6+)
- **构建工具**：无，直接打开 index.html 即可使用
- **数据存储**：localStorage
- **图表绘制**：原生 Canvas API
- **无需框架**：轻量级，无依赖

## 3. 数据结构

### 3.1 localStorage 存储格式

```javascript
// 目标体重
{
  "targetWeight": number // 例如 65.5
}

// 体重记录数组
{
  "weightRecords": [
    {
      "date": "2024-05-25", // ISO日期格式
      "weight": 72.5        // 体重，保留1位小数
    },
    ...
  ]
}
```

### 3.2 数据模型

| 字段名 | 类型 | 说明 |
|--------|------|------|
| targetWeight | number | 目标体重，单位kg，1位小数 |
| weightRecords | Array | 体重记录数组 |
| weightRecords[].date | string | 记录日期，格式YYYY-MM-DD |
| weightRecords[].weight | number | 体重值，单位kg，1位小数 |

## 4. 核心功能模块

### 4.1 存储管理模块
- `loadData()`: 从localStorage加载数据
- `saveData()`: 保存数据到localStorage
- `getTargetWeight()`: 获取目标体重
- `setTargetWeight(weight)`: 设置目标体重

### 4.2 体重记录模块
- `addWeightRecord(weight, date)`: 添加体重记录
- `deleteLastRecord()`: 删除最近一条记录
- `getWeightRecords()`: 获取所有记录
- `getLatestRecord()`: 获取最新记录

### 4.3 图表绘制模块
- `drawChart()`: 绘制完整折线图
- `drawGrid()`: 绘制网格线
- `drawWeightLine()`: 绘制体重折线
- `drawTargetLine()`: 绘制目标虚线
- `drawAxis()`: 绘制坐标轴和标签
- `drawDataPoints()`: 绘制数据点

### 4.4 UI更新模块
- `updateProgressDisplay()`: 更新进度提示
- `updateRecordList()`: 更新历史记录列表
- `formatDate(dateStr)`: 格式化日期显示
