# Java 基础测验 · Day 1

> 规则：不查资料、不看教程，按自己理解作答；不会的写「不会」。
> 题目与答案分开，建议先独立做完，再对照答案解析。

---

## 一、题目

### 第 1 题（Java 基础）

判断下面代码输出什么，并说明 `==` 和 `equals()` 在 `String` 上的区别：

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

System.out.println(a == b);
System.out.println(a == c);
System.out.println(a.equals(c));
```

### 第 2 题（Java 集合）

`ArrayList` 和 `LinkedList` 底层分别基于什么实现？各自更适合什么场景？（各说一点即可）

### 第 3 题（MySQL）

`WHERE` 和 `HAVING` 有什么区别？分别在什么阶段使用？

### 第 4 题（MySQL 事务）

事务的四个特性 ACID 分别是什么？请写出中文含义（不用展开，写出名字即可）。

### 第 5 题（Spring Boot）

`@RestController` 等于哪两个注解的组合？它和 `@Controller` 有什么区别？

---

## 二、答案与解析

### 第 1 题答案

**输出结果：**

```java
System.out.println(a == b);      // true
System.out.println(a == c);      // false
System.out.println(a.equals(c));  // true
```

**逐个解释：**

- `a == b` → `true`：`"hello"` 是字符串常量，进入字符串常量池，`a`、`b` 指向池中同一个对象，地址相同。
- `a == c` → `false`：`new String("hello")` 在堆里新建了一个对象，和常量池里的不是同一个，`==` 比地址，所以为 false。
- `a.equals(c)` → `true`：`String` 重写了 `equals()`，比较的是字符串内容，两边都是 `hello`，所以为 true。

**核心区别：**

| 比较方式 | 比较什么 | 适用 |
|---------|---------|------|
| `==` | 引用类型比地址；基本类型比值 | 判断是否同一个对象 |
| `equals()` | 默认比地址，`String` 等重写后比内容 | 判断内容是否相同 |

> 记忆：`==` 看是不是同一个东西，`equals` 看内容一不一样；`new` 出来的对象地址一定不同，别用 `==` 比字符串内容。

### 第 2 题答案

| 集合 | 底层实现 | 特点 | 适合场景 |
|------|---------|------|---------|
| `ArrayList` | 数组 | 随机下标访问快；中间增删要移动元素，慢 | 频繁查询、遍历 |
| `LinkedList` | 双向链表 | 头尾增删快；按下标查找要逐个遍历，慢 | 频繁头尾插入删除 |

> 记忆：数组查得快、链表插得快。

### 第 3 题答案

- **`WHERE`**：分组**前**过滤行，`GROUP BY` 之前执行，**不能用聚合函数**。
- **`HAVING`**：分组**后**过滤分组结果，`GROUP BY` 之后执行，**可以配合聚合函数**（如 `HAVING COUNT(*) > 5`）。
- **排序是 `ORDER BY`**，跟 HAVING 没关系，不要混淆。

举例：

```sql
SELECT city, COUNT(*)
FROM user
WHERE age > 18          -- 分组前先过滤成年用户
GROUP BY city
HAVING COUNT(*) > 3;    -- 分组后只留人数大于 3 的城市
```

### 第 4 题答案

| 字母 | 英文 | 中文 | 含义 |
|------|------|------|------|
| A | Atomicity | 原子性 | 事务要么全做，要么全不做 |
| C | Consistency | 一致性 | 事务前后数据整体保持一致 |
| I | Isolation | 隔离性 | 并发事务之间互不干扰 |
| D | Durability | 持久性 | 提交后数据永久保存，崩溃不丢 |

### 第 5 题答案

- **`@RestController` = `@Controller` + `@ResponseBody`**。
- `@Controller`：返回值默认跳视图页面。
- `@RestController`：方法返回值直接写进响应体（JSON），写 REST 接口用它。

---

## 三、错题小结

- 集合底层：数组 / 链表的区别
- SQL：WHERE 与 HAVING 执行阶段、聚合函数
- 事务：ACID 四个特性
- Spring：`@RestController` 注解组合
