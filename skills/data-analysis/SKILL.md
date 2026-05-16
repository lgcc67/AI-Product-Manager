---
name: "data-analysis"
description: "数据分析、可视化和报告生成助手。当用户需要分析数据、制作报表、进行 A/B 测试或数据驱动决策时调用。Invoke when user asks for data analysis, reporting, A/B testing, or data-driven decision making."
---

# 数据分析助手

## 功能说明

本技能帮助 AI 产品经理进行数据分析和洞察挖掘，包括：
- 数据清洗和预处理
- 描述性统计分析
- 数据可视化
- A/B 测试设计与分析
- 用户行为分析
- 数据报告生成

## 核心概念

### 1. 数据类型
| 数据类型 | 说明 | 示例 |
|----------|------|------|
| 定量数据 | 可数值化的数据 | 用户数量、收入、时长 |
| 定性数据 | 描述性数据 | 用户反馈、分类标签 |
| 时序数据 | 按时间排列的数据 | 日活、留存率趋势 |
| 分类数据 | 离散类别数据 | 用户等级、渠道来源 |

### 2. 关键指标（北极星指标）
作为产品经理，需要关注的核心指标：

#### 用户指标
| 指标 | 公式 | 说明 |
|------|------|------|
| DAU | 日活跃用户数 | 每天使用产品的独立用户 |
| MAU | 月活跃用户数 | 每月使用产品的独立用户 |
| 留存率 | 第N天仍活跃用户数 / 首日新增用户数 | 用户粘性 |
| 流失率 | 1 - 留存率 | 用户流失情况 |

#### 产品指标
| 指标 | 公式 | 说明 |
|------|------|------|
| 转化率 | 完成目标用户数 / 进入漏斗用户数 | 各环节转化效率 |
| 功能使用率 | 使用该功能的用户数 / 总用户数 | 功能受欢迎程度 |
| 使用时长 | 总使用时长 / 使用次数 | 用户参与度 |
| 崩溃率 | 崩溃次数 / 总启动次数 | 产品稳定性 |

#### 商业指标
| 指标 | 公式 | 说明 |
|------|------|------|
| ARPU | 总收入 / 总用户数 | 每用户平均收入 |
| LTV | 用户生命周期总价值 | 长期价值 |
| CAC | 总获客成本 / 新增用户数 | 获客成本 |
| ROI | (收益 - 成本) / 成本 | 投资回报率 |

## 分析方法

### 1. 描述性分析
了解数据的基本特征：

```python
import json
from collections import Counter

def descriptive_analysis(data):
    """
    描述性统计分析
    
    参数:
        data: 数据列表，每个元素是字典
    返回:
        统计报告
    """
    # 数据量
    total_count = len(data)
    
    # 数值型字段统计
    numeric_fields = ['duration', 'score', 'amount']
    stats = {}
    
    for field in numeric_fields:
        values = [item.get(field, 0) for item in data if field in item]
        if values:
            stats[field] = {
                "总数": len(values),
                "平均值": sum(values) / len(values),
                "最大值": max(values),
                "最小值": min(values),
                "总和": sum(values)
            }
    
    # 分类型字段统计
    categorical_fields = ['status', 'source', 'type']
    distributions = {}
    
    for field in categorical_fields:
        values = [item.get(field) for item in data if field in item]
        if values:
            distributions[field] = dict(Counter(values).most_common(10))
    
    return {
        "总记录数": total_count,
        "数值统计": stats,
        "分布统计": distributions
    }
```

### 2. 漏斗分析
分析用户转化路径：

```python
def funnel_analysis(steps_data):
    """
    漏斗分析
    
    参数:
        steps_data: 字典，键是步骤名，值是用户数
        示例：{"首页": 10000, "详情页": 5000, "加入购物车": 2000, "支付": 1000}
    返回:
        漏斗分析报告
    """
    steps = list(steps_data.keys())
    users = list(steps_data.values())
    
    report = []
    for i in range(len(steps)):
        step_name = steps[i]
        user_count = users[i]
        
        # 计算转化率
        if i == 0:
            conversion_rate = 100.0
            drop_off_rate = 0.0
        else:
            conversion_rate = (user_count / users[i-1]) * 100
            drop_off_rate = 100 - conversion_rate
        
        # 计算总体转化率
        overall_rate = (user_count / users[0]) * 100
        
        report.append({
            "步骤": step_name,
            "用户数": user_count,
            "步骤转化率": f"{conversion_rate:.1f}%",
            "流失率": f"{drop_off_rate:.1f}%",
            "总体转化率": f"{overall_rate:.1f}%"
        })
    
    return report

# 使用示例
funnel_data = {
    "首页访问": 10000,
    "商品详情": 4500,
    "加入购物车": 1800,
    "提交订单": 900,
    "完成支付": 600
}
# result = funnel_analysis(funnel_data)
```

### 3. A/B 测试分析
评估实验效果：

```python
def ab_test_analysis(control_data, treatment_data):
    """
    A/B 测试结果分析
    
    参数:
        control_data: 对照组数据 {"users": 1000, "conversions": 100}
        treatment_data: 实验组数据 {"users": 1000, "conversions": 120}
    返回:
        测试分析报告
    """
    # 计算转化率
    control_rate = control_data["conversions"] / control_data["users"]
    treatment_rate = treatment_data["conversions"] / treatment_data["users"]
    
    # 计算提升幅度
    lift = (treatment_rate - control_rate) / control_rate * 100
    
    # 计算绝对差异
    absolute_diff = treatment_rate - control_rate
    
    # 简单判断（实际应使用统计检验）
    if lift > 5:
        conclusion = "实验组显著优于对照组，建议上线"
    elif lift > 0:
        conclusion = "实验组略有提升，可继续观察"
    elif lift > -5:
        conclusion = "实验组略有下降，需分析原因"
    else:
        conclusion = "实验组显著差于对照组，不建议上线"
    
    return {
        "对照组": {
            "用户数": control_data["users"],
            "转化数": control_data["conversions"],
            "转化率": f"{control_rate*100:.2f}%"
        },
        "实验组": {
            "用户数": treatment_data["users"],
            "转化数": treatment_data["conversions"],
            "转化率": f"{treatment_rate*100:.2f}%"
        },
        "提升幅度": f"{lift:+.2f}%",
        "绝对差异": f"{absolute_diff:+.4f}",
        "结论": conclusion
    }
```

## 数据可视化

### 常用图表类型
| 图表类型 | 适用场景 | 示例 |
|----------|----------|------|
| 折线图 | 趋势变化 | 日活趋势、留存率变化 |
| 柱状图 | 数据对比 | 各渠道用户数对比 |
| 饼图 | 占比分布 | 用户来源分布 |
| 漏斗图 | 转化流程 | 购买转化漏斗 |
| 热力图 | 密度分布 | 用户点击热力图 |
| 箱线图 | 数据分布 | 用户时长分布 |

### Python 可视化示例
```python
import matplotlib.pyplot as plt

def create_simple_chart():
    """创建简单图表示例"""
    # 数据
    days = ['周一', '周二', '周三', '周四', '周五', '周六', '周日']
    dau = [1200, 1350, 1280, 1420, 1500, 1800, 1750]
    
    # 创建图表
    plt.figure(figsize=(10, 6))
    plt.plot(days, dau, marker='o', linewidth=2, markersize=8)
    plt.title('周活跃用户趋势', fontsize=16)
    plt.xlabel('日期', fontsize=12)
    plt.ylabel('活跃用户数', fontsize=12)
    plt.grid(True, alpha=0.3)
    
    # 添加数值标签
    for i, v in enumerate(dau):
        plt.text(i, v + 30, str(v), ha='center')
    
    plt.tight_layout()
    plt.show()
```

## 数据报告模板

### 周报模板
```markdown
# 产品数据周报（[日期范围]）

## 一、核心指标概览
| 指标 | 本周数值 | 上周数值 | 环比变化 |
|------|----------|----------|----------|
| DAU | | | |
| 新增用户 | | | |
| 留存率 | | | |
| 转化率 | | | |

## 二、功能使用情况
| 功能模块 | 使用次数 | 使用人数 | 环比变化 |
|----------|----------|----------|----------|
| | | | |

## 三、用户反馈摘要
- 好评 TOP3：
- 吐槽 TOP3：

## 四、本周发现
1. 
2. 

## 五、下周计划
1. 
2. 
```

### 专项分析报告模板
```markdown
# [分析主题] 专项分析报告

## 背景与目标
- 分析背景：
- 分析目标：
- 分析时间范围：

## 数据说明
- 数据来源：
- 样本量：
- 数据质量：

## 分析过程
### 1. 数据概览
[描述数据基本情况]

### 2. 关键发现
[逐一列出重要发现]

### 3. 深度分析
[对关键发现进行详细分析]

## 结论与建议
### 核心结论
1. 
2. 

### 行动建议
1. 
2. 

### 预期效果
[预估改进后的效果]
```

## 注意事项

1. **数据质量优先**：分析前务必检查数据的完整性和准确性
2. **相关性不等于因果性**：发现相关性时要谨慎推断因果关系
3. **样本量要足够**：小样本的结论可能不可靠
4. **关注异常值**：异常数据可能隐藏着重要信息
5. **可视化要清晰**：图表应该一目了然，避免过度设计
6. **结论要有依据**：每个结论都要有数据支撑
7. **建议要可执行**：提出的建议要具体、可操作
