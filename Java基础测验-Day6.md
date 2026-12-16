# Day6 后端基础测验
> 日期：2026-12-16

## 题目
1. 说说 Spring 中 Bean 的生命周期
2. 什么是事务的四大特性（ACID）？
3. Redis 为什么快？
4. `==` 和 `equals()` 的区别
5. MyBatis 和 MyBatis-Plus 的区别

## 参考答案 & 解析
1. **Spring Bean 的生命周期**
实例化 → 属性填充（依赖注入）→ 初始化（`@PostConstruct` / InitializingBean / init-method）→ 使用 Bean → 销毁（`@PreDestroy` / DisposableBean / destroy-method）

2. **事务四大特性 ACID**
- **A 原子性**：事务内所有操作，要么全部成功，要么全部回滚
- **C 一致性**：事务执行前后数据合法，符合业务与数据库约束
- **I 隔离性**：多个事务执行互相隔离，由隔离级别控制并发问题
- **D 持久性**：事务提交后数据永久保存，服务器宕机也不会丢失

3. **Redis 为什么快**
- 数据存储在内存，内存读写速度远高于磁盘
- 单线程模型，规避多线程锁竞争开销
- C 语言底层实现，执行效率高
- 使用 IO 多路复用处理网络请求

4. **`==` 和 `equals()` 的区别**
- `==`：基本类型比较值；引用类型比较对象内存地址
- `equals()`：Object 原生实现也是比较地址；String、Integer 等类重写之后，用来比较对象内容

5. **MyBatis 和 MyBatis-Plus 的区别**
- MyBatis：持久层框架，核心需要自己编写 SQL，灵活性强，适合复杂查询
- MyBatis-Plus：基于 MyBatis 的增强工具，不改动 MyBatis 原有能力；封装通用 CRUD，基础增删改查不用手写 SQL，提供 Lambda 条件构造器，简化开发

## 错题小结
1. Bean 生命周期、ACID 两个高频基础概念未掌握，优先背诵
2. Redis 为什么快只答对内存这一点，遗漏其余要点
3. `equals()` 理解偏差：不是“肉眼看着一样”，要看该类有没有重写方法
4. 第 5 题描述不准确：MyBatis 不是简略版 JDBC；MP 不是一套新 SQL 语法，是封装基础 CRUD
