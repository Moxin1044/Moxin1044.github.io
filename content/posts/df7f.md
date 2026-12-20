---
title: "【BUUCTF】CRYPTO-刷题记录-RSA"
date: 2025-10-27T17:05:41.000Z
lastmod: 2026-10-16T20:55:41.163Z
tags:
  - BUUCTF
  - CRYPTO
categories:
  - 网络安全
  - CTF
  - BUUCTF
  - CRYPTO
url: /posts/df7f/
image: "/attachments/Pasted%20image%2020251028012434.png"
cover: "/attachments/Pasted%20image%2020251028012434.png"
---

# 题目描述

![](/attachments/Pasted%20image%2020251028011915.png)

# 解题步骤

下载附件，得到：

```plaintext
在一次RSA密钥对生成中，假设p=473398607161，q=4511491，e=17
求解出d作为flga提交
```

- `p = 473398607161`

- `q = 4511491`

- `e = 17`

要求：

- 计算私钥 `d`，使得：`d ≡ e⁻¹ mod φ(n)`

- 其中 `φ(n) = (p-1)*(q-1)`

- 最终以 `flag{d}` 形式提交
主要步骤：

1. 计算欧拉函数：`φ(n) = (p-1)*(q-1)`

2. 计算 `d = e⁻¹ mod φ(n)`，即 `d` 是 `e` 在模 `φ(n)` 下的模逆元

3. 输出 `d`

SageMath 是非常适合数论和 RSA 计算的工具，支持大整数和模逆元直接计算。

```python
# RSA 参数
p = 473398607161
q = 4511491
e = 17

# 计算 phi(n) = (p-1)*(q-1)
phi = (p - 1) * (q - 1)

# 计算 d = e^(-1) mod phi
d = inverse_mod(e, phi)

```

![](/attachments/Pasted%20image%2020251028012434.png)
