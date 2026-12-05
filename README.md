# daily.english

每天 5 个生活与职场高频英语词，音标 + 例句 + 记忆法，5 分钟学完。

> 拾起碎片时光，慢慢变厉害。

公众号「词汇拾光」采用每日主副两篇内容：头条是「每日 5 词」，次条是英文全文在前、完整中文译文在后的历史阅读。两篇同属一个目标日期，自动化只准备草稿，由运营者审阅后决定是否发布。

## 目录结构

| 路径 | 说明 |
|------|------|
| `archive/` | 每期 Markdown 归档，可直接阅读 |
| `wechat/words-episode-N.json` | 每期单词原始数据（音标、释义、例句、记忆贴士） |
| `wechat/lesson-episode-N.json` | 情境对话、用法辨析、易错点与练习（第 7 期起） |
| `outputs/words-episode-N.html` | 每期在线页面，带语音朗读 |
| `wechat/push_wechat.py` | 微信公众号草稿脚本，支持单篇及「单词头条 + 历史次条」多图文 |
| `wechat/history-YYYY-MM-DD.json` | 每日英文历史的双语正文、练习和来源数据，独立于每日五词期数 |
| `wechat/history_article.py` | 生成历史文章归档、页面与多图文次条素材 |
| `wechat/history-card-YYYY-MM-DD.json` | 含完整双语正文和封面的公众号次条素材 |
| `wechat/brand-copy.md` | 品牌文案：简介、自动回复、底部引导语 |

## 往期

| 期数 | 日期 | 单词 |
|------|------|------|
| [第 57 期：用街名与地标核实咖啡馆路线](archive/2026-12-04.md) | 2026-12-04 | avenue · block · opposite · landmark · destination |
| [第 56 期：衬衫不合身时核实换码](archive/2026-11-30.md) | 2026-11-30 | tight · sleeve · length · fit · exchange |
| [第 55 期：胃口不大时核实份量与辣度](archive/2026-11-27.md) | 2026-11-27 | menu · portion · appetite · recommend · mild |
| [第 54 期：办公室闷时协商开窗通风](archive/2026-11-26.md) | 2026-11-26 | stuffy · temperature · breeze · circulate · comfortable |
| [第 53 期：寄杯子前重新包装](archive/2026-11-25.md) | 2026-11-25 | fragile · wrap · cushion · secure · seal |
| [第 52 期：买背包前核实拉链质量与保修](archive/2026-11-23.md) | 2026-11-23 | compare · quality · durable · defect · warranty |
| [第 52 期：买背包前核实拉链质量与保修](archive/2026-11-23.md) | 2026-11-23 | compare · quality · durable · defect · warranty |
| [第 51 期：把跑题会议拉回房间选择](archive/2026-11-19.md) | 2026-11-19 | agenda · focus · relevant · decision · conclude |
| [第 50 期：排查桌子晃动的原因](archive/2026-11-18.md) | 2026-11-18 | loose · tighten · uneven · fold · stable |
| [第 49 期：确认社团合照的公开范围](archive/2026-11-17.md) | 2026-11-17 | private · permission · consent · crop · blur |
| [第 48 期：印刷报价超出预算后保住印量](archive/2026-11-16.md) | 2026-11-16 | budget · afford · expense · reduce · quotation |
| [第 47 期：移走堵住活动室通道的纸箱](archive/2026-11-13.md) | 2026-11-13 | entrance · passage · storage · prohibit · designate |
| [第 46 期：室友轮换家务](archive/2026-11-12.md) | 2026-11-12 | chore · divide · equal · responsibility · rotate |
| [第 45 期：露天电影遇雨后更换场地](archive/2026-11-11.md) | 2026-11-11 | forecast · shelter · venue · alternative · proceed |
| [第 44 期：演讲彩排时调整投影](archive/2026-11-10.md) | 2026-11-11 | [汉代邮书若迟到：河西驿路怎样倒查责任](archive/history-2026-11-11.md) | [阅读页面](outputs/history-2026-11-11.html) |
| 2026-11-10 | audience · visible · glare · adjust · contrast |
| [第 43 期：调查报告交付前核对数据](archive/2026-11-09.md) | 2026-11-09 | allocate · compile · assess · refine · distribute |
| [第 42 期：水槽漏水后止水并报修](archive/2026-11-08.md) | 2026-11-08 | leak · pipe · bucket · shut · repair |
| [第 41 期：雨伞落在咖啡馆，确认并取回](archive/2026-11-07.md) | 2026-11-07 | umbrella · counter · describe · identify · owner |
| [第 40 期：排序错位后找回姓名和分数的对应关系](archive/2026-11-06.md) | 2026-11-06 | column · row · sort · undo · match |
| [第 39 期：投递失败后核对自提信息](archive/2026-11-05.md) | 2026-11-06 | [二万二千三百五十钱：敦煌账目中的乌孙贡物](archive/history-2026-11-06.md) | [阅读页面](outputs/history-2026-11-06.html) |
| 2026-11-05 | attempt · notice · location · identity · pickup |
| [第 38 期：出门前手机充不进电后的逐步排查](archive/2026-11-04.md) | 2026-11-04 | cable · outlet · adapter · plug · unplug |
| [第 37 期：预约撞上工作安排后改约](archive/2026-11-03.md) | 2026-11-03 | appointment · reschedule · slot · reply · remind |
| [第 36 期：核对货架折扣与收银总额](archive/2026-11-01.md) | 2026-11-01 | price · shelf · scan · discount · total |
| [第 35 期：车票日期买错后比较改签与取消](archive/2026-10-31.md) | 2026-10-31 | ticket · date · change · fee · cancel |
| [第 34 期：水果沙拉缺橙子后的食材替换](archive/2026-10-30.md) | 2026-10-30 | recipe · ingredient · missing · replace · mix |
| [第 33 期：外卖地址填错后联系配送员](archive/2026-10-29.md) | 2026-10-29 | address · correct · contact · driver · deliver |
| [第 32 期：Word 作业转 PDF 后提交](archive/2026-10-28.md) | 2026-10-28 | format · convert · preview · upload · submit |
| [第 31 期：酒店夜间噪声与换房](archive/2026-10-27.md) | 2026-10-27 | noise · disturb · report · offer · switch |
| [第 30 期：登机口变更后的信息核对](archive/2026-10-26.md) | 2026-10-26 | announcement · gate · screen · board · depart |
| [第 29 期：新毛衣分开洗](archive/2026-10-25.md) | 2026-10-25 | label · fabric · shrink · separate · gentle |
| [第 28 期：视频会议回声排查](archive/2026-10-24.md) | 2026-10-24 | echo · speaker · microphone · mute · headset |
| [第 27 期：打印机卡纸后核对打印件](archive/2026-10-23.md) | 2026-10-23 | jam · tray · remove · resume · copy |
| [第 26 期：密码重置链接失效后的处理](archive/2026-10-22.md) | 2026-10-22 | spam · request · link · expire · reset |
| [第 25 期：核对估算电费账单](archive/2026-10-21.md) | 2026-10-21 | meter · reading · usage · adjustment · credit |
| [第 24 期：听错交稿时间后的澄清与跟进](archive/2026-10-20.md) | 2026-10-20 | mishear · clarify · assume · recap · follow-up |
| [第 23 期：出发前核对随身行李](archive/2026-10-17.md) | 2026-10-17 | dimension · allowance · weigh · exceed · repack |
| [第 22 期：报名表人数核对](archive/2026-10-16.md) | 2026-10-16 | duplicate · filter · exclude · subtotal · validate |
| [第 21 期：进阶工作坊的候补与正式报名](archive/2026-10-15.md) | 2026-10-15 | prerequisite · eligible · waitlist · enroll · withdraw |
| [第 20 期：小组展示中的来源核查与标注](archive/2026-10-14.md) | 2026-10-14 | credible · paraphrase · attribute · citation · plagiarism |
| [第 19 期：活动午餐订单人数核对](archive/2026-10-13.md) | 2026-10-13 | discrepancy · provisional · specify · reconcile · finalize |
| [第 18 期：退租押金扣款核对](archive/2026-10-12.md) | 2026-10-12 | inspection · inventory · deduction · itemize · dispute |
| [第 17 期：入职门禁的授权与应变](archive/2026-10-10.md) | 2026-10-10 | authorization · pending · escalate · temporary · contingency |
| [第 16 期：包裹显示送达却找不到](archive/2026-10-09.md) | 2026-10-09 | parcel · tracking · doorstep · recipient · claim |
| [第 15 期：咖啡污渍的应急处理](archive/2026-10-08.md) | 2026-10-08 | stain · blot · rinse · soak · air-dry |
| [第 14 期：图书续借失败与归还](archive/2026-10-07.md) | 2026-10-07 | borrow · due · renew · overdue · return |
| [第 13 期：视频会议断网后的接入方案](archive/2026-10-06.md) | 2026-10-06 | outage · battery · hotspot · reconnect · backup |
| [第 12 期：公交绕行后的换乘选择](archive/2026-10-05.md) | 2026-10-05 | commute · detour · route · transfer · fare |
| [第 11 期：会议室撞期后换地点](archive/2026-10-04.md) | 2026-10-04 | overlap · capacity · available · reserve · relocate |
| [第 10 期：评审前的文件版本与权限](archive/2026-10-03.md) | 2026-10-03 | attachment · outdated · access · revise · resend |
| [第 9 期：买菜订单少货与退款](archive/2026-10-02.md) | 2026-10-02 | receipt · charge · verify · substitute · refund |
| [第 8 期：需求临时增加后的项目取舍](archive/2026-10-01.md) | 2026-10-01 | implement · prioritize · leverage · streamline · accommodate |
| [第 7 期：临时改期的工作沟通](archive/2026-09-30.md) | 2026-09-30 | retrieve · notify · arrange · optional · postpone |
| [第 6 期](archive/2026-09-29.md) | 2026-09-29 | compromise · elaborate · suspend · substantial · distinct |
| [第 5 期](archive/2026-09-28.md) | 2026-09-28 | schedule · confirm · purchase · reliable · maintain |
| [第 4 期](archive/2026-09-27.md) | 2026-09-27 | tackle · ambiguous · amend · diligent · prevalent |
| [第 3 期](archive/2026-09-26.md) | 2026-09-26 | coordinate · estimate · routine · resolve · flexible |
| [第 2 期](archive/2026-09-25.md) | 2026-09-25 | synergy · revenue · nominate · obstacle · genuine |
| [第 1 期](archive/2026-09-24.md) | 2026-09-24 | threshold · incentive · stringent · pragmatic · circumvent |

## 每日英文历史

每日英文历史是独立文章，不占用或改写“每日 5 词”的期数。先读英文全文，再按相同段落序号阅读完整中文译文；文后附重点表达、阅读理解与史料链接。

| 日期 | 文章 | 在线页面 |
|------|------|----------|
| 2026-12-05 | [悬泉置的回文：一笔马料账如何得到答复](archive/history-2026-12-05.md) | [阅读页面](outputs/history-2026-12-05.html) |
| 2026-12-04 | [六十三小石谷物：河西官道上的一笔跨县账](archive/history-2026-12-04.md) | [阅读页面](outputs/history-2026-12-04.html) |
| 2026-11-30 | [马匹出勤那一天：悬泉置日作簿留下了什么](archive/history-2026-11-30.md) | [阅读页面](outputs/history-2026-11-30.html) |
| 2026-11-27 | [缺马之后：谁为悬泉置补上传马？](archive/history-2026-11-27.md) | [阅读页面](outputs/history-2026-11-27.html) |
| 2026-11-26 | [赤兔病死之后：悬泉置如何勘验一匹传马](archive/history-2026-11-26.md) | [阅读页面](outputs/history-2026-11-26.html) |
| 2026-11-25 | [车具磨损之后：敦煌郡的一道换领令](archive/history-2026-11-25.md) | [阅读页面](outputs/history-2026-11-25.html) |
| 2026-11-23 | [少了六件车具：一辆传车抵达悬泉置之后](archive/history-2026-11-23.md) | [阅读页面](outputs/history-2026-11-23.html) |
| 2026-11-19 | [十三匹马留置：悬泉置的一次传马调配](archive/history-2026-11-19.md) | [阅读页面](outputs/history-2026-11-19.html) |
| 2026-11-17 | [马到站后吃什么：悬泉置的草料与劳作](archive/history-2026-11-17.md) | [阅读页面](outputs/history-2026-11-17.html) |
| 2026-11-16 | [两匹传马入站：悬泉置如何补足役马](archive/history-2026-11-16.md) | [阅读页面](outputs/history-2026-11-16.html) |
| 2026-11-15 | [少记的二千七百四十钱：悬泉置死马账目之问](archive/history-2026-11-15.md) | [阅读页面](outputs/history-2026-11-15.html) |
| 2026-11-14 | [骝鸿病了：悬泉置如何查验驿马](archive/history-2026-11-14.md) | [阅读页面](outputs/history-2026-11-14.html) |
| 2026-11-13 | [遗失的缰具：悬泉置如何上报官物损失](archive/history-2026-11-13.md) | [阅读页面](outputs/history-2026-11-13.html) |
| 2026-11-12 | [文书抵达以后：汉代边塞官署怎样收文启封](archive/history-2026-11-12.md) | [阅读页面](outputs/history-2026-11-12.html) |
| 2026-11-11 | [汉代邮书若迟到：河西驿路怎样倒查责任](archive/history-2026-11-11.md) | [阅读页面](outputs/history-2026-11-11.html) |
| 2026-11-10 | [鱼离交接的四份文书：汉代驿路上的责任](archive/history-2026-11-10.md) | [阅读页面](outputs/history-2026-11-10.html) |
| 2026-11-09 | [一批运到悬泉置的粟：汉代驿站如何维持运转](archive/history-2026-11-09.md) | [阅读页面](outputs/history-2026-11-09.html) |
| 2026-11-08 | [为什么是酒泉？汉代西行路上的行政节点](archive/history-2026-11-08.md) | [阅读页面](outputs/history-2026-11-08.html) |
| 2026-11-07 | [骆驼到了哪里？酒泉的一场估价争议](archive/history-2026-11-07.md) | [阅读页面](outputs/history-2026-11-07.html) |
| 2026-11-05 | [一件未获偿付的贡物：汉代河西路上的申诉](archive/history-2026-11-05.md) | [阅读页面](outputs/history-2026-11-05.html) |
| 2026-11-04 | [关卡上的一件皮衣：缺少通行凭证的代价](archive/history-2026-11-04.md) | [阅读页面](outputs/history-2026-11-04.html) |
| 2026-11-03 | [从通行凭证到估价争议：悬泉文书能说明什么](archive/history-2026-11-03.md) | [阅读页面](outputs/history-2026-11-03.html) |
| 2026-11-02 | [五个月的路程：一份使团通行文书没说完的事](archive/history-2026-11-02.md) | [阅读页面](outputs/history-2026-11-02.html) |
| 2026-11-01 | [一纸通行文书：外国使团如何走过汉代河西](archive/history-2026-11-01.md) | [阅读页面](outputs/history-2026-11-01.html) |
| 2026-10-31 | [谁能在悬泉置用餐？汉代驿路上的食物与身份](archive/history-2026-10-31.md) | [阅读页面](outputs/history-2026-10-31.html) |
| 2026-10-30 | [悬泉置一匹病马：汉代驿路背后的照料与责任](archive/history-2026-10-30.md) | [阅读页面](outputs/history-2026-10-30.html) |
| 2026-10-29 | [骆驼与申诉：悬泉置留下的一场交易争议](archive/history-2026-10-29.md) | [阅读页面](outputs/history-2026-10-29.html) |
| 2026-10-28 | [姓名、粮食与文书：居延汉简中的边塞日常](archive/history-2026-10-28.md) | [阅读页面](outputs/history-2026-10-28.html) |
| 2026-10-27 | [战事之后：河西走廊如何成为汉朝边郡](archive/history-2026-10-27.md) | [阅读页面](outputs/history-2026-10-27.html) |
| 2026-10-26 | [三角城的城墙与种子：一座聚落的两种时间](archive/history-2026-10-26.md) | [阅读页面](outputs/history-2026-10-26.html) |
| 2026-10-25 | [丝路之前，海藏遗址的种子如何讲述生计变化？](archive/history-2026-10-25.md) | [阅读页面](outputs/history-2026-10-25.html) |
| 2026-10-24 | [丝路之前：河西走廊是怎样形成的？](archive/history-2026-10-24.md) | [阅读页面](outputs/history-2026-10-24.html) |
| 2026-10-22 | [河西走廊如何成为通往中亚的要道](archive/history-2026-10-22.md) | [阅读页面](outputs/history-2026-10-22.html) |

## 关于自动化

每日主稿：选取 5 个新词（与历史去重）→ 围绕具体情境写对话、用法辨析、易错点与练习 → 生成在线页面和归档。

每日副稿：另写一篇有可靠来源的英文历史文章，英文全文在前、逐段完整中文译文在后，独立归档；它不占「每日 5 词」的期数，文章里的重点表达也不计为本期新词。两篇齐备后，按单词头条、历史次条的顺序准备**同一份**公众号多图文草稿。若同日已有单篇草稿且无法安全补充次条，则保留原稿并报告，不再建立重复草稿。

草稿组合由历史文章任务执行：先用 `history_article.py --export-secondary` 输出次条素材，再用 `push_wechat.py --lesson --auto-cover --secondary-article` 一次提交双篇。已存在的双篇草稿按原 media_id 更新；单篇旧稿不由脚本转换。

自动化仅准备草稿，不自动群发。AI 可以辅助整理，但不能替代真人选题、审稿和发布判断；内容质量与平台推荐量均无保证。

单词去重使用完整历史词库，因此公众号期数与内部累计期数是两套编号，公众号从第 1 期起算。

## 说明

- 公众号正文不支持 JavaScript，语音朗读通过「阅读原文」跳转在线页面实现。
- 仓库不含任何凭据文件（`wechat/config.json` 已在 .gitignore 中排除）。
