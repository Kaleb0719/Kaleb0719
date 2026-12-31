# Hi, I'm Kaleb 👋

I’m a graduate student in Digital and Sustainable Finance in Taiwan with a background in business management. I use Python and AI-assisted development to study financial markets, check data quality, and decide which ideas merit further testing.

我關注金融市場與 AI 應用。以下四個研究案例記錄了我如何估算成本、檢查資料，並在證據不足時決定停止投入。

## Selected work · 研究作品

| 研究問題 | 我怎麼判斷 | Project |
| --- | --- | --- |
| 兩家交易平台的價差值得投入嗎？ | 比較 126 次資金費率結算機會。按一般用戶的交易成本估算，平均收益不足以支付成本，因此沒有採用這套策略。 | [Cost analysis](https://github.com/Kaleb0719/retail-funding-arbitrage-research) |
| 一個月看到的現象能持續嗎？ | 把觀察期從 30 天延長到 90 天及 180 天。長期樣本涵蓋 1,620 筆結算紀錄，原先的價格走勢沒有延續。 | [Event study](https://github.com/Kaleb0719/funding-timestamp-event-study) |
| 報表顯示零筆，資料真的不存在嗎？ | 比對原始紀錄與摘要，發現報表沒有同步更新。修正後再核對資料，確認研究結果可以解讀。 | [Reporting audit](https://github.com/Kaleb0719/quant-alpha-validation-framework/blob/main/reports/forward_validator_alignment_report.md) |
| 初期觀察到的市場訊號能通過新資料的檢驗嗎？ | 先固定判斷規則，再用未參與設計的資料驗證。結果未支持原先假設，我保留分析與限制，結束這項測試。 | [Research monitoring](https://github.com/Kaleb0719/funding-decision-observatory) |

## How I work

I start with a decision, define what evidence would change it, and check the data before interpreting the result. For a short example, see the [cost comparison across two exchanges](https://github.com/Kaleb0719/retail-funding-arbitrage-research). For a technical review, see the [validation framework](https://github.com/Kaleb0719/quant-alpha-validation-framework).

These repositories document research and simulated scenarios. They do not place orders or report live trading returns.
