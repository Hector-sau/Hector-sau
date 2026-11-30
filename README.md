# 智能体应用与信息检索

<table>
<tr>
<td width="70%">
<h3><a href="https://github.com/Hector-sau/Livingmind">LivingMind · 家庭设备助手</a></h3>
<p>住户说“客厅亮一点，卧室先别动”。我做的助手会修改原方案，等住户确认后才执行，并逐台核对模拟设备的回执。</p>
<p><b>模拟结果</b>　三项建议收成一项，只有客厅灯调到 65%。<br>
<a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/media/family-evening.mp4">看住户修改计划</a> · <a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/family-validation.md">查看验证记录</a></p>
</td>
<td width="30%" align="center"><a href="https://github.com/Hector-sau/Livingmind/blob/main/docs/media/family-evening.mp4"><img src="https://raw.githubusercontent.com/Hector-sau/Livingmind/main/docs/media/arrival.jpg" alt="家庭设备模拟器中的到家建议和确认按钮" width="290"></a></td>
</tr>
<tr>
<td>
<h3><a href="https://github.com/Hector-sau/kaiwu-lab-showcase">开物研究所 · 工程研发工作台</a></h3>
<p>工程师改了设计，怎么知道改动有效？我做了一个本地工作台，把失效条件、方案版本和验证结果记在同一份案卷里，让两版设计重跑同一组输入。</p>
<p><b>布边检测案例</b>　增加机架固定基准后，三组合成工况的最大误差从 9 毫米降到 0.4 毫米，现场精度待测。<br>
<a href="https://github.com/Hector-sau/kaiwu-lab-showcase#readme">看改版过程</a> · <a href="https://github.com/Hector-sau/kaiwu-lab-showcase/blob/main/replay-inputs.csv">核对回放数据</a></p>
</td>
<td align="center"><a href="https://github.com/Hector-sau/kaiwu-lab-showcase#readme"><img src="https://raw.githubusercontent.com/Hector-sau/kaiwu-lab-showcase/main/assets/workbench.png" alt="开物工程研发工作台和三种建案入口" width="290"></a></td>
</tr>
<tr>
<td>
<h3><a href="https://github.com/Hector-sau/devsearch">DevSearch · 技术文档搜索引擎</a></h3>
<p>开发者想找一段能用的代码，搜到的教程却未必切题。我用 BM25 找候选段落，训练 MiniLM 重排结果，让每条结果都能回到原文。</p>
<p><b>检索评测</b>　在 47 道合成开发题上，首个有用结果的排名指标（useful-MRR@10）从 0.770 提升到 0.861，重排取三次训练的均值。<br>
<a href="https://github.com/Hector-sau/devsearch/blob/main/docs/REPRODUCIBILITY.md">运行检索示例</a> · <a href="https://github.com/Hector-sau/devsearch/blob/main/reports/final966-replication-2026-10-13.md">查看评测口径</a></p>
</td>
<td align="center"><a href="https://github.com/Hector-sau/devsearch/blob/main/reports/final966-replication-2026-10-13.md"><img src="assets/devsearch-evaluation.png" alt="47 道合成开发题上 BM25 与融合重排的前十位有用结果排名对照" width="290"></a></td>
</tr>
</table>
