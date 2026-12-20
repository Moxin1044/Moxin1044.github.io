---
title: "【LeetCode】力扣刷题记录-回文数"
date: 2025-10-26T06:55:17.000Z
lastmod: 2026-10-16T20:55:41.171Z
tags:
  - LeetCode
  - 力扣
  - 算法
  - 编程
categories:
  - 编程
  - LeetCode
  - 算法
url: /posts/dbbd/
image: "/attachments/image-20251026145910008.png"
cover: "/attachments/image-20251026145910008.png"
---

给你一个整数 `x` ，如果 `x` 是一个回文整数，返回 `true` ；否则，返回 `false` 。

回文数是指正序（从左向右）和倒序（从右向左）读都是一样的整数。

- 例如，`121` 是回文，而 `123` 不是。

**示例 1：**

```plaintext
输入：x = 121
输出：true
```

**示例 2：**

```plaintext
输入：x = -121
输出：false
解释：从左向右读, 为 -121 。 从右向左读, 为 121- 。因此它不是一个回文数。
```

**示例 3：**

```plaintext
输入：x = 10
输出：false
解释：从右向左读, 为 01 。因此它不是一个回文数。
```

**提示：**

- `-231 <= x <= 231 - 1`

**进阶：**你能不将整数转为字符串来解决这个问题吗？

```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        # 负数不是回文数
        if x < 0:
            return False

        # 单个数字是回文数
        if x < 10:
            return True

        # 计算x的反转数
        original = x
        reversed_num = 0

        while x > 0:
            digit = x % 10
            reversed_num = reversed_num * 10 + digit
            x //= 10

        # 比较原始数字和反转后的数字
        return original == reversed_num
```

![](/attachments/image-20251026145703511.png)

```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        # 负数一定不是回文数（因为会出现 '-'）
        if x < 0:
            return False
        # 转字符串反转比较
        return str(x) == str(x)[::-1]
```

![](/attachments/image-20251026145816093.png)

```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        if x < 0 or (x % 10 == 0 and x != 0):
            return False

        reversed_half = 0
        while x > reversed_half:
            reversed_half = reversed_half * 10 + x % 10
            x //= 10

        # 当长度为奇数时，reversed_half // 10 去掉中间数字
        return x == reversed_half or x == reversed_half // 10
```

![](/attachments/image-20251026145910008.png)
