# 智能体应用与信息检索

<table>
<tr>
<td width="70%">
<h3><a href="https://github.com/Hector-sau/Livingmind">LivingMind · 家庭设备助手</a></h3>
<ul>
<li><b>场景</b>　住户回家时，系统建议调灯、开空调、拉窗帘。她临时想看书，只想调亮客厅灯。</li>
<li><b>任务</b>　让住户能用一句话修改方案，只执行她确认的动作，并告诉她哪些设备执行成功。</li>
<li><b>行动</b>　我实现了方案修改、确认执行和设备回读。每次修改都生成新版方案，确认后逐台比对目标值和设备读数。</li>
<li><b>效果</b>　在家庭模拟中，三项建议缩成一项。确认前设备读数不变，确认后只有客厅灯调到 65%。</li>
</ul>
<p><a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/media/family-evening.mp4">看住户修改计划</a> · <a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/family-validation.md">查看验证记录</a></p>
</td>
<td width="30%" align="center"><a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/media/family-evening.mp4"><img src="https://raw.githubusercontent.com/Hector-sau/Livingmind/main/docs/media/arrival.jpg" alt="家庭设备模拟器中的到家建议和确认按钮" width="290"></a></td>
</tr>
<tr>
<td>
<h3><a href="https://github.com/Hector-sau/kaiwu-lab-showcase">开物研究所 · 工程研发工作台</a></h3>
<ul>
<li><b>场景</b>　纺织换卷时，相机支架一偏，两侧布边的读数就一起偏移。布宽看似正常，布边位置却报错了。</li>
<li><b>任务</b>　做一个本地研发工作台，让工程师能复现旧设计的失效条件，再用相同输入检验改版是否有效。</li>
<li><b>行动</b>　我把反例、设计版本和试验结果关联到同一份案卷。在布边案例中，我加入机架固定标记来校正相机偏移，再回放两版设计。</li>
<li><b>效果</b>　三组数值工况的合成回放中，最大绝对误差从 9 毫米降至 0.4 毫米。固定标记被遮挡时，新版暂停更新。现场精度待测。</li>
</ul>
<p><a href="https://github.com/Hector-sau/kaiwu-lab-showcase#readme">看改版过程</a> · <a href="https://github.com/Hector-sau/kaiwu-lab-showcase/blob/main/replay-inputs.csv">核对回放数据</a></p>
</td>
<td align="center"><a href="https://github.com/Hector-sau/kaiwu-lab-showcase#readme"><img src="https://raw.githubusercontent.com/Hector-sau/kaiwu-lab-showcase/main/assets/workbench.png" alt="开物工程研发工作台和三种建案入口" width="290"></a></td>
</tr>
<tr>
<td>
<h3><a href="https://github.com/Hector-sau/devsearch">DevSearch · 技术文档搜索引擎</a></h3>
<ul>
<li><b>场景</b>　开发者查“怎样恢复模型训练”时，想直接找到加载检查点的代码。搜到整篇英文教程后，还得自己翻到对应段落。</li>
<li><b>任务</b>　把能回答问题的段落排到前面，保留原文出处，并验证重排是否优于单用关键词检索。</li>
<li><b>行动</b>　我用 BM25 召回前 50 个候选段落，训练 MiniLM 重新打分，再融合两种排名，用同一组问题对照评测。</li>
<li><b>效果</b>　在 47 道合成开发题上，首个有用结果的排名指标（useful-MRR@10）由基线的 0.770 提升至 0.861（重排三次训练的均值）。</li>
</ul>
<p><a href="https://github.com/Hector-sau/devsearch/blob/main/docs/REPRODUCIBILITY.md">运行检索示例</a> · <a href="https://github.com/Hector-sau/devsearch/blob/main/reports/final966-replication-2026-10-13.md">查看评测口径</a></p>
</td>
<td align="center"><a href="https://github.com/Hector-sau/devsearch/blob/main/reports/final966-replication-2026-10-13.md"><img src="assets/devsearch-evaluation.png" alt="47 道合成开发题上 BM25 与融合重排的前十位有用结果排名对照" width="290"></a></td>
</tr>
</table>
