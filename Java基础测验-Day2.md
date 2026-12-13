# Java 基础测验 · Day 2

> 规则：不查资料、不看教程，按自己理解作答；不会的写「不会」。
题目与答案分开，建议先独立做完，再对照答案解析。

## 一、题目

### 第 1 题（Java 基础）

`int` 和 `Integer` 有什么区别？`Integer` 是什么类型？

### 第 2 题（Java 集合）

`HashMap` 底层大概由什么组成？（数组、链表这些，想到什么写什么）

### 第 3 题（MySQL 索引）

索引为什么能让查询变快？主键默认是什么索引？

### 第 4 题（Spring Boot）

`@Autowired` 和 `@Resource` 都是用来注入 Bean 的，你知道它们有什么区别吗？不知道就写不会。

### 第 5 题（Redis）

说出 2～3 个 Redis 常用的数据结构（比如 String、Hash 这种）。

## 二、答案与解析

### 第 1 题答案：int 和 Integer

| 对比 | `int` | `Integer` |
| --- | --- | --- |
| 类型 | **基本数据类型** | **包装类**（引用类型，是个对象） |
| 默认值 | `0` | `null` |
| 存储 | 直接存数值 | 内部封装一个 `int` 值 |
| 能否为 null | 不能 | 能 |

<!--editor-kit-table-meta=%7B%22version%22%3A1%2C%22cells%22%3A%5B%7B%22row%22%3A3%2C%22col%22%3A2%2C%22ops%22%3A%5B%7B%22insert%22%3A%22*%22%2C%22attributes%22%3A%7B%22lmkr%22%3A%221%22%7D%7D%2C%7B%22insert%22%3A%22%E5%86%85%E9%83%A8%E5%B0%81%E8%A3%85%E4%B8%80%E4%B8%AA%20%22%7D%2C%7B%22insert%22%3A%22int%22%2C%22attributes%22%3A%7B%22inlineCode%22%3A%22true%22%7D%7D%2C%7B%22insert%22%3A%22%20%E5%80%BC%5Cn%22%7D%5D%7D%5D%7D-->

- `Integer` 是 `int` 的包装类，用来把基本类型当对象用（比如集合里只能存对象）。
- 两者会**自动装箱 / 拆箱**：`Integer i = 10; int n = i;` 编译器自动转换。
- 小缓存：`Integer` 对 `-128 ~ 127` 做了缓存，超出范围会 `new` 新对象（先了解，不背）。

### 第 2 题答案：HashMap 底层

- **JDK 8 底层：数组 + 链表 + 红黑树**。
- 数组是主体，每个位置叫「桶（bucket）」。
- 哈希冲突时，元素挂到同一个桶上连成**链表**。
- 链表长度超过 8 且数组长度够大，转成**红黑树**，加快查找。
- 存取靠 `hash(key)` 定位到数组下标。

> 先记住：数组 + 链表，冲突严重时链表变红黑树。

### 第 3 题答案：索引

- **没有索引**：查一行要从头到尾**全表扫描**，数据越多越慢。
- **有索引**：相当于书的目录，按索引结构（MySQL 用 **B+ 树**）直接定位到数据位置，不用逐行找。
- **主键默认是聚簇索引**：主键索引的叶子节点直接存整行数据，一张表只能有一个聚簇索引。

### 第 4 题答案：@Autowired 与 @Resource

| 对比 | `@Autowired` | `@Resource` |
| --- | --- | --- |
| 来源 | Spring 注解 | JDK 自带注解 |
| 装配方式 | **默认按类型**（byType） | **默认按名称**（byName），找不到再按类型 |
| 配合 | 常配 `@Qualifier` 指定名称 | 用 `name` 属性指定 Bean 名 |

<!--editor-kit-table-meta=%7B%22version%22%3A1%2C%22cells%22%3A%5B%7B%22row%22%3A3%2C%22col%22%3A1%2C%22ops%22%3A%5B%7B%22insert%22%3A%22*%22%2C%22attributes%22%3A%7B%22lmkr%22%3A%221%22%7D%7D%2C%7B%22insert%22%3A%22%E5%B8%B8%E9%85%8D%20%22%7D%2C%7B%22insert%22%3A%22%40Qualifier%22%2C%22attributes%22%3A%7B%22inlineCode%22%3A%22true%22%7D%7D%2C%7B%22insert%22%3A%22%20%E6%8C%87%E5%AE%9A%E5%90%8D%E7%A7%B0%5Cn%22%7D%5D%7D%2C%7B%22row%22%3A3%2C%22col%22%3A2%2C%22ops%22%3A%5B%7B%22insert%22%3A%22*%22%2C%22attributes%22%3A%7B%22lmkr%22%3A%221%22%7D%7D%2C%7B%22insert%22%3A%22%E7%94%A8%20%22%7D%2C%7B%22insert%22%3A%22name%22%2C%22attributes%22%3A%7B%22inlineCode%22%3A%22true%22%7D%7D%2C%7B%22insert%22%3A%22%20%E5%B1%9E%E6%80%A7%E6%8C%87%E5%AE%9A%20Bean%20%E5%90%8D%5Cn%22%7D%5D%7D%5D%7D-->

> 项目里常用 `@Resource`，记住它默认按名字找即可。

### 第 5 题答案：Redis 数据结构

**5 种基础结构：**

| 结构 | 用途 |
| --- | --- |
| `String` | 字符串、数字、缓存对象 JSON |
| `Hash` | 对象属性（比如 Redis 锁存 field + value） |
| `List` | 列表、消息队列 |
| `Set` | 去重、集合交并差（一人一单标记） |
| `ZSet` | 带权重排序，排行榜 |

**3 种特殊结构：**

- `Bitmap`：位操作，签到、打卡；
- `HyperLogLog`：统计去重基数（UV）；
- `Stream`：消息流，消息队列。

## 三、错题小结

- 包装类与基本类型：`int` / `Integer`
- HashMap 底层：数组 + 链表 + 红黑树
- 索引原理：B+ 树、聚簇索引
- 注入注解：`@Autowired` 按类型、`@Resource` 按名称
- Redis 八种数据结构及用途
