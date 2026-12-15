# 基于SpringBoot+Vue的电竞馆机位预约与赛事组织系统

**项目编号** `NEW-059`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-059，基于SpringBoot+Vue的电竞馆机位预约与赛事组织系统」。具体材料以回复为准。

## 项目简介

机位分区定价、在线预约与开机核销，赛事报名与自动编排赛程，支持包场与会员时长卡，实时展示机位状态。

电竞馆机位靠前台口头分配，高峰排队、低峰空置。举办小型赛事时报名、分组、赛程全靠手写，赛后统计也麻烦。

#### 适用角色

- **玩家**　预约机位、报名赛事、查看赛程。
- **店长**　机位与价格、赛事编排、营收。

#### 核心功能

**运营**

- **上座率**　按时段统计机位占用。
- **会员时长卡**　购买后按小时扣。

#### 业务流程与规则

**核心业务流程**

店长维护机位分区（普通/包间/竞技区）与价格。玩家选时段预约机位，或购买时长卡。到店扫码开机，系统开始计时。下机结算，超时按半小时计费。赛事报名满额后自动分组编排赛程。赛后录入结果，生成排名与奖励。

**关键业务规则**

同一机位同一时段不可重复预约。超时 30 分钟内按半小时计费，超 30 分钟按一小时。赛事报名不足最低队数自动取消并退款。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **机位**　相关记录包括机位号、普通、包间、竞技、配置、时价、空闲、使用中、故障。
- **机位预约**　相关记录包括机位、玩家、开始、预计结束、金额、待开机、使用中、已结算、已取消。
- **赛事**　相关记录包括赛事名、项目、开始、名额、报名费、单败、双败、循环、报名中、进行中、已结束。
- **参赛队伍**　相关记录包括赛事、队名、队员、分组、已报名、已签到、已淘汰。
- **赛程对局**　相关记录包括赛事、轮次、A 队、B 队、A 得分、B 得分、胜者。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用机位、机位预约、赛事定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-059/10.jpg)

### 功能要点

- 机位

- 赛事

- 运营

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-059」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
