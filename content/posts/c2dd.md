---
title: "【LeetCode】力扣刷题记录-连续出现的数字"
date: 2025-10-25T21:05:38.000Z
lastmod: 2026-10-16T20:55:41.173Z
tags:
  - LeetCode
  - 力扣
  - 数据库
  - 算法
  - 编程
categories:
  - 编程
  - LeetCode
  - 数据库
url: /posts/c2dd/
image: "/attachments/image-20251026050716299.png"
cover: "/attachments/image-20251026050716299.png"
---

表：`Logs`

```plaintext
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| num         | varchar |
+-------------+---------+
在 SQL 中，id 是该表的主键。
id 是一个自增列。
```

找出所有至少连续出现三次的数字。

返回的结果表中的数据可以按 **任意顺序** 排列。

结果格式如下面的例子所示：

**示例 1:**

```plaintext
输入：
Logs 表：
+----+-----+
| id | num |
+----+-----+
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |
+----+-----+
输出：
Result 表：
+-----------------+
| ConsecutiveNums |
+-----------------+
| 1               |
+-----------------+
解释：1 是唯一连续出现至少三次的数字。
```

```sql
SELECT DISTINCT num AS ConsecutiveNums
FROM (
    SELECT num,
           LAG(num,1) OVER (ORDER BY id) AS pre1,
           LAG(num,2) OVER (ORDER BY id) AS pre2
    FROM Logs
) AS t
WHERE num = pre1 AND num = pre2;
```

![](/attachments/image-20251026050716299.png)

```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs l1
JOIN Logs l2 ON l2.id = l1.id + 1 AND l2.num = l1.num
JOIN Logs l3 ON l3.id = l1.id + 2 AND l3.num = l1.num;
```

![](/attachments/image-20251026050759593.png)
