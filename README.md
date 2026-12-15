# 基于SpringBoot+Vue的电脑配件商城系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向装机爱好者、硬件商家与平台运营方的电脑配件商城平台，针对硬件型号繁杂导致新手搭配困难、配件兼容性核验门槛高以及多商家供销协同分散等痛点，集商城导购、DIY 自由装机、AI 智能配单、商家履约与平台监管于一体，构建“配件浏览—智能配单—下单结算—商家发货—评价反馈”的完整硬件电商闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，基于 MyBatis-Plus、JWT Bearer Token 与 TypeScript 构建，支持消费者、入驻商家与平台管理员三端权限隔离；内置硬件兼容性校验规则、AI 预算配单推荐、多商家订单分派及后台统计看板等能力，适合作为毕业设计、课程设计与智能电商系统实践参考。

## 主要功能模块

- **三端账号认证与权限隔离**：支持普通用户、入驻商家与系统管理员独立登录鉴权，基于 JWT Bearer Token 严格隔离三端接口权限
- **商城首页与硬件检索**：前台支持按品牌、硬件分类及关键词多条件筛选电脑配件，在详情页展示参数规格与用户购买评价
- **DIY 自由装机配置台**：支持按 CPU、主板、显卡、内存等核心部件逐项选配，实时计算整机预算总价并提供硬件兼容性校验提示
- **AI 智能装机方案推荐**：集成阿里千问大模型接口，依据用户输入的预算区间与使用场景智能生成整机配置清单与搭配建议
- **购物车与收货地址管理**：支持配件及装机清单加入购物车、数量增减与批量结算，并提供多条收货地址的新增、编辑与默认设置
- **订单履约与商品评价**：用户可实时跟踪订单发货与收货状态，交易完成后支持对所购电脑配件发表星级评分与文字评价
- **商家店铺商品与订单管理**：入驻商家可在专属工作台发布上架配件、调整库存价格，并对店铺订单执行发货或拒单等履约操作
- **商家经营数据统计看板**：商家后台聚合展示店铺成交额、订单量与热销商品分布等指标，辅助商家优化备货与促销策略
- **平台品牌分类与商家审核**：管理员统筹维护全平台硬件品牌、商品分类目录及入驻商家资质信息，保障商品库标准化
- **平台全局监管与数据总览**：管理后台仪表盘呈现全站交易与用户规模数据，支持对全量商品、订单及用户账号进行巡检与管控

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + JWT + Validation + FastJSON + Lombok
- **前端**：Vue 3 + Vue Router + TypeScript + Vite + Axios
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/03-%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85.png" alt="03-商品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/04-DIY%E8%A3%85%E6%9C%BA.png" alt="04-DIY装机" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/05-%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="05-我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/06-%E5%95%86%E5%AE%B6%E5%90%8E%E5%8F%B0.png" alt="06-商家后台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5.png" alt="07-管理后台首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/08-%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="08-商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/techmart/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
