---
name: "python-basics"
description: "辅助 Python 编程学习，解释代码逻辑，帮助数据分析与原型验证。当用户需要写 Python 代码、理解代码、调试程序或进行数据处理时调用。Invoke when user asks for Python code, code explanation, debugging, or data processing."
---

# Python 基础助手

## 功能说明

本技能帮助 AI 产品经理掌握 Python 编程基础，用于：
- 数据分析和处理
- API 接口测试
- 快速原型验证
- 自动化脚本编写
- 与开发团队的技术沟通

## 学习目标

作为 AI 产品经理，你不需要成为专业开发者，但需要掌握：
1. 基础语法：变量、数据类型、控制流
2. 数据结构：列表、字典、集合
3. 函数和模块：代码复用
4. 文件操作：读写数据
5. 常用库：requests、pandas、json
6. API 调用：与 AI 服务交互

## 基础语法速查

### 变量与数据类型
```python
# 数字
age = 25              # 整数
price = 19.99         # 浮点数

# 字符串
name = "产品经理"      # 字符串
 description = '''多行
文本'''               # 多行字符串

# 布尔值
is_active = True      # True 或 False

# 空值
result = None         # 表示空值
```

### 数据结构
```python
# 列表（List）- 有序可重复
products = ["手机", "电脑", "平板"]
products.append("手表")           # 添加元素
products[0]                      # 获取第一个元素
len(products)                    # 获取长度

# 字典（Dict）- 键值对
user = {
    "name": "张三",
    "age": 28,
    "role": "产品经理"
}
user["name"]                     # 获取值
user["city"] = "北京"             # 添加键值对

# 集合（Set）- 无序不重复
tags = {"AI", "产品", "技术"}
tags.add("设计")                  # 添加元素
```

### 控制流
```python
# 条件判断
score = 85
if score >= 90:
    grade = "优秀"
elif score >= 80:
    grade = "良好"
else:
    grade = "一般"

# 循环
# for 循环
for product in products:
    print(product)

# while 循环
count = 0
while count < 5:
    print(count)
    count += 1
```

### 函数定义
```python
# 定义函数
def calculate_growth(current, previous):
    """
    计算增长率
    参数:
        current: 当前值
        previous: 上期值
    返回:
        增长率（百分比）
    """
    if previous == 0:
        return 0
    growth = (current - previous) / previous * 100
    return round(growth, 2)

# 调用函数
growth_rate = calculate_growth(120, 100)
print(f"增长率: {growth_rate}%")
```

## 实用代码示例

### 示例一：API 调用（调用 AI 接口）
```python
import requests
import json

def call_ai_api(prompt, api_key):
    """
    调用 AI 接口获取回复
    
    参数:
        prompt: 输入的提示词
        api_key: API 密钥
    返回:
        AI 的回复内容
    """
    url = "https://api.example.com/v1/chat"
    
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {api_key}"
    }
    
    data = {
        "model": "gpt-3.5-turbo",
        "messages": [
            {"role": "user", "content": prompt}
        ]
    }
    
    try:
        response = requests.post(url, headers=headers, json=data)
        response.raise_for_status()
        result = response.json()
        return result["choices"][0]["message"]["content"]
    except requests.exceptions.RequestException as e:
        return f"请求出错: {e}"

# 使用示例
api_key = "your-api-key-here"
prompt = "请用一句话解释什么是产品经理"
reply = call_ai_api(prompt, api_key)
print(reply)
```

### 示例二：数据分析（用户行为统计）
```python
import json
from collections import Counter

def analyze_user_behavior(data_file):
    """
    分析用户行为数据
    
    参数:
        data_file: JSON 数据文件路径
    返回:
        行为统计报告
    """
    # 读取数据
    with open(data_file, 'r', encoding='utf-8') as f:
        data = json.load(f)
    
    # 统计功能使用次数
    features = [item['feature'] for item in data]
    feature_count = Counter(features)
    
    # 统计活跃用户
    active_users = set(item['user_id'] for item in data)
    
    # 计算平均使用时长
    durations = [item['duration'] for item in data]
    avg_duration = sum(durations) / len(durations)
    
    # 生成报告
    report = {
        "总记录数": len(data),
        "活跃用户数": len(active_users),
        "平均使用时长": f"{avg_duration:.2f}秒",
        "功能使用排行": dict(feature_count.most_common(5))
    }
    
    return report

# 使用示例
# report = analyze_user_behavior("user_data.json")
# print(json.dumps(report, ensure_ascii=False, indent=2))
```

### 示例三：文件处理（批量处理数据）
```python
import csv

def process_csv(input_file, output_file):
    """
    处理 CSV 文件，筛选有效数据
    
    参数:
        input_file: 输入 CSV 文件
        output_file: 输出 CSV 文件
    """
    valid_records = []
    
    with open(input_file, 'r', encoding='utf-8') as f:
        reader = csv.DictReader(f)
        for row in reader:
            # 筛选条件：状态为活跃且评分大于 3
            if row['status'] == 'active' and float(row['rating']) > 3:
                valid_records.append(row)
    
    # 写入新文件
    if valid_records:
        with open(output_file, 'w', encoding='utf-8', newline='') as f:
            writer = csv.DictWriter(f, fieldnames=valid_records[0].keys())
            writer.writeheader()
            writer.writerows(valid_records)
    
    print(f"处理完成，有效记录: {len(valid_records)} 条")

# 使用示例
# process_csv("input.csv", "output.csv")
```

### 示例四：自动化脚本（定时任务）
```python
import time
from datetime import datetime

def monitor_api_status(url, interval=60):
    """
    监控 API 接口状态
    
    参数:
        url: 监控的接口地址
        interval: 检查间隔（秒）
    """
    while True:
        try:
            response = requests.get(url, timeout=5)
            status = "正常" if response.status_code == 200 else "异常"
        except:
            status = "无法连接"
        
        current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        print(f"[{current_time}] 状态: {status}")
        
        time.sleep(interval)

# 使用示例（取消注释运行）
# monitor_api_status("https://api.example.com/health")
```

## 常用库速查

### requests - HTTP 请求
```python
import requests

# GET 请求
response = requests.get("https://api.example.com/data")
data = response.json()

# POST 请求
response = requests.post(
    "https://api.example.com/submit",
    json={"key": "value"}
)
```

### json - JSON 数据处理
```python
import json

# 字典转 JSON 字符串
json_str = json.dumps({"name": "张三"}, ensure_ascii=False)

# JSON 字符串转字典
data = json.loads('{"name": "张三"}')

# 读取 JSON 文件
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)
```

### datetime - 日期时间
```python
from datetime import datetime, timedelta

# 当前时间
now = datetime.now()

# 格式化时间
formatted = now.strftime("%Y-%m-%d %H:%M:%S")

# 时间计算
future = now + timedelta(days=7)
```

## 学习路径建议

### 第 1 周：基础语法
- 变量、数据类型、运算符
- 条件判断、循环
- 列表、字典的基本操作

### 第 2 周：函数与模块
- 函数定义和调用
- 参数和返回值
- 导入和使用模块

### 第 3 周：文件与数据处理
- 读写文件
- 处理 CSV、JSON
- 简单的数据分析

### 第 4 周：API 与网络请求
- 使用 requests 库
- 调用 REST API
- 处理 API 响应

## 调试技巧

1. **打印调试**：使用 `print()` 输出变量值
2. **异常捕获**：使用 `try-except` 处理错误
3. **日志记录**：使用 `logging` 模块记录程序运行状态
4. **断点调试**：在 Trae 中设置断点进行调试

## 注意事项

1. 代码要添加注释，方便自己和他人理解
2. 函数要有文档字符串（docstring）说明功能
3. 变量命名要有意义，使用英文单词
4. 处理文件时注意编码问题（推荐 UTF-8）
5. API 密钥等敏感信息不要硬编码在代码中
