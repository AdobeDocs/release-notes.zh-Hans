---
title: 中央发行说明
description: 查找指向Experience Cloud应用程序发行说明的链接。 查看新的教程视频、阅读支持文章并找到有关Experience League的自助资源。
doc-type: release notes
last-update: December 2026
last-substantial-update: 2026-13-2026
author: mfrei
mini-toc-levels: 2
source-git-commit: 8bcf5fd3851c9536575aec3640d65959d236c5be
workflow-type: tm+mt
source-wordcount: '42820'
ht-degree: 10%
---
# [!DNL CX Enterprise]中央发行说明 — 2026年12月 {#top}

此页面可帮助您查找最新信息：

* 所有[!DNL CX Enterprise]应用程序的[发行说明](#application-release-notes)汇总（更新日期： **2026年12月3日**）
* 按应用程序[最新视频和支持文章](#articles)

>[!TIP]
>
>若要接收有关此页面的新[!DNL CX Enterprise]功能和更新的每月电子邮件，请在[[!UICONTROL 新闻稿]](https://account.adobe.com/magazines)页面上启用&#x200B;**[!UICONTROL 产品更新优先级]**。

## 事件 {#events}

| 应用程序 | 活动 | 描述 | 日期 | 注册 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| [!DNL Adobe Experience Platform], [!DNL Real-Time CDP], [!DNL Adobe Journey Optimizer] | _Experience League LIVE_ | 更快扩展，灵活改进：满足Adobe Experience Platform增长信用的要求。 | 12月2日太平洋时间上午8:30 | [注册](https://engage.adobe.com/ExpLeagueLive-261202.html){target="_blank"} |

要查找并注册活动，请访问[Experience League活动](https://experienceleague.adobe.com/zh-hans/events)。

## [!DNL CX Enterprise] 发行说明 {#application-release-notes}

了解所有[!DNL CX Enterprise]应用程序的新（和计划）更新。

**重要信息：**&#x200B;某些应用程序每周发布一次。 要了解最新信息，请经常访问这些页面。

上次更新：**2026年11月30日**

| 应用程序 | 日期已添加 | 发行说明 URL | 新增功能 |
| ------------- | ------------- | ------------- | ------------- |
| **[!DNL Adobe Commerce]as a Cloud Service** | 2026年12月2日 | [Adobe Commerce as a Cloud Service发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce/cloud-service/release-notes){target="_blank"} | <ul><li>自定义电子邮件副本： `POST /V1/custom-email/send`接受可选的`ccEmails`和`bccEmails`数组（12月2日；现在使用Sandbox）</li><li>库存来源提名：用于读取和设置购物车项目提名来源的REST端点，以及来源和库存可用性端点（12月2日）</li><li>购物车项目定价和折扣：`reset_custom_price`扩展属性删除自定义价格；设置为`false`的`apply_discounts`从购物车价格规则中排除项目（12月2日）</li><li>客户希望列表端点；发送到`collect_taxes` webhook的自定义费用；在Admin中重新设计、可搜索的活动和Webhook列表（12月2日）</li><li>通过GraphQL可读取和创建产品审核（默认情况下处于禁用状态）；用于贷项通知单过滤、订单和退货(RMA)的自定义属性（11月18日）</li><li>购物车项目的自定义属性通过`addProductsToCart`突变；装运项目筛选器webhook；新`observer.rma_save_before` webhook （11月10日）</li></ul>[教程和支持文章](#tutorials-commerce) |
| **[!DNL Adobe Journey Optimizer]** | 2026年11月24日 | [[!DNL Journey Optimizer] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/whats-new/release-notes){target="_blank"} | <ul><li>协调的活动：根据上一封邮件的执行元数据重新定位收件人，并使用新映射函数读取元数据值（限量发布）（11月24日）</li><li>迁移事务性电子邮件营销活动：迁移工作区现在支持营销活动，因此您可以将现有营销平台的事务性电子邮件转换为API触发的营销活动（限量发布）（11月17日）</li><li>主页上的AI推荐卡，用于历程自定义操作失败和历程异常检测到的警报，以及在[!DNL CX Enterprise Coworker]（有限可用性）（11月16日）中准备的分析和后续步骤</li><li>Experience Manager片段的动态令牌替换：直接在内容片段中使用配置文件属性路径，无需令牌映射（限量发布）（11月5日）</li><li>用于个性化优化模型的配置文件和上下文功能以提高选件相关性（限量发布）（11月3日）</li></ul>[教程和支持文章](#tutorials-ajo) |
| **[!DNL Adobe Brand Visibility]（以前为[!DNL Adobe LLM Optimizer]）** | 2026年11月21日 | [品牌可见度发行说明](https://abv.adobe.com/articles/release-notes){target="_blank"} | <ul><li>机会：场外推荐的执行简述（Reddit、YouTube、引用了第三方来源）；新的内容新鲜度以及H1和Metatags机会（11月21日）</li><li>代理流量：查看Adobe托管Fastly CDN（11月21日）上来自ChatGPT Agent和Meta Muse等个人代理的流量</li><li>Prompt Library and Strategy：按市场分组和过滤的建议，带有一个入选的默认市场（11月21日）</li><li>AI可见性：从支持的分析中排除子域；仅导出选定的主题（11月21日）</li><li>概述：将设置进度和教程库结合使用的快速入门页面（10月31日）</li><li>提示库：CSV导入作为跟踪的后台作业运行（10月31日）</li></ul>[教程和支持文章](#tutorials-llm-optimizer) |
| **[!DNL Adobe Experience Manager]as a Cloud Service** | 2026年11月19日 | [Adobe Experience Manager as a Cloud Service 当前发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current){target="_blank"} | <ul><li>功能版本2026.11.0现已更新；2026.12.0计划于2026年12月10日发布</li><li>站点：Adobe LLM Apps允许品牌从现有网站构建应用程序并将其发布到ChatGPT和Claude</li><li>Assets：用于资源使用和性能的统一分析功能板；品牌感知元数据通过AI生成元数据；用于公共链接共享的Content Hub更新</li><li>Forms：通过[!DNL CX Enterprise Coworker]中的自然语言请求创作交互式通信；从提交PDF中排除文件附件的选项</li><li>基础：Java 25支持生成和运行时；OpenTelemetry for APM在有限可用性的情况下</li></ul>[教程和支持文章](#tutorials-aem) |
| **[!DNL Adobe Campaign Classic]v7** | 2026年11月18日 | [[!DNL Campaign Classic] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/campaign-classic/using/release-notes/latest-release){target="_blank"} | <ul><li>关键漏洞的安全更新（7.4.5、内部版本9421和7.4.4、内部版本9404、11月18日；需要重新启动`nlserver`；Adobe托管的实例已修复）</li><li>7.4.5（内部版本9420,10月15日）：修复了Analytics外部帐户`Gone`错误、投放停滞在个性化待处理中、高CPU来自锁定循环、误报的“垃圾邮件检查失败”错误，以及软退回后未隔离收件人</li><li>关键漏洞的安全更新（v7.4.3，内部版本9401,8月25日）</li><li>Adobe Analytics连接器已迁移到Analytics 2.0 API（内部版本9400,8月11日）</li></ul>[教程和支持文章](#tutorials-campaign) |
| **[!DNL Adobe Customer Journey Analytics]** | 2026年11月18日 | [Customer Journey Analytics 发行说明](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/releases/latest?lang=en#releases){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]：使用Content Analytics数据询问有关您内容的问题（正式发布）（11月18日）</li><li>自动生成组件和项目的描述（10月29日；GA 11月18日）</li><li>[!DNL Coworker]的产品内体验： Analysis Workspace中将打开项目用作上下文的聊天面板（10月14日；GA 11月3日）</li><li>Adobe Brand Visibility集成，用于衡量AI驱动的发现如何推动网站参与（10月29日）</li><li>历程画布：比较百分比选项显示节点、箭头和流失与上一时段（10月19日）相比的百分点变化</li></ul>[教程和支持文章](#tutorials-cja) |
| **[!DNL Adobe Analytics]** | 2026年11月18日 | [[!DNL Analytics] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/analytics/release-notes/latest){target="_blank"} | <ul><li>Data Warehouse报表中的分类数据改进，包括已删除值的空白（10月14日；GA 11月18日）</li><li>自动生成组件和项目的描述（10月29日；GA 11月18日）</li><li>可视化图表中的简洁图例标签（10月29日）</li><li>[!DNL Coworker Chat]：高级分析、量度更改的根本原因分析以及在Analysis Workspace中打开可视化图表（10月29日）</li><li>[!DNL CX Enterprise Coworker]可以将[!DNL Adobe Analytics]个项目和组件迁移到Customer Journey Analytics（10月26日）</li></ul>[教程和支持文章](#tutorials-analytics) |
| **Adobe Advertising** | 搜索、社交和Commerce： 2026年11月16日<br>DSP： 2026年11月11日<br>Creative： 2026年11月6日 | <ul><li>[搜索、社交和Commerce的新增功能](https://experienceleague.adobe.com/zh-hans/docs/advertising/search-social-commerce/home){target="_blank"}</li><li>[DSP的新增功能](https://experienceleague.adobe.com/zh-hans/docs/advertising/dsp/home){target="_blank"}</li><li>[Creative的新增功能](https://experienceleague.adobe.com/zh-hans/docs/advertising/creative/home){target="_blank"}</li></ul> | <ul><li>搜索、社交和Commerce：现在新UI中提供了大多数旧版UI功能；ChatGPT广告添加了目标CPC和目标CPA竞价、转化活动的计费事件设置以及Adobe技术费用、可计费支出和预计税务报表列（11月16日）</li><li>搜索、社交和Commerce：在优化项目组合中选择使用Google广告预算推荐；预算保持或提高，从不降低（11月4日）</li><li>搜索、社交和Commerce：使用AI Max为Google广告促销活动提供的促销活动级别的品牌包含、品牌排除和URL包含，并提供批量处理工作表支持（11月4日）</li><li>DSP：重命名了“区段报表”列；计费报表添加了已归因的区段数据（11月11日）</li><li>DSP：视频和CTV投放的“位置定位”设置（11月5日）</li><li>DSP：Creative Studio（测试版）；ChatGPT广告对话式广告（11月4日；10月29日）</li><li>Creative：新的Creative库使用流量表（11月6日）为多个第三方托管的创意人员导入广告标记</li><li>Creative：人工智能驱动的决策树编辑器（测试版）（10月28日）</li></ul> |
| **[!DNL Adobe Commerce Optimizer]** | 2026年11月16日 | [Adobe Commerce Optimizer发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/release-notes){target="_blank"} | <ul><li>可以通过客户支持请求（11月16日）增加Facet限制</li><li>引用键作为店面推荐块中的推荐ID的替代项（11月6日）</li><li>推荐单位的缺货排除过滤器（10月12日）</li><li>B2B共享目录可以自动配置为专用目录视图（10月1日）</li><li>多值HTTP标头触发器策略（9月9日）</li></ul>[教程和支持文章](#tutorials-commerce) |
| **[!DNL Adobe Target]** | 2026年11月12日 | [[!DNL Adobe Target] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/target/using/release-notes/release-notes){target="_blank"} | <ul><li>26.11.1：“活动”列表中的[!DNL Coworker]个入口点：“查看我的实时测试”按钮和每个活动的“询问[!DNL Coworker]”菜单</li><li>26.10.2：修复了活动概述中错误显示的目标设置、在编辑促销活动后创建的备份推荐以及大约两周后删除的报告预设；添加了Safari支持（在可视化体验编辑器或增强型体验编辑器中不受支持）</li><li>26.10.1：修复了A4T报表错误，修复了在可视化体验编辑器中显示新添加报表包和原始HTML而非体验片段的选件名称</li><li>26.9.8：样本量计算器（Beta版），用于通过估算流量、持续时间和最低可检测效果来计划试验</li></ul>[教程和支持文章](#tutorials-target) |
| **[!DNL Adobe Experience Manager]6.5** | 2026年11月12日 | [[!DNL Experience Manager] 6.5 服务包发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-65/content/release-notes/release-notes){target="_blank"} | <ul><li>6.5.26.0 (Service Pack 26)：跨Sites、Assets和Foundation的修复和增强功能</li><li>安全性：两个关键修复了元数据编辑器中的服务器端模板插入漏洞</li><li>Assets：C2PA凭据检测和由更新资产工作流生成的演绎版的签名</li><li>站点：针对页面编辑器和站点控制台中的对比度、键盘和屏幕阅读器问题的超过25个辅助功能修复</li><li>对发布实例的内容片段GraphQL锁争用修复（安装内容片段GraphQL索引包1.1.1）</li></ul>[教程和支持文章](#tutorials-aem) |
| **[!DNL Adobe Marketo Engage]** | 2026年11月6 | [Marketo Engage 当前发行说明](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/release-notes/current){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]计划营销活动技能：将营销活动简报转换为[!DNL Marketo Engage]项目设置文档</li><li>可调用代理：作为智能营销活动流步骤运行并将结果写回潜在客户字段的AI代理</li><li>克隆到此程序/文件夹选项以克隆目标</li><li>即时提醒已订阅管理员的CRM同步状态更改</li><li>[!DNL Marketo Engage]个新UI：刷新了菜单、图标和布局</li></ul>[教程和支持文章](#tutorials-marketo) |
| **[!DNL Adobe Journey Optimizer B2B Edition]** | 2026年11月6 | [Journey Optimizer B2B Edition 发行说明](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-b2b/user/release-notes){target="_blank"} | <ul><li>用于定向用户档案的静态和动态人员列表，以及人员列表过滤器，用于按列表成员资格包含或排除用户档案</li><li>历程操作，以将用户添加到静态用户列表或从静态用户列表中删除用户</li><li>历程节点标签以标识画布上的节点</li><li>使用变体拆分路径旅程节点(Beta)以进行A/B测试</li><li>增强&#x200B;_侦听支持多个触发器的事件_&#x200B;节点</li></ul>[教程和支持文章](#tutorials-ajo-b2b) |
| **[!DNL Adobe Experience Manager]&#x200B;[!DNL Cloud Manager]** | 2026年11月5日 | [Experience Manager Cloud Manager 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-manager/content/release-notes/current){target="_blank"} | <ul><li>2026.11.0： AMS程序的Web层管道与全栈部署分开部署Dispatcher和Web层配置</li><li>2026.11.0：代码质量(SonarQube)扫描不再在大型项目中失败</li><li>2026.11.0：站点使用CSV导出显示正确的月份标签；重用访问令牌名称不再覆盖现有令牌</li><li>通过智能构建模块级缓存提高了构建性能</li><li>客户管理密钥（CMK）自助服务</li></ul>[教程和支持文章](#tutorials-aem) |
| **[!DNL CX Enterprise Coworker]** | 2026年11月3日 | [[!DNL CX Enterprise Coworker] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/more-resources/release-notes){target="_blank"} | <ul><li>[!DNL Coworker Chat]： [!DNL Experience Platform]发行说明中列出的功能增强和修复</li><li>团队的[!DNL Coworker]：通过聊天、电子邮件预览和编辑修复、禁止列表管理、社交帖子预览和帐户关联来构建营销活动（11月3日）</li><li>[!DNL CX Enterprise]中心发行说明的链接</li></ul> |
| **[!DNL Adobe Marketing Campaign Analytics]**（以前称为 [!DNL Adobe Mix Modeler]） | 2026年10月29日 | [Marketing Campaign Analytics发行说明](https://experienceleague.adobe.com/zh-hans/docs/marketing-campaign-analytics/using/releases/latest){target="_blank"} | <ul><li>完整funnel建模：在构建模型时启用，以显示营销如何通过funnel移动客户；模型见解添加了funnel流量可视化图表（10月29日）</li><li>付费媒体渠道聚焦：关于付费媒体渠道贡献的焦点模型见解（8月19日）</li><li>营销绩效摘要配置：为基于收入的模型选择量度及其显示方式（8月19日）</li><li>在协调的数据集配置中，按源、粒度和一周的开始过滤数据集规则（8月19日）</li><li>渠道adstock （3月30日）</li></ul>[教程和支持文章](#tutorials-mca) |
| **[!DNL Experience Platform]移动设备SDK** | 2026年10月28日 | [[!DNL Experience Platform] Mobile SDK 发行说明](https://developer.adobe.com/client-sdks/home/release-notes/){target="_blank"} | <ul><li>Brand Concierge iOS 5.10.2和Android 3.10.2：隐私声明、代理消息填充主题令牌和对齐修复（10月27日）</li><li>消息：iOS 5.18.0和Android 3.14.0推送令牌同步更新；Android BOM 3.25.0（10月22日）</li><li>Edge：iOS 5.3.0和Android 3.2.0将设备属性发送到Edge Network，而不依赖于收集同意（10月21日）</li><li>EdgeIdentity： iOS 5.2.0和Android 3.2.0添加`updateOperationalData` API（10月21日）</li><li>核心：iOS 5.13.0和Android 3.11.0添加了转发操作数据规则结果（10月19日）</li></ul> |
| **[!DNL Adobe Experience Platform and Real-Time CDP]** | 2026年10月27日 | [[!DNL Experience Platform] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/release-notes/latest){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]：异常检测技能（可用性限制）和通知技能；[!DNL Coworker]在Microsoft 365 Copilot、ChatGPT和Claude中可用</li><li>目标：6sense帐户（测试版）、交易台第三方受众、交易台的新UID2转化命名空间 — CRM以及何时激活正式可用</li><li>Real-Time Customer Profile：支持非结构化数据（测试版）</li><li>目标：数据登录区支持手动删除Azure和AWS的导出文件</li><li>来源：Azure事件中心虚拟网络已弃用</li></ul>[教程和支持文章](#tutorials-aep) |
| **[!DNL Adobe Workfront]** | 2026年10月22日（2026年第四季度） | [Adobe Workfront 产品发布](https://experienceleague.adobe.com/zh-hans/docs/workfront/using/product-announcements/product-releases/product-releases){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]取代AI助手作为在[!DNL Workfront]和连接的Adobe系统中工作的对话界面（从10月22日起分阶段推出）</li><li>将多个文档分组到一个审批工作流中</li><li>Workfront MCP服务器工具集：将MCP目录限制为特定工具集并按产品权利进行筛选</li><li>适用于Google Cloud Platform和Azure上的实例的画布功能板打开测试版</li><li>费率属性层级自动保持连接（工作流Ultimate）</li></ul>[教程和支持文章](#tutorials-workfront) |
| **[!DNL Adobe GenStudio for Performance Marketing]** | 2026年10月15日 | [GenStudio for Performance Marketing 发行说明](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/release-notes#latest){target="_blank"} | <ul><li>有状态生成：轮流优化内容，而不是从头开始重新提示</li><li>声纹：在具有LinkedIn和Meta等洞察功能的渠道上保持品牌语音的复本</li><li>视觉提示：在所选图像或视频中进行地面复制，或者添加网页URL作为引用上下文</li><li>批量激活：从单个激活表（9月15日）跨付费广告渠道发布多个已批准的体验</li><li>内容片段交换：将文本块替换为AEM中预批准、可重用的内容片段（9月15日）</li></ul>[教程和支持文章](#tutorials-genstudio-marketing) |
| **[!DNL Adobe Brand Concierge]** | 2026 年 10 月 | [Brand Concierge 发行说明](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/release-notes/current){target="_blank"} | <ul><li>实时聊天中的对话评分：代表对存储在潜在客户记录中的每次聊天进行0到3的评分</li><li>用于Smart List触发器和过滤器的Marketo Engage中的礼宾活动（礼宾参与、会议安排、实时聊天）</li><li>访客面板中的完整Marketo配置文件和聊天前表单详细信息</li><li>在Composer 2.0中进行Live Chat和Meeting预订，并移交销售技能（9月）</li><li>使用Marketo商机和公司属性的自定义路由规则（9月）</li></ul>[教程和支持文章](#tutorials-brand-concierge) |
| **[!DNL Adobe Campaign]v8** | 2026年10月15日 | [[!DNL Campaign] v8 发行说明](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/releases/release-notes){target="_blank"} | <ul><li>8.9.4：Client Console UI主题可以在用户之间存储和共享</li><li>8.9.4：针对投放状态和跟踪、崩溃、工作流中的SQL错误、Snowflake/FFDA和Redshift加载以及锁定机制中的CPU使用修复了16个问题</li><li>8.9.3（8月11日）：Adobe在升级期间应用的安全修复</li><li>8.9.3：必须将投放中使用的外部URL添加到控制面板中的已批准允许列表</li><li>8.9.3：Adobe Analytics连接器已移至Analytics 2.0 API</li></ul>[教程和支持文章](#tutorials-campaign) |
| **[!DNL Adobe Campaign]Web用户界面** | 2026年9月22日 | [Campaign Web UI 发行说明](https://experienceleague.adobe.com/zh-hans/docs/campaign-web/v8/release-notes/release-notes){target="_blank"} | <ul><li>LINE渠道支持：在独立投放或工作流中创建和发送LINE消息</li><li>预算和投放开始审批类型</li><li>短信投放现在支持基于访客的定位</li><li>在扩充和构建受众活动中扩充外部数据库</li><li>管理员可以限制特定的侧面导航菜单条目</li></ul>[教程和支持文章](#tutorials-campaign) |
| **[!DNL Adobe System Status]** | 2026年9月16日 | [Adobe系统状态发行说明](system-status-release-notes.md) | <ul><li>AI虚拟助理中连续提示的上下文</li><li>基于您的权利和订阅的默认主页、云和产品页面（在&#x200B;**所有**&#x200B;和&#x200B;**我的事件**&#x200B;之间切换）</li><li>状态MCP（测试版）：通过模型上下文协议将状态API连接到人工智能代理和LLM</li><li>AI虚拟助理正式发布（6月4日）</li><li>Microsoft Teams的状态订阅通知（6月4日）</li></ul>[教程和支持文章](#status) |
| **[!DNL CX Enterprise]** | 2026年7月10日 | [[!DNL CX Enterprise] 中央UI和管理](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/more-resources/release-notes){target="_blank"} | <ul><li>对Federated Guest帐户的[!DNL CX Enterprise]支持（7月10日）</li><li>[!DNL CX Enterprise Coworker]：用于CX工作流的代理AI应用程序（6月11日）</li><li>Agentic AI使用监控仪表板（6月1日）</li><li>Adobe [!DNL CX Enterprise]界面刷新（深色模式，改进了可访问性）（4月20日）</li></ul> |
| **[!DNL Adobe Commerce]** | 持续发布 | [Adobe Commerce 和 Magento Open Source 发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/notes/adobe-commerce/2-4-9){target="_blank"} | <ul><li>REST API 产品图库继承控制（店面视图级别）</li><li>`clearCart`个GraphQL突变现在可供Open Source使用</li><li>添加了PHP 8.5支持；删除了PHP 8.2支持</li><li>为REST和GraphQL API强制实施验证码验证</li><li>USPS集成已通过OAuth 2.0迁移到RESTful API</li><li>支持MariaDB 11.8/12.x和OpenSearch 3.x</li></ul>[教程和支持文章](#tutorials-commerce) |
| **[!DNL Adobe Workfront Fusion]** | 2026 年 6 月 | [Adobe Workfront Fusion 发行活动](https://experienceleague.adobe.com/zh-hans/docs/workfront-fusion/using/fusion-release-activity/fusion-releases-2026/fusion-2026-6-1){target="_blank"} | <ul><li>重新触发特定场景执行</li><li>Run Once 功能更新</li></ul>[教程和支持文章](#tutorials-workfront) |
| **[!DNL Adobe Pass]** | 2026 年 5 月（3.7.0.2） | [Adobe Pass 3.7.0 发行说明](https://experienceleague.adobe.com/zh-hans/docs/pass/authentication/product-releases/2026/auth-rn-370){target="_blank"} | <ul><li>支持基于 OAuth2 的 MVPD 身份验证 PKCE</li><li>TVE Dashboard 1.5.1</li><li>修复 Apple SSO 配置不匹配问题</li><li>修复 HTTP 500 授权拒绝问题</li></ul>[教程和支持文章](#tutorials-pass) |
| **[!DNL Experience Manager]桌面应用程序** | 2026 年 5 月 13 日 | [[!DNL Experience Manager] 桌面应用程序发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-desktop-app/using/release-notes){target="_blank"} | <ul><li>修复问题以提升整体稳定性和性能（v3.0.2）</li></ul> |
| **[!DNL Experience Manager]Assets Dynamic Media** | 2026 年 5 月 9 日 | [[!DNL Experience Manager] AEM Assets Dynamic Media 发行说明](https://experienceleague.adobe.com/zh-hans/docs/dynamic-media-developer-resources/release-notes/s7rn2017){target="_blank"} | <ul><li>HTTP/2 内容交付</li><li>为 Scene7 Servlet 添加身份验证</li><li>支持 FTP WebAdmin 的 OKTA 身份验证</li><li>Viewer Analytics 现支持 Experience Cloud 组织 ID</li><li>HTML5 查看器中的键盘无障碍支持（Image Serving 5.8.1）</li></ul> |
| **[!DNL Adobe Campaign Standard]** | 2026年4月24日(26.2) | [[!DNL Campaign Standard] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/campaign-standard/using/release-notes/release-notes){target="_blank"} | <ul><li>Debian 13 和 PostgreSQL 17 升级</li><li>增强的动态报告可靠性</li><li>增强的IMS身份验证</li><li>选项中的加密密码类型字段</li><li>修复了AEM内容检索错误</li></ul>[教程和支持文章](#tutorials-campaign) |
| **[!DNL Marketo Engage]&#x200B;[!DNL Dynamic Chat]** | 2026年3月 | [Dynamic Chat 发行说明](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/release-notes/dynamic-chat){target="_blank"} | <ul><li>访客等待时间限制</li><li>下载对话记录</li><li>路由逻辑重构</li></ul>[教程和支持文章](#tutorials-marketo) |
| **[!DNL Experience Manager]&#x200B;[!DNL Brand Portal]** | 2026 年 1 月 1 日 | [Experience Manager Brand Portal 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-brand-portal/using/introduction/brand-portal-release-notes){target="_blank"} | <ul><li>Dynamic Media 配置重置按钮</li><li>发布前验证源文件夹</li></ul> |
| **[!DNL Experience Manager]&#x200B;[!DNL Dispatcher]** | 2025 年 11 月 20 日 | [Experience Manager Dispatcher 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-dispatcher/using/getting-started/release-notes){target="_blank"} | <ul><li>Dispatcher配置中的`/allowedClients`控件</li><li>429个响应的`stale-while-error`处理</li><li>虚名 URL 加载优化</li></ul> |
| **[!DNL Adobe Streaming Media Analytics]** | 2025 年 10 月 7 日 | [Streaming Media Analytics 发行说明](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/release-notes){target="_blank"} | <ul><li>支持计划数据</li></ul> |
| **[!DNL Experience Manager]&#x200B;[!DNL Assets Essentials]** | 2024 年 7 月 25 日 | [Experience Manager Assets Dynamic Media 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-assets-essentials/help/release-notes){target="_blank"} | <ul><li>Content Credentials 集成</li><li>文件夹内容的视觉预览</li><li>上下文搜索</li><li>就地重命名资源和文件夹</li><li>Express 视频快速操作</li></ul> |
| **[!DNL Experience Manager]自动表单转换服务** | 2022 年 2 月 24 日 | [Automated Forms Conversion Service 发行说明](https://experienceleague.adobe.com/zh-hans/docs/aem-forms-automated-conversion-service/using/release-notes){target="_blank"} | <ul><li>自动将章节转换为片段，以提升渲染速度</li></ul> |

[回到顶部](#top)

## 最新视频和支持文章 {#articles}

按应用程序链接到最新的视频教程和[支持](https://experienceleague.adobe.com/support/v2/en/?lang=zh-Hans)文章。

**正在查找发行说明？** 请转到[发行说明表](#application-release-notes)以了解应用程序的新功能和修复。 以下部分仅列出视频和支持文章。

* [Adobe [!DNL CX Enterprise Coworker]](#ai)
* [[!DNL Adobe Experience Platform]](#tutorials-aep)
* [[!DNL Adobe Real-Time CDP]](#tutorials-rtcdp)
* [[!DNL Adobe Analytics]](#tutorials-analytics)
* [[!DNL Adobe Customer Journey Analytics]](#tutorials-cja)
* [[!DNL Adobe Streaming Media Analytics]](#tutorials-sma)
* [[!DNL Adobe Marketing Campaign Analytics]](#tutorials-mca)
* [[!DNL Adobe Experience Manager]](#tutorials-aem)
* [[!DNL Adobe Commerce]](#tutorials-commerce)
* [[!DNL Adobe Target]](#tutorials-target)
* [[!DNL Adobe Campaign]](#tutorials-campaign)
* [[!DNL Adobe Journey Optimizer]](#tutorials-ajo)
* [[!DNL Adobe Journey Optimizer B2B Edition]](#tutorials-ajo-b2b)
* [[!DNL Adobe Marketo Engage]](#tutorials-marketo)
* [[!DNL Adobe Workfront]](#tutorials-workfront)
* [[!DNL Adobe GenStudio for Performance Marketing]](#tutorials-genstudio-marketing)
* [[!DNL Adobe Pass]](#tutorials-pass)
* [[!DNL Adobe Document Cloud]](#tutorials-document-cloud)
* [[!DNL Adobe Creative Cloud for enterprise]](#tutorials-creative-cloud)
* [[!DNL Adobe Brand Concierge]](#tutorials-brand-concierge)
* [[!DNL Adobe LLM Optimizer]](#tutorials-llm-optimizer)
* [客户数据管理 — 意见](#tutorials-voices)
* [客户体验编排Blueprint](#tutorials-blueprints)
* [Adobe 认证](https://experienceleague.adobe.com/zh-hans/certification-home){target="_blank"}
* [Adobe产品安全漏洞](https://helpx.adobe.com/cn/security.html){target="_blank"}

### [!DNL CX Enterprise Coworker]和AI资源 {#ai}

在[!DNL CX Enterprise]应用程序中查找为[!DNL Coworker]和AI功能发布的最新学习资源。 有关[!DNL Coworker]中的新功能和修复，请参阅[[!DNL CX Enterprise Coworker] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/more-resources/release-notes){target="_blank"}。

| 应用程序 | 更新 | 描述 | 更新 |
| ------- | ------- | ------- | ------- |
| [!DNL Coworker] | **历程** | [与同事一起加速客户历程编排](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/journeys/accelerate-personalized-customer-engagement){target="_blank"} — 了解[!DNL Coworker]如何通过识别访客受众、在[!DNL Journey Optimizer]中创建历程以及准备促销消息，将营销目标转化为个性化参与历程。 | 2026年11月5日 |
| [!DNL Coworker] | **受众** | [为什么我的受众规模会增加或减少？](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/audiences/why-your-audience-size-changed){target="_blank"}  — 了解如何在[!DNL Coworker]中使用纯语言提示来调查意外的受众规模更改，使用因果分析将其与操作数据连接并排除配置更改。 | 2026年11月5日 |
| [!DNL Coworker] | **历程** | [使用辅助进程比较历程版本](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/journeys/journey-version-comparison){target="_blank"} — 了解如何将[!DNL Journey Optimizer]历程的版本与活动、分支和历程属性的可视化比较和详细更改摘要进行比较。 | 2026年11月4 |
| [!DNL Coworker] | **AI平台** | 用于AI平台的[[!DNL Adobe CX Enterprise Coworker] &#x200B;](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/ai-platforms){target="_blank"} — 了解如何在Microsoft 365 Copilot、ChatGPT、Claude和其他AI平台中使用[!DNL Coworker]，包括先决条件、设置步骤、示例提示和已知限制。 | 2026年11月4 |
| [!DNL Coworker] | **历程** | [使用同事模拟历程](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/journeys/simulate-journey-using-coworker){target="_blank"} — 了解如何在发布之前模拟[!DNL Journey Optimizer]历程以测试路径、接收校样消息和查看路径覆盖率。 | 2026年11月3日 |
| [!DNL Coworker] | **工作流** | [同事聊天工作流](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/workflows){target="_blank"} — 现在列出了检查[!DNL Experience Manager]工作流和探索Dispatcher见解的技能，以及清单分发、清单运行状况、谱系和重复检测的新受众技能。 | 2026年11月2 |
| [!DNL Coworker] | **开始使用** | [开始使用同事聊天](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/ui-guide){target="_blank"} — 重写以匹配当前界面，包括帐户菜单、导航边栏、**项目**、**体验上下文**，以及如何选择组织和沙盒。 | 2026年10月26日 |
| [!DNL Coworker] | **历程** | [从图像创建历程](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/journeys/create-journey-from-image){target="_blank"} — 查看[!DNL Coworker]如何在[!DNL Journey Optimizer]中将流程图图像（如营销团队的幻灯片）转换为准备编辑的历程。 | 2026年10月23日 |
| [!DNL Experience Manager] | **登陆页面** | [与同事一起创建和优化AEM登陆页面](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/brand-visibility/create-and-refine-aem-landing-page){target="_blank"} — 了解如何使用现有[!DNL Experience Manager]页面作为模板、应用营销活动内容和SEO元数据以及在通用编辑器中优化图像和副本，将营销活动简介转换为草稿登陆页面。 | 2026年10月23日 |
| [!DNL Coworker] | **警报** | [客户与Experience Platform和同事的警报](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/alerts/customer-alerts){target="_blank"} — 了解同事如何为[!DNL Experience Platform]管理员提供有关警报严重性、状态、顶级警报类型和受严重警报影响最大的对象的对话摘要，以及如何管理订阅。 | 2026年10月16日 |
| [!DNL Coworker] | **数据分析** | [通过同事、AEM和CJA加速数据洞察](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/data-insights/accelerate-data-insights){target="_blank"} — 了解[!DNL Coworker]如何连接[!DNL Experience Manager]、[!DNL Experience Platform]、Web SDK和[!DNL Customer Journey Analytics]来计划和实施实施，以便网站参与数据随时可供分析。 | 2026年10月14 |
| [!DNL Coworker] | **Experience League LIVE** | [同事已解锁](https://www.youtube.com/live/hrNuDVQFtLA){target="_blank"}：同事中的受众和历程B2C功能 | 2026年10月8 |
| [!DNL Coworker] | **营销活动** | [与同事一起计划数字营销活动启动](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/workflow-and-planning/plan-digital-campaign-launch){target="_blank"} — 了解如何通过一次聊天中构建受众、历程、内容和登陆页面来计划和启动B2C营销活动。 | 2026年10月8 |
| [!DNL Adobe Target] | **优化** | [加速使用同事、AEM和Target的试验](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/optimization/accelerate-experimentation){target="_blank"} — 查看跨产品工作流程，该流程会在WKND Magazine页面上创建一个试验，让同事协调实现目标所需的Adobe功能。 | 2026年10月8 |
| [!DNL Coworker] | **技能** | [使用数据验证技能验证数据集质量](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/data-insights/validate-dataset-quality-for-cja){target="_blank"} — 了解数据验证技能如何在构建功能板和历程之前检查Customer Journey Analytics数据集的架构、标识和字段质量问题。 | 2026年10月8 |
| [!DNL Coworker] | **技能** | [管理和迭代技能](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/customizations/skills/manage-and-iterate-on-skills){target="_blank"} — 了解如何编辑、通过基线比较进行评估以及随时间推移删除技能。 | 2026年10月8 |
| [!DNL Coworker] | **集成** | [了解同事中的集成](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/customizations/integrations/understanding-integrations-in-coworker){target="_blank"} — 获取同事中的集成导览，包括它们是什么、为什么要使用集成以及如何使用界面。 | 2026年10月8 |
| [!DNL Coworker] | **插件** | [管理您组织的插件](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/customizations/plugins/manage-plugins-for-your-org){target="_blank"} — 了解管理员如何使用批准的插件扩展同事聊天，并管理对技能和关联工具的访问。 | 2026年10月8 |

[回到顶部](#top)

### [!DNL Adobe System Status] {#status}

[!DNL Adobe System Status] 提供了关于 Adobe 产品与服务的详细信息、状态更新以及电子邮件通知。 获取有关故障、中断和维护活动的通知。 在[status.adobe.com](https://status.adobe.com/zh-cn/){target="_blank"}查看状态更新。 有关新功能和修复，请参阅[[!DNL Adobe System Status] 发行说明](system-status-release-notes.md)。

有关累积的发行说明，请参阅[Adobe系统状态发行说明](system-status-release-notes.md)。

### [!DNL Adobe Experience Platform]视频和支持文章 {#tutorials-aep}

有关新功能和修复，请参阅[[!DNL Experience Platform] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/release-notes/latest){target="_blank"}。

### 新的AEP教程

查看[!DNL Experience Platform]的最新视频教程。

| 发布日期 | 应用程序 | 名称 | 类型 | 描述 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026年12月 | [!DNL Experience Platform], [!DNL Real-Time CDP], [!DNL Journey Optimizer] | [[!DNL Experience League LIVE]：使用Adobe Experience Platform增长积分更快地进行扩展，灵活地发展](https://engage.adobe.com/ExpLeagueLive-261202.html){target="_blank"} | 活动 | 了解[!DNL Experience Platform]增长积分，这是根据您的需求变化为您的[!DNL Real-Time CDP]或[!DNL Journey Optimizer]投资添加容量的灵活方法。 12月2日太平洋时间上午8:30上线。 |
| 2026 年 10 月 | [!DNL Experience Platform] | [AI Assistant安全概述](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/ai-assistant/security-overview){target="_blank"} | 视频 | 根据Adobe的AI Assistant安全情况说明书，大致了解Adobe Experience Platform中AI Assistant背后的安全功能。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [监控和解决增长信用超额](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/license-usage/growth-credits/monitor-and-address-growth-credit-overage){target="_blank"} | 教程 | 了解如何在Adobe Experience Platform中监控增长信用使用情况，并在过度使用影响您的帐户之前解决过度使用问题。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [计划流容量](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/license-usage/growth-credits/schedule-streaming-capacity){target="_blank"} | 视频 | 了解如何在重大业务事件之前安排额外的流容量，以便Experience Platform在流量激增期间保持实时服务平稳运行。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [增长积分](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/license-usage/growth-credits/what-are-growth-credits){target="_blank"} | 视频 | 了解增长积分是什么，以及它们如何帮助Adobe Experience Platform客户在超出合同限制的情况下管理使用情况。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [管理批次受众容量](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/license-usage/growth-credits/manage-batch-audience-capacity){target="_blank"} | 视频 | 了解如何使用增长点数来添加批量受众评估容量，以便Experience Platform能够满足营销团队的需求。 |

<!-- 
#### New [!DNL Experience Platform] support knowledge base articles{#kb-aep}

New articles and updates to existing articles for [!DNL Experience Platform].

| Published | Name | Type | Description |
| --------- | ---- | ---- | ----------- |
| June 2026 | [SFTP destination connection fails in Adobe Experience Platform](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-33771) | New article | Learn about the solutions to the issue when the SFTP destination connection fails in Adobe Experience Platform even when all required IP addresses are allow-listed and the credentials are correct because the SFTP server supports only outdated SSH key exchange algorithms that are incompatible with the validator. |
-->

### [!DNL Adobe Real-Time CDP]视频和支持文章 {#tutorials-rtcdp}

有关新功能和修复，请参阅[[!DNL Experience Platform] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/release-notes/latest){target="_blank"}，其中也涵盖[!DNL Real-Time CDP]。

#### Real-Time CDP教程

查看 Real-Time CDP 的最新视频教程和支持文章。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 8 月 | [了解您的受众及其激活位置](https://experienceleague.adobe.com/zh-hans/docs/cx-enterprise-agentic-tools/using/in-action/query-audiences){target="_blank"} | 文章 | 了解如何使用通过CX [!DNL Coworker]网关连接到Real-Time CDP的AI客户端来评估受众运行状况、发现激活差距并为您的区段获取战略建议，而无需导航多个平台屏幕。 |

**更多帮助**

* 视频教程： [Real-Time CDP教程](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/rtcdp/understanding-the-real-time-customer-data-platform){target="_blank"}

* 产品文档： [Real-Time CDP](https://experienceleague.adobe.com/zh-hans/docs/real-time-customer-data-platform){target="_blank"}

### [!DNL Adobe Analytics]视频和支持文章 {#tutorials-analytics}

Adobe Analytics 的发布采用持续投放模型，从而支持更具扩展性、分阶段的功能部署方式。 发行说明每月会更新多次。 有关新功能和修复，请参阅[[!DNL Analytics] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/analytics/release-notes/latest){target="_blank"}。

#### AppMeasurement {#appm}

* [AppMeasurement for JavaScript发行说明](https://github.com/adobe/appmeasurement/releases){target="_blank"}

<!--
#### New [!DNL Analytics] support knowledge base{#kb-analytics}

New articles and updates to existing articles for [!DNL Analytics].

| Published | Name | Type | Description |
| --------- | -------- | --------- | --------- |
| February 2026 | [Data Warehouse export contains values exceeding 255 bytes due to escape sequences](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-29977){target="_blank"} | New article | Learn about the solutions to the issue when Data Warehouse export contains field values that exceed the 255-byte limit because special characters are escaped with additional backslashes. |
-->

### [!DNL Adobe Customer Journey Analytics]视频和支持文章 {#tutorials-cja}

有关新功能和修复，请参阅[[!DNL Customer Journey Analytics] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/releases/latest?lang=en#releases){target="_blank"}。

#### [!DNL Customer Journey Analytics] 的新教程

[!DNL Customer Journey Analytics] 新发布的教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 9 月 | [在Analysis Workspace项目中将区段用作维度](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions){target="_blank"} | 视频 | 了解如何在Analysis Workspace项目中将区段用作维度时比较和可视化区段。 |
| 2026 年 9 月 | [创建快速区段](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics-learn/tutorials/components/filters/create-a-quick-filter){target="_blank"} | 视频 | 了解如何直接在您的项目中创建快速区段，以根据简单标准分段组件数据并立即查看结果。 |
| 2026 年 9 月 | [区段概述](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics-learn/tutorials/components/filters/introduction-to-filters-in-cja){target="_blank"} | 视频 | 了解Customer Journey Analytics中区段生成器的关键组件。 |
| 2026 年 9 月 | [浏览自由格式表中的行和列设置](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics-learn/tutorials/analysis-workspace/freeform-tables/cja-explore-row-and-column-settings-in-freeform-tables){target="_blank"} | 视频 | 了解Analysis Workspace中自由格式表中的设置，以及它们如何影响进入这些表的数据。 |
| 2026 年 9 月 | [在Analysis Workspace中使用日期范围和比较](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics-learn/tutorials/analysis-workspace/calendar-and-date-ranges/cja-use-date-ranges-and-comparisons){target="_blank"} | 视频 | 了解如何在项目中使用日期范围比较来分析性能。 |

<!--
#### New [!DNL Customer Journey Analytics] support knowledge base{#kb-cja}

New articles and updates to existing articles for [!DNL Customer Journey Analytics].

| Published | Name | Type | Description |
| --------- | ---- | ---- | ----------- |
| October 2026 | [Derived field containers are limited to event, session, and person scope](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-50143) | New article | Learn about the solutions to the issue when derived field functions in Customer Journey Analytics support only event, session, and person scope containers and don't allow a dimension to act as a container. |
-->

### [!DNL Marketing Campaign Analytics]视频和支持文章 {#tutorials-mca}

[!DNL Marketing Campaign Analytics]基于[!DNL Adobe Experience Platform]构建，可衡量营销活动效果并帮助跨付费、免费和自有渠道优化营销计划。 有关新功能和修复，请参阅[[!DNL Marketing Campaign Analytics] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/marketing-campaign-analytics/using/releases/latest){target="_blank"}。

* [Marketing Campaign Analytics文档](https://experienceleague.adobe.com/zh-hans/docs/marketing-campaign-analytics/using/overview){target="_blank"}，用于查找产品概述、操作指南和发行信息。

### [!DNL Adobe Experience Manager]视频和支持文章 {#tutorials-aem}

有关新增功能和修复，请参阅[[!DNL Experience Manager] as a Cloud Service发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current){target="_blank"}。

#### [!DNL Experience Manager] 的新教程

Experience Manager as a Cloud Service的最新视频教程和支持文章。

* [最新的AEM CS发行版概述视频](https://experienceleague.adobe.com/zh-hans/events#f-el_product=Experience%20Manager%20as%20a%20Cloud%20Service){target="_blank"}

为 [!DNL Experience Manager as a Cloud Service] 发布了新的视频和图文教程（文章）。

| 发布日期 | 应用程序 | 名称 | 格式 | 描述 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 11 月 | [!DNL AEM Assets] | [处理轮廓](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/authoring/processing-profiles){target="_blank"} | 视频 | 了解如何在AEM Assets中处理用户档案。 |
| 2026 年 11 月 | [!DNL AEM Assets] | [设置和配置品牌感知元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/metadata/brand-aware-metadata#set-up-and-configure-brand-aware-metadata){target="_blank"} | 视频 | 了解如何在AEM Assets中设置和配置品牌感知元数据。 |
| 2026 年 10 月 | [!DNL AEM Sites] | [Adobe LLM应用概述](https://experienceleague.adobe.com/zh-hans/docs/llm-apps/using/overview){target="_blank"} | 视频 | 了解什么是Adobe LLM应用程序以及它可以为您的品牌做什么。 |
| 2026 年 10 月 | [!DNL AEM Forms] | [创建通用映射组件以显示按状态提交的表单](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/cloud-service/forms/generic-map-component/introduction){target="_blank"} | 代码示例 | 了解如何在AEM Sites中构建通用的交互式USA映射组件，该组件可按状态显示表单提交。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Assets], [!DNL AEM Forms] | [通过OpenTelemetry的可观察性概述](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/cloud-service/observability-via-opentelemetry/opentelemetry-in-aem){target="_blank"} | 文章 | 了解AEM as a Cloud Service中通过OpenTelemetry实现什么可观察性，以及为何使用、何时使用以及如何使用。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Assets], [!DNL AEM Forms] | [配置OpenTelemetry以深入了解AEM应用程序](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/cloud-service/observability-via-opentelemetry/configure-opentelemetry){target="_blank"} | 教程 | 了解如何在AEM as a Cloud Service中设置OpenTelemetry，包括YAML配置文件、Cloud Manager密钥、配置管道和验证。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [管理权限](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/governance/permissions-management){target="_blank"} | 视频 | 了解如何在AEM Assets Assets视图中管理权限和访问权限。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [管理对AEM Assets的访问](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/governance/grant-access){target="_blank"} | 视频 | 了解如何授予和管理AEM Assets的访问权限。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [Assets视图中的智能标记和分类管理](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/metadata/tagging-and-taxonomy){target="_blank"} | 视频 | 了解智能标记、如何阻止不需要的智能标记，以及如何在AEM Assets Assets视图中管理和使用标记分类。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [品牌感知元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/metadata/brand-aware-metadata){target="_blank"} | 视频 | 了解AEM Assets提示编辑器如何通过AI生成的品牌感知元数据自动增强您的资源。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Forms] | [使用Co-worker创建带有自适应表单的AEM Sites联系页面](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/cloud-service/forms/aem-forms-coworker/using-coworker-with-aem-forms){target="_blank"} | 文章 | 了解如何使用同事构建一个嵌入了自适应表单的AEM Sites联系我们页面，该页面包括一个自动填充城市和州的邮政编码查找功能和一个在Azure Storage中存储数据的提交流程。 |
| 2026 年 10 月 | [!DNL AEM Sites] | [使用CX Enterprise Coworker创作AEM Sites页面](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/brand-visibility/author-web-pages){target="_blank"} | 视频 | 了解CX Enterprise Coworker如何帮助您在AEM Sites页面上创作新体验，包括使用可视化内容片段创建主页促销活动。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [与同事一起在AEM Assets中载入您的品牌](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/brand-visibility/onboard-aem-assets){target="_blank"} | 视频 | 了解如何使用同事在AEM Assets中设置和配置DAM。 |
| 2026 年 10 月 | [!DNL AEM Assets] | Assets视图中的[元数据表单](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/metadata/metadata-schemas-and-forms){target="_blank"} | 视频 | 了解如何在AEM Assets Assets视图中配置和使用元数据表单。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [使用资源视图](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/overview#browse-search-and-download-assets-in-the-assets-view){target="_blank"} | 视频 | 了解在AEM Assets Assets视图中浏览、搜索和下载资源的基础知识。 |
| 2026 年 10 月 | [!DNL AEM Forms] | 使用Microsoft Entra [安全AEM Forms门户](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/cloud-service/forms/aem-with-entra-id/secure-forms-portal-wth-entra){target="_blank"} | 教程 | 了解如何使用AEM Forms Entra ID保护Microsoft Portal的安全。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [AEM Assets Assets视图中的Dynamic Media](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/asset-distribution/dynamic-media){target="_blank"} | 视频 | 了解如何在AEM Assets Assets视图中查看Dynamic Media演绎版。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [Assets查看报表和分析](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-learn/assets/governance/insights){target="_blank"} | 视频 | 了解如何使用AEM Assets Assets视图中的分析和报表来了解资源使用情况。 |

#### 新的 [!DNL Experience Manager] 支持知识库{#kb-aem}

[!DNL Experience Manager] 的新文章和现有文章的更新。

| 发布日期 | 名称 | 类型 | 描述 |
| --------- | -------- | --------- | --------- |
| 2026 年 11 月 | [缓解Dynamic Media上Adobe Scene7 SDK示例页面中的XSS漏洞](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45127) | 新文章 | 了解当Dynamic Media附带的Adobe Scene7 SDK示例页面中存在跨站点脚本(XSS)漏洞时，如何解决精心编制的`serverurl`参数可在浏览器中插入和执行任意[!DNL JavaScript]或HTML的问题。 |
| 2026 年 11 月 | 在Adobe Experience Manager Dynamic Media中启用OpenAPI的[许可要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43911) | 新文章 | 了解当AEM Dynamic Media中的OpenAPI功能由于组织没有所需的Dynamic Media权限而无法激活或配置时问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media Classic桌面应用程序许可和使用要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45369) | 新文章 | 在您需要知道Dynamic Media Classic桌面应用程序是否为免费软件以及运行它是否需要后端许可证时，了解该问题的解决方案。 |
| 2026 年 11 月 | [AEM Dynamic Media中的间断FTP上传超时疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44504) | 新文章 | 了解当FTP上传到Dynamic Media FTP服务器时断断续续超时，同一文件有时在重试后上传，并显示常规消息（如&#x200B;*连接超时*&#x200B;或&#x200B;*传输失败*）时问题的解决方案。 |
| 2026 年 11 月 | [在资产激活时管理Dynamic Media Classic缓存失效](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44345) | 新文章 | 了解在您需要说明Dynamic Media Classic是否具有超出CDN缓存的缓存层以及激活或发布资产时每个缓存层的缓存到期(TTL)行为时问题的解决方案。 |
| 2026 年 11 月 | [FTP上传后Dynamic Media批处理作业挂起](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46192) | 新文章 | 了解当由FTP上载触发的已计划Dynamic Media批处理作业保持活动状态数小时而未完成，作业日志显示错误（如&#x200B;*无法为资产ID加载资产*），以及其他资产保持阻止状态时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：资源发布状态在Dynamic Media Classic中未更新](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44779) | 新文章 | 了解当AEM资产同步到Dynamic Media Classic，收到[!UICONTROL 上次发布]日期，并且可通过公共交付URL访问，但在Dynamic Media Classic中不显示绿色发布指示器时问题的解决方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：模板编辑器中未显示自定义字体](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45225) | 新文章 | 了解当通过AEM Assets上传和发布的自定义字体未显示在Dynamic Media模板的字体选择下拉列表中，或显示在模板编辑器中的其他名称下时，问题的解决方案。 |
| 2026 年 11 月 | [发布的资源未与AEM as a Cloud Service中的Dynamic Media同步](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44746) | 新文章 | 了解当AEM as a Cloud Service中发布的资产未同步到Dynamic Media，并且资产属性中的Dynamic Media元数据在发布后未更新时，该问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media出现图像同步问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44658) | 新文章 | 了解当上传到AEM 6.5 LTS的图像在计划的同步作业后（通常是在大容量资源移动期间）间歇性地未显示在Dynamic Media (Scene7)中时问题的解决方案。 |
| 2026 年 11 月 | [从AEM中的存储库路径创建和下载内容包](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44933) | 新文章 | 了解当您需要将特定AEM存储库路径中的内容导出为可下载包以将其传输到其他环境或保留时间点副本时，问题的解决方案。 |
| 2026 年 11 月 | [用户在AEM Users控制台中不可见，且无法重新创建，因为&#x200B;*已存在*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45103) | 新文章 | 了解当AEM Users控制台搜索结果中缺少用户帐户，尝试重新创建这些帐户时返回&#x200B;*已存在*&#x200B;错误，并且用户节点仍然存在于`/home/users`下时问题的解决方案。 |
| 2026 年 11 月 | 将Adobe Experience Manager升级到Service Pack 25后，[[!UICONTROL 工具]菜单选项无响应](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45161) | 新文章 | 了解选择[!UICONTROL 工具]菜单选项（如[!UICONTROL Forms]或[!UICONTROL 查看事务报告]）时问题的解决方案，在将AEM升级到Service Pack 25后，即使事务报告仍可通过其直接URL访问，也不会生成响应。 |
| 2026 年 11 月 | 环境升级后[AEM创作实例URL无法访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45257) | 新文章 | 了解在环境升级或基础设施更改后，从各种网络（包括内部网络或远程访问解决方案）无法访问一个或多个AEM创作实例URL时该问题的解决方案。 |
| 2026 年 11 月 | [AEM：由于DAM文件夹权限不足，用户无法上传资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45073) | 新文章 | 了解当仅对`/content/dam`具有读取访问权限的帐户无法在AEM中上传、删除或修改资源，并且[!UICONTROL 添加资源]按钮不可见时问题的解决方案。 |
| 2026 年 11 月 | 在AEM[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45082)中，内容AI 搜索激活返回&#x200B;*403 Forbidden* | 新文章 | 了解当AEM ContentAI 搜索激活或配置失败&#x200B;*HTTP 403 Forbidden*，并且出现&#x200B;*需要有效的实验范围才能访问此实验API*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager：间歇性&#x200B;*无法保存*&#x200B;消息，但已保存更改](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45384) | 新文章 | 了解当您在AEM中编辑和保存内容时，即使更改经常被保留，*无法保存*&#x200B;消息会间歇性显示时的问题的解决方案。 |
| 2026 年 11 月 | [ABAC规则映射到AEM Content Hub中不正确的组](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46378) | 新文章 | 了解当AEM Content Hub中的ABAC规则更改映射到错误的组名称时问题的解决方案，即使您的存储库中存在所需的组。 |
| 2026 年 11 月 | [AEM：对AMCV和AMCVS Cookie的HttpOnly和Secure属性支持](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43952) | 新文章 | 了解当安全评估建议在所有应用程序Cookie上启用Secure和HttpOnly标记时，这个问题的解决方案，您需要知道HttpOnly是否可以应用于Adobe Experience Cloud Identity Service (ECID)设置的AMCV和AMCVS Cookie。 |
| 2026 年 11 月 | [解决Adobe Edge Delivery Services中的规范URL与结尾斜杠重写不匹配的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44961) | 新文章 | 了解当Adobe Edge Delivery Services中的请求在查找`blog/index.md`并返回&#x200B;*HTTP 404*&#x200B;时（当文件不存在时），带结尾斜杠（如`/blog/`）的请求将解析为文件（如`blog.md`）时问题的解决方案。 |
| 2026 年 11 月 | [TIFF文件预览和呈现版本未在Adobe Experience Manager中生成](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44984) | 新文章 | 了解当TIFF （`.tif`或`.tiff`）资源在AEM Assets预览中显示空白页并且未生成其演绎版时，JPG和PNG文件按预期工作时，此问题的解决方案。 |
| 2026 年 11 月 | [*net：：ERR_CONNECTION_RESET*&#x200B;加载通用编辑器CORS库时出错](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44993) | 新文章 | 了解从`https://universal-editor-service.adobe.io/cors.js`加载通用编辑器CORS库脚本时因浏览器中出现&#x200B;*net：：ERR_CONNECTION_RESET*&#x200B;错误而失败的问题解决方案。 |
| 2026 年 11 月 | [AEM操作菜单和富文本编辑器未加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44996) | 新文章 | 了解当侧面和顶部操作菜单以及富文本编辑器(RTE)未在AEM中加载，并且标准创作和编辑操作在生产、暂存和开发环境中不可用时，该问题的解决方案。 |
| 2026 年 11 月 | [PDF选项卡顺序与Adobe Experience Manager中的XDP遍历设置不匹配](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45000) | 新文章 | 了解当从AEM中的XDP模板生成的PDF中的选项卡顺序与XDP中定义的遍历顺序不匹配，并且扁平化、标记的PDF中的键盘导航不遵循XDP字段顺序时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Content Hub：正在解决由于组和组ID不匹配而导致ABAC规则配置错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-49906) | 新文章 | 了解当AEM Content Hub中的ABAC规则配置对于某些用户组成功，但对于其他用户组失败，并出现以下错误时该问题的解决方案：实例的组和组ID不匹配。 |
| 2026 年 11 月 | 安装带有广泛筛选器的包后，[AEM实例无响应](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44927) | 新文章 | 了解当您通过AEM包管理器安装具有广泛的FileVault过滤器的存储库结构包（如`/apps`或`/content/dam`）后，CRX创作和发布实例变得无响应时，以及包管理器保持在&#x200B;*正在安装包……*&#x200B;状态时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中提高Dynamic Media预览性能](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44959) | 新文章 | 了解此问题的解决方案：在AEM中生成新的唯一Dynamic Media预览图像需要几秒钟时间，尤其是生成高分辨率预览或上传的大型插图文件时，而重复请求同一预览URL的速度更快。 |
| 2026 年 11 月 | 在Adobe Experience Manager JEE中访问`/system/console/bundles`时出现[HTTP 404错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44970) | 新文章 | 了解在AEM JEE中访问`/system/console/bundles`时返回&#x200B;*HTTP 404 Not Found*&#x200B;时问题的解决方案，即使应用程序和部署的组件（如Forms、PDFG和Output）继续正常运行。 |
| 2026 年 11 月 | [租赁协议PDF在AEM B2B Commerce中缺少产品说明和序列号](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44973) | 新文章 | 了解当PDF在AEM B2B Commerce站点中的订单工作流后生成的租赁协议缺少产品说明和序列号，并且在文档生成期间不显示错误时，该问题的解决方案。 |
| 2026 年 11 月 | [无响应的AEM Managed Services发布者实例疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44982) | 新文章 | 了解当AEM Managed Services Publisher实例关闭且无法访问、关键控制台和站点无法访问、尝试访问`/system/console/bundles`失败、日志包含重复的OSGi服务错误（如&#x200B;*服务工厂返回null*）时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中管理临时保管库包存档](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45644) | 新文章 | 了解当在AEM实例上发生循环磁盘存储警告警报，并且临时目录达到或超过具有大量大`vaultpack*.zip`文件的严重磁盘使用阈值时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中解决504错误和CPU使用率过高问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44913) | 新文章 | 了解当AEM创作环境中发生&#x200B;*504 Gateway Timeout*&#x200B;错误，并且发布服务器上发生CPU使用率较高时问题的解决方案。 |
| 2026 年 11 月 | [Dispatcher在AEM中不一致地阻止`.children.json`端点](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44951) | 新文章 | 了解当您实施安全增强规则后某些AEM Dispatcher实例使用&#x200B;*HTTP 404*&#x200B;阻止`.children.json`端点，但其他Dispatcher实例允许相同的请求并返回包含内容的HTTP 200时，此问题的解决方案。 |
| 2026 年 11 月 | [解决Adobe Experience Manager中合作伙伴组资源访问的ABAC映射规则问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44957) | 新文章 | 了解当合作伙伴组无法查看或访问通过AEM中的ABAC映射规则分配给他们的已发布资产时，该问题的解决方案。 |
| 2026 年 11 月 | [了解Adobe授权网站中的联系人角色和访问权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44731) | 新文章 | 了解当用户无法在Adobe授权网站中查看或管理其组织的授权帐户的联系人，或对其角色和权限有疑问时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM：尽管拥有镜像权限，创作选项仍然不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44783) | 新文章 | 了解当AEM帐户无法使用创作选项（如[!UICONTROL Configuration]、[!UICONTROL Edit]、[!UICONTROL Copy]和[!UICONTROL Paste]）时问题的解决方案，即使其权限和组成员资格似乎与工作创作帐户的权限和组成员资格匹配。 |
| 2026 年 11 月 | [Adobe Experience Manager中的间歇性页面转出失败疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44897) | 新文章 | 了解当AEM中的页面转出间歇性失败或出现临时延迟，并且转出功能无需手动干预即可恢复正常时问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager资源中的图像处理速度缓慢疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44903) | 新文章 | 了解当图像在AEM资源服务器上处理或加载缓慢，或无法正确显示且没有特定错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [由于缺少启动路径错误，无法将页面添加到AEM MSM翻译作业](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45735) | 新文章 | 了解在将以前翻译的页面添加到AEM MSM翻译作业时遇到的问题的解决方案，该问题会导致错误指示所需的启动路径不存在，同时可以添加新页面。 |
| 2026 年 11 月 | 网络更改后[AEM发布实例前门页面未加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45737) | 新文章 | 了解当网络更改后AEM发布实例的前门页面未在浏览器中加载，并且未显示特定错误消息时的问题的解决方案。 |
| 2026 年 11 月 | [文件夹未在Adobe Experience Manager和Brand Portal之间同步或取消发布](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-42414) | 新文章 | 了解当在AEM中创建的文件夹在Brand Portal中不可见，并且文件夹或其子文件夹无法从Brand Portal取消发布，而发布和取消发布单个资产却可按预期工作时的问题解决方案。 |
| 2026 年 11 月 | [AEM作者在DAM包部署期间无响应](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44710) | 新文章 | 了解当在使用DAM内容部署包期间由于触发了大量DAM更新资源工作流而AEM创作环境暂时无响应时，该问题的解决方案。 |
| 2026 年 11 月 | 内容提升后[组件中缺少图像](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44763) | 新文章 | 了解当内容提升后AEM页面上的多个组件中缺少图像或图像显示为空白时（即使图像之前已正确呈现），该问题的解决方案。 |
| 2026 年 11 月 | [*504网关超时*&#x200B;错误和无响应的发布者](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44840) | 新文章 | 了解当执行资源密集型操作的自定义端点导致AEM Publisher无响应，并且请求返回&#x200B;*504网关超时*&#x200B;错误时问题的解决方案。 |
| 2026 年 11 月 | 在AEM Managed Services中自定义域的[SSL证书采购和安装](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44667) | 新文章 | 了解需要在AEM Managed Services环境中为自定义域及其www子域启用安全HTTPS访问时问题的解决方案。 |
| 2026 年 11 月 | 由于AEM中缺少权限，登录后出现[空白屏幕和HTTP 404错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44694) | 新文章 | 了解当登录后，帐户的一致子集看到空白屏幕而不是AEM主页，并且日志显示`/aem/start.html`和`/sites.html/content`的重复HTTP 404响应时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Managed Services中取消发布后，[资源仍可访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44724) | 新文章 | 了解当AEM Managed Services中的资产在Assets取消发布和计划程序工作流将其标记为未发布并从所有发布实例中删除后，仍可通过其发布URL访问时，该问题的解决方案。 |
| 2026 年 11 月 | [验证AEM发布服务器上已卸载的OSGi捆绑包状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44734) | 新文章 | 了解当您在部署或维护活动后需要验证AEM Publish服务器上是否已卸载或仍安装了哪些OSGi捆绑包时，该问题的解决方案。 |
| 2026 年 11 月 | [解决AEM作者在重新启动后的登录问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44737) | 新文章 | 了解当所有受影响的帐户无法登录到AEM创作环境时，甚至是服务器重新启动后、自定义创作URL返回网关超时或&#x200B;*HTTP 403*&#x200B;错误，或者在输入凭据后身份验证未完成时，此问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media自定义域未在AEM Cloud Manager中上线](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44744) | 新文章 | 了解为AEM Cloud Manager中的Dynamic Media自定义域选择[!UICONTROL 上线]时问题的解决方案，该域不会激活，即使其DNS配置似乎与工作环境匹配也是如此。 |
| 2026 年 11 月 | [对Adobe Experience Manager中`/api/assets`终结点的公共访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44748) | 新文章 | 了解当匿名用户可以访问AEM发布环境上的`/api/assets`端点，并且具有匿名“读取”权限的任何人都可以将DAM文件夹和资产元数据检索为JSON时，该问题的解决方案。 |
| 2026 年 11 月 | [`VersionPurge`作业未按照AEM](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44635)中的预期删除版本 | 新文章 | 了解当AEM中的`VersionPurge`配置了保留期和最大层代数，但在计划维护后未删除预期版本，而`AuditlogPurge`按预期运行时，该问题的解决方案。 |
| 2026 年 11 月 | [内容树未跨AEM Sites环境加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44662) | 新文章 | 了解当内容树未加载并且侧面板在所有AEM Sites环境（甚至在来宾或无痕浏览器窗口中）的编辑器模式下显示空白时问题的解决方案。 |
| 2026 年 11 月 | [AEM Edge函数：解决边缘工作程序部署期间的HTTP 503错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44678) | 新文章 | 了解在使用`aio aem edge-functions deploy`命令部署边缘工作进程时失败并出现&#x200B;*无法部署HTTP 503*&#x200B;错误的问题解决方案，无论要部署什么函数。 |
| 2026 年 11 月 | 在脱机压缩维护期间无法访问[AEM非生产环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44697) | 新文章 | 了解在计划的离线压缩维护时段内无法访问AEM非生产环境，以及登录URL返回不可用响应时，该问题的解决方案。 |
| 2026 年 11 月 | [Assets对AEM Content Hub中的有限访问用户不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44270) | 新文章 | 了解针对以下问题的解决方案：只有Content Hub访问权限的用户在AEM Content Hub Portal中看不到任何资源，而具有较高访问权限的用户则可以看到这些资源，并且不会显示错误消息。 |
| 2026 年 11 月 | [Adobe Experience Manager安全错误修复策略概述](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44516) | 新文章 | 了解当您需要了解Adobe Experience Manager是否具有已发布的正式安全错误修复策略以及已定义的修复时间表，以及Adobe如何传达安全更新和针对AEM的修复指导时，该问题的解决方案。 |
| 2026 年 11 月 | [解决升级后由于AEM查询重载导致的Oak作者性能问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44613) | 新文章 | 了解当升级的AEM Author实例出现间歇性缓慢和频繁停机时（即使最近没有自定义代码更改或批量操作），并且日志包含大量Oak索引遍历警告时，问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中将内容包从Stage Author部署到Production Author](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44673) | 新文章 | 了解当您需要在AEM中将最终内容从暂存创作环境移动到生产创作环境，而无需将其复制到其他环境时，该问题的解决方案。 |
| 2026 年 11 月 | [对AEM Managed Services Publish实例上的CPU使用量过高和连接中断进行故障排除](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44865) | 新文章 | 了解当一个或多个AEM Managed Services Publish实例上CPU使用量突然激增、连接暂时丢失或响应延迟，以及请求日志显示并发处理计数急剧增加而没有外部流量显着增加时，此问题的解决方案。 |
| 2026 年 11 月 | 具有CA配置的第三方 [!DNL wcm.io] 配置编辑器的[AEM支持边界](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44870) | 新文章 | 了解当您使用开源[!DNL wcm.io]配置编辑器在AEM中编辑上下文感知配置（CA配置）时问题的解决方案，并且您对Adobe的支持或与此外部工具相关的问题的保修范围存在疑问。 |
| 2026 年 11 月 | [AEM Managed Services：由于自定义捆绑包激活顺序而解析空白的Publisher页面](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45319) | 新文章 | 了解当AEM Managed Services Publisher登录和内容页面在重新启动后显示为空白，而创作环境正确呈现页面，且所有网络请求返回“HTTP 200确定”时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM创作无法启动，因为repoinit *ConstraintViolationException*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45337) | 新文章 | 了解当您部署新的repoinit脚本后，AEM创作实例无法启动时的问题的解决方案，该脚本在没有匹配属性定义的情况下在存储库节点上设置属性，并且日志显示&#x200B;*ConstraintViolationException*&#x200B;错误。 |
| 2026 年 11 月 | [在Adobe Experience Manager中仅编辑页面时发布引用的资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45355) | 新文章 | 了解在发布已编辑的AEM页面时也会发布引用的资产（例如图像）时问题的解决方案，即使资产本身没有发生更改也是如此。 |
| 2026 年 11 月 | [在Adobe Experience Manager中诊断和优化复制队列延迟](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44585) | 新文章 | 了解当本地AEM中的复制队列长时间保持[!UICONTROL 活动]或[!UICONTROL 已阻止]状态，并且队列长度在批量发布后未按预期耗尽时问题的解决方案。 |
| 2026 年 11 月 | [AEM：正在解决从外部应用程序注销重定向期间的超时错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45188) | 新文章 | 了解当用户注销外部应用程序后收到超时错误而不是重定向到预期的AEM页面时该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中批量复制内容片段期间解决HTTP 504错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45194) | 新文章 | 了解当AEM中的webhook驱动的内容片段复制或更新失败并出现&#x200B;*HTTP 504*&#x200B;错误（如&#x200B;*ServiceUnreachableIOException：获取响应状态504*，偶尔出现&#x200B;*SocketTimeoutException：读取超时*&#x200B;错误）时的问题的解决方案。 |
| 2026 年 11 月 | [AEM Publisher在操作系统修补后返回500个错误和不满意的组件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45211) | 新文章 | 了解当AEM Publisher实例在操作系统打补丁后保持联机，但多个OSGi组件处于&#x200B;*不满意*&#x200B;状态，并且页面无法正确呈现时出现&#x200B;*HTTP 500*&#x200B;错误时的问题的解决方案。 |
| 2026 年 11 月 | [AEM ContentHub筛选器创建卡在排队状态或消失](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45220) | 新文章 | 了解当AEM Content Hub中的新筛选器保持排队状态，然后在未创建的情况下消失时，阻止设置访问控制规则或资源筛选，该问题的解决方案。 |
| 2026 年 11 月 | 服务终止后[从Adobe Admin Console中删除AEM Managed Services](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44527) | 新文章 | 了解当合同结束后在Adobe Admin Console中的[!UICONTROL Products]下仍显示AEM Managed Services产品卡，并且删除所有关联的用户和组不会删除它时，该问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager创作环境中的登录失败疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44552) | 新文章 | 了解当AEM创作环境不可访问，并且登录屏幕显示错误，指出用户名和密码不匹配时，问题的解决方案。 |
| 2026 年 11 月 | 由于配置文件命名错误，[SAML身份验证失败和500错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44569) | 新文章 | 了解当用户通过身份提供程序登录后重定向回`/saml_login`端点并显示&#x200B;*500*&#x200B;错误，并且AEM Managed Services Publish实例上的SAML身份验证失败时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM本地：处理临时文件和磁盘空间问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44587) | 新文章 | 了解当大量临时文件（如`filevault*.zip`、`vaultpack*.zip`和`java_pid*.hprof`）在本地AEM服务器上的Java临时目录中累积并占用操作系统根驱动器上的磁盘空间时，该问题的解决方案。 |
| 2026 年 11 月 | 针对文件大小和附件计数的[AEM PDF合并限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45024) | 新文章 | 了解当您需要了解PDF或JPEG的数量限制以及最终PDF的总大小限制时，以及AEM合并生成的多个PDF且每个附件最大为10 MB时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：下载MOV文件，而不是通过CDN链接流式传输](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45038) | 新文章 | 了解在访问发布到AEM Dynamic Media的`.mov`视频的基本资源CDN URL时，当Dynamic Media生成的MP4演绎版URL内联流时，提示下载文件而不是播放视频时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：未对映射组外的用户强制执行ABAC策略](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-49493) | 新文章 | 了解当非在ABAC规则配置中引用的任何组成员的用户仍然可以在AEM as a Cloud Service的Content Hub中查看图像并且不显示错误消息时，问题的解决方案。 |
| 2026 年 11 月 | [解决AEM Managed Services中Dispatcher断开连接后的HTTP 502错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44221) | 新文章 | 了解当通过AEM Managed Services中的应用程序网关路由的请求返回&#x200B;*HTTP 502错误网关*&#x200B;错误，并且Dispatcher在自动修补操作系统后未接收传入请求时，该问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media智能裁剪呈现无法在Adobe Experience Manager中加载或编辑](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44227) | 新文章 | 了解当AEM中的Dynamic Media智能裁剪演绎版可见但无法在AMS管理的、AEM as a Cloud Service或内部部署环境中加载或打开以进行编辑时问题的解决方案。 |
| 2026 年 11 月 | 由于AEM中的Dispatcher缓存，[部署后出现过时的内容](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44234) | 新文章 | 了解当部署后最近的代码或内容更改不可见，并且AEM为特定路径（如`/etc.clientlibs/`或`/content/your-site/`）提供过期内容时问题的解决方案。 |
| 2026 年 11 月 | [[!DNL Azure AD] 组角色更改未同步到Adobe Experience Manager](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44239) | 新文章 | 了解当[!DNL Azure AD]中更新的组分配未反映在AEM中，并且在Adobe Admin Console中停止和重新启动同步不会更新组成员身份时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Author中大量转出时，CPU使用率高且速度慢](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44274) | 新文章 | 了解当AEM创作环境中的CPU利用率在大型转出期间跨多个内核高达90%，系统速度减慢，并且线程转储显示大多数线程处于等待状态时，问题的解决方案。 |
| 2026 年 11 月 | [解决AEM Stage Author和Publish实例返回空白响应或变得不可用的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44299) | 新文章 | 了解当AEM Stage Author或Publish实例不可用，Publish URL返回空白或无法访问的响应，并且实例显示为活动状态但不提供内容时，此问题的解决方案。 |
| 2026 年 11 月 | AEM Edge Delivery Services源日志中的[`cli_ip`字段填充包含 [!DNL Akamai] CDN](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44328) | 新文章 | 了解AEM Edge Delivery Services源日志中的`cli_ip`字段包含中介服务（如[!DNL Akamai]、[!DNL New Relic]或[!DNL Amazon]）的IP地址而不是最终用户设备时问题的解决方案。 |
| 2026 年 11 月 | AEM 6.5 LTS中的[JVM栈大小和默认JVM参数](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44351) | 新文章 | 了解当您需要确定在[!DNL Java] 17或21上为AEM 6.5 LTS推荐的JVM栈大小以及定义了默认JVM参数时，该问题的解决方案。 |
| 2026 年 11 月 | [无法在Adobe Experience Manager中编辑或保存内容片段](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44437) | 新文章 | 了解当AEM中的内容片段无法编辑或保存、编辑选项缺失或保存时返回&#x200B;*无法创建片段的新版本*&#x200B;错误时的问题的解决方案。 |
| 2026 年 11 月 | [Federated ID用户无法在AEM Content Hub中查看已批准的资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44442) | 新文章 | 了解当分配给正确产品配置文件的Federated ID用户可以访问AEM Assets Content Hub，但无法查看批准的资源，并且显示&#x200B;*批准要从AEM Assets分发的资源*&#x200B;消息时，问题的解决方案。 |
| 2026 年 11 月 | 在页面编辑器中未加载[AEM侧面板会阻止创作新组件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44444) | 新文章 | 了解当AEM页面编辑器中的侧面板未加载、作者无法添加新组件或查看内容树，并且浏览器控制台显示有关读取未定义的`querySelector`属性的[!DNL JavaScript]错误时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM：由于缺少运行模式，未生成Scene7 Dynamic Media元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44510) | 新文章 | 了解当在AEM LTS中没有为使用Scene7 Dynamic Media配置上传的图像生成元数据，并且活动运行模式中缺少`dynamicmedia_scene7`运行模式时，问题的解决方案。 |
| 2026 年 11 月 | [解决因环境版本不匹配而阻止的AEM Managed Services部署](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44648) | 新文章 | 了解当部署到一个AEM Managed Services环境被与共享同一管道的其他环境在版本上不匹配，并且发行版分支不支持旧版本时问题的解决方案。 |
| 2026 年 11 月 | [Edge Delivery Services：阻止在技术内容中处理图标快捷方式](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53128) | 新文章 | 了解当Edge Delivery Services用图标范围替换`:word:`格式的文本（如`:dns:`或`:ldap:`）并加载`/icons/word.svg`时，以及当SVG不存在时原始文本消失时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Guides编辑器中编辑宽表2.0](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53285) | 新文章 | 了解在AEM Guides编辑器2.0中宽表内容被截断且难以编辑时，因为编辑器不允许像编辑器1.0那样扩大页面所导致问题的解决方案。 |
| 2026 年 11 月 | [阻止在Adobe Experience Manager中将引用的内容一起发布](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44873) | 新文章 | 了解在AEM中发布页面时，该问题的解决方案会自动包含引用的内容，如图像或链接的组件，您希望阻止出现这种包含情况。 |
| 2026 年 11 月 | [容器字段标签在通用编辑器中的深色主题中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44261) | 新文章 | 了解当通用编辑器中可折叠字段组的容器字段标签以黑色文本显示，并启用了[!UICONTROL 深色]主题时，而其他字段类型的标签转换为浅色时，这个问题的解决方案。 |
| 2026 年 11 月 | [AEM Scene7无效API间歇性地失败，出现XML分析错误30000](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44347) | 新文章 | 了解当AEM `s7-flush-agent`触发的Scene7失效API调用间歇性地失败并出现XML分析错误30000，并且刷新代理队列被阻止时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Content Hub搜索未返回部分值的结果](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44199) | 新文章 | 了解在搜索AEM Content Hub时，如果搜索部分值（例如部分资源标识符）未返回任何结果，而完整值返回预期资源，该问题的解决方案。 |
| 2026 年 11 月 | [制表符选择为带有包装的制表符的AEM组件对话框中的对齐错误加下划线](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44413) | 新文章 | 了解当单击带有折叠选项卡的AEM组件对话框顶部行的选项卡时，该问题的解决方案，该选项卡会在底部行的其他选项卡下显示选择下划线。 |
| 2026 年 11 月 | 在Adobe Experience Manager中部署[CDN配置失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44130) | 新文章 | 了解当CDN配置更改无法通过Cloud Manager中的Edge Delivery管道部署并且Cloud Manager不显示特定错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides Web Editor工具栏自定义支持状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44134) | 新文章 | 了解当您通过`ui_config.json`和文件夹配置文件配置将自定义按钮添加到AEM Guides Web编辑器工具栏时，这个问题的解决方案，并且您需要知道此自定义在版本2502 (5.0)及更高版本中是否受支持。 |
| 2026 年 11 月 | 在AEM中发布后[解决`.aem.live` URL上的404错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44219) | 新文章 | 了解在AEM Edge Delivery Services中发布的页面在`.aem.live` URL上返回&#x200B;*404“未找到”*&#x200B;错误时问题的解决方案，即使发布似乎已成功完成。 |
| 2026 年 11 月 | [无法在AEM Brand Portal中自定义访问过期消息](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-47701) | 新文章 | 了解当您需要在AEM Brand Portal的`TestTenantAccess.html`页面上修改访问过期消息并向表单或类似资源添加超链接时问题的解决方案。 |
| 2026 年 11 月 | [安装后AEM Observability Insights中未显示任何数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-48305) | 新文章 | 了解在AEM生产服务器上安装可观察性分析后，可观察性分析UI不显示创作、发布或Dispatcher环境相关信息的问题的解决方案。 |
| 2026 年 11 月 | [由于AEM](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43693)中的FSClassLoader *FileNotFoundException*，站点页面图标缺失 | 新文章 | 了解当站点页面图标未显示在本地AEM创作实例中，并且错误日志报告已编译JSP类的&#x200B;*FileNotFoundException*&#x200B;时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中处理大型SAML声明和组成员资格同步](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43695) | 新文章 | 了解当SAML声明包含大量组成员资格和角色，并且身份验证后AEM中缺少某些组成员资格和角色，没有明确错误消息或截断警告时问题的解决方案。 |
| 2026 年 11 月 | [由于AEM中的CDN缓存，生产站点上的更新延迟](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43898) | 新文章 | 了解当发布的页面更改和更新的重定向未立即出现在AEM生产网站上，并且用户继续接收旧版本时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager内部部署的大规模资源迁移期间限制内容传输工具并发](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44009) | 新文章 | 了解当与其他进程一起运行内容传输工具时该问题的解决方案，它会加载本地AEM服务器并影响调度程序和工作流，并且您希望限制该工具使用的线程。 |
| 2026 年 11 月 | [内容片段更新未反映在AEM中的CDN端点上](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44110) | 新文章 | 了解当您在AEM中发布或更新内容片段后，CDN提供的内容API端点返回过期内容，同时直接通过Dispatcher或源提供最新内容时，该问题的解决方案。 |
| 2026 年 11 月 | 复制多个大型节点时，[AEM内容集复制工具失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44162) | 新文章 | 了解当AEM内容集复制工具在一次操作中复制多个大型节点失败，并且即使导出成功完成，导入目标也停止时，该问题的解决方案。 |
| 2026 年 11 月 | [解决Adobe Experience Manager暂存环境中过时的内容显示问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44175) | 新文章 | 了解当AEM暂存环境在最近的更新后显示已过时的内容，并且最近的内容更改不可见时的问题的解决方案。 |
| 2026 年 11 月 | [启用Dynamic Media Scene7后，AEM 6.5.25中的视频预览为空白](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44177) | 新文章 | 了解当AEM 6.5.25中视频资源的[!UICONTROL 资源详细信息]页面上的[!UICONTROL 内容]窗格为空时，启用Dynamic Media Scene7运行模式且资源未同步到Scene7时，即使资源及其演绎版有效，该问题的解决方案。 |
| 2026 年 11 月 | [AEM创作实例不可用，原因是&#x200B;*OutOfMemoryError*&#x200B;和自动重新启动](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44057) | 新文章 | 了解当AEM创作实例变得不可访问，用户看到错误页面（如`error.html`），并通过标准创作URL或SSO尝试登录失败时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms Designer中的中文字符粗体样式不一致](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44037) | 新文章 | 了解当AEM Forms Designer的PDF预览中的中文字符呈现不一致时（仅第一个字母为粗体、整个单词为纯体或整个单词为粗体）这个问题的解决方案。 |
| 2026 年 11 月 | 在AEM 6.5[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44156)中，TarMK冷备用同步因 [!DNL Netty] 资源泄漏错误而失败 | 新文章 | 了解当AEM 6.5 SP13及更早版本中的TarMK冷备用同步失败，主创作`error.log`包含[!DNL Netty] `ResourceLeakDetector`错误，并且失败与大型Blob传输和超时同时存在时的问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5的安全编码和开发准则](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43900) | 新文章 | 了解当开发团队需要AEM 6.5应用程序开发的安全编码标准、最佳实践和核对清单时，该问题的解决方案。 |
| 2026 年 11 月 | [额外用户选项显示在AEM工作流的[!UICONTROL 下一步]下拉列表中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44453) | 新文章 | 了解当AEM 6.5工作流的[!UICONTROL 完成工作项]对话框中的[!UICONTROL 下一步]下拉菜单显示作为已配置参与者组的直接成员的个人帐户时问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager 6.5[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44904)中，Dynamic Media资源停留在&#x200B;*正在处理*&#x200B;状态 | 新文章 | 了解当上传到启用了Dynamic Media的AEM 6.5 LTS的资源保持[!UICONTROL 正在处理]状态，并且未生成预览、缩略图和呈现版本时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5到AEM as a Cloud Service的迁移： [!DNL JUnit] 测试和内容卷要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44681) | 新文章 | 了解当您计划从AEM 6.5迁移到AEM as a Cloud Service时问题的解决方案，并需要了解Cloud Manager代码质量检查强制执行的单元测试期望以及如何评估您的生产内容量。 |
| 2026 年 11 月 | [相关的资源关系在Adobe Experience Manager Content Hub中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45164) | 新文章 | 了解当相关或捆绑的资源关系在AEM Assets中可见，但在批准后在Content Hub中不可见，并且Content Hub不提供用于查看或搜索这些关系的UI选项时，问题的解决方案。 |
| 2026 年 11 月 | [Assets在Adobe Experience Manager中停滞在处理循环](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45944) | 新文章 | 了解当新上传或重新处理的AEM资源仍处于处理状态，并且在集成系统（如[!DNL Drupal]或Content Hub）中不可用时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets中的Dynamic Media发布失败或挂起](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44471) | 新文章 | 了解当无法将资产从AEM Assets发布到Dynamic Media、发布对话框无限期加载并且清除浏览器缓存后发布仅工作一次时的问题解决方案。 |
| 2026 年 11 月 | [文件夹删除失败，无法在AEM Assets中访问文件夹](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44772) | 新文章 | 了解当您在AEM Assets中无法删除大文件夹，并且该文件夹保留在存储库中，但在Assets界面中变得空白或无法访问时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：使用`indexTag`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45657)的搜索结果排序和性能 | 新文章 | 了解当AEM Assets搜索结果不按带有`orderby`和`orderby.sort`参数的最新项先排序，并且使用`indexTag`时搜索速度较慢时问题的解决方案。 |
| 2026 年 11 月 | [报告以前从AEM Assets中的其他文件夹发布的NFNI文件夹中的资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45672) | 新文章 | 了解这个问题的解决方案，当您需要识别AEM Assets中NFNI文件夹内以前从其他文件夹发布的资源时，标准报表不会在资源移动后跟踪以前的文件夹路径。 |
| 2026 年 11 月 | 针对具有MongoMK和NFS的AEM Assets Author群集的[栈大小分配建议](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45674) | 新文章 | 了解在需要为使用MongoMK （[!DNL MongoDB]副本集）和高内存节点上的外部NFS文件数据存储的本地AEM Assets创作群集确定最佳JVM栈大小时该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：由于自定义工作流启动器，HTML文件上传速度缓慢](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44799) | 新文章 | 了解当您将约500 KB的HTML文件上传到AEM Assets时需要几个小时才能完成，并且不会显示错误消息时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中根据多个许可证到期日期自动执行资产到期操作](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44718) | 新文章 | 了解当您需要根据多个许可证到期日期（如型号、音乐和股票许可证）中的最早日期在AEM Assets中强制实施资产到期时，而标准`pur:expirationDate`字段控制到期时的问题的解决方案。 |
| 2026 年 11 月 | [解决自定义AEM审核日志工具中缺少筛选器和导出不完整的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44619) | 新文章 | 了解当自定义AEM审核日志工具中缺少特定于国家/地区的筛选器选项，并且导出的日志不包含选定日期范围内的所有记录时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Asset Selector： `aem-tier=delivery`无法使用文件夹浏览](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45341) | 新文章 | 了解当配置了`aem-tier=delivery`的AEM资产选择器不显示文件夹结构，并且作者只能通过搜索或标记找到资产时，该问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media视频无法呈现，因为缺少大文件投放支持](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44287) | 新文章 | 了解当AEM Assets中的主Dynamic Media视频演绎版无法在其暂存和生产中的交付URL处呈现错误时，同一视频演绎版的低分辨率演绎版成功呈现时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets视图：[!UICONTROL 发布]按钮可见，但由于缺少权限而未发布资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44883) | 新文章 | 了解当用户在AEM Assets视图中看到[!UICONTROL 发布]按钮而没有发布的后端权限，并且资产在使用时未发布时，该问题的解决方案。 |
| 2026 年 11 月 | [捆绑资源搜索返回&#x200B;*在AEM Asset Studio中未找到资源*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44138) | 新文章 | 了解在Asset Studio中搜索捆绑资源时（例如，由UPC搜索），在您将自定义Oak索引迁移到AEM as a Cloud Service中的简化索引管理后，返回&#x200B;*未找到资源*&#x200B;问题的解决方案。 |
| 2026 年 11 月 | 当修订创建被拒绝时，[AEM Launch促销活动不会更新“生产”页面](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44055) | 新文章 | 了解提升AEM Launch时，解决该问题的方法不会更新特定用户或组的相应生产页面，并且创作日志包含&#x200B;*AccessDeniedException*&#x200B;和&#x200B;*LaunchException*&#x200B;错误。 |
| 2026 年 11 月 | [RFID元数据虚URL未在AEM Assets中解析](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44017) | 新文章 | 了解当使用AEM Assets中的RFID元数据字段的虚URL无法解决，而使用资源ID模式的URL继续工作时的问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Dynamic Media Open API中未检测到或交付描述子资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43704) | 新文章 | 了解当已批准视频资源的字幕文件在AEM Assets中经过处理和批准，但未在带有OpenAPI播放器的Dynamic Media中显示时，问题的解决方案。 |
| 2026 年 11 月 | [改进AEM Dynamic Media VideoViewer中屏幕捕获和文本的模糊视频播放](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43714) | 新文章 | 了解当AEM Dynamic Media视频查看器在多个设备上播放带屏幕捕获的高质量视频和文本播放模糊时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets和Content Hub预览失败，因为Dynamic Media投放URL存在基于IP的限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44011) | 新文章 | 了解当AEM Assets视图不显示缩略图和演绎版，并且Content Hub资源预览无法通过对Dynamic Media投放URL的基于IP的限制正确加载时问题的解决方案。 |
| 2026 年 11 月 | 由于缺少包依赖项，[AEM Cloud Manager部署因&#x200B;*DEPLOY_FAILED_BAD_PACKAGES*&#x200B;而失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44907) | 新文章 | 了解在AEM Cloud Manager管道执行期间部署到暂存或生产环境失败并出现&#x200B;*DEPLOY_FAILED_BAD_PACKAGES*&#x200B;错误时该问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允许列表弹出窗口出现在屏幕外](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45093) | 新文章 | 了解当AEM Cloud Manager中的IP允许列表弹出窗口部分出现在浏览器视区之外，并且无法向允许列表添加或从中删除IP地址时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Manager生成映像步骤因过期而失败 [!DNL Docker] 基本映像](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45003) | 新文章 | 了解当为`ui.tests` ([!DNL Cypress])模块生成[!DNL Docker]映像时，AEM Cloud Manager管道在[!UICONTROL 生成映像]步骤中失败，并且安装在`apt`更新和安装命令中失败时，该问题的解决方案。 |
| 2026 年 11 月 | 推送到Cloud Manager Git时[出现间歇性HTTP 429错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45015) | 新文章 | 了解当自动化管道在向Cloud Manager Git推送大量提交时间歇性地失败，并且出现错误消息&#x200B;*请求的URL返回错误： 429*。 |
| 2026 年 11 月 | [未在Cloud Manager中部署预构建的AEM包](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43622) | 新文章 | 了解在Cloud Manager部署后仅安装`ui.content`包且未安装依赖包（如`ui.apps`）时，即使生成管道成功完成该问题的解决方案。 |
| 2026 年 11 月 | 在生产部署后[AEM Cloud Manager UAT管道无法启动](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44876) | 新文章 | 了解当AEM Cloud Manager UAT管道在生产部署后不久无法启动，并显示&#x200B;*错误*&#x200B;状态且所有步骤均处于[!UICONTROL 未启动]状态时的问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允许列表[!UICONTROL 编辑]部分未显示所有IP地址](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45203) | 新文章 | 了解当AEM Cloud Manager中的命名IP允许列表的[!UICONTROL Edit]部分只显示前一个或两个IP地址，并且您无法滚动访问完整列表时问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager Cloud Manager中审批生产部署期间的[体验审核步骤行为](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44512) | 新文章 | 了解当体验审核步骤在AEM Cloud Manager中的生产部署期间保持运行数小时，并且[!UICONTROL 生产审批]选项可用时的问题的解决方案。 |
| 2026 年 11 月 | [解决Adobe Cloud Manager管道卡在待审批上的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44859) | 新文章 | 了解当Adobe Cloud Manager管道执行仍处于挂起状态时(因为它们需要在某些阶段（如[!UICONTROL 部署到暂存环境]）或在生产部署之前)手动审批此问题的解决方案。 |
| 2026 年 11 月 | [解决AEM Cloud Manager管道中的 [!DNL Java] 版本生成失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44825) | 新文章 | 了解当AEM Cloud Manager管道生成步骤因无法识别的[!DNL Java]版本而失败，并且日志显示`.cloudmanager/java-version`文件不包含可识别的值，因此管道默认为[!DNL Java] 8时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Cloud Manager中不可见的环境[!UICONTROL 计划概述]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44827) | 新文章 | 了解当您在AEM Cloud Manager中选择程序后，环境部分为空，并且无法触发管道构建或访问特定于环境的功能时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Cloud Manager中为非生产管道完成配置电子邮件通知](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44416) | 新文章 | 了解针对成功的非生产管道完成（例如AEM Cloud Manager中的QA或暂存）需要电子邮件通知时问题的解决方案，该功能仅为生产管道事件提供内置电子邮件通知。 |
| 2026 年 11 月 | [自适应Forms在AEM Forms中显示自定义区域设置的未定义消息](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45087) | 新文章 | 了解当AEM Forms自适应Forms显示`undefined`而不是自定义区域设置的预期运行时消息（例如，显示或隐藏字段时）而英语区域设置显示预期消息时问题的解决方案。 |
| 2026 年 11 月 | [正在解析&#x200B;*在AEM 6.5 SP25更新期间由于磁盘空间不足而发生无法配置核心*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43764) | 新文章 | 了解当更新[!DNL Windows]上的AEM 6.5 SP25失败，出现&#x200B;*无法配置核心*&#x200B;错误以及更新日志报告磁盘空间不足的`ALC-LCM-010-100`错误时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms：解决因配置名称不匹配而导致的Adobe Sign提交失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45006) | 新文章 | 了解当AEM Forms与Adobe Sign集成提交的内容在Target环境中失败，并且错误指示无法找到表单引用的Adobe Sign配置时问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms：正在解决 [!DNL Power Automate] 集成](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44929)的502错误 | 新文章 | 了解在生产环境中提交已发布的AEM表单时问题的解决方案。当同一表单在“预览”或“创作”环境中成功提交时，返回一个&#x200B;*502*&#x200B;错误，并且错误日志引用[!DNL Power Automate]集成的过期刷新令牌。 |
| 2026 年 11 月 | [在Adobe Forms Designer中断后编辑XFA表单](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44944) | 新文章 | 了解当使用Adobe Forms Designer创建的XFA表单的PDF文档中的下拉菜单或其他字段无法编辑时，问题的解决方案，因为Adobe Acrobat不允许编辑XFA表单结构。 |
| 2026 年 11 月 | [AEM Forms：解决由于包卡在[!UICONTROL 已安装]状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45719)中而导致LCA存档创建失败的问题 | 新文章 | 了解当从本地AEM Forms JEE中的Workbench创建LCA存档失败、多个包处于[!UICONTROL 已安装]状态并且为Forms服务返回&#x200B;*HTTP 500*&#x200B;错误时，此问题的解决方案。 |
| 2026 年 11 月 | 在AEM Forms中生成带有附件的记录文档期间，[表单提交失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44465) | 新文章 | 了解在提交带有文件附件的AEM Forms自适应表单时断断续续地失败，并且日志显示&#x200B;*AMASNS00002 — 当提交包含大型、损坏、格式错误或不支持的附件时，无法执行DDX*&#x200B;错误。 |
| 2026 年 11 月 | [解决&#x200B;*筛选器状态：在JDK11升级后，AEM Forms JEE SP18中出现“已拒绝”*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44785) | 新文章 | 了解当服务器启动期间发生&#x200B;*过滤器状态： REJECTED*&#x200B;错误或在JDK11升级后在AEM Forms JEE SP18中运行Configuration Manager，并且无法继续执行[!UICONTROL 准备DSC部署]等步骤时问题的解决方案。 |
| 2026 年 11 月 | [安全扫描程序标记AEM Forms中的a [!DNL jQuery Mobile] XSS漏洞](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44324) | 新文章 | 了解当安全扫描程序在AEM Forms中的`/etc.clientlibs/fd/af/runtime/clientlibs/guideRuntime.min.js`中检测到[!DNL jQuery Mobile] 1.4.1并报告XSS漏洞时该问题的解决方案。 |
| 2026 年 11 月 | 在远程会话中断后，[AEM Forms安装卡在数据源配置中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45198) | 新文章 | 了解当网络或远程会话故障中断[!DNL JBoss EAP]上的AEM Forms JEE安装，并且重新运行Configuration Manager卡在数据源配置中时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms JEE 6.5.25和6.5.26终止支持和扩展支持选项](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45223) | 新文章 | 了解在您需要有关AEM Forms JEE 6.5.25和6.5.26支持终止和扩展支持选项的信息以进行升级计划时问题的解决方案。 |
| 2026 年 11 月 | 带有片段的自适应Forms中未强制[[!DNL reCAPTCHA] 验证](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44322) | 新文章 | 了解当后端接受带有无效、缺失或篡改[!DNL reCAPTCHA]令牌的AEM Forms自适应表单提交，并且该表单将[!DNL reCAPTCHA]与自适应表单片段一起使用时问题的解决方案。 |
| 2026 年 11 月 | [解决AEM Forms JEE中由于临时目录磁盘空间耗尽而导致定位器崩溃的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44500) | 新文章 | 了解在集群AEM Forms JEE安装中的高容量批处理期间，当临时文档存储目录填满并耗尽磁盘空间以及定位器崩溃时，该问题的解决方案。 |
| 2026 年 11 月 | 当文件夹名称包含空格时，[AEM Forms [!DNL SharePoint] 提交失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44306) | 新文章 | 了解当AEM Forms提交到[!DNL SharePoint]文档库失败，在路径&#x200B;*中出现* 502内部服务器错误&#x200B;*和*&#x200B;非法字符时，该问题的解决方案，因为文件夹路径包含空格或特殊字符。 |
| 2026 年 11 月 | 升级到 [!DNL Java] 21[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44046)后，AEM Forms通信管理中出现书信呈现和代理UI问题 | 新文章 | 了解当创建通信界面中的信件预览为空，并且代理UI在升级到[!DNL Java] 21后无法在AEM 6.5 LTS上的AEM Forms通信管理中加载时问题的解决方案。 |
| 2026 年 11 月 | [Adobe Designer 6.5中的安装错误疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44051) | 新文章 | 了解当[!DNL Windows]上的独立AEM Forms Designer 6.5安装未完成、安装程序显示错误或回滚，或者Designer在安装后无法启动时，此问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms Designer 6.5安装失败，因为缺少 [!DNL Visual C++] 可再分发软件或未完成卸载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44053) | 新文章 | 了解当[!DNL Windows]上的AEM Forms Designer 6.5安装失败、出现与`FileSystemBrowser.dll`相关的错误并且难以找到正确的安装程序包时问题的解决方案。 |
| 2026 年 11 月 | [AEM Sites：由于安全更改，无法添加组件或打开侧面板](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45159) | 新文章 | 了解当作者无法将组件添加到AEM Sites页面、页面编辑器侧面板未打开以及在页面初始化期间发生[!DNL JavaScript]错误时问题的解决方案。 |
| 2026 年 11 月 | 在AEM Sites中切换语言后，[[!UICONTROL 发布页面]函数消失](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44849) | 新文章 | 了解问题的解决方案，当您使用AEM Sites中的语言导航组件切换到其他语言后，[!UICONTROL 发布页面]函数不再出现在左边栏中。 |
| 2026 年 11 月 | [AEM Sites： [!UICONTROL 切换侧面板]未显示且无法添加组件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45043) | 新文章 | 了解当AEM Sites页面编辑器中的[!UICONTROL 切换侧面板]不显示任何内容，并且组件无法添加到页面时问题的解决方案。 |
| 2026 年 11 月 | [AEM Sites：自定义内容块组件中存在空白和图像样式问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44856) | 新文章 | 了解当已发布的AEM Sites页面中的图像下方出现意外空白，图像边框半径样式缺失，以及图像或内容块放置得太靠近相邻内容时，此问题的解决方案。 |
| 2026 年 11 月 | [AEM Sites中的激活工作流卡住且收件箱通知缺失](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44039) | 新文章 | 了解当AEM Sites激活工作流（如激活请求、删除请求或资源元数据更新）在步骤1中卡住，并且用户不会收到收件箱通知以继续这些操作时，问题的解决方案。 |
| 2026 年 11 月 | [解决AEM 6.5](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44899)中的资源查找器内容片段过滤器性能问题 | 新文章 | 了解在AEM 6.5 LTS SP2的资源查找器中过滤内容片段速度缓慢或返回HTTP 500错误（声明查询读取或遍历超过100,000个节点）时问题的解决方案。 |
| 2026 年 11 月 | [InDesign资源缩略图在AEM LTS SP2](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44729)中处理时卡住 | 新文章 | 了解当AEM LTS SP2中的InDesign资源不生成缩略图并保持处理状态，并且工作流在媒体提取步骤失败并出现&#x200B;*com.adobe.granite.workflow.WorkflowException： java.lang.NullPointerException*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM核心折叠组件重新排序和删除操作不适用于新项目](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44572) | 新文章 | 了解当在AEM核心折叠组件对话框中重新排序或删除新项目的选项无法按预期发挥作用，并且浏览器控制台中未显示任何错误时，问题的解决方案。 |
| 2026 年 11 月 | [解决AEM 6.5 LTS迁移后的ACE策略排序问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45036) | 新文章 | 了解当正确权限组中的作者无法访问从以前版本迁移过的AEM 6.5 LTS创作实例上的`/content/projects`时，由于`everyone`的拒绝ACE出现在自定义允许条目之后，该问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5智能标记配置未发布，因为缺少`jcr:content`节点](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44189) | 新文章 | 了解在升级到AEM 6.5 LTS SP2后，智能标记配置节点未通过工作流发布，版本创建失败并且父节点缺少`jcr:content`子节点时问题的解决方案。 |
| 2026 年 11 月 |  [!DNL Java] 17和21[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44353)上AEM 6.5 LTS的JVM垃圾收藏集参数 | 新文章 | 了解将AEM 6.5 LTS升级为在[!DNL Java] 17或21上运行以及来自[!DNL Java] 8的`-XX:+UseConcMarkSweepGC`选项已弃用且不受支持时问题的解决方案。 |
| 2026 年 11 月 | 环境迁移后[AEM发布清单文件作业运行时间比预期长](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45660) | 新文章 | 了解当AEM 6.5 LTS中的计划发布清单文件作业在迁移到新环境后运行超过其预期完成时间，并且日志引用不可用端点或资源传输失败时，问题的解决方案。 |
| 2026 年 11 月 | 当Configuration Manager未使用提升的权限运行时，[AEM [!DNL JBoss] LTS SP2安装因缺少JAR文件而失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45681) | 新文章 | 了解当AEM [!DNL JBoss] LTS SP2安装失败并缺少JAR文件时问题的解决方案，因为Configuration Manager在运行时没有管理员或root权限。 |
| 2026 年 11 月 | [AEM Forms 6.5.0 LTS SP2：在32位 [!DNL Linux] EAR包](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45683)中不存在`adobe-XMLForm.war` | 新文章 | 了解当使用Configuration Manager为AEM Forms 6.5.0 LTS SP2生成的本机EAR文件拆分WAR文件，因此32位EAR缺少`adobe-XMLForm.war`，而64位EAR缺少`adobe-ConvertPdf.war`时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms 6.5： SP2 (SP25)](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45207)中引入了WSDL身份验证要求 | 新文章 | 了解在未通过身份验证访问FormService WSDL或其他SOAP和WSDL端点时，在升级到AEM Forms 6.5 LTS SP2 (SP25)后返回身份验证提示或&#x200B;*HTTP 401未授权*&#x200B;错误时问题的解决方案。 |
| 2026 年 11 月 | 对AEM 6.5 LTS的[RHEL 9.x平台支持](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44064) | 新文章 | 了解在您需要确认AEM 6.5 LTS是否支持RHEL 9.x、AEM Forms加载项所需的操作系统依赖项以及是否支持从AEM 6.5.22升级时问题的解决方案。 |
| 2026 年 11 月 | [AEM LTS SP1空闲时的高内存使用率 [!DNL Linux]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44073) | 新文章 | 了解在运行AEM LTS SP1 (Forms OSGi)的[!DNL Linux]服务器上即使没有活动，内存使用率也始终保持在80-84%的高水平时问题的解决方案。 |
| 2026 年 11 月 | [Apache Sling线程池和主servlet设置的AEM 6.5 LTS默认值和建议值](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44361) | 新文章 | 了解在需要确认AEM 6.5 LTS中Apache Sling默认线程池、每个请求的主Servlet调用以及事件线程池队列大小的默认值时问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS中的默认日志轮换、保留和日志级别设置](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44363) | 新文章 | 了解在您需要确认AEM 6.5 LTS中的默认日志轮换计划、保留的日志文件计数和全局日志级别时问题的解决方案。 |
| 2026 年 11 月 | [旧版RTE自定义在新的AEM内容片段编辑器中不起作用](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44756) | 新文章 | 了解当旧版自定义RTE插件在当前的AEM内容片段编辑器中不起作用，并且您需要将自定义按钮添加到RTE工具栏或应用自定义排版、HTML元素或CSS类时，问题的解决方案。 |
| 2026 年 11 月 | [已发布引用的内容，尽管已在AEM中复制“拒绝”权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44843) | 新文章 | 了解当AEM as a Cloud Service中的[!UICONTROL 发布包含引用的配置]发布引用的配置、模板或内容节点时（即使您对这些节点具有复制“拒绝”权限），该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Edge Delivery Services中为[静态资源提供gzip压缩，尽管有`Accept-Encoding: identity`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44977) | 新文章 | 了解当AEM Edge Delivery Services返回静态资源（例如[!DNL JavaScript]或CSS文件）并进行gzip压缩时（即使请求指定了`Accept-Encoding: identity`），以及需要未压缩资源的下游系统失败时，该问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中同步期间解决工作流运行时模型持久性故障](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45153) | 新文章 | 了解在AEM as a Cloud Service的AEM工作流模型编辑器中同步工作流模型时问题的解决方案，同步时显示&#x200B;*工作流运行时模型持久性失败*，并且无法同步受影响的工作流模型。 |
| 2026 年 11 月 | [AEM Sites页面编辑器左侧面板在编辑模式下不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45157) | 新文章 | 了解当包含[!UICONTROL 组件]、[!UICONTROL Assets]和[!UICONTROL 内容树]的左侧面板在多个环境的AEM Sites页面编辑器中在编辑模式下不可见（即使在您刷新页面之后）时，问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service部署期间[解决DAM映像配置文件节点上的&#x200B;*ConstraintViolationException*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45241) | 新文章 | 了解当Cloud Manager部署管道在AEM as a Cloud Service中安装内容包期间失败，并且日志显示DAM图像配置文件节点存在&#x200B;*javax.jcr.nodetype.ConstraintViolationException：未找到匹配的节点定义*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service管道中的转换阶段故障疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45251) | 新文章 | 了解当AEM as a Cloud Service生产管道执行在转换阶段失败，没有特定错误代码或栈栈跟踪，并且阻止生产版本时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：发布环境缺少管理员产品配置文件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45255) | 新文章 | 了解当创作环境存在但发布环境在AEM as a Cloud Service中缺少AEM管理员产品配置文件，因此用户无法映射到查看受限制的`/home/users`节点的权限时问题的解决方案。 |
| 2026 年 11 月 | [来自第三方集成和用户分配的数据泄露](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44938) | 新文章 | 了解问题的解决方案，在您需要调查向Adobe Admin Console中的AEM访问组新增的第三方集成和用户分配是否授予了对AEM内容的意外访问权限时。 |
| 2026 年 11 月 | [AEM as a Cloud Service：在资源选择对话框中启用搜索](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45026) | 新文章 | 了解当AEM as a Cloud Service中的[!UICONTROL Select路径]对话框仅允许您在选择DAM资源时按文件夹导航，并且不提供搜索字段时问题的解决方案。 |
| 2026 年 11 月 | Pod重新启动期间[迁移脚本失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45033) | 新文章 | 了解当AEM as a Cloud Service中的批量内容迁移脚本在数小时后因&#x200B;*javax.jcr.RepositoryException：由于会话终止*&#x200B;错误导致存储库不可用，并且在迁移时段内发生pod重新启动时问题的解决方案。 |
| 2026 年 11 月 | [迁移到简化的索引管理](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45075) | 新文章 | 了解当迁移到AEM as a Cloud Service中的简化索引管理期间旧版索引定义保留在代码库中、`diff.index/.content.xml`中缺少所需条目或在`/oak:index`上而不是`/oak:index/diff.index`上设置筛选规则时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中发布资产之前强制实施所需的元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45077) | 新文章 | 了解针对以下问题的解决方案：在AEM Assets元数据架构中根据需要配置了描述等元数据字段，但AEM仍允许上传和发布缺少所需元数据的资源。 |
| 2026 年 11 月 | 在AEM创作环境中，[浏览器选项卡名称在 [!DNL Chrome] 中显示不正确](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45138) | 新文章 | 了解当[!DNL Chrome]中的浏览器选项卡名称不显示生产和开发中AEM创作环境的预期页面标题时问题的解决方案。 |
| 2026 年 11 月 | [AEM Sites：内容树和编辑面板未在创作环境中打开](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45142) | 新文章 | 了解在AEM Sites创作环境中为页面选择[!UICONTROL 编辑]时问题的解决方案，它会打开一个空白的“编辑”面板，并且内容树不会按预期打开。 |
| 2026 年 11 月 | [AEM as a Cloud Service：配置更改后未加载页面编辑器和创作面板](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45308) | 新文章 | 了解在配置更改后，页面编辑器和左侧创作面板未在AEM as a Cloud Service中加载，且作者无法添加或修改组件时，该问题的解决方案。 |
| 2026 年 11 月 | [解决高成本标记引用请求中AEM as a Cloud Service创作速度缓慢的问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45316) | 新文章 | 了解当AEM as a Cloud Service创作环境变得非常缓慢，页面加载时间达到30秒或更长时间时，由于多次请求标记引用屏幕中的标记应用于许多页面或资源，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Sites中确认版本标签](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45390) | 新文章 | 了解问题的解决方案，当不知道如何确认哪个标签分配给AEM Sites中的内容版本，或版本信息在不同部署中显示不同时。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中，创作环境较慢且Pod不正常](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46401) | 新文章 | 了解当您可以间歇性登录到AEM as a Cloud Service创作环境，但页面通常无法加载、网络请求保持挂起状态，以及资产后处理不完整时的问题解决方案。 |
| 2026 年 11 月 | [ABAC规则未限制对Dynamic Media Open API URL中机密资产的访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53356) | 新文章 | 了解当在AEM as a Cloud Service中配置ABAC规则后，在Dynamic Media中使用OpenAPI的受限资源URL在没有ABAC投放令牌或所需的组成员身份的情况下仍可访问时，问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中域上线期间调查HTTP 403错误峰值](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45028) | 新文章 | 了解当域上线期间AEM as a Cloud Service发布层上出现&#x200B;*HTTP 403*&#x200B;错误间歇性尖峰，并且监视工具不提供URL级别详细信息时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager 6.5](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45099)中优化大批量计划发布激活的吞吐量 | 新文章 | 了解当在内部部署AEM 6.5创作实例上完成大量计划发布激活（如2,000个项目）需要很长时间，并且复制吞吐量降至每分钟只有几个项目时，问题的解决方案。 |
| 2026 年 11 月 | [对缓慢或无响应的AEM as a Cloud Service生产创作环境进行故障排除](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45106) | 新文章 | 了解当AEM as a Cloud Service生产创作环境严重缓慢或无响应、页面不加载或返回内部错误、创作pod反复重新启动或显示不正常状态时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由于请求大小限制，Asset Compute无法生成PNG呈现版本](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45396) | 新文章 | 了解针对以下问题的解决方案：上传到AEM as a Cloud Service DAM文件夹的PNG资源保持在`PREPROCESSING`状态，不生成演绎版，并且Asset Compute微服务返回格式错误的HTTP响应。 |
| 2026 年 11 月 | 在AEMaaCS[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46929)中，Assets卡在&#x200B;*工作流*&#x200B;状态中 | 新文章 | 了解当上传到AEM as a Cloud Service的资源在多个DAM文件夹中保持工作流程&#x200B;*中*&#x200B;状态，并且重新处理它们未完成处理时，问题的解决方案。 |
| 2026 年 11 月 | [在AEM Content Hub中，受限用户收到拒绝访问错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-49119) | 新文章 | 了解当您以受限用户产品配置文件成员身份打开AEM Content Hub，而管理员可以将其打开时收到&#x200B;*访问被拒绝*&#x200B;错误时问题的解决方案。 |
| 2026 年 11 月 | 配置ABAC规则后，[Assets在Content Hub中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53151) | 新文章 | 了解当受影响的ABAC组的成员在AEM Assets as a Cloud Service中登录到Content Hub，但资源网格为空或仅显示部分预期资源且没有错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：慢版本时间线和HTTP 500版本预览](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43758) | 新文章 | 了解当AEM as a Cloud Service Sites控制台中的版本时间线加载非常慢，并且预览历史版本失败并出现&#x200B;*无法预览版本*&#x200B;消息时的问题的解决方案。 |
| 2026 年 11 月 | AEM Dispatcher中的[默认值和建议值`/statfileslevel`和`/gracePeriod`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44369) | 新文章 | 了解当您需要确认AEM Dispatcher中`/statfileslevel`和`/gracePeriod`参数的默认值和建议的最小值时问题的解决方案，以及它们与缓存失效的关系。 |
| 2026 年 11 月 | [AEM as a Cloud Service：在配置浏览器中创建新配置时出错](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44987) | 新文章 | 了解在AEM as a Cloud Service的配置浏览器中创建配置时问题的解决方案，显示&#x200B;*创建新配置时出错*，即使有时配置已成功创建。 |
| 2026 年 11 月 | 使用OpenAPI在Dynamic Media中进行ABAC限制的资产投放的[404响应](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-51542) | 新文章 | 了解当使用OpenAPI的Dynamic Media中受限制资产的投放请求返回&#x200B;*404 Not Found*，并且仅错误无法区分授权拒绝与不可用或错误寻址的资产时的问题的解决方案。 |
| 2026 年 11 月 | [内容顾问配置值不可用于外部应用程序](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44789) | 新文章 | 了解当您无法通过与Content Advisor集成的外部应用程序对用户进行身份验证或浏览AEM资源时，因为所需的IMS配置值不可用，该问题的解决方案。 |
| 2026 年 11 月 | AEMaaCS中的内容引用构件中缺少[资产上传选项](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44949) | 新文章 | 了解当AEM as a Cloud Service内容片段编辑器的内容引用小组件中缺少资产上传选项，并且无法通过它上传PDF或图像时问题的解决方案。 |
| 2026 年 11 月 | [缓解AEM as a Cloud Service表单上的垃圾邮件提交](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44967) | 新文章 | 了解当垃圾邮件提交继续在公共AEM as a Cloud Service表单端点上时（即使配置了CDN速率限制规则，因为每个客户端IP都保持在阈值以下）问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中进行产品功能测试期间解决HTTP 500错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44980) | 新文章 | 了解当Cloud Manager管道在AEM as a Cloud Service中的产品功能测试期间失败，并且自动测试从创作和发布中返回持久的&#x200B;*HTTP 500*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：正在解决升级后 [!DNL Groovy] 控制台脚本执行权限错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45639) | 新文章 | 了解在AEM as a Cloud Service中升级[!DNL Groovy]控制台后执行任何[!DNL Groovy]脚本时问题的解决方案，会返回一个错误，指出您无权在[!DNL Groovy]控制台中运行脚本。 |
| 2026 年 11 月 | [AEM as a Cloud Service：内容片段自动保存和必填字段](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45640) | 新文章 | 了解当AEM as a Cloud Service中的内容片段自动保存，即使必填字段（如`name`）未填写并且下游系统使用不完整的片段时，问题的解决方案。 |
| 2026 年 11 月 | [缓解AEM as a Cloud Service中的自动流量激增](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45642) | 新文章 | 了解当自动流量激增导致AEM as a Cloud Service生产环境暂时无响应、访问验证或身份验证请求备份且用户无法访问产品页面时问题的解决方案。 |
| 2026 年 11 月 | [如何获取 [!DNL New Relic] 与Adobe Experience Manager as a Cloud Service集成的支持](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45651) | 新文章 | 了解当您在AEM as a Cloud Service中访问或配置[!DNL New Relic]监视或者集成相关问题时问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中处理和存储AEM核心组件表单提交的PII的最佳实践](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44854) | 新文章 | 了解在迁移到AEM as a Cloud Service并需要替换旧版工作流（用于将AEM核心组件表单提交的PII存储在JCR存储库中）时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的延迟资源图像处理疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44922) | 新文章 | 了解当AEM as a Cloud Service中上传的图像在特定时间范围内间歇性地保持[!UICONTROL 处理]状态10-15分钟而不是通常的30-60秒时问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中为域配置 [!DNL Akamai] CDN](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44924) | 新文章 | 了解当您需要为AEM as a Cloud Service中的特定域配置自定义CDN（例如[!DNL Akamai]），而其他域继续使用Adobe管理的CDN时，该问题的解决方案。 |
| 2026 年 11 月 | 由于缺少服务用户[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44947)，AEM Cloud Manager部署在`PREPARE_CONTENT`期间失败 | 新文章 | 了解当Cloud Manager管道在[!UICONTROL 部署到开发环境]期间失败，`PREPARE_CONTENT`任务超出允许的执行时间且&#x200B;*ERROR_TASK_TIMEOUT*&#x200B;时（因为存储库初始化引用缺少的服务用户）问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： `selectionTier`设置不限制资源选取器端点](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45008) | 新文章 | 了解当投放存储库端点仍然出现在使用`selectionTier=["author"]`配置的AEM as a Cloud Service内容片段编辑器资源选取器中，并且从中选择资源会保留基于UUID的引用时，该问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager中创作时[意外的登录重定向](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45019) | 新文章 | 了解当在AEM中创作页面时，特定用户帐户意外地被重定向到登录页面，并在身份验证后返回编辑页面时问题的解决方案。 |
| 2026 年 11 月 | 超过360天的日期[AEM下载报表显示[!UICONTROL 无数据]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45070) | 新文章 | 了解当下载过去超过360天的报表会在AEM as a Cloud Service中显示[!UICONTROL 无数据]（即使发生了下载），而同期的其他报表则会返回数据时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中启用视频字幕生成和翻译并排除其故障](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45691) | 新文章 | 了解在启用视频字幕生成和翻译后，AEM as a Cloud Service中视频资源的资源属性中缺少[!UICONTROL 字幕]和[!UICONTROL 声道]选项卡时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Author中诊断间歇性滞后和UI冻结](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45701) | 新文章 | 了解当AEM as a Cloud Service创作环境中的多个作者在不同页面和工作区出现间歇性滞后、UI冻结和页面加载失败时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service MSM：组合标准转出操作和`targetActivate`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45704) | 新文章 | 了解当您希望AEM as a Cloud Service中的MSM转出运行标准同步操作并在修改源内容时自动发布Live Copy时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中发布后，预览或内部应用程序链接未在本机应用程序中打开页面](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45714) | 新文章 | 了解当从AEM as a Cloud Service中的测试或沙盒内容发布的页面的预览或内部应用程序URL在本机应用程序中无法正确打开页面，而页面在Web浏览器中运行时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中将BYOM与动态内容片段集成](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45727) | 新文章 | 了解通过API交付的动态内容片段在前端应用程序中无法按预期显示，并且集成返回的HTML需要重大代码更改时问题的解决方案。 |
| 2026 年 11 月 | [正在还原Adobe Experience Manager Assets中缺少的区域设置文件夹和`jcr:content`属性](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44700) | 新文章 | 了解当某些AEM Assets缺少所需的区域设置文件夹，区域设置特定属性的`jcr:content`节点中不存在，并且本地化工作流不处理区域设置时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中为内容顾问和交付层配置用户访问权限，但不具有Content Hub访问权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44703) | 新文章 | 了解当您需要用户通过AEM as a Cloud Service中的内容顾问或交付层使用资源而不访问Content Hub门户时，该问题的解决方案。 |
| 2026 年 11 月 | [未经授权访问AEM as a Cloud Service Dispatcher中的`/graphql/execute.json`端点](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44798) | 新文章 | 了解当AEM as a Cloud Service Dispatcher中的`/graphql/execute.json`端点及其后缀变量未经授权即可访问时的问题解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中使用文件夹API](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45581) | 新文章 | 了解当您需要使用AEM as a Cloud Service中的文件夹API与文件夹结构交互时问题的解决方案，并验证它涵盖了哪些端点。 |
| 2026 年 11 月 | [AEM as a Cloud Service： *您在开发沙盒中无权访问该实例*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44280) | 新文章 | 了解当所有用户（包括管理员）都被重定向到带有&#x200B;*的AEM仪表板时，当他们访问AEM as a Cloud Service开发沙盒环境时出现“您无权访问实例*”错误，该问题的解决方案。 |
| 2026 年 11 月 | [在被 [!DNL Imperva] 机器人保护阻止时，允许Adobe Edge Delivery Services媒体提取器访问DAM资源](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44705) | 新文章 | 了解当[!DNL Imperva]机器人保护阻止从Edge Delivery Services媒体提取器向`/content/dam/*`下的资源发出请求，且提取器收到机器人质询、验证码页面或&#x200B;*HTTP 401未授权*&#x200B;响应时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM前端管道 [!DNL Node.js] 版本选择和验证](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53299) | 新文章 | 了解在AEM前端管道中指定打补丁的[!DNL Node.js]版本（如22.23.4）时导致生成失败（对版本26.x、24.x和22.x进行[!DNL Node.js]次安全更新后）问题的解决方案。 |
| 2026 年 11 月 | [音频播放图标不会更改AEM 6.5.22 Assets卡片视图中的状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44720) | 新文章 | 了解当AEM 6.5.22 Assets控制台卡片视图中的音频文件的播放图标在播放开始后未更改状态，并且用户无法从UI暂停或停止音频时，此问题的解决方案。 |
| 2026 年 11 月 | [IMS同步的组出现在AEM Assets中，尽管只分配了Sites和Forms](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44722) | 新文章 | 了解当IMS同步的组出现在AEM Assets环境中且成员计数不同时（即使该组仅分配给Sites和Forms程序中的产品配置文件），该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：前端管道配置未复制到发布](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44766) | 新文章 | 了解当用于生成静态资源URL的配置节点存在于Author上，但在AEM as a Cloud Service中进行前端管道部署后在Publish上缺失，因此无法正确解析静态资源URL时问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中进行内容复制期间解决BND-500未知的命名空间前缀错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43666) | 新文章 | 了解当AEM as a Cloud Service中的内容复制在导出期间失败，且在源存储库中未注册的命名空间前缀出现&#x200B;*BND-500：导出请求中的命名空间前缀未知*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中[计划程序和电子邮件处理停止](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44663) | 新文章 | 了解当大多数AEM as a Cloud Service功能不可用或降级、调度程序作业排队而不处理，以及导出报告和电子邮件调度程序无法运行时的问题解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：拆分合并的管道后增加了部署持续时间](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45593) | 新文章 | 了解当您将组合部署管道拆分为单独的非生产和生产管道后，AEM as a Cloud Service中的端到端发布总持续时间增加时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：管理Developer Console访问权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45600) | 新文章 | 了解当仅具有Cloud Manager开发人员角色的开发人员失去对AEM Developer Console中的包、配置、组件和服务访问权限时，除非他们是AEM Users或AEM Administrators产品配置文件的成员，否则问题的解决方案。 |
| 2026 年 11 月 | 在AEMaaCS中迁移或清理后缺少[Assets](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43998) | 新文章 | 了解当迁移或清理操作后在AEM as a Cloud Service DAM中找不到之前上传的资源，并且资源活动日志显示上传、编辑和删除事件时，该问题的解决方案。 |
| 2026 年 11 月 | [卡住的MSM语言副本工作流导致AEM as a Cloud Service中的页面加载间歇性变慢](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44604) | 新文章 | 了解在AEM as a Cloud Service Sites编辑器中加载页面速度间歇性缓慢、对话框显示无限旋转图，并且某些作者的保存操作偶尔会失败并出现&#x200B;*HTTP 409冲突*&#x200B;时，此问题的解决方案。 |
| 2026 年 11 月 | [作者无法在Sites创作面板中添加或查看组件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44650) | 新文章 | 了解当AEM as a Cloud Service Sites编辑器中的左侧面板为空，[!UICONTROL +]按钮不起作用，并且作者无法添加或查看组件时问题的解决方案。 |
| 2026 年 11 月 | [Cloud Manager管道在部署期间似乎卡住](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44652) | 新文章 | 了解当AEM as a Cloud Service中的Cloud Manager管道执行数小时保持在[!UICONTROL 正在运行]状态，并且创作pod多次重新启动且未稳定到就绪状态时，问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中克隆或备份生产环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44675) | 新文章 | 了解当您想要在主要部署之前对AEM as a Cloud Service生产创作和发布环境进行预防性备份或克隆，并且没有直接的自服务克隆选项时，该问题的解决方案。 |
| 2026 年 11 月 | [防止AEM as a Cloud Service中断进行恶意扫描和自定义404逻辑](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44691) | 新文章 | 了解当AEM as a Cloud Service发布层完全站点中断、CPU使用率过高、线程耗尽以及发生意外服务重新启动时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：栈栈跟踪未捕获为 [!DNL New Relic]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45321)中的多行条目 | 新文章 | 了解当AEM as a Cloud Service日志转发到[!DNL New Relic]发送错误事件，但[!DNL Java]栈栈跟踪仅显示为单行消息而不是多行条目时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service Developer Console不显示OSGi配置或环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45323) | 新文章 | 了解当AEM as a Cloud Service Developer Console不显示OSGi配置、捆绑包或环境，并且控制台选项无响应且无错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中导入CRX包后恢复已删除的DAM文件夹](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45329) | 新文章 | 了解当在AEM中导入CRX包后立即删除DAM路径下的文件夹及其内容，并且在包安装期间不报告错误时该问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides：解决&#x200B;*无法保存文件*&#x200B;错误，因为`fmdita.configmanager`文件夹被排除](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45331) | 新文章 | 了解这个问题的解决方案，当用户可以在启用了`fmdita.configmanager`的AEM Guides中创建新主题，但无法保存内容，并且显示&#x200B;*无法保存文件*&#x200B;错误时。 |
| 2026 年 11 月 | [解决Adobe Edge Delivery Services中的自定义域的HTTP 500错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45339) | 新文章 | 了解当通过AEM Edge Delivery Services的CDN配置的自定义域在每次请求时都返回&#x200B;*HTTP 500*&#x200B;错误并带有空响应正文，而默认域提供内容时，该问题的解决方案。 |
| 2026 年 11 月 | [使用 [!DNL Azure Key Vault]在AEM as a Cloud Service中管理应用程序密钥](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45352) | 新文章 | 了解当您需要将AEM as a Cloud Service应用程序密钥存储在[!DNL Azure Key Vault]中而不是Cloud Manager环境变量中，并且没有内置连接器时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中的HTTPS日志转发审核期间，[管道部署失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44295) | 新文章 | 了解如何解决在AEM as a Cloud Service中部署日志转发配置时Cloud Manager管道失败的问题，并且日志摄取端点间歇性地为凭据审核ping返回503错误。 |
| 2026 年 11 月 | 由于AEM Cloud Service中的自定义Granite UI叠加，[[!UICONTROL 工具]菜单选项未加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44610) | 新文章 | 了解当[!UICONTROL 工具]菜单选项（如[!UICONTROL 工作流]、[!UICONTROL 站点]和[!UICONTROL Assets]）可见，但在所有AEM as a Cloud Service创作实例中选择时未加载时问题的解决方案。 |
| 2026 年 11 月 | [迁移后出现翻译不一致和启动访问问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44633) | 新文章 | 了解在将翻译结果从本地AEM迁移到AEM as a Cloud Service后不一致，[!UICONTROL 工具] > [!UICONTROL 启动项]显示&#x200B;*意外错误：看起来我们的服务存在一些问题。* 消息。 |
| 2026 年 11 月 | [部署自定义AEM Asset Compute工作程序， [!DNL FFmpeg] 超过Adobe I/O Runtime大小限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45215) | 新文章 | 了解在部署自定义AEM Asset Compute Worker时由于操作包超出22 MB压缩大小限制并且仅所需的[!DNL FFmpeg]二进制文件大于限制而导致问题的解决方案。 |
| 2026 年 11 月 | [管理AEM as a Cloud Service作业队列中的大量待处理作业](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45221) | 新文章 | 了解当AEM as a Cloud Service作业队列路径下出现大量待处理作业，并且系统之间的同步被延迟或阻止时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： [!DNL Splunk] 日志转发因TLS证书过期而失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45230) | 新文章 | 了解当特定时间戳后配置的[!DNL Splunk]索引中未显示新的AEM as a Cloud Service日志事件，并且使用同一HEC端点的所有环境的日志转发停止时，此问题的解决方案。 |
| 2026 年 11 月 | [具有AEM Edge Delivery Services的 [!DNL Imperva] CDN或WAF的可支持性](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45357) | 新文章 | 了解当您考虑将[!DNL Imperva]作为CDN或Web应用程序防火墙(WAF)放在生产AEM Edge Delivery Services站点前面时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service访问令牌有效期](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45359) | 新文章 | 了解当安全合规性要求来自AEM as a Cloud Service服务凭据的访问令牌在默认的24小时（如30分钟或1小时）内有效时问题的解决方案。 |
| 2026 年 11 月 | [自定义servlet导致AEM as a Cloud Service中的内容请求增加](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44289) | 新文章 | 了解当AEM as a Cloud Service中的自定义servlet端点出现在内容请求报表中，并且内容请求计数突然增加时（因为servlet返回200 OK而不是最多301个响应）问题的解决方案。 |
| 2026 年 11 月 | [由于“连接的Assets”配置，Adobe Experience Manager中的Dynamic Media无法正常工作](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44292) | 新文章 | 了解上传的资源未摄取到AEM as a Cloud Service中的Dynamic Media公司中，并跳过Dynamic Media上传和重新处理时（即使Dynamic Media云配置显示为已连接），该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的管道产品测试失败，出现HTTP 409错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44320) | 新文章 | 了解在使用HTTP 409而不是201创建`/conf/test-site`时Cloud Manager `productTest`步骤失败，并且Author错误日志包含&#x200B;*javax.jcr.nodetype.ConstraintViolationException：没有可用的默认节点类型*&#x200B;时问题的解决方案。 |
| 2026 年 11 月 | 预览层[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44581)上的网站内容出现404错误 | 新文章 | 了解当AEM as a Cloud Service预览层上的站点内容请求针对未经身份验证的用户返回&#x200B;*404*&#x200B;错误，而发布层上的相同内容可访问时，该问题的解决方案。 |
| 2026 年 11 月 | [Timeout和连接拒绝了AEM as a Cloud Service域的警报](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44637) | 新文章 | 了解当外部监控服务报告AEM as a Cloud Service域超时或连接被拒绝警报，并且探测器在警报窗口期间未收到HTTP响应时，该问题的解决方案。 |
| 2026 年 11 月 | [访问AEMaaCS升级的安全评估和漏洞报告](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-51512) | 新文章 | 了解在您需要访问AEM as a Cloud Service升级的安全评估和漏洞报告时该问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中自动迁移页面模板和组件重构](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-42663) | 新文章 | 了解当您需要在AEM as a Cloud Service中的多个页面之间更新页面模板或移动组件，并且手动迁移对于大型内容卷不切实际，这个问题的解决方案。 |
| 2026 年 11 月 | Adobe Experience Manager中的[通用编辑器为没有发布权限的用户显示误导性的发布成功消息](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43592) | 新文章 | 了解当没有`crx:replicate`权限的用户可以在通用编辑器中选择[!UICONTROL 发布]并看到一条消息，指出发布已成功启动，但内容未发布，此问题的解决方案。 |
| 2026 年 11 月 | [AEM Screens计划电子邮件警报在失败投放后的延迟时间发送](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43956) | 新文章 | 了解当重试的AEM Screens计划电子邮件警报导致在延迟时间而不是最初配置的时间发送后续每日警报时问题的解决方案。 |
| 2026 年 11 月 | [调查AEM as a Cloud Service API集成缺少的OAuth作用域](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44049) | 新文章 | 了解AEM as a Cloud Service API集成因授权或缺少范围错误而失败时问题的解决方案，因为其访问令牌缺少所需的范围，例如`aem.folders`或`aem.assets.author`。 |
| 2026 年 11 月 | [自定义元数据属性未出现在Adobe Experience Manager as a Cloud Service的内容顾问资源详细信息面板中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44148) | 新文章 | 了解通过`infoPopoverMap`配置的自定义元数据属性未显示在AEM as a Cloud Service的内容审查程序资源详细信息面板中，且自定义元数据表单仅显示在创作环境中时问题的解决方案。 |
| 2026 年 11 月 | [资产演绎版错误在AEM Cloud Service环境中持续存在](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44151) | 新文章 | 了解当AEM as a Cloud Service创作或发布环境报告多个无法解释的暂时性错误以及资产演绎版处理失败时问题的解决方案。 |
| 2026 年 11 月 | 在AEM Assets中，[收藏集页面加载缓慢或失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44154) | 新文章 | 了解当AEM Assets收藏集页面加载速度非常慢，或者为非管理员用户显示无休止的旋转图标或空白屏幕时，管理员不受影响的问题解决方案。 |
| 2026 年 11 月 | AEM RDE包部署期间的&#x200B;[*AuthenticationFailed*&#x200B;错误在7%](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44181)处停止 | 新文章 | 了解当AEM RDE包部署在上传期间在7%处停止，并且错误消息包含&#x200B;*AuthenticationFailed*，状态代码为&#x200B;*403*&#x200B;时问题的解决方案。 |
| 2026 年 11 月 | Cloud Manager程序中的[AEM Guides加载项可用性](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44187) | 新文章 | 了解当AEM Guides加载项仅针对一个Cloud Manager项目出现，而不针对同一组织中的另一个项目出现时，问题的解决方案。 |
| 2026 年 11 月 | [请求时间点生产克隆以在Adobe Experience Manager as a Cloud Service中恢复内容](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44195) | 新文章 | 了解当AEM as a Cloud Service生产环境中缺少DAM资源等关键内容，并且您需要时间点快照来进行选择性内容恢复时，该问题的解决方案。 |
| 2026 年 11 月 | [无扩展URL重定向到AEM as a Cloud Service中的内部域](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44276) | 新文章 | 了解在访问AEM as a Cloud Service中的自定义域URL时，如果`.html` URL保留在自定义域上，而无扩展名（如`/en/example-page`）会重定向到内部域上的同一路径，该问题的解决方案。 |
| 2026 年 11 月 | [[!UICONTROL 验证您的身份]提示阻止共享的Adobe ID对AEM的访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44278) | 新文章 | 了解当使用共享Adobe ID登录到AEM的用户收到[!UICONTROL 验证您的身份]提示时，以及无权访问共享邮箱的用户无法检索验证代码时问题的解决方案。 |
| 2026 年 11 月 | [SAML 2.0 SP元数据在AEM as a Cloud Service](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44283)中不可用作URL或XML文件 | 新文章 | 了解当您的身份提供程序要求AEM的SAML 2.0 SP元数据作为URL或XML文件以作为信赖方载入AEM as a Cloud Service，但并未生成SP元数据URL或文件时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44285)中，从 [!DNL Jenkins] 到 [!DNL GitHub Actions] 的CDN缓存清除自动化迁移 | 新文章 | 了解当您需要将AEM as a Cloud Service的CDN缓存清除自动化从[!DNL Jenkins]迁移到[!DNL GitHub Actions]并且无法检索存储为掩盖[!DNL Jenkins]凭据的现有清除密钥时问题的解决方案。 |
| 2026 年 11 月 | [AEMaaCS中的恶意软件检测和上传限制控制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44337) | 新文章 | 了解当您需要明确可用的恶意软件检测和上传限制控制以防止在AEM as a Cloud Service Assets中的资产摄取期间出现恶意文件时，该问题的解决方案。 |
| 2026 年 11 月 | 未通过OAuth集成触发[AEM as a Cloud Service事件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44454) | 新文章 | 了解当测试事件从Adobe Developer Console到达webhook端点时问题的解决方案，但AEM as a Cloud Service中的实际页面发布或取消发布操作不会触发事件，并且日志显示有关`exchange_jwt`范围的错误。 |
| 2026 年 11 月 | 由于AEM强制，[列入允许列表编辑器侧面板无法加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44502) | 新文章 | 了解当AEM编辑器侧面板（包括资产选取器和页面树）在AEM as a Cloud Service创作环境中加载失败，并且通过`ProxyResolveServlet`的Unified Shell代理解析失败时，该问题的解决方案。 |
| 2026 年 11 月 | [在Brand Portal中仍然存在时还原Adobe Experience Manager中缺少的资源文件夹](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44506) | 新文章 | 了解当之前在AEM中可用的资源文件夹丢失或无法访问，而相同的文件夹和资源在Brand Portal中保持可见时，问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：支持通过 [!DNL NerdGraph]/NRQL API导出指标](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45050)的状态 | 新文章 | 了解当您要通过[!DNL NerdGraph]或NRQL API从AEM as a Cloud Service的Adobe管理的[!DNL New Relic]帐户导出APM和JVM指标（如Apdex、响应时间和吞吐量）时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：确认2026.09版本的部署时间表](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45055) | 新文章 | 了解在需要确认AEM as a Cloud Service 2026.09版本的部署日期以计划测试该版本中包含的修复时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： [!UICONTROL 保存并关闭]按钮在旧版内容片段编辑器中无响应](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45060) | 新文章 | 了解当AEM as a Cloud Service中旧版内容片段编辑器中的[!UICONTROL 保存并关闭]按钮无响应，单击它们不会保存更改或显示任何消息时，问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： IP允许列表UI不允许更改](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45066) | 新文章 | 了解问题的解决方案，当AEM as a Cloud Service Cloud Manager中的IP允许列表UI不允许您在现有列表中添加或删除IP地址，并且UI对于这些操作似乎无响应时。 |
| 2026 年 11 月 | 在AEM as a Cloud Service部署期间未安装[包](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45068) | 新文章 | 了解在AEM as a Cloud Service Publish实例上安装但不在创作实例上安装包时问题的解决方案，即使管道执行标记为成功。 |
| 2026 年 11 月 | [部署更改未反映在AEMaaCS RDE中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44144) | 新文章 | 了解当AEM as a Cloud Service RDE部署历史记录显示已成功完成，但在重置后首次部署后所做的更改未反映在创作实例中时问题的解决方案。 |
| 2026 年 11 月 | 来自AEM 6.5中旧版本的[存储库膨胀](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44367) | 新文章 | 了解当AEM 6.5 LTS存储库随着旧版本的积累而过度增长时，因为默认情况下在Day CQ WCM版本管理器OSGi配置中禁用版本清除，该问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager as a Cloud Service中发布后，[Assets间歇性地从Dynamic Media中消失](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44879) | 新文章 | 了解当从AEM as a Cloud Service间歇性发布的资源在Dynamic Media中不可见，并且搜索这些资源时，即使它们以前可用，也不会返回任何结果时问题的解决方案。 |
| 2026 年 11 月 | [AEM Sites：由于CDN缓存失效，在二进制交换后智能裁剪图像更新延迟](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43595) | 新文章 | 了解当更新的智能裁剪演绎版在二进制交换和发布后数小时内未显示在AEM Sites页面上，甚至在CDN缓存失效后也无法显示时，该问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Managed CDN中支持[基于国家/地区的挑战/[!DNL Fastly]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43932) | 新文章 | 了解当您需要通过Adobe托管的CDN ([!DNL Fastly])向特定国家/地区的请求发起交互式或非交互式挑战（例如CAPTCHA或浏览器挑战）时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEMaaCS中发布内容片段时出现[500错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44142) | 新文章 | 了解在AEM Cloud Sites中使用新编辑器发布内容片段时，当从经典Screens中[!UICONTROL 管理发布]和[!UICONTROL 快速发布]工作时，返回有关无法创建工作流包的500错误。 |
| 2026 年 11 月 | 由于`ORG`和`SITE`值不正确，[在`tools.aem.live`上验证失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44801) | 新文章 | 了解当`tools.aem.live`上的项目身份验证失败，输入`ORG`和`SITE`值后仪表板未加载，并且出现&#x200B;*未找到网址*&#x200B;的网页错误时，此问题的解决方案。 |
| 2026 年 11 月 | [缓解Adobe Experience Manager as a Cloud Service中的分号路径操作](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44806) | 新文章 | 了解当路径中带有分号（如`/content/dam.children.json;foo=bar.css`）的HTTP请求在AEM as a Cloud Service中被CDN、Dispatcher和AEM以不同的方式解释时，并绕过基于扩展或基于路径的过滤时问题的解决方案。 |
| 2026 年 11 月 | 由于Dynamic Media配置问题，Adobe Experience Manager中的预览中缺少[Assets](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44812) | 新文章 | 了解当AEM管理UI中的所有资源和文件夹缺少资源预览，并且控制台日志针对`/api/v2.0/shares/.../driveItem`请求显示重复的&#x200B;*404*&#x200B;错误时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中为Dynamic Media [缓存失效和CDN清除](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44062) | 新文章 | 了解当更新的资源在AEM as a Cloud Service中的OpenAPI投放URL的Dynamic Media上不立即可见，而Assets界面中的缩略图显示更新时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Content Hub：删除后孤立的资源仍然可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44183) | 新文章 | 了解当从AEM Assets中删除的资产继续显示在AEM Content Hub中，并且无法通过UI从Content Hub中删除它时问题的解决方案。 |
| 2026 年 11 月 | [配置AEM as a Cloud Service CDN以代理指向外部源的单个路径](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44410) | 新文章 | 了解通过AEM as a Cloud Service CDN将特定路径（如`/cdn-proxy/rdstation/loader.js`）代理到`cdn.yaml`中具有`originSelectors`和`requestTransformations`的外部主机时问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中[OSGi变量引用（无论是否具有默认值）](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43906) | 新文章 | 了解问题的解决方案，当您需要确定AEM as a Cloud Service如何在缺少引用的值时解析引用密钥或环境变量（无论是否具有默认值）的OSGi配置占位符。 |
| 2026 年 11 月 | 在AEMaaCS中进行CDN日志转发的[Source IP地址](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44136) | 新文章 | 了解当您需要AEM as a Cloud Service用于将CDN日志转发到外部端点（如[!DNL Elasticsearch]服务器）的源IP地址或范围来设置防火墙规则时，该问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager翻译XML导出中富文本字段的双重编码](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44249) | 新文章 | 了解当AEM在翻译XML中导出纯文本字段和编码不同的富文本字段，并且富文本字段被双重编码时，该问题的解决方案。 |
| 2026 年 11 月 | [在AEM Content Hub中显示相关资源和URL元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44268) | 新文章 | 了解当使用AEM Assets中的[!UICONTROL 关联]功能创建的相关资源在Content Hub中不可见，并且包含URL的元数据字段显示为纯文本时，此问题的解决方案。 |
| 2026 年 11 月 | [如何提交Adobe Experience Manager网站的安全调查表](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43567) | 新文章 | 了解当您的组织需要Adobe查看或完成有关AEM服务的安全调查问卷，并且您需要知道在何处查找发布的安全信息时的问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中，创作速度严重缓慢，面板频繁重新启动](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44000) | 新文章 | 了解当AEM as a Cloud Service创作UI速度慢、pod频繁重新启动以及错误日志报告缺少工作流模型版本和工作流有效负载缓存初始化失败时问题的解决方案。 |
| 2026 年 11 月 | [复制代理在AEMaaCS中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44007) | 新文章 | 了解在仅AEM as a Cloud Service Assets程序的创作环境中的[!UICONTROL Tools] > [!UICONTROL Deployment]下复制选项和复制代理不可见时问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中为自定义域配置TLS而不导出私钥](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44075) | 新文章 | 了解当您的安全要求阻止导出私钥，但在AEM as a Cloud Service中通过Adobe托管的CDN配置自定义域路由需要将SSL证书、链和私钥上传到Cloud Manager时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Dispatcher：尽管存在筛选规则，仍允许在站点根目录进行POST请求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52398) | 新文章 | 了解当AEM Dispatcher筛选规则仅允许对特定路径和扩展进行POST请求，但对站点根节点的POST请求仍会返回HTTP 200并到达后端时问题的解决方案。 |
| 2026 年 11 月 | [PSD和PSB资源未在AEM Assets中生成缩略图](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46144) | 新文章 | 了解将PSD或PSB文件上传到AEM Assets as a Cloud Service时出现问题的解决方案。显示&#x200B;*资源处理失败*&#x200B;消息，并且资源缩略图仍然不可用，即使在重新处理之后也是如此。 |
| 2026 年 11 月 | 当ECMA脚本存储在AEM中受信任的根之外时，[Assets工作流失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-50214) | 新文章 | 了解当AEM Assets as a Cloud Service中的DAM资源后处理工作流在版本发布后引用自定义ECMA脚本的步骤中失败，并出现错误消息&#x200B;*工作流脚本必须位于/libs或/apps*&#x200B;下时，该问题的解决方案。 |
| 2026 年 11 月 | [文件夹ACL未阻止对AEM Assets中下级资源的访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44446) | 新文章 | 了解当您在AEM Assets控制台中看不到受限资源文件夹，但可通过其存储库支持的URL访问、预览或查看其中的资源元数据时，该问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中索引通道分配错误后，资源处理速度慢且缺少元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44911) | 新文章 | 了解针对以下问题的解决方案：在AEM as a Cloud Service中，上传到Content Hub的资源处理时间显着延长，一些资源缺少所需的元数据，并且资源搜索结果不完整。 |
| 2026 年 11 月 | 在Adobe Experience Manager Assets中重新处理资源期间，[阻止`dc:title`元数据被覆盖](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45350) | 新文章 | 了解在AEM Assets中重新处理资源时（例如在迁移内容传输工具后）使用资源嵌入的XMP元数据的值覆盖`dc:title`元数据字段时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中自动为视频资源生成元数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45394) | 新文章 | 了解当AEM Assets中人工智能生成的元数据不可用于视频格式（如MP4或MOV）并且视频资源缺少描述字段、关键字、标记和替换文本等元数据字段时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Assets[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46261)中，CSS和 [!DNL JavaScript] 资源保留在[!UICONTROL 正在处理]中 | 新文章 | 了解当上传到AEM Assets as a Cloud Service中的DAM文件夹的CSS或[!DNL JavaScript]文件保持在[!UICONTROL 正在处理]状态并且无法发布同时图像和视频文件正常处理时问题的解决方案。 |
| 2026 年 11 月 | 在AEM Assets[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52168)中，DOCX资源保留在[!UICONTROL 正在处理]中 | 新文章 | 了解当AEM Assets as a Cloud Service中上传的DOCX文件保持在[!UICONTROL 处理]状态约50分钟或更长时间以及下游工作流延迟时，问题的解决方案。 |
| 2026 年 11 月 | 在AEM Assets中，[资源上传返回503和文件夹请求返回404](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52452) | 新文章 | 了解当将程序化资源上传到AEM Assets as a Cloud Service时返回HTTP 503、对新创建的文件夹的查询返回HTTP 404以及摄取队列快速增长时的问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets编辑器：编辑模式中未反映垂直对齐方式](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44942) | 新文章 | 了解在AEM Assets编辑器中为文本图层选择垂直对齐选项（如[!UICONTROL Bottom]、[!UICONTROL Center]或[!UICONTROL Top]）时问题的解决方案，该选项不会在“编辑”模式下重新定位文本。 |
| 2026 年 11 月 | 在Adobe Experience Manager Assets中[集中监控错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45708) | 新文章 | 了解在单独的位置（如AEM日志、工作流历史记录和自定义日志）记录AEM Assets错误导致难以监控和响应问题时，该问题的解决方案。 |
| 2026 年 11 月 | AEM Content Hub中的[AI助手不接受命令并返回搜索结果](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45589) | 新文章 | 了解当AEM Content Hub中的AI助手返回搜索结果而不是执行命令（例如“在Content Hub中显示现有规则”）时，并提示不要再显示常用命令时问题的解决方案。 |
| 2026 年 11 月 | [自定义AEM Assets疑难解答到 [!DNL Salsify] PIM集成事件处理程序注册问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45603) | 新文章 | 了解未通过自定义集成将资产从AEM as a Cloud Service发布到[!DNL Salsify]时、连接器的入口点逻辑不会显示日志条目，并且自定义事件处理程序在OSGi系统控制台中不可见时问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：[!UICONTROL 重新运行]功能未启用具有多个自定义属性的[!UICONTROL 创建]按钮](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45335) | 新文章 | 了解在具有多个自定义属性的AEM Assets as a Cloud Service资产报表上使用[!UICONTROL 重新运行]功能后，[!UICONTROL 创建]按钮在向导中保持禁用状态时该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中提供仅查看PDF体验](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45232) | 新文章 | 了解该问题的解决方案，即最终用户可以在AEM中下载或编辑已发布的PDF，但您的业务要求这些PDF仅供查看。 |
| 2026 年 11 月 | [AEM Assets中的Assets视图中缺少自定义筛选器](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44318) | 新文章 | 了解当以前在AEM Assets视图中可用的自定义筛选器不再显示，并且只显示标准现成筛选器时（即使这些筛选器未被删除），问题的解决方案。 |
| 2026 年 11 月 | 没有为大于300 MB的视频文件生成[智能标记](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44486) | 新文章 | 了解为您上传到AEM Assets as a Cloud Service的大于300 MB的视频文件未生成智能标记时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Assets as a Cloud Service中将内容从生产环境同步到非生产环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45045) | 新文章 | 了解当AEM Assets as a Cloud Service非生产环境不反映生产环境的最新内容和元数据（这会影响集成测试）时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中限制资源投放URL](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45052) | 新文章 | 了解当AEM Assets中的带有OpenAPI资源投放URL的Dynamic Media可不受限制地访问时，以及您需要根据用户组或资源元数据限制访问时，问题的解决方案。 |
| 2026 年 11 月 | [大文件上传失败和502错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45186) | 新文章 | 了解在提交具有大文件附件（通常为70 MB或更大）的AEM Forms as a Cloud Service自适应表单时问题的解决方案，该问题会返回502错误，指出字符串值长度超过平台最大值。 |
| 2026 年 11 月 | 使用Dynamic Media发布的AEM Sites页面上缺少[描述性音频MP3文件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44823) | 新文章 | 了解当添加到已发布视频资源的描述性音频MP3文件未出现在已发布AEM Sites页面的视频播放器中，并且Dynamic Media清单不包含跟踪时，问题的解决方案。 |
| 2026 年 11 月 | [在AEM Assets中更新与Workfront集成的元数据架构的最佳实践](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44433) | 新文章 | 了解当您需要更新与Workfront集成的AEM Assets元数据表单以满足新要求时（例如将文本字段转换为下拉列表），该问题的解决方案。 |
| 2026 年 11 月 | [正在分析Adobe Experience Manager as a Cloud Service许可证仪表板中的内容请求量](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45653) | 新文章 | 了解当您需要在AEM as a Cloud Service许可证功能板中确定哪些URL或端点会生成最高的内容请求量时，该问题的解决方案。 |
| 2026 年 11 月 | 由于超时，[AEM as a Cloud Service中的Dynamic Media激活失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45806) | 新文章 | 了解在AEM as a Cloud Service暂存或非生产环境中激活Dynamic Media失败且在UI中没有特定错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Cloud Manager中还原失败的发布服务器实例](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45809) | 新文章 | 了解当AEM Cloud Manager中的生产部署被阻止，并且环境运行状况检查指示发布者实例失败时问题的解决方案。 |
| 2026 年 11 月 | [SmartBuild不适用于Adobe Experience Manager Cloud Manager中的STAGE管道](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45693) | 新文章 | 了解为Cloud Manager中的所有全栈管道启用SmartBuild时问题的解决方案，但STAGE管道需要大约一小时的时间来构建，而DEV和SIT管道大约需要5分钟才能完成。 |
| 2026 年 11 月 | 完成所有步骤后，[Cloud Manager管道执行停滞在[!UICONTROL 进行中]状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44742) | 新文章 | 了解当Cloud Manager管道执行长时间保持在[!UICONTROL 进行中]状态时问题的解决方案，即使所有单个步骤显示已完成。 |
| 2026 年 11 月 | [不一致的包版本和不完整的部署](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44669) | 新文章 | 了解当AEM as a Cloud Service将某些包作为发行版本安装，将其他包作为快照版本安装，并且某些应用程序未完全安装，从而导致页面丢失或功能不完整时该问题的解决方案。 |
| 2026 年 11 月 | [Cloud Manager IP允许列表编辑对话框被截断](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45585) | 新文章 | 了解当Cloud Manager中的“IP允许列表编辑”对话框被切断，并且您无法在其中单击以添加或编辑IP地址时问题的解决方案。 |
| 2026 年 11 月 | [解决AEM as a Cloud Service生产环境中的意外版本降级](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44617) | 新文章 | 了解当AEM as a Cloud Service生产环境功能在管道部署后意外更改，并且功能或资源恢复为以前的状态时问题的解决方案。 |
| 2026 年 11 月 | [集成 [!DNL GitHub Actions] 不带OAuth的Adobe Experience Manager Cloud Manager Git存储库](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45367) | 新文章 | 了解当您想要通过[!DNL GitHub Actions]将代码从[!DNL GitHub]推送到Adobe管理的Cloud Manager Git存储库时，该问题的解决方案，但该存储库不支持Git操作的OAuth身份验证。 |
| 2026 年 11 月 | [AEM Cloud Manager部署因创作实例无响应而失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44301) | 新文章 | 了解当Cloud Manager部署管道失败，因为AEM as a Cloud Service创作实例变得无响应，并且日志在上传包时报告连接重置或HTTP 404时，该问题的解决方案。 |
| 2026 年 11 月 | [使用Cloud Manager IP允许列表限制对AEM Publish的公开访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44316) | 新文章 | 了解当您的AEM as a Cloud Service Publish环境可从Internet访问时，以及您需要使用Cloud Manager IP允许列表限制对已定义网络的访问时，问题的解决方案。 |
| 2026 年 11 月 | [在AEM Cloud Manager部署期间解决&#x200B;*HTTP 403 Forbidden*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44481) | 新文章 | 了解当Cloud Manager部署在产品测试阶段失败，并且日志在标准创作操作期间显示多个包含&#x200B;*HTTP 403 Forbidden*&#x200B;响应的测试失败时的问题的解决方案。 |
| 2026 年 11 月 | [Cloud Manager生产管道在对&#x200B;*SITES_TESTING_TIMEDOUT*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43737)进行性能测试时失败 | 新文章 | 了解在成功执行生成、代码质量、部署和安全测试步骤之后，Cloud Manager生产管道在`loadTest`性能测试步骤中通过&#x200B;*SITES_TESTING_TIMEDOUT*&#x200B;失败时问题的解决方案。 |
| 2026 年 11 月 | [生产部署失败，在AEM Cloud Manager中出现SSL配置错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44060) | 新文章 | 了解当AEM Cloud Manager管道中的每个生产部署失败并出现SSL配置错误，并且管道日志指示AEM实例无响应时，问题的解决方案。 |
| 2026 年 11 月 | [在AEM Cloud Service BPO报告中未检测到自定义UI测试](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44160) | 新文章 | 了解当AEM as a Cloud Service的BPO报告指出未实施自定义UI测试（即使已配置），并且测试成功分数降低时问题的解决方案。 |
| 2026 年 11 月 | [Cloud Manager：管道计划不适用于暂存环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45048) | 新文章 | 了解当用于计划针对暂存环境的Cloud Manager部署管道的选项不可用，并且只显示手动触发器选项时问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允许列表编辑菜单显示不正确](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45063) | 新文章 | 了解当AEM Cloud Manager中IP允许列表的[!UICONTROL 编辑]菜单部分显示在表行后面，并且界面显示为压缩状态时，问题的解决方案。 |
| 2026 年 11 月 | [使用Cloud Manager管道自动化AEM as a Cloud Service创作测试](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-42695) | 新文章 | 了解在需要AEM as a Cloud Service的自动创作回归和验证测试时问题的解决方案，因为创作测试用例的手动执行不会随着频繁的产品更新而扩展。 |
| 2026 年 11 月 | [AEM Cloud Manager：解决`frontend-maven-plugin`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44405)中的间断`install-pnpm`失败 | 新文章 | 了解在`ui.frontend`生成阶段期间，Cloud Manager生成管道在`frontend-maven-plugin`的`install-pnpm`目标处间歇性地失败，且未更改`pom.xml`、`package.json`或pnpm配置时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms：在自定义自适应Forms模板中提交后不显示带格式的感谢消息](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45150) | 新文章 | 了解当在AEM Forms as a Cloud Service自定义自适应Forms模板中提交后格式化的富文本感谢消息不显示，而基于现成模板的表单不受影响时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms： XDP模板更改后缓存重置和服务器重启要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45140) | 新文章 | 了解当您不确定在AEM Forms中更改XDP模板后是否需要重置缓存并重新启动AEM服务器时，此问题的解决方案，并注意事项生成失败并出现错误消息，指出输出URI不存在。 |
| 2026 年 11 月 | 预览环境中缺少[AEM Forms [!DNL reCAPTCHA] 站点密钥](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45730) | 新文章 | 了解当AEM as a Cloud Service上的AEM Forms处理创作和发布工作，但在预览环境中提交失败，因为表单的`model.json`响应中缺少[!DNL reCAPTCHA]站点密钥时问题的解决方案。 |
| 2026 年 11 月 | [使用AEM Forms [!DNL SharePoint] 连接器解决附件上载失败和大型DOR文件问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45196) | 新文章 | 了解当通过AEM Forms [!DNL SharePoint]连接器上传超过10个每个大小为20 MB的附件时，如果失败或超时，并出现错误（如&#x200B;*内部提交错误*）时问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms：通用编辑器现在支持 [!DNL GitHub Enterprise] URL](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45213) | 新文章 | 了解通用编辑器中的表单创建向导显示&#x200B;*时问题的解决方案。请输入有效的GitHub URL。* 在AEM Forms as a Cloud Service中为新的Edge Delivery Services表单输入[!DNL GitHub Enterprise] URL时出错。 |
| 2026 年 11 月 | [EDS配置选择器在AEM Forms as a Cloud Service中不显示选项](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44303) | 新文章 | 了解当AEM Forms as a Cloud Service中[!UICONTROL 创建表单]模式的EDS配置选择器不显示现有配置（即使这些配置已创建和发布）时问题的解决方案。 |
| 2026 年 11 月 | [由于 [!DNL JavaScript] 错误，无法在AEM as a Cloud Service页面上添加或删除组件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44460) | 新文章 | 了解当您在AEM as a Cloud Service创作模式下无法跨所有内容根和模板向页面添加或放置组件，页面编辑器侧面板无法加载，且浏览器控制台显示创作界面[!DNL JavaScript]错误时，问题的解决方案。 |
| 2026 年 11 月 | [解决Adobe Experience Manager站点上OAI-AdsBot和OAI-SearchBot的 [!DNL CloudFront] 403错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44458) | 新文章 | 了解当来自机器人（如OAI-AdsBot和OAI-SearchBot）的请求在访问AEM网站时收到来自[!DNL CloudFront]的&#x200B;*HTTP 403 Forbidden*&#x200B;响应，而其他机器人未被阻止时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： AEM Edge函数生产准备就绪和支持状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45209) | 新文章 | 了解问题的解决方案，当您需要知道AEM Edge功能是否可以从公共文档中删除测试版免责声明后正式提供、是否支持用于生产以及是否受标准SLA涵盖时。 |
| 2026 年 11 月 | [自定义块无法在AEM Sites中的EDS列块内渲染](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44158) | 新文章 | 了解当置于AEM Sites中现成EDS列块内的自定义块未由其[!DNL JavaScript]或CSS修饰，并且仅渲染默认内联内容时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：翻译作业中有意外的I18N组件字符串词典项目](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44420) | 新文章 | 了解当AEM as a Cloud Service翻译作业包含意外的I18N组件字符串词典项目，并且作业节点在不同翻译连接器间包含非零`cq:i18nComponentStringDictCount`值时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：站点插入对话框中显示空组件组](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44814) | 新文章 | 了解当AEM as a Cloud Service Sites中的组件浏览器插入对话框显示的组件组不包含所选模板的可用组件时，这个问题的解决方案，选择它们将显示一个空列表。 |
| 2026 年 11 月 | [区域AEM站点上A/B测试的一致选择器用法](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44672) | 新文章 | 了解当基于AEM的网站上使用Adobe Target A/B测试中的内容更改（例如删除Web窗体）未在所有地区都一致地应用时，问题的解决方案。 |
| 2026 年 11 月 | AEM Guides后处理未完成时，[Assets保留在`customWorkflowProcessing`中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52721) | 新文章 | 了解在具有AEM Guides的AEM Assets as a Cloud Service中上传到DAM的资源保持`customWorkflowProcessing`状态并且无法用于Dynamic Media交付时问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager Guides中重新获取Git连接器批量导入程序期间出现[错误合并冲突](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44066) | 新文章 | 了解Git连接器批量导入程序在AEM Guides中重新获取操作时，报告虚假内容不匹配问题的解决方案，因为导入程序会将生成的指南ID与原始Markdown引用路径进行比较。 |
| 2026 年 11 月 | [AEM Guides：使用旧版AEM Sites输出生成大型DITAMAP文件的输出缓慢](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44193) | 新文章 | 了解当大型DITAMAP文件（例如，具有2,600个或更多主题的文件）的输出生成在AEM Guides中使用旧版AEM Sites输出预设超过6小时并影响创作实例性能时，该问题的解决方案。 |
| 2026 年 11 月 | [Workfront增强型连接器不适用于新的AEM Assets as a Cloud Service集成](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44326) | 新文章 | 了解在新的Workfront as a Cloud Service环境中的[!UICONTROL 工具] > [!UICONTROL Cloud Services] > [!UICONTROL Workfront工具配置]下未提供AEM Assets增强型连接器配置菜单时问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides编辑器中表的垂直对齐限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43574) | 新文章 | 了解当您无法在AEM Guides Editor 1.0或2.0中的单个操作中将垂直对齐方式(`valign`)应用于整个表并且必须单独为每个表单元格设置它时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides：缓解自定义SAX解析器使用中的XXE漏洞](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43949) | 新文章 | 了解当安全扫描工具标记使用`com.adobe.fmdita.profiles.SaxParser`类作为潜在XXE漏洞的自定义AEM Guides代码时问题的解决方案(CWE-611)。 |
| 2026 年 11 月 | 在AEM Guides中[翻译导入失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44015) | 新文章 | 了解当翻译文件无法导入AEM Guides、翻译作业状态保持不完整以及AEM日志显示指示节点已锁定的错误时，问题的解决方案。 |
| 2026 年 11 月 | 在AEM Screens[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44759)中，视频播放切换到回退并显示&#x200B;*MEDIA_ELEMENT_ERROR* | 新文章 | 了解当AEM Screens显示设备间歇性地切换到有效视频资源的回退播放，并且日志包含&#x200B;*MEDIA_ELEMENT_ERROR*&#x200B;播放错误时，该问题的解决方案。 |
| 2026 年 11 月 | [正在将AEM Dispatcher内部部署的 [!DNL Apache httpd] 升级到2.4.68](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43630) | 新文章 | 了解当您需要将AEM Dispatcher本地AEM 6.5.23.0的[!DNL Apache httpd]从2.4.37升级到2.4.68以提高安全性合规性时该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Forms JEE中[从`generatePdfOutput`检索PDF页数](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44497) | 新文章 | 了解当AEM 6.5.23 Forms JEE中的`generatePdfOutput`操作返回生成的PDF而不返回其页数时，以及您需要为JEE LiveCycle进程以编程方式检索页数时的问题的解决方案。 |
| 2026 年 11 月 | [在AEM 6.5中配置资源上传文件大小限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44357) | 新文章 | 了解针对以下问题的解决方案：本地AEM 6.5 LTS在默认情况下将资源上传限制为2 GB，并且您需要上传大于2 GB的资源。 |
| 2026 年 11 月 | [AEM 6.5.25](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44259)的“注释”屏幕中缺少视频播放控件 | 新文章 | 了解当AEM 6.5.25中视频资源的[!UICONTROL 批注]屏幕不显示控制栏或进度栏，并且视频无法擦除时的问题的解决方案。 |
| 2026 年 11 月 | [在AEM中将验证的内容包从“暂存创作”移动到“生产创作”](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43888) | 新文章 | 了解当作为时间敏感型部署的一部分，必须在一个或多个生产环境中安装在AEM 6.5暂存创作环境中测试和验证的内容包时问题的解决方案。 |
| 2026 年 11 月 | 在AEM Forms汇编器中合并XFA表单时出现&#x200B;[*PDFM_S02011*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-42494) | 新文章 | 了解在AEM Forms Assembler服务中将平面PDF与静态或动态XFA表单合并失败并出现错误（例如&#x200B;*AEM-ASM-S00-002）时问题的解决方案：无法执行DDX*&#x200B;和&#x200B;*PDFM_S02011*，但合并两个平面PDF成功。 |
| 2026 年 11 月 | [Adobe Experience Manager中的站点时间轴中缺少工作流操作按钮](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45669) | 新文章 | 了解当工作流操作按钮（如[!UICONTROL 选择加入引用]）在工作流启动后未显示在AEM Sites时间轴中时，而步骤仍可通过“通知”和“AEM收件箱”访问时，该问题的解决方案。 |
| 2026 年 11 月 | 非活动用户帐户的[AEM SAML登录HTTP 500错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45155) | 新文章 | 了解当单个用户无法通过SAML身份验证登录到AEM 6.5 LTS创作环境，并且访问`/saml_login`返回&#x200B;*HTTP错误500服务器错误*&#x200B;时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager 6.5 LTS中配置ZIP提取限制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44359) | 新文章 | 了解当您需要确认或调整AEM 6.5 LTS中的默认ZIP提取限制（例如存档中的最大文件数、每个目录中的文件和提取的文件夹大小）时，问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS SP3存储库损坏修复和修补程序要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43972) | 新文章 | 了解当您准备从AEM 6.5.23升级到AEM 6.5 LTS SP3时，问题的解决方案，已知问题文档引用存储库损坏，但未找到适用于Service Pack 3的单独修补程序。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中配置共享链接过期](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44615) | 新文章 | 了解当AEM Assets中的共享链接在默认时间段（如Assets视图中的两周）后过期，而您希望全局设置更长的默认过期时间时问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets GraphQL标记筛选器未返回任何结果，尽管标记匹配](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45013) | 新文章 | 了解当按`tags`字段筛选的AEM Assets GraphQL查询未返回任何内容片段时问题的解决方案，即使存在所请求的标记，而按概要进行查询时返回了预期的片段。 |
| 2026 年 11 月 | [AEM Content Hub的资源详细信息页面中缺少业务元数据和标记](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43936) | 新文章 | 了解当AEM Content Hub中的资源详细信息页面不显示任何资源的业务元数据或标记字段时（即使AEM中的元数据正确，并且Content Hub配置似乎正确），该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：图像在处理状态中卡住](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-41912) | 新文章 | 了解在AEM Assets中上传的图像保持处于[!UICONTROL Processing]状态，并且日志包含导致周期&#x200B;*的错误(如* ServiceFactory.getService())时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Assets中创建标记时，[名称字段验证错误仍然存在](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44626) | 新文章 | 了解当您在AEM Assets中的标记创建期间输入唯一值后未清除必需[!UICONTROL Name]字段验证错误时问题的解决方案，即使仍然可以创建标记。 |
| 2026 年 11 月 | [在AEM Dynamic Media中迁移自定义域和别名](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44373) | 新文章 | 了解当您的企业重新品牌化时，这个问题的解决方案，并且您需要迁移AEM Dynamic Media中使用的自定义域和别名，以便与您的新品牌标识保持一致。 |
| 2026 年 11 月 | [由AEM Managed Services中的资源处理过载导致的部署管道延迟](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44558) | 新文章 | 了解当安装大型DAM内容包后，由于连续的资源后处理会导致高磁盘I/O，导致到AEM Managed Services Stage环境的代码部署显着延迟或无法完成时，该问题的解决方案。 |
| 2026 年 11 月 | [解决由于速率限制而导致的Dynamic Media资源上传失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45235) | 新文章 | 了解将资产上传到Dynamic Media时问题的解决方案，该问题返回了&#x200B;*500内部服务器错误，错误代码为30000*，因为在大量或并发上传和删除请求后，请求数量超出了允许的限制。 |
| 2026 年 11 月 | [由于SSH主机密钥兼容性，清单文件未传送到SFTP](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44644) | 新文章 | 了解清单文件在AEM发布操作期间未传输到外部SFTP服务器，且连接验证指示SSH主机密钥算法兼容性问题时，该问题的解决方案。 |
| 2026 年 11 月 | 在迁移到简化的索引管理后，处于处理状态的[Assets不可搜索](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44202) | 新文章 | 了解在使用`diff.json`将自定义`damAssetLucene`索引迁移到简化的索引管理后，AEM Assets中未以纯全文搜索返回处于处理状态的资产时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中验证Dynamic Media OpenAPI的智能裁剪权利](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44841) | 新文章 | 了解问题的解决方案，以帮助您在需要确认您的Dynamic Media许可证包是否通过AEM中的Dynamic Media OpenAPI包含智能裁剪时，使用这些解决方案。 |
| 2026 年 11 月 | [Cloud Manager [!UICONTROL 环境信息]表](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46640)中未显示带有OpenAPI的Dynamic Media | 新文章 | 了解当具有OpenAPI的Dynamic Media在启用后未显示在Cloud Manager环境信息表或AEM实例概述中时问题的解决方案，即使该功能可用且运行正常。 |
| 2026 年 11 月 | [AEM Dynamic Media中模糊或像素化的图像](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44223) | 新文章 | 了解通过AEM Dynamic Media URL访问的图像出现模糊或像素化，并且当您请求的大小大于回复图像大小限制或远远小于原始图像大小限制时，质量下降时问题的解决方案。 |
| 2026 年 11 月 | [AEM云站点：由于缺少权限，无法为 [!DNL SendGrid] SMTP添加高级网络配置](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44608) | 新文章 | 了解当您无法在AEM Cloud Sites中为出站[!DNL SendGrid] SMTP（例如端口587上的`smtp.sendgrid.net`）添加高级网络配置时问题的解决方案，这会阻止电子邮件功能。 |
| 2026 年 11 月 | [[!UICONTROL CDN性能]指标未在Adobe Experience Manager Cloud Manager中更新](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44537) | 新文章 | 了解当AEM Cloud Manager中的[!UICONTROL CDN性能]部分不更新，并且其[!UICONTROL 上次更新]日期在几天内保持不变（即使最近的CDN日志包含当前流量）时，问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Manager Developer Console中的&#x200B;*403 Forbidden*&#x200B;错误疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45058) | 新文章 | 了解当AEM Cloud Manager中的Developer Console身份验证流程失败并显示消息（如&#x200B;*登录失败*&#x200B;或&#x200B;*无法登录*）并且访问返回403禁止的错误时，该问题的解决方案。 |
| 2026 年 11 月 | [解决在Cloud Manager中部署AEM Dispatcher期间出现&#x200B;*未加载MPM* [!DNL Apache] &#x200B;配置错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44885) | 新文章 | 了解通过Cloud Manager部署AEM Dispatcher在[!DNL Apache]启动期间失败（使用&#x200B;*AH00534）时问题的解决方案： httpd：配置错误：未加载MPM。* 更新Dispatcher配置文件时出错。 |
| 2026 年 11 月 | [Cloud Manager管道部署到旧的AMS QA环境，而不是新的LTS环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43590) | 新文章 | 了解当您将JDK从11更新为21后触发的Cloud Manager内部版本部署到以前的AEM Managed Services QA环境而不是新的LTS QA环境时，该问题的解决方案。 |
| 2026 年 11 月 | Forms日志中的&#x200B;[*验证码验证失败*&#x200B;个错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44692) | 新文章 | 了解当AEM Forms发布错误日志（如`/var/log/aem/error.log`）中出现&#x200B;*验证失败*&#x200B;错误（即使最终用户成功提交表单）时问题的解决方案。 |
| 2026 年 11 月 | [文件附件组件显示AEM Forms不支持的文件类型的常规错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44589) | 新文章 | 了解通过AEM Forms文件附件组件上传不支持的文件类型时遇到的问题的解决方案。当自定义文件大小消息正确显示时，会显示通用弹出错误而不是配置的自定义验证消息。 |
| 2026 年 11 月 | 对Adobe Experience Manager (AEM) LTS SP3[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45706)的[!DNL WebLogic] 平台支持 | 新文章 | 了解在JEE LTS SP3上运行AEM Forms时问题的解决方案，您需要验证[!DNL WebLogic]是否是受支持的应用程序服务器以及哪些版本兼容。 |
| 2026 年 11 月 | [区域图像在AEM Edge Delivery Services中显示为像素化](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44469) | 新文章 | 了解当章节图像在AEM Edge Delivery Services店面中显示为像素时（即使打算发布高分辨率资源），问题的解决方案。 |
| 2026 年 11 月 | [在AEM Sites痕迹导航v2](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44591)中阻止不可呈现的主题标题页面显示为链接 | 新文章 | 了解当AEM Sites中的痕迹导航v2显示从AEM Guides生成的主题标题页的可点击链接时，如果选择这些链接会导致空白页面和后端错误，该问题的解决方案。 |
| 2026 年 11 月 | 暂存环境不支持[AEM Sites Optimizer配置部署](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44602) | 新文章 | 了解当AEM Sites Optimizer配置在开发环境中成功部署，但未部署到暂存环境且没有出现错误消息时，问题的解决方案。 |
| 2026 年 11 月 | [解决Adobe Experience Manager中的严重Lucene索引运行状况问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44243) | 新文章 | 了解当AEM Sites Author中的操作仪表板运行状况报告显示异步索引处于关键状态并且`async`和`fulltext-async`索引通道都失败时，该问题的解决方案。 |
| 2026 年 11 月 | [在AEM Omnisearch中启用内容片段和模型筛选器](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44384) | 新文章 | 了解当AEM 6.5 Assets控制台中的Omnisearch不显示内容片段或内容片段模型的过滤器，并且您不易将结果缩小到特定模型时问题的解决方案。 |
| 2026 年 11 月 | 由于复制代理名称不匹配，[AEM预览发布工作流在LTS升级后失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45731) | 新文章 | 了解当AEM LTS中的预览发布工作流在LTS升级后未将内容复制到预览环境，并且发布者日志中未显示任何条目时问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS：在生产就绪模式下缩小设置和Gzip设置](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44365) | 新文章 | 了解在您需要确认当Adobe 6.5 LTS以生产就绪模式（`nosamplecontent`运行模式）安装时，是否已自动启用HTML Granite AEM Library Manager的“缩小”和“Gzip”设置时问题的解决方案。 |
| 2026 年 11 月 | [AEM Forms LTS 6.6：表单数据模型`GET`服务中的&#x200B;*SerializationException InvalidClassException*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44971) | 新文章 | 了解在[!DNL OpenJDK] 21.0.10上的AEM Forms LTS 6.6表单数据模型中，使用`GET`服务获取数据时失败并出现&#x200B;*SerializationException*&#x200B;和&#x200B;*InvalidClassException*&#x200B;的问题的解决方案。 |
| 2026 年 11 月 | 在AEM LTS环境中，[PDF生成失败，出现&#x200B;*IllegalAccessException*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-48593) | 新文章 | 了解通过AEM API生成PDF的请求在AEM Forms LTS环境中失败，出现&#x200B;*HTTP 500内部服务器错误*，并且日志包含`com.sun.org.apache.xerces.internal.jaxp`的[!DNL Java] *IllegalAccessException*&#x200B;时问题的解决方案。 |
| 2026 年 11 月 | [AEM Developer Console访问限制和权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44377) | 新文章 | 了解当您收到有关AEM as a Cloud Service中Developer Console访问限制更改的通知，并需要知道AEM用户或AEM管理员产品配置文件成员是否保留访问权限时，问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：不支持作者主机名的自定义CNAME记录](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44787) | 新文章 | 了解当尝试在AEM as a Cloud Service中添加或更新Adobe配置的作者主机名的CNAME记录或DNS委派不受支持，并且无法将自定义域映射应用于它们时，问题的解决方案。 |
| 2026 年 11 月 | [解决由AssetShare查询效率低导致的AEM发布中断问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44891) | 新文章 | 了解当AEM发布环境不可用、监视工具报告&#x200B;*检测到无索引的查询*&#x200B;警报以及AssetShare搜索查询在多个DAM路径中执行UNION搜索时问题的解决方案。 |
| 2026 年 11 月 | [Dispatcher虚拟主机配置中的意外重定向](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44706) | 新文章 | 了解当访问AEM as a Cloud Service发布URL时问题的解决方案，该问题会始终将浏览器重定向到其他域的登录页面或主页，然后再提供任何AEM内容。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的无扩展名页面URL返回404](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44767) | 新文章 | 了解当特定内容路径下的无扩展URL在AEM as a Cloud Service Publisher实例上返回&#x200B;*HTTP 404*，而相同页面可通过追加`.html`进行访问时，该问题的解决方案。 |
| 2026 年 11 月 | [正在恢复自定义AEM核心图像组件v3对话框中的断点创作](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44770) | 新文章 | 了解当自定义AEM核心图像组件v3对话框中的断点和图像创作在集成、暂存或生产环境中不起作用，并且断点值在开发环境运行时未填充时问题的解决方案。 |
| 2026 年 11 月 | [Cloud Manager [!UICONTROL 生成映像]步骤因 [!DNL Debian Bullseye] EOL](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44698)而失败 | 新文章 | 了解当Cloud Manager非生产管道在[!UICONTROL 生成图像]步骤期间失败，出现有关过期的[!DNL Debian Bullseye]安全存储库元数据的错误并且命令返回退出代码100时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中重命名资源后[Dynamic Media投放URL更新](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-47903) | 新文章 | 了解当您重命名已同步或发布到Dynamic Media的资源后，AEM as a Cloud Service中的Dynamic Media投放URL会更新的问题解决方案。 |
| 2026 年 11 月 | [AEM Assets： `DM_DELIVERY_HOST`变量未应用于自定义实施中的Dynamic Media URL](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44646) | 新文章 | 了解自定义AEM Assets实施中的Dynamic Media投放URL在您设置`DM_DELIVERY_HOST`后继续使用默认主机名时问题的解决方案。 |
| 2026 年 11 月 | [请求升级暂停超过7天](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44686) | 新文章 | 了解当您需要暂停AEM as a Cloud Service自动更新超过7天，但自助服务工具允许最多暂停7天时，该问题的解决方案。 |
| 2026 年 11 月 | [为Adobe Experience Manager Edge Delivery Services启用和疑难解答RUM仪表板](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45583) | 新文章 | 了解在您的AEM Edge Delivery Services域下启用RUM并部署页面后，当预期的URL未显示在Real User Monitoring (RUM)仪表板中时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中使用Web控制台更新OSGi配置](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45587) | 新文章 | 了解当您需要在AEM创作或发布环境中更改捆绑包的OSGi配置属性以解决功能或资源相关问题时，问题的解决方案。 |
| 2026 年 11 月 | [Dynamic Media OpenAPI配置要求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44628) | 新文章 | 了解这个问题的解决方案，当您不确定是否需要旧版Scene7凭据或旧版Dynamic Media Cloud Service配置来将Dynamic Media与AEM as a Cloud Service中的OpenAPI集成，并设置缺少电子邮件和密码凭据的提示时。 |
| 2026 年 11 月 | AEM as a Cloud Service中具有长路径的资源出现&#x200B;[*标头溢出*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44555) | 新文章 | 了解当在AEM as a Cloud Service生产中访问具有长路径或复杂路径的DAM资源时返回&#x200B;*标头溢出错误(HTTP 503)*，而同一URL在非生产环境中工作时，此问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：联合用户的单个并发作者会话强制](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44599) | 新文章 | 了解问题的解决方案，贵组织要求每个联合AEM as a Cloud Service创作帐户只能有一个活动会话，并且从其他浏览器或设备的登录必须将之前的会话失效或阻止。 |
| 2026 年 11 月 | [AEM as a Cloud Service：部署后由于配置冲突而丢失`workflow-user`权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44683) | 新文章 | 了解当AEM as a Cloud Service中的`workflow-user`帐户在每次部署后失去所有分配权限，并且应用程序工作流失败时，该问题的解决方案。 |
| 2026 年 11 月 | [解决无限制的QueryBuilder查询和Lucene索引排序的AEM发布过载问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45201) | 新文章 | 了解AEM as a Cloud Service发布层出现高严重性过载、JVM垃圾收集活动增加、`AdaptiveRateLimitFilter`拒绝以及准备和活动探测失败时问题的解决方案。 |
| 2026 年 11 月 | 由于 [!DNL Webpack] 和`@types/node` [!DNL TypeScript] 错误，[AEM Cloud Service管道生成失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53053) | 新文章 | 了解当AEM as a Cloud Service中的Cloud Manager管道在[!UICONTROL 生成和单元测试]阶段失败，并且[!DNL Webpack]报告`node_modules/@types/node/ffi.d.ts`中的多个[!DNL TypeScript]语法错误时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中执行计划的导入程序作业期间，[存储库不可用错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44521) | 新文章 | 了解当AEM as a Cloud Service中计划的自定义导入程序作业间歇性地报告&#x200B;*org.apache.sling.api.resource.LoginException：存储库不可用*，并且作业运行中只有一些记录失败时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Cloud Manager中解决OSGi和前端依赖项生成失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44534) | 新文章 | 了解当构建在本地和其他CI工具中成功，但在[!DNL Maven]构建阶段期间在AEM Cloud Manager中失败，以及有关未导出的所需包的OSGi依赖关系分析器错误时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中更新回滚后[意外内容发布](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44546) | 新文章 | 了解当过期或以前未发布的内容（例如已删除的内容片段或标记）在AEM as a Cloud Service中更新回滚后重新出现在实时网站上时，该问题的解决方案。 |
| 2026 年 11 月 | AEM as a Cloud Service中的[OSGi配置不变性和替代项](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43886) | 新文章 | 了解当AEM as a Cloud Service中的OSGi配置在运行时不可变，并且您不能像在内部部署AEM 6.5中那样通过`/system/console/configMgr`更新值时问题的解决方案。 |
| 2026 年 11 月 | [删除AEM as a Cloud Service中未使用的生产和暂存环境](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44427) | 新文章 | 了解当您无法在其他AEM as a Cloud Service程序中创建新生产环境时，因为已达到环境配额，并且存在未使用的生产或暂存环境，问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中，创作侧面板显示为空白或灰色](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44435) | 新文章 | 了解当AEM as a Cloud Service创作侧面板在编辑模式下间歇性地显示空白或灰色，并且创作选项（如[!UICONTROL 组件]、[!UICONTROL Assets]和[!UICONTROL 内容树]）未显示时，问题的解决方案。 |
| 2026 年 11 月 | 由于AEM as a Cloud Service中缺少变量文件，[Web层Dispatcher部署失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44448) | 新文章 | 了解当Cloud Manager中的Web层Dispatcher部署失败时问题的解决方案，因为[!DNL Apache]无法在`/etc/httpd/conf.d/variables`中没有所需的`ams_*.vars`文件的情况下启动。 |
| 2026 年 11 月 | [左侧面板在Adobe Experience Manager页面编辑器中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44478) | 新文章 | 了解当AEM页面编辑器中缺少左侧面板，并且在编辑页面时无法从左侧面板访问组件或选项时问题的解决方案。 |
| 2026 年 11 月 | AEM as a Cloud Service中的Adobe Commerce API出现[间断&#x200B;*SocketTimeoutException*](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43968) | 新文章 | 了解当AEM as a Cloud Service在生产环境中为产品数据调用Adobe Commerce GraphQL API时间歇性地收到&#x200B;*SocketTimeoutException*&#x200B;错误，并且超时请求未到达Commerce应用程序时的问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中创建包时出现[间歇性406错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44338) | 新文章 | 了解当您在AEM as a Cloud Service创作中的包管理器中创建包，并且包管理器和站点URL在几分钟内返回406错误时，出现&#x200B;*HTTP 406*&#x200B;错误的问题解决方案。 |
| 2026 年 11 月 | [减少AEM as a Cloud Service中CDN流量过滤器规则的电子邮件警报](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44342) | 新文章 | 了解针对配置了`alert: true`的同一AEM as a Cloud Service CDN流量过滤器规则，您在短时间内收到多个电子邮件警报时问题的解决方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中进行生产部署期间，[[!UICONTROL 发布页面]选项不可用](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44349) | 新文章 | 了解当具有所需权限的作者在AEM as a Cloud Service生产部署期间看不到[!UICONTROL 发布页面]选项，并且只有[!UICONTROL 启动工作流]可用时，该问题的解决方案。 |
| 2026 年 11 月 | [没有用于跨语言复制页面选择的选项](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44388) | 新文章 | 了解在为多种语言创建AEM翻译项目时，由于没有复制页面选择的选项，您必须手动将非连续页面添加到每个语言特定的翻译作业时问题的解决方案。 |
| 2026 年 11 月 | [AEM Content Hub中显示的资源比DAM中批准的少](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44263) | 新文章 | 了解当AEM Content Hub显示的资源明显少于在AEM as a Cloud Service DAM中标记为已批准的数量并且没有错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [解决AEM Assets中的标记创建和搜索问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44307) | 新文章 | 了解当标记无法在AEM Assets界面中创建或保存、未出现在UI中，或未在资源搜索结果中返回，且没有特定错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets中具有特殊字符的文件夹名称共享链接图像预览失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44314) | 新文章 | 了解当具有特殊字符（如`&`或`#`）的Asset View文件夹的AEM Assets共享链接中的图像预览失败，并双击图像重定向到AEM登录页面时问题的解决方案。 |
| 2026 年 11 月 | 未在Adobe Experience Manager中触发已上传资源的[Dynamic Media重新上传工作流](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44423) | 新文章 | 了解当Dynamic Media重新上传工作流未触发新上传或移动的AEM资源，并且`scene7FileStatus`属性缺失或未更新时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager合作伙伴沙盒环境中请求访问权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43218) | 新文章 | 了解当您需要请求访问AEM合作伙伴沙盒环境时问题的解决方案，这些环境与标准生产环境分开管理。 |
| 2026 年 11 月 | [在重新品牌化后更新Adobe Exchange列表上的公司名称和品牌化](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44403) | 新文章 | 了解当您的Adobe Exchange列表在重新品牌后显示过时的公司信息，并且某些发布者或合作伙伴配置文件字段在发布后无法在Exchange门户中编辑时问题的解决方案。 |
| 2026 年 11 月 | 在浏览器深色模式下[通用编辑器内容选取器可见性问题](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45695) | 新文章 | 了解当通用编辑器内容选取器中的导航窗格内容在启用浏览器深色模式的情况下可见性较差，而AEM Cloud Manager深色主题显示正确时问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager：存储使用情况在分析仪表板中不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-50091) | 新文章 | 了解当存储使用情况数据在AEM Insights仪表板中不可见，并且需要手动报告或支持请求才能获取该数据时问题的解决方案。 |
| 2026 年 11 月 | [无法在AEM Content Hub搜索结果中调整缩略图大小](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52770) | 新文章 | 了解当AEM Content Hub搜索结果中的缩略图显示过大，从而限制屏幕上可见的资源数量时问题的解决方案。 |
| 2026 年 11 月 | 在AEM中的发布和预览环境中安装[供应商包](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43707) | 新文章 | 了解当您需要在AEM as a Cloud Service预览或发布中使供应商提供的功能或包内容可用时的问题的解决方案，并确定包是否包含代码和/或内容。 |
| 2026 年 11 月 | 在AEM中，连续报告之间的[BPO分数发生变化](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43902) | 新文章 | 了解当AEM BPO得分在连续报告之间发生显着变化，即使没有对环境进行重大手动更改时，问题的解决方案。 |
| 2026 年 11 月 | 在Lucene索引迁移[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44112)期间，AEM as a Cloud Service部署在`diff.json`中的标准分析器失败 | 新文章 | 了解当您在将自定义AEM as a Cloud Service Lucene索引迁移到简化的索引管理，并且`diff.json`包含标准分析器块之后，在[!UICONTROL 更新索引]步骤期间Oak部署失败时该问题的解决方案。 |
| 2026 年 11 月 | 由于 [!DNL MongoDB] 延迟，[AEM as a Cloud Service环境不可用](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44116) | 新文章 | 了解当AEM as a Cloud Service Author环境返回&#x200B;*500*&#x200B;错误，生成管道耗时异常长，并且由于存储库初始化超过了运行状况检查宽限期，Author pod反复重新启动时，该问题的解决方案。 |
| 2026 年 11 月 | [检索Adobe Experience Manager as a Cloud Service的用户上次登录日期](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44174) | 新文章 | 了解IAM重新认证需要AEM as a Cloud Service的用户上次登录信息，而Adobe用户管理API (UMAPI)不公开上次登录时间戳时问题的解决方案。 |
| 2026 年 11 月 | [[!UICONTROL 修改的主题]弹出窗口显示AEM as a Cloud Service中的服务帐户](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44197) | 新文章 | 了解当AEM as a Cloud Service中的[!UICONTROL 修改的主题]弹出窗口将服务帐户显示为DITA主题的修饰符而非进行更改的人时问题的解决方案。 |
| 2026 年 11 月 | 在长超时后，[AEM as a Cloud Service配置管道失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44098) | 新文章 | 了解当AEM as a Cloud Service配置管道耗时超过两小时并出现一般错误而失败时（即使验证和构建步骤已成功完成），该问题的解决方案。 |
| 2026 年 11 月 | [发布实例已关闭且无法访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44171) | 新文章 | 了解当内部部署或AEM Managed Services发布实例关闭，且用户无法通过实例URL访问已发布的内容或服务时，该问题的解决方案。 |
| 2026 年 11 月 | 由于批量导入或服务事件期间未完成Dynamic Media同步，[Assets卡在`PROCESSING`状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45040) | 新文章 | 了解当某些资产在批量导入或服务事件期间未完成Dynamic Media同步、保持处于`PROCESSING`状态并且配置的后处理工作流未启动时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：使用[!UICONTROL 还原]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45733)后，所需的单选下拉列表验证错误仍然存在 | 新文章 | 了解当您在AEM Assets元数据中清除所需的单选下拉字段、使用[!UICONTROL 还原]和&#x200B;*填写此字段时问题的解决方案。* 验证错误仍然存在，因此无法保存表单。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中为批处理任务失败配置警报](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45544) | 新文章 | 了解当AEM Assets批量任务（如资源上传或工作流执行）在没有通知的情况下失败且仅通过手动检查或日志审查发现失败时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets Brand Portal中未处理智能裁剪演绎版](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-48262) | 新文章 | 了解当没有为上传到AEM Assets Brand Portal的图像资源生成智能裁剪演绎版，并且资源仍未处理时问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager Assets中的图像加载缓慢和低分辨率预览](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45554) | 新文章 | 了解当AEM Assets中的图像加载缓慢或仅对所有图像文件类型显示低分辨率和模糊预览时问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets： Assets视图中间歇性地缺少Stage标记](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46272) | 新文章 | 了解当AEM Assets视图中的[!UICONTROL Stage]标记间歇性缺失（模式不一致）时问题的解决方案。 |
| 2026 年 11 月 | [Adobe Experience Manager中的DAM集成间歇性错误疑难解答](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44179) | 新文章 | 了解当AEM中的DAM集成期间出现的间歇性错误在不同时间影响不同的帐户，并且并不总是显示特定错误消息时，该问题的解决方案。 |
| 2026 年 11 月 | [对AEM Assets中的高级Adobe Stock许可错误进行故障排除](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44191) | 新文章 | 了解当您在AEM Assets界面中许可或下载高级Adobe Stock图像，并且该图像无法保存到预期的DAM文件夹时出错的问题的解决方案。 |
| 2026 年 11 月 | 从Adobe转移到仅限App Builder的合同时，[AEM Sites权利](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44389) | 新文章 | 了解当您的组织从AEM Sites和AEM Assets过渡到仅限AEM Assets的合同时，该问题的解决方案，并且您需要知道Adobe App Builder权利是否仍然包含在内。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由于安装程序锁定，部署后缺少内容片段模型更改](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-49289) | 新文章 | 了解当Cloud Manager管道成功完成，但目标AEM as a Cloud Service环境中缺少内容片段模型更改时问题的解决方案。 |
| 2026 年 11 月 | [AEM发布：在Cloud Manager部署后解决客户端库捆绑包404错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44539) | 新文章 | 了解当客户端库捆绑包在AEM Publish上在Cloud Manager部署后返回&#x200B;*404*&#x200B;错误，站点组件无法呈现，并且在您清除Dispatcher和外部缓存后，问题仍然存在，此问题的解决方案。 |
| 2026 年 11 月 | [AEM Cloud Service生产管道在部署前取消](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46088) | 新文章 | 了解当AEM Cloud Service生产管道执行在构建阶段后自动取消、在部署开始之前并且未记录任何步骤级失败时，该问题的解决方案。 |
| 2026 年 11 月 | [[!DNL Java] 11 AEM as a Cloud Service中的运行时和Cloud Manager内部版本兼容性](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43890) | 新文章 | 了解当您需要知道本地AEM SDK内部版本和Cloud Manager管道是否立即弃用[!DNL Java] 11时问题的解决方案，以及当您迁移到较新的[!DNL Java]版本时首先失去支持的功能。 |
| 2026 年 11 月 | [Edge Delivery Services站点配置失败疑难解答在AEM中自带Git](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44232) | 新文章 | 了解在Cloud Manager中使用Bring Your Own Git为Edge Delivery Services创建站点失败并导致&#x200B;*站点创建失败时问题的解决方案。 请重试。* 网站保持在&#x200B;*创建*&#x200B;状态后出错，Sidekick无法发现新网站。 |
| 2026 年 11 月 | [AEM Sites语言母版文件夹中缺少或删除的页面](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45129) | 新文章 | 了解当AEM Sites中的`language-masters`文件夹下缺少页面，您需要确定该页面是被删除、移动还是受其他操作影响时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Cloud Sites中停用子页面后，清理空的父文件夹](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44727) | 新文章 | 了解当未发布子页面的父文件夹作为空`cq:Page` shell保留在AEM Cloud Sites发布环境中，不包含`jcr:content`或子页面时，问题的解决方案。 |
| 2026 年 11 月 | [在Edge Delivery Services中控制图像格式投放](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44069) | 新文章 | 了解当您出于兼容性或集成原因而需要控制通过AEM Edge Delivery Services交付的图像是以WebP还是JPEG格式呈现时，该问题的解决方案。 |
| 2026 年 11 月 | Adobe Journey Optimizer和Adobe Experience Manager中的[内容顾问筛选器逻辑](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52725) | 新文章 | 了解当Adobe Journey Optimizer中AEM内容片段的内容审查程序标记过滤器默认通过`OR`逻辑与只读过滤器（如`status:published`）组合时问题的解决方案。 |
| 2026 年 11 月 | [基于微服务的HTML5发布在本地AEM SDK中不可用](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44791) | 新文章 | 了解当您在AEM Guides中无法使用来自本地HTML SDK实例的基于微服务的AEM as a Cloud Service5发布时，以及您需要配置本地HTML5发布时问题的解决方案。 |
| 2026 年 11 月 | [在本地AEM Guides环境中将输出预设启用为模板](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44623) | 新文章 | 了解当在本地安装AEM Guides后，UI中无法使用输出预设作为模板功能时，而同一版本中的其他功能则可按预期使用时问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides：自定义CSS隐藏的AI助手结果面板](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44450) | 新文章 | 了解当AEM Guides AI Assistant结果面板在生成简短描述并且底部控制面板未显示后无法控制地展开并连续滚动时的问题的解决方案。 |
| 2026 年 11 月 | [PDF模板和CSS未应用于AEM Guides中的单主题导出](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44312) | 新文章 | 了解当AEM Guides中的单主题PDF导出不包含预期的模板和CSS样式，而完整指南或地图PDF导出应用预期的格式时，此问题的解决方案。 |
| 2026 年 11 月 | [AEM Agentic Translation OAuth 2.0客户端凭据和自定义端点支持](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53785) | 新文章 | 了解当您计划通过公司API网关将AEM Agentic Translation连接到外部LLM提供商时，该问题的解决方案，并需要知道它是否支持OAuth 2.0客户端凭据和自定义端点。 |
| 2026 年 11 月 | [在AEM Edge Delivery Services产品详细信息页面的初始HTML中生成动态JSON-LD](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53771) | 新文章 | 了解当AEM Edge Delivery Services中的产品详细信息页面在初始HTML响应后通过客户端[!DNL JavaScript]生成结构化数据架构，并且您在初始HTML中需要动态JSON-LD时问题的解决方案。 |
| 2026 年 11 月 | [AEM i18n词典区分大小写和键处理](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53826) | 新文章 | 了解当AEM i18n词典将仅大写不同的单词（如`Previous`和`previous`）视为需要单独翻译的单独键时问题的解决方案。 |
| 2026 年 11 月 | 在AEM 6.5 LTS中DAM更新资产失败时，[Assets保留在[!UICONTROL 处理中]](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46474) | 新文章 | 了解当上传到AEM 6.5 LTS SP2 DAM的资产仍然处于[!UICONTROL 正在处理]状态、DAM更新资产工作流失败并且工作流模型包含产品资产上传步骤时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM Forms中处理ExportData工作流失败的[错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45119) | 新文章 | 了解当AEM Forms工作流在`FormDataIntegration (ExportData)`步骤失败时，日志显示&#x200B;*设置失败结果*&#x200B;值（无异常详细信息），并且同时上传多个PDF时问题重新出现。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中验证专用出口IP配置和出站路由](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44861) | 新文章 | 了解在需要确认分配给AEM as a Cloud Service项目的专用出口IP，并确认出站流量在开发、暂存和生产环境中使用它时问题的解决方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service上启用AEM Edge功能、KV存储区和密钥存储](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44776) | 新文章 | 了解当您需要为AEM as a Cloud Service环境启用AEM Edge Functions、KV Store和Secret Store时，以及部署的边缘函数必须通过其预期端点访问时，该问题的解决方案。 |
| 2026 年 11 月 | [在AEM LTS升级并迁移到 [!DNL Java] 21](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-43989)后未反映的代码更改 | 新文章 | 了解当在升级到[!DNL Java] 21并迁移后（甚至在成功构建后），最近更改的代码未反映在已部署的AEM LTS内部版本中，并且管道根据`.cloudmanager/java-version`文件针对AEM 6.5时，此问题的解决方案。 |
| 2026 年 11 月 | Adobe Launch配置中的[AEM as a Cloud Service：[!UICONTROL 公司]和[!UICONTROL 属性]字段为空](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44247) | 新文章 | 了解当AEM as a Cloud Service中的Adobe Launch配置中的[!UICONTROL 公司]和[!UICONTROL 属性]字段在保存后显示空白或重置且未加载Analytics库时，问题的解决方案。 |
| 2026 年 11 月 | 使用AEP Web SDK集成时，[AEM定位组件显示空白](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45176) | 新文章 | 了解当使用AEM 6.5 LTS创作的目标内容未在使用AEP Web SDK的网站上呈现时，以及在没有默认体验回退的创作预览和发布交付中，目标区域显示为空白时问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5：[!UICONTROL 启动工作流]选项对自定义作者组不可见](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53808) | 新文章 | 了解当AEM 6.5 LTS中的自定义作者组在体验片段上看不到[!UICONTROL 启动工作流]选项时问题的解决方案，即使他们对`/content`、`/conf`和`/var`具有权限也是如此。 |
| 2026 年 11 月 | [Adobe Experience Manager：同事功能定价和成本条件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53801) | 新文章 | 了解在11月16日后为所有用户启用AEM中的同事功能时该问题的解决方案，您需要澄清使用该功能是否会导致额外收费。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由于授权，站点内容管理API范围缺失](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46092) | 新文章 | 了解当您在配置AEM as a Cloud Service API集成并且只有已配置产品（例如Assets）的API可见时，站点内容管理API及其页面级范围不可选择时的问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中启用多项目搜索](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46096) | 新文章 | 了解当AEM Assets搜索一次仅支持一种产品样式或文件名，并且没有内置选项可一次搜索多个术语时问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：正在捕获从ZIP文件提取的资源的初始用户](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46098) | 新文章 | 了解当通过AEM Assets中的默认ZIP提取工作流从ZIP文件中提取的资产将`jcr:createdBy`设置为服务用户而不是上传文件的用户时问题的解决方案。 |
| 2026 年 11 月 | [AEM：用户无法使用[!UICONTROL 使用Adobe登录]身份验证](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46110)登录 | 新文章 | 了解当通过[!UICONTROL 使用Adobe登录]选项登录到AEM时，所有帐户始终无法成功登录，并阻止开发和QA活动，此问题的解决方案。 |
| 2026 年 11 月 | [响应AEM as a Cloud Service生产环境问题通知](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46115) | 新文章 | 了解当自动通知警告您AEM as a Cloud Service生产环境存在问题时，即使问题为暂时性或已解决，并且您已经计划了生产部署时，该问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Dynamic Media中生成资源使用和库存报告](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45804) | 新文章 | 了解当企业用户需要详细的资源使用情况报告和其AEM Dynamic Media租户的完整资源清单以进行资源管理和协调时的问题的解决方案。 |
| 2026 年 11 月 | [在程序转出期间无意中自动发布Live Copy](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45145) | 新文章 | 了解当AEM 6.5.2中的Live Copy页面在程序化转出后立即发布，而Blueprint页面保持未发布状态并且转出配置包含激活操作时，问题的解决方案。 |
| 2026 年 11 月 | [如何在Adobe Experience Manager (AEM)内部部署中减小DataStore大小](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46031) | 新文章 | 了解当本地AEM中的DataStore目录在Lucene索引重新索引或索引修复后未减小且磁盘使用率持续高时问题的解决方案。 |
| 2026 年 11 月 | [解决AEM创作到发布复制期间的&#x200B;*HTTP 403禁止访问*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46034) | 新文章 | 了解当复制代理测试或复制尝试失败，并且AEM发布实例返回`/bin/receive`端点的&#x200B;*HTTP 403 Forbidden*&#x200B;时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service作业队列和线程池配置](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46039) | 新文章 | 了解问题的解决方案，在您需要了解每个AEM as a Cloud Service环境的作业队列和线程池配置值时以及是否可以在何处更改它们。 |
| 2026 年 11 月 | 在Adobe Experience Manager as a Cloud Service中清除[日志保留和版本历史记录](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46051) | 新文章 | 了解当审核或合规性审查需要有关AEM as a Cloud Service管理员和访问日志的存储位置、保留期以及如何检索这些日志的详细信息时，该问题的解决方案。 |
| 2026 年 11 月 | [验证AEM as a Cloud Service中非Adobe管理的端点的安全漏洞报告](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46052) | 新文章 | 了解当安全漏洞报告在被认为与您的AEM as a Cloud Service环境关联的端点上识别发现（如SSH或[!DNL OpenSSH]漏洞）并请求确认端点所有权时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：从 [!DNL Windows] 上载文件夹时缺少文件和压缩的文件名](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46054) | 新文章 | 了解当从[!DNL Windows]向AEM Assets的文件夹上传中静默缺少具有长路径的文件，或者当您单独上传这些文件时其文件名显示压缩时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM 6.5.21： Service Pack降级后的内容片段字段重复](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53845) | 新文章 | 了解当每个Content Fragment中的每个字段在Service Pack降级后在本地AEM 6.5.21生产创作实例中显示两次并且仅保存第二个副本中的编辑时，问题的解决方案。 |
| 2026 年 11 月 | 在AEM Managed Services部署期间[正在解决&#x200B;*504网关超时*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46057) | 新文章 | 了解当最终用户在AEM Managed Services 6.5 LTS版本部署期间和之后加载页面时遇到&#x200B;*504网关超时*&#x200B;错误，并且自动页面抓取显着减慢时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides编辑器：通过痕迹导航删除属性元素会留下空元素](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46061) | 新文章 | 了解当通过新AEM Guides编辑器中的痕迹导航菜单删除属性元素时，仅清除其值，并在XML结构中保留空元素时问题的解决方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中请求历史峰值性能数据](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46063) | 新文章 | 了解在即将到来的峰值期到来之前需要每个AEM实例的CPU历史和内存利用率数据以进行容量规划和监控阈值时，该问题的解决方案。 |
| 2026 年 11 月 | [AEM Assets：版本更新需要与原始资源相同的文件类型](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46065) | 新文章 | 了解AEM Assets视图中的[!UICONTROL 版本]选项卡允许您在上传新版本时仅选择与原始资源具有相同扩展名的文件时该问题的解决方案。 |
| 2026 年 11 月 | 在AEM LTS迁移和Cloud Manager部署后不显示[体验片段](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46069) | 新文章 | 了解在将内容从AEM 6.5迁移到AEM LTS并通过Cloud Manager部署代码更改后，当某些Experience Fragments不显示在已发布的页面上的问题的解决方案。 |
| 2026 年 11 月 | [AEM Guides：上传大于2 GB的HTML5输出ZIP文件失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46074) | 新文章 | 了解在上传大于2 GB的AEM Guides HTML5输出ZIP文件到输出目录时由于&#x200B;*发布失败：上传失败。* 错误，较小文件上传成功。 |
| 2026 年 11 月 | [在AEM内部部署中禁用了如何验证远程验证](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46078) | 新文章 | 了解问题的解决方案，如果贵组织需要确保在本地环境中保持禁用远程验证功能（用于向Adobe报告活动AEM实例数）。 |
| 2026 年 11 月 | 导入具有相同源URL的资源时，[AEM Assets API：*DUPLICATE_URLS*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46085) | 新文章 | 了解当对AEM Assets `/adobe/assets/import/fromUrl` API端点的批量导入请求返回带有&#x200B;*DUPLICATE_URLS*&#x200B;错误代码的&#x200B;*400 Bad Request*&#x200B;时，该问题的解决方案，因为两个或更多文件引用了同一源URL。 |
| 2026 年 11 月 | [数据库初始化因缺少 [!DNL SQL Server] 权限而失败](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45205) | 新文章 | 了解当配置管理器在具有[!DNL JBoss]的[!DNL Windows Server 2016]上的AEM Forms Service Pack 23的数据库初始化步骤中失败，并且服务器日志报告缺少[!DNL SQL Server]权限（例如`CREATE TABLE`和`CREATE VIEW`）时，该问题的解决方案。 |
| 2026 年 11 月 | 重新打开时[复合多字段对话框值未恢复](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45178) | 新文章 | 了解当您重新打开配置了复合多字段的自定义AEM Forms as a Cloud Service自适应表单组件对话框时，仅恢复主字段值时问题的解决方案。 |
| 2026 年 11 月 | [上载和显示带有iXBRL文件的XHTML](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45167) | 新文章 | 了解当您需要将带有内联XBRL (iXBRL)标记的XHTML文件上传到AEM Assets as a Cloud Service，并在网站上显示其内容和资产标题时，问题的解决方案。 |
| 2026 年 11 月 | 使用共享Blob存储迁移AEM内容传输工具期间&#x200B;[*S3 404未找到*&#x200B;错误](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45177) | 新文章 | 了解当使用共享S3或[!DNL Azure] Blob存储的AEM内容传输工具迁移失败并出现&#x200B;*S3 404 Not Found*&#x200B;错误，并且日志引用缺少的Blob标识符和&#x200B;*DataStoreException*&#x200B;时，此问题的解决方案。 |
| 2026 年 11 月 | [内容片段发布后GraphQL持久查询的即时缓存失效](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-45109) | 新文章 | 了解当本地AEM 6.5 Dispatcher缓存GraphQL持久查询响应（如`/graphql/execute.json/...`）并且不会在您发布更新的内容片段后立即失效时问题的解决方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：计划从S3](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53828)引入资源 | 新文章 | 了解当您将定期资源摄取工作流从本地文件系统迁移到AEM as a Cloud Service（不支持本地文件系统访问）时，该工作流处理ZIP包时问题的解决方案。 |
| 2026 年 11 月 | [在AEM Assets中重新处理批次资源所花费的时间比预期要长](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-48763) | 新文章 | 了解当AEM Assets as a Cloud Service中的资产重新处理批次大约需要50分钟（而不是3到5分钟）时间，并且某些批次作业在超时后失败，而资产仍在处理时，该问题的解决方案。 |
| 2026 年 11 月 | 在AEM中使用自定义工作流的[DAM资源停留在[!UICONTROL 正在处理]状态](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-48324) | 新文章 | 了解当通过本地AEM Assets中的自定义工作流上传的资源在发布实例上仍处于[!UICONTROL 正在处理]状态而其他资源通过同一工作流成功处理时，问题的解决方案。 |
| 2026 年 11 月 | 当AEM中存在重复的Dynamic Media配置时，[Assets仍在预处理中](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-46772) | 新文章 | 了解当AEM Assets as a Cloud Service中的资产保持在`pre-processing`状态（即使在重新处理之后），并且Dynamic Media [!UICONTROL 常规设置]页面显示&#x200B;*未能获取数据*&#x200B;时，该问题的解决方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager Cloud Manager沙盒程序中[HTTP *403 Forbidden*&#x200B;和无限期加载](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44205) | 新文章 | 了解当用户（包括管理员）在访问Cloud Manager沙盒程序时看到无限加载进度环和&#x200B;*403禁止访问*&#x200B;错误时的问题的解决方案。 |

### [!DNL Adobe Commerce]视频和支持文章 {#tutorials-commerce}

有关新功能和修复，请参阅[[!DNL Adobe Commerce] as a Cloud Service发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce/cloud-service/release-notes){target="_blank"}或 [!DNL Adobe Commerce] 和 [!DNL Magento Open Source]&#x200B;[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/notes/adobe-commerce/overview){target="_blank"}的发行说明。

#### [!DNL Commerce] 的新教程

获取 [!DNL Adobe Commerce] 最新教程和知识库支持文章。

* [Adobe [!DNL Commerce] 服务指南](https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/home){target="_blank"}
* [产品可用性](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/product-availability){target="_blank"}

Experience League 上的 [!DNL Adobe Commerce] 新教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [导览：浏览商店配置和系统菜单](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/admin/store-configuration-and-system-menu){target="_blank"} | 视频 | 浏览Adobe Commerce中的商店配置和系统菜单，其中涵盖产品网格、筛选、保存的视图和商店范围的设置。 |
| 2026 年 10 月 | [演示：管理客户](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/customers/customer-groups){target="_blank"} | 视频 | 了解Adobe Commerce中的客户组如何允许您针对特定类型的客户定制定价、税则、类别可见性和私有销售。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent概述](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-overview-technical-video){target="_blank"} | 视频 | 了解Adobe Commerce Developer Agent如何在不人工编码的情况下，将纯英语请求转换为已部署、经过测试的店面功能（从创意到实时测试）。 |
| 2026 年 9 月 | [Adobe Commerce开发人员代理Blueprint和开发阶段](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-blueprint-and-develop-stages-technical-video){target="_blank"} | 视频 | 了解开发人员代理如何将纯英文购物车限制规则转换为已批准的Blueprint，然后生成并自验证有效的webhook代码。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent连接集成](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-connect-integrations-technical-video){target="_blank"} | 视频 | 了解在启用该功能之前，如何将开发人员代理生成的代码连接到App Builder、您的Adobe Commerce实例和GitHub。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent配置和测试](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-configure-and-test-technical-video){target="_blank"} | 视频 | 了解如何配置购物车限制规则的业务设置，并在店面中测试该设置，而无需更改或重新部署代码。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent部署、关联和安装](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-deploy-associate-and-install-technical-video){target="_blank"} | 视频 | 了解如何部署开发人员代理的应用程序，然后在Adobe Commerce管理员中关联并安装该应用程序以激活新的webhook功能。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent迁移现有代码](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-migrate-existing-code-technical-video){target="_blank"} | 视频 | 了解如何使用迁移评估工具扫描旧版模块，然后让开发人员代理将其重建为经过测试的App Builder扩展。 |
| 2026 年 9 月 | [Adobe Commerce开发人员代理结论](https://experienceleague.adobe.com/zh-hans/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-conclusion-technical-video){target="_blank"} | 视频 | Commerce Developer Agent演练的总结，通过要求或旧版扩展来实现无需手动编码且经过测试的有效商店功能。 |

#### 新的 [!DNL Commerce] 支持知识库{#kb-commerce}

Adobe Commerce 的新文章和现有文章的更新。

| 发布日期 | 名称 | 类型 | 描述 |
| --------- | -------- | --------- | --------- |
| 2026 年 11 月 | [[!DNL Quality Patches Tool] （QPT）](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/tools/quality-patches-tool/patches-available-in-qpt/patches-available-in-qpt-tool-overview) | 新文章 | 已发布有关如何应用QPT 1.1.84、QPT 1.1.85和QPT 1.1.86中提供的修补程序的新文章，这些文章可在各自的章节中找到。 |
| 2026 年 11 月 | [获取站点创建者工具和Commerce的出站IP地址](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-41774) | 新文章 | 了解在站点创建者工具与Adobe Commerce端点集成时返回的&#x200B;*端点被拒绝*&#x200B;错误问题的解决方案，因为Commerce端点未配置为接受来自该工具出站IP地址的连接。 |
| 2026 年 11 月 | [在Adobe CIF Cloud Sites中启用AEM Cloud加载项需要Commerce权限](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-44456) | 新文章 | 了解当无法在Cloud Manager for AEM Sites as a Cloud Service中启用CIF加载项、安装或激活该加载项的选项不可用，或者由于所需的CIF点数不可用而导致安装失败时，该问题的解决方案。 |

### [!DNL Adobe Target]视频和支持文章 {#tutorials-target}

有关新功能和修复，请参阅[[!DNL Adobe Target] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/target/using/release-notes/release-notes){target="_blank"}。

#### [!DNL Target] 的新教程

访问 [!DNL Adobe Target] [教程](https://experienceleague.adobe.com/zh-hans/docs/target-learn/tutorials/overview)获取最新内容。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [基于配置文件属性的推荐](https://experienceleague.adobe.com/zh-hans/docs/target-learn/tutorials/recommendations/most-viewed-by-profile-attribute){target="_blank"} | 视频 | 了解如何使用Adobe Target的“查看次数最多”配置文件属性功能来提供本地化的、特定于区段的推荐，而不是一个放之四海而皆准的人气列表。 |

### [!DNL Adobe Campaign]视频和支持文章 {#tutorials-campaign}

有关新功能和修复，请参阅[[!DNL Campaign] v8](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/releases/release-notes){target="_blank"}、[[!DNL Campaign Classic] v7](https://experienceleague.adobe.com/zh-hans/docs/campaign-classic/using/release-notes/latest-release){target="_blank"}、[[!DNL Campaign] Web用户界面](https://experienceleague.adobe.com/zh-hans/docs/campaign-web/v8/release-notes/release-notes){target="_blank"}和[[!DNL Campaign Standard]](https://experienceleague.adobe.com/zh-hans/docs/campaign-standard/using/release-notes/release-notes){target="_blank"}的发行说明。

#### [!DNL Campaign] 的新教程

查看 Adobe Campaign 的最新视频教程和支持文章。

* 要查找教程和文档，请参阅[Campaign文档和视频教程主页](https://experienceleague.adobe.com/zh-hans/docs/campaign)

<!-- 
| Published | Application | Name | Type | Description |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| August 2025 | Campaign v8 Web User Interface |[Enhance a delivery with dynamic content](https://experienceleague.adobe.com/zh-hans/docs/campaign){target="_blank"} | Video tutorial | Learn how to use the generative AI powered Content Generator to create and enhance the email content, optimizing your email deliveries to better resonate with your audience. |
| August 2025 | Campaign v8 Web User Interface |[Configure JavaScript code activity](https://experienceleague.adobe.com/zh-hans/docs/campaign-web-learn/tutorials/workflows/configure-java-script-code-activity){target="_blank"} | Video tutorial | Learn how to use the JavaScript Code activity in Adobe Campaign Web v8 to enhance your workflows. This tutorial covers both simple and advanced scripting modes. It explains execution settings and error handling. View real-world examples, such as targeting VIP profiles, transforming data, and triggering conditional operations. | 
-->

#### 新的 [!DNL Campaign] 支持知识库{#kb-campaign}

[!DNL Campaign] 的新文章和现有文章的更新。

| 发布日期 | 名称 | 类型 | 描述 |
| --------- | ---- | ---- | ----------- |
| 2026 年 11 月 | 已取消或停止的投放无法访问[镜像页面](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-52534) | 新文章 | 了解当Adobe Campaign v8中未显示某些电子邮件投放的镜像页面，受影响的投放处于&#x200B;*已取消*&#x200B;或&#x200B;*已停止*&#x200B;状态，并且呈现镜像页面所需的投放资源不再可用时，此问题的解决方案。 |

### [!DNL Adobe Journey Optimizer]视频和支持文章 {#tutorials-ajo}

有关新功能和修复，请参阅[[!DNL Journey Optimizer] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/whats-new/release-notes){target="_blank"}。

#### [!DNL Journey Optimizer] 的新教程

查看有关Experience League的最新教程和支持文章。

| 发布日期 | 应用程序 | 名称 | 类型 | 描述 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [使用渠道优化来联系他们参与的客户](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/journeys/use-channel-optimization){target="_blank"} | 视频 | 了解如何使用操作组将电子邮件、推送和短信结合起来，然后通过手动优先级、客户偏好或 AI 参与度分数来优化渠道选择。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [使用自然语言创建历程条件](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/journeys/create-journey-conditions-using-natural-language){target="_blank"} | 视频 | 了解[!DNL Journey Optimizer] AI如何在不编写表达式语言的情况下将纯英语提示转换为历程条件。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [探索忠诚度挑战的配置选项](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/loyalty/set-up-loyality/explore-the-configuration-options-for-loyalty-challenges){target="_blank"} | 视频 | 探索支持忠诚度挑战的配置选项，包括全局设置、报告、奖励、事件映射、产品清单和排除项。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [设置Android的实时更新](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/channels/live-activities/android-live-updates){target="_blank"} | 视频 | 了解如何在Journey Optimizer中配置Android实时更新渠道，以通过营销活动和API提供实时、永久的客户体验。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [设置忠诚度数据摄取：连接并映射忠诚度数据](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/connect-and-map-loyalty-data){target="_blank"} | 视频 | 了解如何创建HTTP API连接和数据流，然后将传入的忠诚度用户档案和事件字段映射到您在Journey Optimizer Loyalty中的数据集。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [设置忠诚度数据摄取：验证忠诚度数据并配置绩效报表](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/verify-loyalty-data-and-configure-performance-reporting){target="_blank"} | 视频 | 了解如何在Experience Platform中验证忠诚度配置文件和事件数据，然后在忠诚度绩效设置中选择数据集并优先处理KPI。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [设置会员数据摄取：准备会员数据结构](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/prepare-loyalty-data-structures){target="_blank"} | 视频 | 了解如何在Experience Platform中设置接收忠诚度会员和事件数据所需的XDM架构和启用配置文件的数据集。 |

#### 新的 [!DNL Journey Optimizer] 支持知识库{#kb-ajo}

[!DNL Journey Optimizer] 的新文章和现有文章的更新。

| 发布日期 | 名称 | 类型 | 描述 |
| --------- | ---- | ---- | ----------- |
| 2026 年 11 月 | [使用`metadata.custom`](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-53681)在Journey Optimizer自定义SMS提供程序有效负载中传递计算字段值 | 新文章 | 了解当您在Journey Optimizer自定义SMS API凭据的提供程序有效负载中定义额外字段，并需要通过`metadata.custom`传递计算的字段值时，问题的解决方案。 |


#### [!DNL Journey Optimizer] 的更多资源

* [[!DNL Journey Optimizer] 文档](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target="_blank"} - [操作方法视频](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/overview){target="_blank"}
* [决策管理文档](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/decisioning/offer-decisioning/get-started-decision/starting-offer-decisioning){target="_blank"} - [操作方法视频](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/decision-capabilities/decision-management/introduction-to-decision-management){target="_blank"} - [最新文档更新](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/whats-new/documentation-updates){target="_blank"}

### [!DNL Adobe Journey Optimizer B2B Edition]视频和支持文章 {#tutorials-ajo-b2b}

有关新功能和修复，请参阅[[!DNL Journey Optimizer B2B Edition] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-b2b/user/release-notes){target="_blank"}。

#### [!DNL Journey Optimizer B2B Edition] 的新教程

查找 Journey Optimizer B2B Edition 的学习资源。

* [[!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-b2b){target="_blank"}（全部自助）
* [!DNL Journey Optimizer B2B Edition] 的[产品文档](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-b2b/user/guide-overview){target="_blank"}
* [!DNL Journey Optimizer B2B Edition] 的[视频概述和教程](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-b2b-learn/tutorials/overview){target="_blank"}

### [!DNL Adobe Marketo Engage]视频和支持文章 {#tutorials-marketo}

有关新功能和修复，请参阅[[!DNL Marketo Engage] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/release-notes/current){target="_blank"}。

#### [!DNL Marketo] 的新教程

为 Adobe Marketo 发布的新教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [发送电子邮件给Designer概述](https://experienceleague.adobe.com/zh-hans/docs/marketo-learn/tutorials/email-marketing/email-designer-overview){target="_blank"} | 视频 | 进一步了解Marketo Engage中的高级电子邮件Designer。 |
| 2026 年 9 月 | [Sales Qualifier概述](https://experienceleague.adobe.com/zh-hans/docs/sales-qualifier/using/home){target="_blank"} | 视频 | 了解Sales Qualifier产品，包括其特性和功能。 |

* [Marketo Engage教程](https://experienceleague.adobe.com/zh-hans/docs/marketo-learn/tutorials/overview){target="_blank"} — 浏览教程库并充分利用Marketo Engage。

有关最新的产品文档，请参阅 [Marketo 产品文档](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/home){target="_blank"}主页。

<!-- 
#### New [!DNL Marketo] support knowledge base

New articles and updates to existing articles for [!DNL Marketo].

| Published | Name | Type | Description |
| ----------- | ---------- | ---------- | ---------- |
| February 2026 | [Understanding persistent report subscriptions for standard analytics reports](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-29909){target="_blank"} | New article | Learn about the solutions to the issue when Marketo Engage continues sending scheduled subscription emails for standard workspace-level analytics reports even when the report isn't a custom or standalone report. |
-->

### [!DNL Adobe Workfront]视频和支持文章 {#tutorials-workfront}

有关新功能和修复，请参阅[[!DNL Workfront] 产品版本](https://experienceleague.adobe.com/zh-hans/docs/workfront/using/product-announcements/product-releases/product-releases){target="_blank"}或[[!DNL Workfront Fusion] 版本活动](https://experienceleague.adobe.com/zh-hans/docs/workfront-fusion/using/fusion-release-activity/fusion-release-activity){target="_blank"}。

#### [!DNL Workfront] 的新教程

Experience League 上的新 [!DNL Workfront] 教程和活动。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [路由器演练](https://experienceleague.adobe.com/docs/workfront-learn/tutorials-workfront/fusion/universal-connectors-and-routing/routers-walkthrough.html?lang=zh-Hans){target="_blank"} | 视频 | 浏览Adobe Workfront Fusion中的路由器。 |

<!--
#### New [!DNL Workfront] support knowledge base

New articles and updates to existing articles for [!DNL Workfront].

| Published | Name | Type | Description |
| ----------- | ---------- | ---------- | ---------- |
| August 2025 | [Calendar appears blank when owner is deactivated in Workfront](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27192){target="_blank"} | New article | Learn about the solutions to the issue when the owner of a calendar is deactivated, the calendar becomes blank, and no tasks or events are visible. |
| August 2025 | [Error appears when assigning resource managers in Workfront](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27251){target="_blank"} | New article | Learn about the solutions to the issue when the error *Only users with a plan license can be added as resource managers* occurs when attaching a project template that includes resource managers without the required license type. |
| August 2025 | [Issue to project conversion grants home group "view" access by default in Workfront](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27261){target="_blank"} | New article | Learn about the solutions to the issue when converting an issue into a project using a template in Adobe Workfront, the creator's home group automatically receives view access to the resulting project. |
| August 2025 | [Duplicate folders auto-created in Workfront via [!DNL Fusion] scenarios](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27287){target="_blank"} | New article | Learn about the solutions to the issue when duplicate folders are automatically created in certain Adobe Workfront projects due to active [!DNL Fusion] connections. |
| August 2025 | [Unable to report on specific approver actions in Adobe Workfront](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27298){target="_blank"} | New article | Learn about the solutions to the issue when Adobe Workfront reports don't natively support isolating actions taken by specific approvers in multi-stage approval workflows. |
| August 2025 | [Unable to attach template to an existing project in Workfront](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27305){target="_blank"} | New article | Learn about the solutions to the issue when an error occurs when attaching a template to an existing project in Adobe Workfront related to system-wide sharing permissions settings. |
-->

有关最新的产品文档，请参阅 [Adobe [!DNL Workfront] 文档主页](https://experienceleague.adobe.com/zh-hans/docs/workfront/using/home){target="_blank"}。

### [!DNL Adobe GenStudio for Performance Marketing]视频和支持文章 {#tutorials-genstudio-marketing}

有关新功能和修复，请参阅[[!DNL GenStudio for Performance Marketing] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/release-notes#latest){target="_blank"}。

#### [!DNL GenStudio] 的新教程

GenStudio for Performance Marketing 视频教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 7 月 | [GenStudio Figma集成演示](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/integrations/figma-plugin#convert-figma-frames-to-photoshop){target="_blank"} | 视频 | 观看GenStudio for Performance Marketing中Figma集成的演示，包括如何将Figma帧转换为Photoshop。 |

**GenStudio for Performance Marketing 资源**

* [GenStudio for Performance Marketing](https://experienceleague.adobe.com/zh-hans/browse/genstudio-for-performance-marketing){target="_blank"}（全自助）
* GenStudio for Performance Marketing [的产品文档](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/home){target="_blank"}
* [GenStudio for Performance Marketing](https://business.adobe.com/cn/products/genstudio-for-performance-marketing.html) 产品信息

### [!DNL Adobe Pass]视频和支持文章 {#tutorials-pass}

[!DNL Adobe Pass] 是一个多屏幕电视平台，可帮助广播公司、有线电视网和服务提供商创造有吸引力的个性化观看体验并从中盈利。 有关新功能和修复，请参阅[[!DNL Adobe Pass] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/pass/authentication/product-releases/2026/auth-rn-370){target="_blank"}。

* [Adobe Pass 文档](https://experienceleague.adobe.com/zh-hans/docs/pass){target="_blank"}，查找版本特有的信息、系统要求、限制、已修复问题和已知问题。

### [!DNL Adobe Document Cloud]视频和支持文章 {#tutorials-document-cloud}

查看为 [!DNL Document Cloud] 发布的新教程，包括 [!DNL Acrobat Services] 和 [!DNL Acrobat Sign]。

| 发布日期 | 应用程序 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | Acrobat | [创建播客](https://experienceleague.adobe.com/zh-hans/docs/document-cloud-learn/acrobat-learning/get-started/ai/podcast){target="_blank"} | 视频 | 了解如何从Acrobat Studio中的文档创建AI生成的播客，然后随着内容的更改对其进行自定义和更新。 |
| 2026 年 10 月 | Acrobat Analyzer | [构造：查找分包中的利润风险](https://experienceleague.adobe.com/zh-hans/docs/document-cloud-learn/acrobat-learning/analyzer/use-cases/identify-margin-erosion){target="_blank"} | 视频 | 了解建筑和项目团队如何使用Acrobat Studio中的Analyser在影响利润率之前查找未完成的更改单、过期的RFI以及分包合同保护中的漏洞。 |
| 2026 年 10 月 | Acrobat Analyzer | [信息安全审核：识别供应商风险](https://experienceleague.adobe.com/zh-hans/docs/document-cloud-learn/acrobat-learning/analyzer/use-cases/vendor-risk){target="_blank"} | 视频 | 了解Acrobat Studio中的Analyzer如何主动识别供应商合同中的信息安全风险。 |

要浏览 [!DNL Document Cloud] 教程，请参阅：

* [Adobe Acrobat](https://experienceleague.adobe.com/zh-hans/docs/document-cloud-learn/acrobat-learning/overview){target="_blank"}
* [Adobe Acrobat Sign](https://experienceleague.adobe.com/zh-hans/docs/document-cloud-learn/sign-learning-hub/overview){target="_blank"}
* [Adobe Acrobat 服务 API 教程](https://experienceleague.adobe.com/zh-hans/docs/acrobat-services-learn/tutorials/overview){target="_blank"}
* [Document Cloud学习与支持](https://helpx.adobe.com/cn/support/document-cloud.html)

### [!DNL Adobe Creative Cloud for enterprise]视频和支持文章 {#tutorials-creative-cloud}

浏览 [Creative Cloud 企业版](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/overview){target="_blank"}教程库，以获取更多内容。

Adobe基于节点的创意自动化工具[!DNL Firefly Graph]的新教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [填补剪裁中的空白：B卷、音频和过早结束的剪辑](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/fill-gaps){target="_blank"} | 视频 | 了解如何使用Premiere中的“创成扩展”，从已有的剪辑生成额外的素材，以便能够精确地根据需要进行剪切。 |
| 2026 年 10 月 | [几分钟内即可形成无缝矢量模式，而不是几小时](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/seamless-vector){target="_blank"} | 视频 | 了解如何使用生成模式在Illustrator中构建无缝品牌模式，添加您自己的徽标图标，扩展重复范围，以及使用创新型重新着色来构建三种颜色。 |
| 2026 年 10 月 | [将平面矢量图转换为任意角度而不重新绘制](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/turn-flat-vector-art){target="_blank"} | 视频 | 了解如何使用文本到图案来探索选项、将您自己的品牌图案添加到重复项、为不同应用程序调整图案大小以及从一种可编辑设计构建三种颜色方式。 |
| 2026 年 10 月 | [更快地完成粗略剪辑](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/rough-cut){target="_blank"} | 视频 | 了解如何在Premiere中使用基于文本的编辑和Media Intelligence从访谈和B滚中构建粗略剪辑，而无需翻阅每个剪辑。 |
| 2026 年 10 月 | [生成预设，以便在拍摄过程中保持颜色一致](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/build-presets){target="_blank"} | 视频 | 了解如何在Lightroom中构建颜色预设，然后在Firefly中通过批量操作将该颜色级别应用于一批图像。 |
| 2026 年 10 月 | 午餐前[20条路线，从一则简讯开始](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/one-brief){target="_blank"} | 视频 | 了解如何使用Firefly展示板将创意简报转换为视觉方向共享展示板，然后进一步编辑为两三个值得辩护的展示板。 |
| 2026 年 10 月 | [从简介到情节提要：在生产之前探索视频方向](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/brief-to-storyboard){target="_blank"} | 视频 | 了解如何在Firefly展示板上将简介和几个参考转换为情节提要帧、生成短动画测试并并排比较两个方向。 |
| 2026 年 10 月 | [加快润饰速度并保持原始像素](https://experienceleague.adobe.com/zh-hans/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/retouch-faster){target="_blank"} | 视频 | 了解如何在Photoshop中使用“协调”为产品照片添加自然阴影，同时保持原始像素完好无损。 |

### [!DNL Adobe Brand Concierge]视频和支持文章 {#tutorials-brand-concierge}

有关新功能和修复，请参阅[[!DNL Brand Concierge] 发行说明](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/release-notes/current){target="_blank"}。

#### [!DNL Brand Concierge] 的新教程

查看[!DNL Adobe Brand Concierge]的新教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 11 月 | [在Marketo中使用Brand Concierge活动](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/live-chat-and-meeting-booking/use-brand-concierge-activities-in-marketo){target="_blank"} | 教程 | 了解Brand Concierge如何将潜在客户详细信息和参与活动发送到Marketo，以及如何在智能营销活动中使用它们。 |
| 2026 年 11 月 | [配置实时聊天和会议的可用性和路由](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/live-chat-and-meeting-booking/configure-availability-and-routing-for-live-chat-and-meetings){target="_blank"} | 教程 | 了解代表如何设置其可用性，以及管理员如何为Brand Concierge Live Chat和Meeting Booking创建路由规则。 |
| 2026 年 10 月 | [Live Chat和会议预订：端到端体验](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/live-chat-and-meeting-booking/live-chat-and-meeting-booking-end-to-end-experience){target="_blank"} | 教程 | 了解Brand Concierge如何通过Live Chat或Meeting Booking将网站访客与代表连接起来。 |
| 2026 年 10 月 | [使用查询服务和终端导出对话](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/getting-started/exporting-conversations-using-query-service-and-terminal){target="_blank"} | 教程 | 了解如何使用Brand Concierge查询服务和终端保存和导出Experience Platform对话。 |
| 2026 年 10 月 | [使用Adobe CX Enterprise Coworker导出对话](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/getting-started/exporting-conversations-using-adobe-cx-enterprise-coworker){target="_blank"} | 教程 | 了解如何使用Brand Concierge查询服务和同事保存和导出Experience Platform对话。 |
| 2026 年 10 月 | [多语言功能](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/getting-started/multilingual-capabilities){target="_blank"} | 教程 | 了解Brand Concierge如何让您为每个礼宾实例选择响应语言，这样即使知识源使用其他语言，对话也会本地化。 |
| 2026 年 10 月 | [测量质量并设置护栏](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/go-live-guide/measuring-quality-and-setting-guardrails){target="_blank"} | 教程 | 了解如何构建一组黄金的示例问题和理想答案，并为敏感主题定义护栏，以在启动之前衡量和验证Brand Concierge的质量。 |
| 2026 年 10 月 | [与Marketo集成](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/getting-started/integration-with-marketo){target="_blank"} | 教程 | 了解Brand Concierge如何与Marketo Engage集成，以便通过Concierge对话捕获的潜在客户作为可在Smart Campaigns中使用的本机活动自动流入Marketo。 |
| 2026 年 10 月 | [技术设置和可选功能](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/go-live-guide/technical-setup-and-optional-features){target="_blank"} | 教程 | 了解部署Brand Concierge所需的技术设置（标签管理、页面定位、AEP沙盒和数据流）以及会议预订、实时聊天和Marketo集成等可选功能。 |
| 2026 年 10 月 | [您的上线前核对清单和转出计划](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/go-live-guide/your-pre-go-live-checklist-and-rollout-plan){target="_blank"} | 教程 | 浏览Brand Concierge的上线前核对清单，了解如何从内部测试到完全流量逐步推出，同时在此过程中监控质量。 |

### [!DNL Adobe Brand Visibility] （以前为[!DNL Adobe LLM Optimizer]）视频和支持文章 {#tutorials-llm-optimizer}

有关新功能和修复，请参阅[[!DNL Brand Visibility] 发行说明](https://abv.adobe.com/articles/release-notes){target="_blank"}。

#### [!DNL Brand Visibility] 的新教程

查看[!DNL Adobe Brand Visibility]的新教程。

| 发布日期 | 名称 | 类型 | 描述 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [什么是Google首选源？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/news-and-insights/what-are-google-preferred-sources){target="_blank"} | 视频 | 了解Google的首选源功能的功能、它为什么增长迅速，以及如何通过两行HTML添加它。 |
| 2026 年 10 月 | [什么是WebMCP？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/news-and-insights/what-is-webmcp){target="_blank"} | 视频 | 了解WebMCP如何让网页公开AI代理可以直接调用的工具、它与MCP有何不同以及在何处开始。 |
| 2026 年 10 月 | [Impact Measurement Engine如何工作？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work){target="_blank"} | 视频 | Adobe Brand Visibility中的影响测量引擎可测量优化之前和之后的AI可见性，并自动构建之前和之后报表。 |
| 2026 年 10 月 | [是否必须优化整个网站？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/do-you-have-to-optimize-your-entire-website){target="_blank"} | 视频 | 了解Adobe Brand Visibility如何让您选择要优化的页面、代理其余的页面而不更改，以及随时回滚。 |
| 2026 年 10 月 | 2026年5月从ChatGPT增加[引荐流量](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/referral-traffic-increase-from-chatgpt-in-may-2026){target="_blank"} | 视频 | 了解ChatGPT现在如何将品牌提及超链接，推动引荐流量增长约60%，并将其从品牌渠道重新转变为流量渠道。 |
| 2026 年 10 月 | [AI助理如何决定何时使用外部源以及什么是引用？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/how-do-ai-assistants-decide-when-to-use-outside-sources-and-what-are-citations){target="_blank"} | 视频 | 了解AI助理如何在从训练数据中回答和检索实时源之间做出选择，以及引文的真实含义，包括为什么某些引文会出现幻觉。 |
| 2026 年 10 月 | [如何编写提示，为您提供可靠的可重复的GEO分析](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/how-do-you-write-prompts-that-give-you-reliable-repeatable-geo-insights){target="_blank"} | 视频 | 学习将GEO提示视为现实、具体且可重复的测试案例，并对它们进行版本更改以获取稳定、可靠的AI可见性见解。 |
| 2026 年 10 月 | [在GEO中还无法测量的内容以及测量将如何随着时间的推移而改进](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/what-we-cant-measure-well-yet-in-geo-and-how-measurement-will-improve-over-time){target="_blank"} | 视频 | GEO测量比较困难，因为AI具有不确定性，并且因地区和个性化而异。 看看今天很难衡量什么，以及它正在如何改进。 |
| 2026 年 10 月 | [哪些技术基础知识可帮助LLM正确抓取和解读您的网站？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/what-technical-basics-help-llms-crawl-and-interpret-your-website-correctly){target="_blank"} | 视频 | 了解可让LLM抓取您的网站的技术基础知识，从robots.txt和CDN机器人规则到客户端渲染，让您的内容保持可见性和可编辑性。 |
| 2026 年 10 月 | [什么是代理流量，它如何为优化决策提供信息？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/what-is-agentic-traffic-and-how-can-it-inform-optimization-decisions){target="_blank"} | 视频 | 代理流量正在与您的网站进行AI交互。 了解监控点击量、成功率和内容可见度如何指导您的优化决策。 |
| 2026 年 10 月 | [添加AI友好页面摘要隐藏吗？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/is-adding-ai-friendly-page-summaries-cloaking){target="_blank"} | 视频 | 了解为什么为代理添加对AI友好的摘要不会遮蔽，因为Edge中的优化会重新组织页面上已有的内容。 |
| 2026 年 10 月 | [LLM的工作方式：营销人员指南](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/how-llms-work-a-marketers-guide){target="_blank"} | 视频 | 了解RAG中有多少语言模型可以预测、学习和检索资源，以及为什么引用是GEO新的可见性。 |
| 2026 年 10 月 | [在AI答案中被提及和被引用之间有何区别？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/what-is-the-difference-between-being-mentioned-and-being-cited-in-an-ai-answer){target="_blank"} | 视频 | 提及内容会在文本中命名您的品牌；引文会将您的页面链接为源。 了解为何引文来自检索并且是更强的可见性信号。 |
| 2026 年 10 月 | [为什么情绪在AI答案中很重要？情绪分析会漏掉哪些内容？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/brand-presence/why-does-sentiment-matter-in-ai-answers-and-what-can-sentiment-analysis-miss){target="_blank"} | 视频 | 情绪决定了AI如何诠释你的品牌，但分析可能会误读讽刺和行业术语。 了解上下文在跟踪它时为什么很重要。 |
| 2026 年 10 月 | [如何监视AI品牌响应中的区域差异](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/brand-presence/how-to-monitor-regional-differences-in-ai-brand-responses){target="_blank"} | 视频 | 人工智能答案因地区而异。 了解为什么将位置写入提示本身会使品牌监控反映客户实际看到的内容。 |
| 2026 年 10 月 | [Bing网站管理员工具人工智能性能报表](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/bing-webmaster-tools-ai-performance-report){target="_blank"} | 视频 | 探索Microsoft的Bing网站管理员工具AI性能报表 — 它如何跟踪AI答案中的引用以及它对于GEO可见性的含义。 |
| 2026 年 10 月 | [LLMs.txt：它是否相关？ （2026年6月）](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/llmstxt-is-it-relevant-june-2026){target="_blank"} | 视频 | 一项对近5000个AEM网站的审计表明，LLMs.txt的采用率很小，引用率也微不足道，但谷歌现在能读懂它，因此创建这种网站就是廉价保险。 |
| 2026 年 10 月 | [为什么应定期监视AI助理对您的品牌或主题的评价？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/brand-presence/why-should-you-regularly-monitor-what-ai-assistants-say-about-your-brand-or-topic){target="_blank"} | 视频 | AI答案会随着模型和Web更新而快速变化。 定期监控是品牌叙事的质量保证，可及早发现错误和丢失的引用。 |
| 2026 年 10 月 | [大型语言模型如何决定其响应中要包含哪些引文？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/how-do-large-language-models-llms-decide-which-citations-to-include-in-their-responses){target="_blank"} | 视频 | LLM关注许多子查询并引用在所有子查询中排名靠前的源，因此深入的话题报道和SEO仍然驱动着哪些品牌被引用。 |
| 2026 年 10 月 | [如何改进AI助理对您的产品或服务的评价？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/brand-presence/what-can-you-do-to-improve-what-ai-assistants-say-about-your-products-or-services){target="_blank"} | 视频 | 通过使您的网站成为最清晰、最一致的来源，并调整AI提到的有关您品牌的第三方来源，改进AI对您的评价。 |
| 2026 年 10 月 | [为什么将提示映射到角色，以及如何为不同的受众定制提示？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/foundations/why-map-prompts-to-personas-and-how-do-you-tailor-prompts-to-different-audiences){target="_blank"} | 视频 | 将提示映射到真实角色可显示内容在何处获胜或失败，因为在整个受众中平均可见性会隐藏您在AI答案中的真实立场。 |
| 2026 年 10 月 | [提高低代理流量域的品牌权限](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/brand-presence/increasing-brand-authority-for-low-agentic-traffic-domains){target="_blank"} | 视频 | 构建可提升搜索排名和AI引用次数的链接、提及次数和声誉，然后使用Adobe Brand Visibility对其进行测量，即使在AI流量较低时也是如此。 |
| 2026 年 10 月 | [什么是Edge优化？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/what-is-optimize-at-the-edge){target="_blank"} | 视频 | Edge中的优化位于您的CDN中，并且为人工智能机器人提供预呈现的HTML，以便它们能够看到隐藏在客户端JavaScript后面的内容，而不会对用户产生任何影响。 |
| 2026 年 10 月 | [什么是可见度分数，应该使用什么指标来衡量AI可见性？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/measurement/what-is-visibility-score-and-what-metrics-should-you-use-to-measure-ai-visibility){target="_blank"} | 视频 | 可见度分数汇总提及次数、引用次数、位置和情绪。 了解它衡量的指标以及与其配对的量度，以使AI可见性可操作。 |
| 2026 年 10 月 | [AI机器人遮盖的预呈现内容是否为？](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/technical/is-pre-rendering-content-for-ai-bots-cloaking){target="_blank"} | 视频 | 预渲染不会掩盖。 它只是让AI代理能够查看人类看到的相同内容，从而匹配Google关于JavaScript渲染的指导。 |
| 2026 年 10 月 | [Google现在通过AI概述回答您的品牌名称](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility-learn/tutorials/news-and-insights/google-now-answers-your-brand-name-with-an-ai-overview){target="_blank"} | 视频 | Google现在为大多数品牌名称搜索显示AI概述。 了解您的品牌发生了哪些变化（从引文到搜索控制台展示次数），以及要观看哪些变化。 |

### 客户数据管理 - 意见 {#tutorials-voices}

[客户数据管理意见](https://experienceleague.adobe.com/zh-hans/events#f-el_event_series=Customer%20Data%20Management%20Voices){target="_blank"}是您作为客户数据管理技术和营销实践领导者和专家的目标。 本教程合集是一项综合性学习资源，帮助您聆听同行经验、获取灵感，并了解营销技术（MarTech）领域的最新发展。 无需注册。

### 客户体验编排Blueprint {#tutorials-blueprints}

[客户体验编排Blueprint](https://experienceleague.adobe.com/zh-hans/docs/blueprints-learn/architecture/overview){target="_blank"}是可重复的实施，可让您处理战略并快速解决既定的业务问题。 每个 Blueprint 都提供了一系列构件，这些构件说明了高价值业务问题、体系结构、实施步骤、技术注意事项以及指向相关文档的链接。

[回到顶部](#top)
