# Day9
## 题目
1. 什么是事务的四大特性（ACID）？
2. Redis 里 String 类型一般适合存什么？
3. Spring 中 Bean 的作用域有哪些？
4. 什么是 SQL 注入？怎么防范？
5. 线程的 wait() 和 sleep() 区别是什么？

## 参考答案
1. **ACID**
- 原子性（Atomicity）：事务内操作要么全部成功，要么全部回滚
- 一致性（Consistency）：事务执行前后，数据库数据合法、状态一致
- 隔离性（Isolation）：多个事务之间互相隔离，互不干扰
- 持久性（Durability）：事务提交后，修改永久保存，宕机也不会丢失

2. Redis String：简单字符串、数字、JSON、计数器、缓存对象、session、验证码等。

3. Spring Bean 常用作用域：
- `singleton`（默认）：整个容器只实例化一个
- `prototype`：每次获取都新建对象
- `request`：一次 HTTP 请求一个实例
- `session`：同一个会话一个实例
- `application`：Servlet 上下文范围

4. SQL 注入：恶意用户输入特殊字符，拼接进 SQL 改变语句逻辑，盗取/破坏数据。
防范：使用预编译（`#{}`, PreparedStatement）、过滤特殊字符、权限控制，尽量不要直接拼接用户输入。

5. wait() vs sleep()
- `wait()`：Object 的方法，释放锁，等待 notify/notifyAll 唤醒，必须在同步块里
- `sleep()`：Thread 的静态方法，不释放锁，时间到自动恢复运行

## 错题小结
✅ 第 1、4 题掌握不错
❌ 2、3、5 不熟悉：Redis String 使用场景、Spring Bean 作用域、wait 与 sleep 的区别，优先背诵。
