# Java 后端 + AI 应用 春招冲刺计划

> 启动日期：2026-12-21 ｜ 身份：2027 届大四本科生 ｜ 每天投入：4-5 小时
> 目标：春招拿到 Java 后端 / AI 应用开发岗位 offer

## 关键时间节点

| 时间 | 事项 |
|---|---|
| 2026-12-21 ~ 2027-01-17（W1-4） | 基础补强 + Spring Boot 速通 + 第一个上线项目 + 大模型部署入门 |
| 2027-01-18 ~ 2027-02-07（W5-7） | 主力项目（AI 增强后端）+ 部署上线 + 技术博客（春节 2/6，期间保持轻量学习） |
| 2027-01-中下旬 | 简历初版完成，开始投递补录/提前批 |
| 2027-02-08 ~ 02-21（W8） | 简历定稿、八股冲刺、模拟面试、批量投递 |
| 2027-02-22 起（W9+） | 春招高峰：边投、边面、边补，每周复盘 |

## 双轨策略

- **主线**：Java 后端（Spring Boot + MySQL + Redis + MQ + Docker + Spring Cloud 基础）
- **加成线**：AI 应用工程化（vibe coding 工作流 + 本地大模型部署 + RAG + Agent/MCP + Spring AI / LangChain4j）
- **核心项目**：把 AI 能力做进主力后端项目里（如"企业知识库智能工单/客服系统"），一个项目同时覆盖两条线，可复用为毕业设计

## 每日 4-5 小时模板

| 时段 | 时长 | 内容 |
|---|---|---|
| 主线 | 1.5-2h | Java / MySQL / Spring / Redis 等后端内容 |
| 加成线 | 1-1.5h | 大模型部署、RAG、Agent、Spring AI 实操 |
| 算法 | 0.5-1h | LeetCode 1-2 题 |
| 收尾 | 0.5h | 学习笔记 + git commit + 记录疑问 |

原则：全程用 AI 编程工具辅助（vibe coding），但写下的每行关键代码必须自己理解、能讲清楚。

## 阶段任务

### Phase 1（W1-2，12/21-1/3）基础补强 + 速通
- Java 高频基础：集合源码（HashMap/ArrayList）、并发入门、JVM 内存与 GC 基础
- MySQL 强化：索引/B+树、事务隔离级别、MVCC、explain
- Spring Boot 快速上手：REST API、MyBatis-Plus、参数校验、统一异常、JWT 登录
- AI 入门：LLM 基本概念、API 调用、Ollama 本地部署 Qwen、配置 AI 编程工具
- 算法：LeetCode 累计 30 题
- 验收：能用 Spring Boot + MySQL 写出带登录的增删改查接口

### Phase 2（W3-4，1/4-1/17）项目 1 + 部署
- Redis 基础（数据类型、缓存、Spring Cache）、Docker 基础、Linux 常用命令
- 项目 1：博客/笔记/后台管理类 CRUD 项目，Docker 部署到云服务器公网可访问
- AI：Prompt 工程、结构化输出、Function Calling；用 Spring AI / LangChain4j 调通本地模型
- 简历初版（1 月中下旬）
- 算法：累计 60 题

### Phase 3（W5-7，1/18-2/7）主力项目（AI 增强）
- Spring Cloud Alibaba（Nacos / Gateway / OpenFeign）按需学，先模块化再拆微服务
- RabbitMQ 基础、JUC 进阶、JVM 调优常识
- AI：RAG 全流程（切分、embedding、向量库 pgvector/Redis Stack/Milvus、检索、重排、引用溯源、评测）、Agent/MCP 概念与实现、vLLM 部署与压测、SSE 流式输出、限流降级与成本控制
- 项目 2（主力）：Spring Boot + MySQL + Redis + RabbitMQ + Spring AI/LangChain4j + 向量库 + Ollama/vLLM(Qwen) + Docker Compose + Nginx
- 交付：公网可访问、GitHub README（架构图、亮点、压测数据）、2-3 篇技术博客
- 算法：累计 150 题（Hot 100 为主）

### Phase 4（W8，2/8-2/21）面试冲刺 + 投递
- 八股专题复盘：Java、MySQL、Redis、Spring、网络、操作系统、MQ、分布式、AI/RAG 项目追问
- 简历定稿 + 模拟面试
- 集中投递：牛客、Boss 直聘、公司官网校招、内推

### Phase 5（W9 起）春招面试期
- 每场面试当天复盘，补进自己的 Q&A 知识库
- 持续刷题保持手感，针对弱项补漏
- 谈薪与 offer 选择

## AI 加成线 8 周大纲

1. LLM 基础概念 + API 调用 + Ollama 本地部署 + vibe coding 工具上手
2. Prompt 工程 + 结构化输出 + Function Calling + Spring AI / LangChain4j
3. RAG 基础：文档切分、embedding、向量库、极简 RAG demo
4. RAG 进阶：混合检索、重排、引用、评测、幻觉控制，接入主项目
5. Agent 与 MCP：工具调用、Agent 循环、工作流编排
6. vLLM 部署 Qwen + 量化概念 + OpenAI 兼容接口 + 并发压测
7. 工程化：SSE 流式、限流降级、语义缓存、成本控制、监控日志
8. 打磨简历亮点 + 技术博客 + AI 方向面试题

## vibe coding 原则

- 工具选 1-2 个主力（Claude Code / Cursor / Copilot / Codex），不要天天换
- 工作流：写清需求 → AI 拆任务 → 小步生成 → 自己 review + 跑测试 → 不懂就让 AI 讲透 → 能独立复述
- 红线：核心代码必须自己懂，面试官一定会追问；AI 生成的代码要改过、测过
- 加分项：把"如何用 AI 高效交付 + 如何保证质量"讲成自己的方法论（写进 README 或博客）

## 资源

### 文档 / 网站
- 后端八股：JavaGuide（javaguide.cn，GitHub: Snailclimb/JavaGuide）、CS-Notes（CyC2018/CS-Notes）、advanced-java（doocs/advanced-java）
- 图解系列：小林 coding（xiaolincoding.com：MySQL / Redis / 网络 / 操作系统）
- 算法：代码随想录（programmercarl.com，GitHub: youngyangyang04/leetcode-master）、Hello 算法（krahets/hello-algo，动画图解）、labuladong 算法小抄（labuladong/fucking-algorithm）、LeetCode 热题 100
- AI：Ollama 文档（ollama.com）、Spring AI 文档、LangChain4j 文档、vLLM 文档

### GitHub 教学仓库
- 入门/八股：Snailclimb/JavaGuide、CyC2018/CS-Notes、doocs/advanced-java
- 算法：krahets/hello-algo、youngyangyang04/leetcode-master、labuladong/fucking-algorithm、doocs/leetcode
- 实战项目（学习用）：macrozheng/mall（+ mall-learning 教程）、newbee-ltd/newbee-mall、linlinjava/litemall、YunaiV/ruoyi-vue-pro（芋道，代码质量高）、spring-projects/spring-petclinic（官方示例）
- 大模型：datawhalechina/self-llm（国内开源大模型部署指南，Qwen/vLLM/LoRA）、datawhalechina/llm-universe（动手学大模型应用开发）、datawhalechina/happy-llm、NirDiamant/RAG_Techniques（RAG 技巧合集）、mlabonne/llm-course、microsoft/generative-ai-for-beginners、rasbt/LLMs-from-scratch
- Java + AI 落地：spring-projects/spring-ai、langchain4j/langchain4j-examples、ollama/ollama、vllm-project/vllm
- MCP / vibe coding：modelcontextprotocol/servers、hesreallyhim/awesome-claude-code、anthropics/claude-code
- Awesome 合集：akullpp/awesome-java

### 视频课（B 站，选一套跟完，别换来换去）
- Java 基础：黑马程序员《Java 从入门到起飞》或 尚硅谷《JavaSE》
- MySQL：尚硅谷《MySQL 基础 + 进阶》
- Spring Boot：黑马《SpringBoot3 + Vue3》（注意用 Spring Boot 3.x，别跟 2.x 老教程）
- 实战课：黑马《苍穹外卖》/《黑马点评》/ 尚硅谷《谷粒商城》——适合练手，但简历主力项目要自己做出差异化
- 计算机基础：湖科大教书匠《计算机网络》、王道《操作系统》
- 大模型：李宏毅《生成式 AI 导论》、吴恩达 DeepLearning.AI 短课、Datawhale 相关课程

### 使用提醒
- 大仓库只下载最新一次提交：`git clone --depth 1 <地址>`；clone 慢可改用本机已配置的 SSH
- 项目仓库是用来"读 + 改 + 借鉴"的，不要照抄当简历项目


## 每日执行记录

（每天在此追加：日期 | 完成内容 | 卡点 | 明日计划）

- **2026-12-21（Day 1）**
  - 完成：制定 8 周冲刺计划；配置 Git + SSH（github.com:443 被重置，改走 ssh.github.com:443），仓库 `java-backend-learning` 建好并推送；补充资源清单；开始面向对象重学（类与对象、`new` 过程、构造方法、this、封装/private 意义、成员变量 vs 局部变量），笔记写入 `notes/2026-12-21.md`
  - 卡点：OOP 基础遗忘较多（多态、成员变量/局部变量、构造方法特点不清）；`this` 掌握 OK
  - 明日计划：12-22 上午看继承与重写，下午学多态并写代码验证，晚上完成 Student 校验练习 + 笔记推送；刷 2 道 LeetCode
- **2026-12-22（Day 2）**
  - 完成：继承、方法重写、多态；多态 8 题小测（3 对 / 2 半对 / 3 不会：重载 vs 重写、变量看左边、向下转型 + instanceof、初始化顺序待补）；LeetCode 1 两数之和只会暴力 O(n²)，复盘写入 `algo/0001-two-sum.md`；建好独立 `algo/` 复盘文件夹；装好 Ollama 并配置 `qwen3:8b`；新增 LeetCode 704 二分查找笔记（整理为 `algo/0002-binary-search.md` 并入索引，待补全）
  - 卡点：重写规则记错（参数列表必须完全相同）；多态里成员变量看左边混淆
  - 明日计划：12-23 上午 OOP 尾巴（抽象类/接口、equals/hashCode、String/包装类），下午 ArrayList / HashMap 源码 + 重写两数之和 O(n)
- **2026-12-23（Day 3）**
  - 完成：抽象类与接口（小测 8 题，补漏 5 点）；Object 与 equals/hashCode（**hashCode 运行逻辑仍不清楚，需复习**）；String 与包装类；ArrayList / HashMap 源码；笔记写入 `notes/2026-12-23.md`（含复习提纲）；晚上再做 2 道算法题并补笔记
  - 卡点：hashCode 的运行逻辑（hash 扰动 → 桶下标 → 冲突 → 与 equals 配合）
  - 明日计划：12-24 并发入门 + JVM 基础；LeetCode 217 / 242
- **2026-12-24（Day 4）**
  - 完成：并发入门（三种线程创建方式、Callable+FutureTask 与异常处理、多线程案例为什么加循环、synchronized 概念、线程池 7 参数与创建示例）；JVM 基础（运行时数据区、OOM 与 StackOverflowError、堆为什么要分代、对象晋升、GC 入门）；笔记写入 `notes/2026-12-24.md`（含代码示例 + 复习提纲）；算法 27 移除元素、977 有序数组的平方已复盘
  - 卡点：hashCode 运行逻辑仍需复习；ArrayList 源码尚未细读
  - 12-25 休息一天
- **2026-12-25（Day 5，休息）**
  - 有事休息，不安排学习任务
- **2026-12-26（Day 6）**
  - 完成：并发（Lock/ReentrantLock 售票、阻塞队列 ArrayBlockingQueue 版生产者消费者、Executors 与自定义 ThreadPoolExecutor、execute vs submit、线程命名）；JVM（类加载 7 阶段、四种引用、对象死亡判断 引用计数/可达性分析、运行时数据区、栈帧、StackOverflowError/OOM、堆）；并发专题总结（线程结束方式、共享资源方式、生产者消费者要点、foodflag 标记）
  - 笔记写入 `notes/2026-12-26.md`（含复习提纲）
  - 待补：ArrayList 源码细读、LeetCode 217 / 242（如未做）
- **2026-12-27（Day 7）**
  - 完成：安装 MySQL 8.0.46（PATH 配置、DBeaver/图形工具）；SQL 基础（建库建表脚本、SELECT/WHERE/ORDER BY/LIMIT、聚合函数、GROUP BY/HAVING、INNER JOIN/LEFT JOIN/子查询、COUNT 区别、重复插入与 TRUNCATE）；索引（B+ 树、聚簇/二级索引、回表、覆盖索引、联合索引最左前缀、索引失效、EXPLAIN 列）；事务（ACID、脏读/不可重复读/幻读、隔离级别、MVCC 版本链 + ReadView、快照读/当前读）；补充：InnoDB、B+ 树重复值查找、B 树偶分裂
  - 笔记写入 `notes/2026-12-27.md`（含五部分复习提纲）
  - 待整理：算法部分（217 / 242 等）明天整理
- **2026-12-28（Day 8）—— 部分完成（MySQL 部分顺延到 12-29）**
  - 已做：改写 my.ini 慢查询阈值 10s→2s 并重启服务；学习查看慢查询日志；LeetCode 209 长度最小的子数组、59 螺旋矩阵 II 复盘写入 `algo/`（0209、0059）并更新索引
  - 未做（顺延）：`EXPLAIN` 实战实验、事务双窗口实验、MySQL 综合复习、笔记
- **2026-12-29（Day 9）—— 补学 Day 8 的 MySQL 巩固内容**
  - 完成：索引补充（聚集索引/二级索引/回表、索引创建查看删除语法、SQL 提示 USE/IGNORE/FORCE INDEX、覆盖索引、最左前缀原则）；EXPLAIN 实战（big_user 1 万行：索引失效、联合索引 key_len、覆盖索引）；慢查询日志查看（文件 + mysql.slow_log）；事务双窗口实验（RR vs RC）
  - 笔记写入 `notes/2026-12-29.md`（含六部分复习提纲）；原始笔记存档 `notes/raw/2026-12-29.txt`；建立 `notes/raw/` 原始笔记暂存区
- **2026-12-30（Day 10）**
  - 完成：Spring Boot 4.0.11 + JDK 25 项目 `D:\Users\Code\demo` 搭建并跑通；HelloController / UserInfoController / UserInfo / UserInfoMapper / UserInfoService / UserInfoServiceImpl；MyBatis-Plus 3.5.19（boot4 starter，IService 新包名）CRUD 跑通；MySQL 建 sb_demo 库与 user_info 表
  - 教学调整：用户反馈无法独立写代码、只能照抄 → 改为项目驱动带练（改 → 补 → 写），不再直接给完整答案
- **2026-12-31（Day 11）—— 项目带练日**
  - 第一关：A 口述 GET /users 调用链；B 给 user_info 加 phone 字段并让接口返回（改表 → 实体加字段 → 重启测试）
  - 第二关：填空写新接口 `GET /users/name/{username}`；之后视情况做统一返回 + 全局异常 + 参数校验

