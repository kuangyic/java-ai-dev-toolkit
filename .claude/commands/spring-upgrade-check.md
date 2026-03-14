扫描当前项目，评估从 Spring Boot 2.x 升级到 3.x 的影响范围，生成一份可以直接交给团队的迁移工作清单。

## 扫描步骤

**第一步：确认当前版本**
查找 pom.xml 或 build.gradle，确认当前 Spring Boot 版本。

**第二步：扫描以下迁移点**

### javax → jakarta 命名空间
搜索所有 `import javax.` 的使用，以下包在 Spring Boot 3 中已迁移到 jakarta：
- `javax.servlet.*` → `jakarta.servlet.*`
- `javax.persistence.*` → `jakarta.persistence.*`
- `javax.validation.*` → `jakarta.validation.*`
- `javax.transaction.*` → `jakarta.transaction.*`
- `javax.annotation.*` → `jakarta.annotation.*`

统计涉及文件数量和大致改动行数。

### Spring Security 配置
查找继承了 `WebSecurityConfigurerAdapter` 的类（Spring Boot 3 已移除，需改为 SecurityFilterChain Bean 方式）。
查找 `antMatchers`、`mvcMatchers` 的使用（已改为 `requestMatchers`）。
查找 `authorizeRequests()` 的使用（已改为 `authorizeHttpRequests()`）。

### Actuator 端点路径变化
检查配置文件中是否有 `management.endpoints` 的自定义配置，确认是否与新版路径冲突。

### 其他高频问题
- `spring.datasource.initialization-mode` → `spring.sql.init.mode`
- `spring.redis.*` → `spring.data.redis.*`
- Hibernate 6 中 `createQuery` 返回类型变化（需显式传 class 参数）

**第三步：汇总输出**

## 输出格式

```
## Spring Boot 升级评估报告（2.x → 3.x）

### 当前版本
Spring Boot x.x.x

### 影响范围汇总
| 迁移项 | 涉及文件数 | 预估改动量 | 优先级 |
|--------|-----------|-----------|--------|
| javax→jakarta | X 个文件 | 约 X 处替换 | 🔴 必做 |
| Security 配置重构 | X 个类 | 需重写 | 🔴 必做 |
| 配置项变更 | X 处 | 小改 | 🟡 必做 |
| Hibernate API 变更 | X 处 | 按需修改 | 🟡 视情况 |

### 建议升级步骤
1. ...
2. ...

### 风险提示
- ...

---
预估工作量：X 人天（仅机械性改动，不含回归测试）
```
