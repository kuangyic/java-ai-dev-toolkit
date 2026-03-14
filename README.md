# Java AI Dev Toolkit

> 一组面向 Java 后端开发者的 Claude Code slash commands，把日常开发中重复的工程判断沉淀为可复用的 AI 工作流。

## 为什么做这个

Code Review、Spring Boot 升级评估、写 PR 描述——这些事情每天都在做，每次都要重新思考同样的问题。

这个工具集把这些判断固化成 Claude Code 命令，让 AI 按照真实工程经验来做，而不是泛泛的"最佳实践"。

## 安装

```bash
# 将 .claude/commands/ 目录复制到你的项目根目录
cp -r .claude/commands/ /your-project/.claude/commands/
```

然后在项目目录下打开 Claude Code，直接使用命令即可。

## 命令列表

### `/java-review`
**提交 PR 前的 Java 代码深度自查**

检查 7 类在生产环境中真实出现过的问题：

- 事务失效（自调用、try-catch 吞异常、private 方法上的 @Transactional）
- 空指针风险（链式调用、MyBatis 返回值、Optional 误用）
- N+1 查询 / 索引失效（循环内 SQL、前缀 LIKE）
- 并发安全（非线程安全集合、单例 Bean 存状态）
- 异常处理（吞异常、finally return、丢失原始堆栈）
- 接口规范（缺少入参校验、直接返回实体、分页无上限）
- 资源释放（流未关闭、线程池未 shutdown）

输出按高/中/低风险分级，附带具体修改建议。

```
/java-review
/java-review src/main/java/com/example/service/OrderService.java
```

---

### `/spring-upgrade-check`
**Spring Boot 2.x → 3.x 升级影响评估**

扫描项目，输出迁移工作清单：

- javax → jakarta 命名空间涉及文件数和改动量
- Spring Security 配置（WebSecurityConfigurerAdapter 移除、API 变更）
- 配置项变更（spring.redis.* 等）
- Hibernate 6 API 变更

输出可直接交给团队的影响范围表 + 建议步骤 + 工作量预估。

```
/spring-upgrade-check
```

---

### `/gen-pr-desc`
**根据 git 改动生成规范 PR 描述**

读取当前 staged 改动和 commit message，生成包含以下内容的 PR 描述：

- 改动说明（做了什么 + 为什么）
- 影响的接口 / 数据库表
- 是否需要执行 SQL / 修改配置
- 自测 checklist
- 给 reviewer 的关注点说明

```
/gen-pr-desc
```

## 使用建议

- `/java-review` 建议在每次 `git add` 之后、push 之前运行一次
- `/spring-upgrade-check` 在升级前跑一次，输出直接发给技术负责人评估
- `/gen-pr-desc` 替代手写 PR 描述，统一团队 PR 格式

## 贡献

欢迎提 Issue 或 PR，特别是：
- 新增检查项（附上真实踩坑背景）
- 修正误报 / 漏报的规则
- 新的业务场景命令（如 `/mybatis-review`、`/api-design-check`）

## License

MIT
