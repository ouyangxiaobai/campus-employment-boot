# 就业信息与岗位管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/46814) · [GitHub](https://github.com/ouyangxiaobai/campus-employment-boot) · [Gitee](https://gitee.com/asdfasdasdfe/campus-employment-boot)

企业和求职者通过岗位分类查找招聘信息，后台维护岗位类别、新闻和留言。可从 GangweifenleiController 进入分类管理，再对照两组 Discuss 控制器查看评论流程。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 就业门户

![就业门户](docs/1.png)

### 信息展示

![信息展示](docs/2.png)

### 企业资料

![企业资料](docs/3.png)

### 后台查询

![后台查询](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 16 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE springbootjlvpC CHARACTER SET utf8mb4;
USE springbootjlvpC;
SOURCE schema.sql;
~~~

## 部署应用

编辑 [应用配置](src/main/resources/application.yml)，使用 JDK 8 和 Maven 启动 com.SpringbootSchemaApplication。服务地址为 http://localhost:8080/springbootjlvpC/ 。在 [管理端](src/main/resources/admin/admin/package.json) 所在目录执行 `npm install` 和 `npm run serve`。核对前端请求前缀与后端上下文。 密码重置为随机值，请配置本地密码发放流程。

请勿将本机数据库口令提交到仓库。

## 功能检查

先录入一个岗位分类和虚构企业，发布一条测试招聘信息。按岗位类别查找后打开详情，核对公司名称和职位要求。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
