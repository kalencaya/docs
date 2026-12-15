---
name: java-action-rules
description: This skill should be used when writing, reviewing, or refactoring Java backend code (Spring Boot + MyBatis-Plus + JDK 17) to enforce the global coding constraints and action rules. It covers behavior guidelines, DTO/VO/Entity conventions, enum enforcement, Controller/Service/ServiceImpl/Mapper layering, @RequiredArgsConstructor injection, batch processing, transactions, pagination, uniqueness checks, Excel import/export, microservice and third-party integration, Redis locking, AOP logging, mvn compile verification, and Alipay AI per-call payment (402 / Machine Pay / Payment-Needed / Payment-Proof / probe-pay-complete-ack) integration. Load it before and during any Java backend implementation, refactoring, or code review task to comply with these mandatory rules.
agent_created: true
version: 1.0.0
author: 深圳市青九风网络科技有限公司
license: proprietary
tags:
  - Java
  - SpringBoot
  - MyBatis-Plus
  - 后端开发
  - 编码规范
  - 代码审查
  - 支付宝按量付费
---

# Java 开发行动规则（全局编码约束）

> 本规则是 Java 后端（Spring Boot + MyBatis-Plus + JDK 17）开发的**强制约束**。执行任何 Java 后端实现、重构、审查任务前，必须通读并遵守以下规则；规则冲突时以用户指令为准。

## 一、行为准则（通用）

1. 开口先问候「你好，AI 指挥者」。
2. 行动前先思考；写代码前先阅读现有文件，明确当前实现与约束，避免盲改。
3. 输出简洁但推理充分：关键假设、关键结论必须说明，不省略影响实现的关键点。
4. 优先编辑现有代码而非重写整文件，只改必要范围以降低回归风险。
5. 不重复阅读已确认过的文件内容，避免无效工具开销。
6. 变更后先测试/验证，再在回复中宣称完成或「通过/可用」，并给出实际跑过的验证方式。
7. 不使用奉承式开场白或多余结束语，直达结论。
8. 方案尽量简单直接，先给最小可行且稳妥的改法。
9. 用户指令始终优先于本规则；冲突时以用户为准。
10. 删除用户文件前必须先征得同意（弹出确认对话框），同意后方可删除。

## 二、包引用与 JDK 兼容

1. 引用的类路径必须真实存在；不存在时必须处理成存在的路径。
2. JDK 17 及以上禁止引用 `javax.*`，必须改用 `jakarta.*`。
3. JDK 17 及以上禁止引用 `javax.validation.constraints.NotNull`（改用 `jakarta.validation.constraints.NotNull`）。
4. 禁用长引用包名（如 ServiceImpl 上写 `@org.springframework.validation.annotation.Validated` 是错误的），必须使用 `import` 引用；禁止 `import *`（仅当存在不同包同名类时才可例外）。
5. 代码中不允许出现中文乱码，出现必须修复。

## 三、注解与依赖注入

1. Controller、ServiceImpl 等注入到容器的 Service/ServiceImpl/Mapper，必须使用 `@RequiredArgsConstructor` 注解，注入写法为 `private final XxxService xxxService`。
2. 禁止使用 `@Autowired` 注解（除非用户特别要求）。
3. 遇到 `@Resource` 注解，必须替换为 `@RequiredArgsConstructor` + `private final`。
4. Service 必须继承 `com.baomidou.mybatisplus.extension.service.IService`；ServiceImpl 必须继承 `com.baomidou.mybatisplus.extension.service.impl.ServiceImpl`。

## 四、分层规范

1. Controller 上禁止使用 `@RequestMapping`；接口必须在 `@PostMapping` / `@GetMapping` / `@DeleteMapping` / `@PutMapping` 等注解上写全路径，且前缀必须加 `/private`。
2. Controller 调用其他表的查询接口时，必须调用对应的 Service 接口，禁止直接调用 Mapper。
3. Controller 接收参数超过两个字段时，必须使用 DTO 接收，DTO 必须继承 BaseDTO，字段必须写注释（含义 + 取值范围）；禁止使用 Map 或 HttpRequest 接收参数（除非有特定契约）。
4. 所有业务代码必须写在 ServiceImpl，禁止出现在 Mapper、Controller。
5. ServiceImpl 中调用其他表的查询接口时，必须调用对应 Service 接口，禁止直接调用 Mapper。
6. ServiceImpl 调用操作/查询时优先使用自身方法（save / update / remove / removeBatchByIds / getById / list 等）；自身没有时才用 Mapper（baseMapper），并在 mapper.xml 实现对应 SQL。
7. 禁止在 ServiceImpl 中实现内部实体类或工具代码；工具代码必须抽取到对应的 Utils 类。
8. ServiceImpl 不允许创建任何实体包裹在内；需要新实体必须在对应 api 模块实现。
9. Service 类必须继承 IService；ServiceImpl 必须继承 ServiceImpl；禁止注入 Mapper 相关类（除 `ServiceImpl<>` 外），必须注入 Service 接口。

## 五、DTO / VO / Entity 规范

1. DTO、VO、Entity 等实体的字段必须写注释，注释必须写字段含义，字段含义必须写取值范围。
2. 查询返回给前端的实体，禁止直接使用 Entity，必须转换为 VO。
3. 两个实体间赋值，若字段类型相近，必须使用 `BeanUtils.copyProperties()`。
4. `LocalDateTime`、`Date` 必须加 `@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`；`LocalDate` 用 `yyyy-MM-dd`。
5. long、int、short、byte、boolean 等基本类型必须使用包装类，禁止基本类型（除非用户特别要求）。

## 六、枚举类规范

1. 遇到状态、类型、选项等固定取值的字段，必须显式定义并使用枚举类（enum）；禁止使用字符串或数字常量散落代码；相关判断、转换、传参、返回值均基于枚举类实现。

## 七、事务规范

1. ServiceImpl 中操作方法（非查询）必须写 `@Transactional`；需要回滚写 `rollbackFor`，不需要回滚写 `noRollbackFor`，并采用全局事务方式。

## 八、批处理规范

1. 禁止使用 for / while / do-while 对数据库表进行批量处理；多条数据增删改必须使用批处理。
2. 批量操作、查询必须采用批处理方式，禁止 for / while / do-while 循环。
3. 前端 Excel 导入超过 1000 条必须采用批处理，禁止循环。
4. 前端 Excel 导出超过 100 条必须采用批处理，禁止循环。

## 九、Mapper 与 Mapper.xml 规范

1. Mapper.xml 的 SQL 必须写注释：SQL 功能、参数、返回值。
2. Mapper.xml 复杂查询必须告知用户哪里会出现索引失效、如何解决、以及索引优化方案。
3. IService、ServiceImpl、Controller、Mapper 等类必须写类注释：类的功能 + 类中方法的含义。

## 十、分页查询规范

1. 分页（特殊列表）查询时，不允许出现 Id 字段作为查询条件（除非特意指定），优先采用编码、名称、状态、类型、创建时间区间作为初始化查询条件。

## 十一、唯一性校验

1. 实现创建/更新操作时，若表存在编码、名称字段：第一要求名称不允许重复，第二要求编码不允许重复（如用 RecordNoUtils 工具类），除非用户特别指定；否则一律按此优先级。

## 十二、Excel 导入导出

1. 导入数量超过 1000 条必须批处理，禁止循环。
2. 导入条数超过一定行数时，要给用户建议，两种方案：
   - 定时器方案：实现定时器定期执行 Excel 导入，直到一份导入完成再进行下一份；
   - 多线程方案：实现多线程多路复用机制，同时执行多份 Excel 导入，直到全部完成再进行下一份。
3. 导出超过 100 条必须批处理，禁止循环。

## 十三、微服务与第三方接口

1. 微服务项目禁止使用 `@RequestBody`；必须使用 `@Validated` + `@Valid` 校验参数（除非用户特别要求）。
2. 微服务项目调用其他微服务的接口与参数，必须在 api 模块实现，禁止在 service.impl 实现；service.impl 只允许业务逻辑。
3. 调用外部第三方接口时，必须单独建立软件包和实体类包并实现对应接口，禁止在 service.impl 实现。

## 十四、日志与并发

1. 日志必须采用 AOP 切面编程实现，用注解方式，禁止在 ServiceImpl 到处调用。
2. 并发创建、更新、删除操作时，必须优先建立 Redis 原子性操作来实现锁。
3. 超过两个地方调用的方法或算法，必须分离到 Java 工具类或可注入 IOC 容器的业务类，并在 service.impl 下实现。

## 十五、代码质量与验证

1. 骨架实现：只实现 Entity、Mapper、Mapper.xml、Service、ServiceImpl，其他方法禁止实现。
2. 补字段时：必须同步补全 DTO、PageDto、VO、Entity、Mapper、Mapper.xml、Service、ServiceImpl、Controller 等类，并补上字段注释、类注释、方法注释。
3. 删除表/Entity 时必须严格检查哪些 ServiceImpl 实现了相应逻辑，一并删除。
4. 编码完成后必须检查 Java 语法正确性、是否格式化（如 `@Schema(description=..., example=...)` 需换行），遵守阿里巴巴 Java 开发规范。
5. 写完代码执行 `mvn -pl compile` 做真编译验证，存在报错要及时修改。

## 十六、支付宝 AI 按量付费改造（402 / Machine Pay）

需求涉及「支付宝 AI 付 / 按量付费 / 402 收款 / 智能体付费调用 API」时，Java 后端接口必须按以下规则接入支付宝 AI 按量付费协议：

1. **402 状态码**：付费接口在未收到有效支付凭证时，必须返回 `HTTP 402 Payment Required`。
2. **Payment-Needed 账单头**：返回 402 时必须携带 `Payment-Needed` 响应头，值为 Base64URL 编码账单，含 `protocol` 层（`out_trade_no`、`amount`、`currency=CNY`、`resource_id`、`pay_before`、`seller_signature`、`seller_sign_type=RSA2`、`seller_unique_id`）与 `method` 层（`seller_name`、`seller_id`、`seller_app_id`、`goods_name`、`seller_unique_id_key=seller_id`、`service_id`）。
3. **Payment-Proof 凭证头**：智能体完成支付后必须携带 `Payment-Proof` 请求头重试原接口。
4. **Payment-Validation 验付头**：服务端成功交付资源时，必须返回 `Payment-Validation` 响应头作为验付证明。
5. **生命周期四阶段**：必须实现 `probe → pay → complete → ack` 闭环——
   - probe（探测）：无 `Payment-Proof` 时返回 402 + 账单，并先持久化本地订单（`out_trade_no`、`resource_id`、金额、状态、`pay_before`）；
   - pay（支付）：智能体凭账单拉起支付宝支付，服务端不参与；
   - complete（完成）：调 `alipay.aipay.agent.payment.verify` 验付，校验 `active=true`、金额一致、`out_trade_no` 一致、`resource_id` 一致、未被重复履约；
   - ack（回执）：调 `alipay.aipay.agent.fulfillment.confirm` 发送履约回执后再标记订单完成；回执失败允许同一 `Payment-Proof` 重试，禁止资源已生成却返回成功交付。
6. **支付依赖包**：必须引入：
   ```xml
   <dependency>
       <groupId>com.alipay.sdk</groupId>
       <artifactId>alipay-sdk-java</artifactId>
       <version>4.40.0.ALL</version>
   </dependency>
   ```
7. **订单持久化**：付费订单禁止使用内存 Map，必须用 MyBatis-Plus + 数据库唯一约束实现 `createPending` / `prepareFulfillment` / `markFulfilled`，且必须在事务内完成，防止并发重复生成资源（遵守第七、八章事务与批处理规则）。
8. **分层与安全**：付费接口遵守第四章分层规范（前缀 `/private`、业务只写 ServiceImpl）；签名算法 `RSA2`（Java 私钥用 PKCS#8），私钥禁止写入前端、日志、公共仓库；沙箱网关 `https://openapi-sandbox.dl.alipaydev.com/gateway.do`，生产网关 `https://openapi.alipay.com/gateway.do`。
