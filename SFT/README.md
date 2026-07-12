# SFT（Supervised Fine-Tuning）

本目录用于存放 SFT（监督微调）相关的内容。

## 目录结构

```
SFT/
├── README.md    # 本说明文件
├── data/        # 训练/验证数据集（如 JSONL 格式的指令数据）
├── configs/     # 训练配置文件（超参数、模型路径等）
├── scripts/     # 训练、推理、数据处理等脚本
└── outputs/     # 训练产出（模型权重、日志等，建议加入 .gitignore）
```

## 使用说明

- 数据集建议使用 JSONL 格式，每行一条样本，例如：

```json
{"instruction": "问题或指令", "input": "可选的补充输入", "output": "期望的回答"}
```

- 大文件（模型权重、大规模数据集）不建议直接提交到 Git 仓库，可使用 Git LFS 或云存储。
