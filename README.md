# java灵动源码-平行志愿填报系统

> 🎓 **计算机毕业设计 · java灵动源码-平行志愿填报系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/13.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>java灵动源码-平行志愿填报系统</h1>
<h2>项目概述</h2>
<p>本项目名为“java灵动源码-平行志愿填报系统”，旨在为高校招生录取环节提供高效、透明的平行志愿投档与数据分析支持。系统核心功能涵盖学生信息管理、志愿计划配置、多维度分布统计（成绩、地域、人数）、智能排队调整及结果查询等模块，适用于教育管理部门或学校招生办公室进行录取流程监控与决策辅助。技术架构采用 Spring Boot 后端框架结合 MyBatis 数据持久层，前端基于 Vue 分离式部署，通过 Druid 连接池优化数据库性能，并集成 EasyExcel 实现数据导入导出。系统无前台用户端，仅面向后台管理员开放，确保数据操作的安全性与专业性。</p>
<h2>技术架构</h2>
<h3>前后端架构</h3>
<p>系统采用前后端分离模式（vue-separate）。后端基于 Spring Boot 构建 RESTful API 接口，负责业务逻辑处理、数据校验及服务调度；前端使用 Vue.js 框架渲染管理界面，通过 Axios 调用后端接口获取数据。这种架构降低了耦合度，提升了系统的可维护性与扩展性。</p>
<h3>核心技术选型理由</h3>
<ol>
<li><strong>Spring Boot</strong>：提供自动配置与快速开发能力，简化了 Web 应用搭建过程。</li>
<li><strong>MyBatis</strong>：灵活 SQL 映射机制，便于复杂查询优化，适配志愿填报中多条件筛选场景。</li>
<li><strong>Druid</strong>：高性能数据库连接池，具备监控功能，保障高并发下的数据访问稳定性。</li>
<li><strong>EasyExcel</strong>：轻量级 Excel 处理库，用于批量导入学生信息及导出录取结果，避免内存溢出风险。</li>
<li><strong>PageHelper</strong>：分页插件，提升大数据量列表展示效率。</li>
</ol>
<h3>数据库设计要点</h3>
<p>虽未提供具体表结构，但根据路由推断，数据库需支撑以下实体关系：</p>
<ul>
<li>学生基本信息表（含成绩、生源地等）</li>
<li>志愿计划表（院校专业组、招生计划数）</li>
<li>投档队列状态表（实时排名、退出记录）</li>
<li>统计分析视图或中间表（按年级、地域、分数段聚合数据）</li>
</ul>
<h2>功能模块</h2>
<p>由于项目无前台导航菜单及个人中心，所有功能均集中在后台管理端。以下是各模块详细说明：</p>
<h3>后台管理端功能</h3>
<table>
<thead>
<tr>
<th>模块名称</th>
<th>路由路径</th>
<th>功能描述</th>
</tr>
</thead>
<tbody><tr>
<td>登录页</td>
<td><code>/backstage</code></td>
<td>管理员身份认证入口，验证账号密码后进入主控制台。</td>
</tr>
<tr>
<td>学生志愿计划</td>
<td><code>/backstage/studentPlan</code></td>
<td>查看和管理学生的志愿填报详情，包括志愿顺序、选择的专业等。</td>
</tr>
<tr>
<td>总体情况概览</td>
<td><code>/backstage/situation</code></td>
<td>展示当前投档工作的整体进度、关键指标汇总，如已投档人数、剩余名额等。</td>
</tr>
<tr>
<td>学生信息检索</td>
<td><code>/backstage/studentInfo</code></td>
<td>支持按姓名、ID、成绩等多维度搜索学生基础档案，查看个人详细信息。</td>
</tr>
<tr>
<td>成绩分布分析</td>
<td><code>/backstage/gradeDistribute</code></td>
<td>可视化呈现考生分数段分布直方图，辅助判断生源质量结构。</td>
</tr>
<tr>
<td>地域分布分析</td>
<td><code>/backstage/geoDistribute</code></td>
<td>地图或图表形式展示考生来源地分布，识别区域招生热点。</td>
</tr>
<tr>
<td>人数分布统计</td>
<td><code>/backstage/countDistribute</code></td>
<td>统计各批次、各专业组的报考人数与实际录取人数对比。</td>
</tr>
<tr>
<td>年级综合分析</td>
<td><code>/backstage/gradeAnalyze</code></td>
<td>对特定年级群体进行深度数据挖掘，生成综合分析报告。</td>
</tr>
<tr>
<td>录取结果查询</td>
<td><code>/backstage/result</code></td>
<td>显示最终确定的录取名单及其对应院校专业，支持状态跟踪。</td>
</tr>
<tr>
<td>队列动态调整</td>
<td><code>/backstage/adjustQueue</code></td>
<td>手动干预投档队列顺序，处理特殊案例或重新排序规则。</td>
</tr>
<tr>
<td>退档操作管理</td>
<td><code>/backstage/exitQueue</code></td>
<td>执行从投档队列中移除特定考生的操作，记录退档原因。</td>
</tr>
<tr>
<td>搜索结果展示</td>
<td><code>/backstage/searchResult</code></td>
<td>返回高级检索条件下的匹配结果列表，供进一步审核。</td>
</tr>
</tbody></table>
<h2>用户角色与权限</h2>
<p>本系统仅设单一角色：<strong>后台管理员</strong>。</p>
<h3>管理员权限范围</h3>
<ul>
<li><strong>访问权限</strong>：可登录系统并访问全部 <code>/backstage/*</code> 路由页面。</li>
<li><strong>数据操作权</strong>：<ul>
<li>查看学生个人信息、志愿计划、录取结果。</li>
<li>执行队列调整（<code>adjustQueue</code>）和退档操作（<code>exitQueue</code>），直接影响投档状态。</li>
<li>浏览各类统计分析图表（成绩、地域、人数、年级）。</li>
<li>使用搜索功能定位特定学生或结果集。</li>
</ul>
</li>
<li><strong>限制说明</strong>：无普通用户、教师或其他子角色权限划分；不支持自助注册；所有操作均需登录后进行。</li>
</ul>
<blockquote>
<p>注：根据现有信息无法确定是否存在细粒度按钮级权限控制，默认视为全功能管理员权限。</p>
</blockquote>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>专注平行志愿投档逻辑</strong>：区别于通用教务系统，本系统聚焦于“平行志愿”这一特定录取模式，提供专门的队列调整与退档机制，贴合实际业务痛点。</li>
<li><strong>多维数据分析看板</strong>：集成成绩、地域、人数、年级四大维度分布视图，帮助管理者从不同角度洞察生源结构与竞争态势，提升决策科学性。</li>
<li><strong>高效数据处理能力</strong>：借助 Druid 连接池与 PageHelper 分页机制，在处理大规模考生数据时保持响应速度；EasyExcel 支持大批量数据导入导出，降低人工录入错误率。</li>
<li><strong>简洁专业的后台体验</strong>：摒弃冗余前台交互，专为内部管理人员打造极简操作界面，突出核心业务流程——从信息查询到队列调控再到结果确认。</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软件环境：</p>
<table>
<thead>
<tr>
<th>组件</th>
<th>版本要求</th>
<th>用途说明</th>
</tr>
</thead>
<tbody><tr>
<td>JDK</td>
<td>8 或以上</td>
<td>Java 运行环境，支撑 Spring Boot 应用启动。</td>
</tr>
<tr>
<td>MySQL</td>
<td>5.7+ 或 8.0+</td>
<td>关系型数据库，存储学生、志愿、录取等核心数据。</td>
</tr>
<tr>
<td>Maven</td>
<td>3.6+</td>
<td>项目构建工具，用于依赖管理与打包编译。</td>
</tr>
<tr>
<td>Node.js</td>
<td>LTS 版本</td>
<td>前端 Vue 项目构建所需运行时环境（若前端独立部署）。</td>
</tr>
<tr>
<td>Nginx / Apache</td>
<td>最新稳定版</td>
<td>Web 服务器，用于托管静态资源及反向代理后端接口。</td>
</tr>
<tr>
<td>IDE</td>
<td>IntelliJ IDEA / Eclipse</td>
<td>开发与调试工具（非必需，用于本地开发）。</td>
</tr>
</tbody></table>
<blockquote>
<p>注意：本项目不包含微信开发者工具需求，亦无移动端适配要求。</p>
</blockquote>
<h2>五、技术特性</h2>
<ul>
<li>前后端分离架构，前端独立部署</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>后台管理端</h3>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="后台-登录页"></a></p>
<h4>后台-AdjustQueue</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-AdjustQueue"></a></p>
<h4>后台-CountDistribute</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台-CountDistribute"></a></p>
<h4>后台-ExitQueue</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="后台-ExitQueue"></a></p>
<h4>后台-GeoDistribute</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-GeoDistribute"></a></p>
<h4>后台-GradeAnalyze</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-GradeAnalyze"></a></p>
<h4>后台-GradeDistribute</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-GradeDistribute"></a></p>
<h4>后台-Result</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-Result"></a></p>
<h4>后台-SearchResult</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="后台-SearchResult"></a></p>
<h4>后台-Situation</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="后台-Situation"></a></p>
<h4>后台-StudentInfo</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="后台-StudentInfo"></a></p>
<h4>后台-StudentPlan</h4>
<p><a href="https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="后台-StudentPlan"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | java灵动源码-平行志愿填报系统 |
| 运行截图 | 本文 12 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/java%E7%81%B5%E5%8A%A8%E6%BA%90%E7%A0%81-%E5%B9%B3%E8%A1%8C%E5%BF%97%E6%84%BF%E5%A1%AB%E6%8A%A5%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
