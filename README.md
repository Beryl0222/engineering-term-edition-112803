# 工程规程术语审订

业务资料由各方以本地交换文件提交。资料中的组织、人名和事件为合成内容。Python 3.11.2 可直接读取，使用标准库。

## 文本交换

`materials/desk.jsonl` 使用 UTF-8，每行是一条记录。`id` 是本套资料中的唯一编号，`kind` 与 `body` 保留提供者的类别与正文，`refs` 是提供者给出的关联编号，未必已经确认含义或归属。`attrs` 是随正文交来的元数据。输入顺序不代表生效或发生顺序。

规范的 edition 和 scope 来自原资料编号及标题层级。图注的 figure 给出定位，部位和引用版次保留在原文。稿件 section 是拟印刷的章节标题，译者的既有批准状态见 approval。手册存档记录已发布的内容。百分比、百分点和 kWh 在资料里分别按各自原文口径使用。

## 读档

```sh
python3 records.py materials/desk.jsonl
python3 records.py materials/desk.jsonl --record G01
python3 -m unittest discover -s tests -v
```

读档输出资料分布或指定记录的原内容。检查涵盖资料引用、编码保真及交换文件内的编号冲突。
