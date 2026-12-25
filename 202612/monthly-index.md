# 2026-12 Monthly Index

(2026-12-25) [An Ode to Header Files](2026-12-25-an-ode-to-header-files.md)
- 头文件的技术使命已终结，但其接口 / 实现分离的工程价值仍值得现代语言继承：作者设想由编译器自动生成只含公共 API 与 ABI 的模块化文件，让 API 契约可见、可 diff、可版本化。

(2026-12-25) [The internet didn't get worse, you just got old](2026-12-25-the-internet-didn%27t-get-worse%2C-you-just-got-old.md)
- 互联网没有变差，只是你老了；人们怀念的多是青少年时期初次上网的新鲜感、社群归属与圈内梗。旧网络也有厌女和排他文化，小众社群如今仍在，关键在于是否愿意投入。

(2026-12-25) [The Joy of Missing Out](2026-12-25-the-joy-of-missing-out.md)
- 别再追信息流：内容越多、信噪比越低。等几周再判断是否值得读，只保留少数会暴露配置与失败经验的来源，并把信任建立在自己能廉价验证的事情上。

(2026-12-24) [We are entering the software singularity](2026-12-24-we-are-entering-the-software-singularity.md)
- 软件正从手写代码转向提示 AI：摩擦骤降、产出加速，瓶颈变为定义问题与组织协调。作者称，当构建软件快于规划下一步，我们已进入“软件奇点”。

(2026-12-23) [语言与存在](2026-12-23-%E8%AF%AD%E8%A8%80%E4%B8%8E%E5%AD%98%E5%9C%A8.md)
- 语言的意义不止于词典定义，而源于身体经验与生活索引；母语鲜活、外语灰白取决于习得路径。词要真正属于你，须让它与生活再次相遇。

(2026-12-23) [NPU 编译器为什么偏爱 NHWC 布局](2026-12-23-npu-%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%BA%E4%BB%80%E4%B9%88%E5%81%8F%E7%88%B1-nhwc-%E5%B8%83%E5%B1%80.md)
- NPU 编译器偏爱 NHWC，是因为物理内存一维线性：通道连续可喂饱矩阵内积与 SRAM 突发带宽，并让空间分块、切片和原地拼接近零拷贝；布局需按图传播与最小割权衡，并非一律适用。

(2026-12-22) [为什么 AI 看得懂照片，却认不准一张户型图？](2026-12-22-%E4%B8%BA%E4%BB%80%E4%B9%88-ai-%E7%9C%8B%E5%BE%97%E6%87%82%E7%85%A7%E7%89%87%EF%BC%8C%E5%8D%B4%E8%AE%A4%E4%B8%8D%E5%87%86%E4%B8%80%E5%BC%A0%E6%88%B7%E5%9E%8B%E5%9B%BE%EF%BC%9F.md)
- AI 能看懂照片靠的是切块后的视觉 Token，但户型图缺少冗余，缩图与精确几何提取才是弱项；更关键的是这个窄市场商业上不划算。别被同一个上传框骗了。

(2026-12-21) [全球最大影子图书馆倒下了，互联网「大海贼时代」正在落幕](2026-12-21-%E5%85%A8%E7%90%83%E6%9C%80%E5%A4%A7%E5%BD%B1%E5%AD%90%E5%9B%BE%E4%B9%A6%E9%A6%86%E5%80%92%E4%B8%8B%E4%BA%86%EF%BC%8C%E4%BA%92%E8%81%94%E7%BD%91%E3%80%8C%E5%A4%A7%E6%B5%B7%E8%B4%BC%E6%97%B6%E4%BB%A3%E3%80%8D%E6%AD%A3%E5%9C%A8%E8%90%BD%E5%B9%95.md)
- 安娜档案馆因音乐版权诉讼与服务器失控宣告终结。它曾让读秀等珍贵馆藏流通，也喂饱了 AI 大模型。作者认为，靠历史契机形成的互联网「大海贼时代」正在落幕，但保存与开放知识不该永远由「海盗」继承。

(2026-12-21) [Top 10 Prompts to Try with GPT-6.3 Astra](2026-12-21-top-10-prompts-to-try-with-gpt-6.3-astra.md)
- 文章给出 10 个 GPT-6.3 Astra 提示词模板，强调指明输入、限定改动范围、规定验证方式；前 4 个做音视频只读分析，后 6 个在 Codex 沙箱中做代码任务。

(2026-12-18) [A Language For Nobody](2026-12-18-a-language-for-nobody.md)
- 编程语言正从「人写给人用」转向「agent 为 agent 构建」：Rust 成新宠又因编译慢被大量 slopfork，Blood 等新语言由 agent 生成，人类的社区与维护承诺成为最大变量。

(2026-12-18) [Space Data Centers Don't Work](2026-12-18-space-data-centers-don%27t-work.md)
- 轨道数据中心受制于真空辐射散热、发射质量与成本，模块化星座也难解；再叠加量子计算和量子 AI，等于把三层未解工程问题与未验证技术一起融资。

(2026-12-18) [3 million open-weight models, and what’s inside one](2026-12-18-3-million-open-weight-models%2C-and-what%E2%80%99s-inside-one.md)
- 开放权重模型已超 300 万，社区衍生远多于原版。文章拆解 GLM 5.3 权重文件与推理流程，并解释量化、微调和 MoE 如何催生庞大生态。

(2026-12-16) [Principles of Loop Engineering](2026-12-16-principles-of-loop-engineering.md)
- 九个原则：给循环清晰可测目标、限制在途 PR、避免循环依赖、闭合反馈、单一目的、代码库即 harness、支持减法、缩短反馈、指令隔离与停止开关。

(2026-12-11) [工程师要解决的一批新问题](2026-12-11-%E5%B7%A5%E7%A8%8B%E5%B8%88%E8%A6%81%E8%A7%A3%E5%86%B3%E7%9A%84%E4%B8%80%E6%89%B9%E6%96%B0%E9%97%AE%E9%A2%98.md)
- 文章指出，多 agent 系统暴露基础设施、身份授权、安全隔离、监控叫停四类新问题；软件工程师若能解决，将决定 AI 能否释放真正潜力。

(2026-12-11) [Visualizing code helps a lot](2026-12-11-visualizing-code-helps-a-lot.md)
- 作者厌倦 LLM 的代码文本堆砌，介绍 Atlas，用容器与关系可视化代码架构，并可下钻组件、围绕关系提问和审查提交；虽有深度限制，但比文本倾倒更易理解仓库。

(2026-12-11) [10th Person](2026-12-11-10th-person.md)
- 别把共识当正确。做团队里的“第十人”：质疑默认、推演失败、逼人说明理由，用纪律性怀疑避免群体思维和技术债。

(2026-12-11) [Zig, C, Rust and Go: Which One for Which Job](2026-12-11-zig%2C-c%2C-rust-and-go-which-one-for-which-job.md)
- 作者按项目语言、目标编译器、安全边界与维护周期选型：C 贴旧生态，Rust 防内存安全漏洞，Go 做服务与 CLI，Zig 做小工具和底层控制；四者可混合使用。

(2026-12-11) [Cryptography rumors are getting more specific](2026-12-11-cryptography-rumors-are-getting-more-specific.md)
- 传闻称新算法将 N 位 ECC 安全强度从 N/2 位降至 N/3 位，RSA 不变；256 位 ECC 或仅约 85 位安全，但仍非轻易可破，P-384 可回到约 128 位。

(2026-12-10) [过去几个月，我在学习与开发中使用 AI Agent 的一点体会](2026-12-10-%E8%BF%87%E5%8E%BB%E5%87%A0%E4%B8%AA%E6%9C%88%EF%BC%8C%E6%88%91%E5%9C%A8%E5%AD%A6%E4%B9%A0%E4%B8%8E%E5%BC%80%E5%8F%91%E4%B8%AD%E4%BD%BF%E7%94%A8-ai-agent-%E7%9A%84%E4%B8%80%E7%82%B9%E4%BD%93%E4%BC%9A.md)
- 作者认为 AI Agent 应作为外脑：学习上用其拓展知识广度，开发中用早期抽象、视觉巡检与多层测试追求“更好”，人始终负责方向、边界与验收。

(2026-12-10) [How to Keep 100,000 Lines of AI-Written Code from Rotting...](2026-12-10-how-to-keep-100%2C000-lines-of-ai-written-code-from-rotting....md)
- AI 写十万行代码不腐化的关键，不是更强模型或更长提示词，而是用仓库级确定性闭环防腐：精简 AGENTS.md、双层 pre-push 门禁、异步 ocr 审查、As-Built 活体 Wiki 加单测守门。

(2026-12-10) [The Cryptographic Crisis in the Age of AI](2026-12-10-the-cryptographic-crisis-in-the-age-of-ai.md)
- AI 加速数学发现，叠加量子计算与后量子迁移压力，正把密码学推向系统性危机：攻击能力可能快过人类升级安全基础设施的速度。

(2026-12-10) [Charlie Tyson: "The New Autodidacts"](2026-12-10-charlie-tyson-the-new-autodidacts.md)
- 文章从作者向俄国钢琴教师学琴的经历出发，考察终身学习市场与 MasterClass 式平台：大学危机催生自学热潮，但教育被商品化、技能化与 AI 化，真正的师生关系不可替代。

(2026-12-09) [State of AI 2026](2026-12-09-state-of-ai-2026.md)
- OpenRouter 2026 年 AI 用量爆炸，agent 贡献 79% tokens；开源权重占多数 tokens 但闭源仍拿约四分之三支出；单价大降、模型更替极快，基准排名与实际采用明显脱节。

(2026-12-07) [Using Kindle Paperwhite 1st gen (5th gen) in 2026](2026-12-07-using-kindle-paperwhite-1st-gen-%285th-gen%29-in-2026.md)
- 作者 20 美元购入二手初代 Kindle Paperwhite，记录越狱、安装 KOReader/KUAL/kterm 的过程与体验，认为只读书不必越狱，但折腾后仍值得。

(2026-12-04) [当三台 Mac mini 跑起大模型之后：从部署踩坑理解 Model Infra](2026-12-04-%E5%BD%93%E4%B8%89%E5%8F%B0-mac-mini-%E8%B7%91%E8%B5%B7%E5%A4%A7%E6%A8%A1%E5%9E%8B%E4%B9%8B%E5%90%8E%EF%BC%9A%E4%BB%8E%E9%83%A8%E7%BD%B2%E8%B8%A9%E5%9D%91%E7%90%86%E8%A7%A3-model-infra.md)
- 三台 Mac mini 跑本地大模型：耗时须拆成冷启动、TTFT、TPOT 分别归因；KV Cache 有容量、位置、一致性三类失效，重启只清暂态；Model Infra 是状态系统，调度突破不了长上下文并发的硬件边界。
- Tags: #setup

(2026-12-03) [C++ Needs to Catch Up, and Fast](2026-12-03-c%2B%2B-needs-to-catch-up%2C-and-fast.md)
- C++ 的问题不只是内存安全，而是缺少 Cargo 式包生态、可组合库与渐进标准机制；AI 不能补缺，C++ 正从通用语言退为底层 kernel/ABI。

(2026-12-01) [Self-hosted software development factory](2026-12-01-self-hosted-software-development-factory.md)
- 作者用 Proxmox 搭家庭自托管开发工厂：每项目一 VM，Forgejo 管 issue/CI，tipoca 调度 Claude Code，VLAN 与 agent-vault 隔离，人工审查。

(2026-12-01) [Letter to a junior technical writer](2026-12-01-letter-to-a-junior-technical-writer.md)
- 文章认为 AI 时代技术写作仍值得进入，但初级写作者须从文字执行者转为知识架构师，用作品、观点、人脉和持续学习争取机会，并靠人文训练与社群支持成长。
