# 电商订单与库存台账清洗预警看板

## 项目简介
个人求职练习项目（使用模拟数据）。结合仓库台账与单据核对经验，模拟电商多平台订单与库存数据，完成数据清洗、异常检测和库存预警看板，解决多来源数据口径不一致、重复单、负库存、超卖风险等问题。

> 声明：本项目全部使用模拟生成数据，不包含任何企业真实数据。

## 技术栈
- Python
- Pandas
- SQLite / SQL
- Streamlit

## 主要功能
- 多平台订单/库存 CSV 合并与字段标准化
- 缺失值、重复订单、异常价格、负库存处理
- 按 SKU 统计库存，识别低库存、缺货、滞销风险
- 生成可筛选的预警看板并导出报表

## 运行方式
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
