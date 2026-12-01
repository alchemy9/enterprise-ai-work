# Enterprise AI Work

**用一份模拟台账，走完从项目周报到整改验收的流程。**

这是企业项目协同工作台的本地演示复刻，使用模拟数据。它要展示一个关键区别：**报告获批，只发布报告；要把风险变成整改任务，必须另行确认。**

[查看演示路线](https://github.com/alchemy9/enterprise-ai-work/blob/main/docs/Demo_Guide.md) · [本地启动](#本地启动)

![待审核的项目进度报告：中间是报告版本和模拟台账统计，右侧可核对数据来源](assets/readme/report-review.png)

*本地实机：规则生成的初稿等待人工审核，数据均为模拟。更多画面见[演示截图](https://github.com/alchemy9/enterprise-ai-work/tree/main/docs/evidence/current)。*

## 从周报看到整改结果

1. **汇总。** 用项目经理演示账号登录，从模拟台账新建进度汇总。系统固定这期台账，再按规则计算完成率和逾期项；报告可以回查对应的台账证据。
2. **审核。** 检查并修订草稿，由指定审核人核对当前版本并发布。发布报告不会自动派发整改。
3. **派发。** 从已发布报告挑一条风险，填写负责人、截止日与验收标准。核对清单并另行确认后，系统才创建整改任务。
4. **验收。** 切换为负责人，提交处理说明与证据；回到验收角色，可通过或退回补证。负责人不能自行验收。

只想看关键设计，可以直接对比「核对通过并发布」和「确认整改事项」这两个动作。

## 本地启动

需要 Python 3.11+。下载或克隆仓库后，在仓库根目录执行：

```sh
./start.sh --port 8765
```

打开终端显示的地址（以上命令使用 `127.0.0.1:8765`）。如果端口被占用，可以换一个 `--port` 值。首次启动会安装依赖、创建模拟台账和演示账号，登录方式见[演示路线](https://github.com/alchemy9/enterprise-ai-work/blob/main/docs/Demo_Guide.md)。服务只监听本机，记录保存在本地 SQLite，重启不会清空。

## 演示范围

- **还可以体验**：台账 CSV 导入、带引用的知识问答、可视化流程、模板版本与样本评审。
- **不需要模型密钥**：进度分析使用规则；知识问答用本地关键词检索并摘录原文。没有连接真实企业系统，也不把模拟数据当作业务成效或模型质量证据。
- **了解实现和验证边界**：[需求覆盖记录](https://github.com/alchemy9/enterprise-ai-work/blob/main/docs/requirements/Coverage.md) · [历史验证报告](https://github.com/alchemy9/enterprise-ai-work/blob/main/docs/Validation_Report.md)。历史验证不覆盖后来新增的全部功能。
