# Hector

I build AI applications and test how they behave when a user changes a request, a measurement drifts, or a search model meets unfamiliar questions.

我做 AI 应用，也关心它们在条件变化时会怎样：用户临时改了主意，传感器读数发生偏移，或检索模型遇到一批新问题。

### [LivingMind](https://github.com/Hector-sau/Livingmind) · A home agent / 家庭空间 Agent

A resident comes home and asks for a brighter living room. The agent revises its plan and waits for confirmation. In the simulator, only the living-room lamp changes, and its reported brightness can be checked against the request.

住户回家后说：“客厅亮一点，卧室先别动。”Agent 把三项建议收成一项，等住户确认后才执行。演示里只有客厅灯的模拟读数变成 65%，可以逐台核对。

[Watch the demo / 观看演示](https://github.com/Hector-sau/Livingmind/blob/main/docs/media/family-evening.mp4) · [Validation / 查看验证记录](https://github.com/Hector-sau/Livingmind/blob/main/docs/family-validation.md)

### [Kaiwu Lab · 开物研究所](https://github.com/Hector-sau/kaiwu-lab-showcase) · Engineering research / 工程研发

What happens when two fabric edges appear to move together? Kaiwu records how a camera shift fooled the first design, why the engineer added a fixed reference, and which experiment should come next.

相机一偏，两侧布边读数一起移动，布宽校验却依然通过。开物把这个反例和修订方案记在同一份案卷里。在三组合成数值工况中，加入固定机架基准后，最大绝对误差从 9 mm 降到 0.4 mm。现场精度仍待实测。

[Work through the example / 手算这个反例](https://github.com/Hector-sau/kaiwu-lab-showcase#readme)

### [DevSearch](https://github.com/Hector-sau/devsearch) · Technical document search / 技术文档检索

DevSearch retrieves passages with BM25 and compares them with results reranked by MiniLM. An early reranker improved validation scores but fell behind BM25 on 59 new synthetic questions. The evaluation records why that candidate stayed experimental.

DevSearch 帮开发者查找英文技术文档里的段落和代码示例。我用 BM25 做基线，再比较 MiniLM 重排后的结果。一个早期候选在验证集上领先，换成 59 道新的合成问题后却落后于基线。评测报告保留了继续把它作为实验选项的依据。

[Try the CPU example / 运行 CPU 示例](https://github.com/Hector-sau/devsearch/blob/main/docs/REPRODUCIBILITY.md) · [Read the evaluation / 阅读留出评测](https://github.com/Hector-sau/devsearch/blob/main/reports/r5-independent-holdout-2026-10-10.md)
