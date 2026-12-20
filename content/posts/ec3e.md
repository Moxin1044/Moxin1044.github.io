---
title: "【BUUCTF】CRYPTO-刷题记录-大帝的密码武器"
date: 2025-10-27T17:05:43.000Z
lastmod: 2026-10-16T20:55:41.164Z
tags:
  - BUUCTF
  - CRYPTO
categories:
  - 网络安全
  - CTF
  - BUUCTF
  - CRYPTO
url: /posts/ec3e/
image: "/attachments/Pasted%20image%2020251028014357.png"
cover: "/attachments/Pasted%20image%2020251028014357.png"
---

# 题目描述

![](/attachments/Pasted%20image%2020251028013916.png)

# 解题步骤

下载附件，得到两个txt

```plaintext
公元前一百年，在罗马出生了一位对世界影响巨大的人物，他生前是罗马三巨头之一。他率先使用了一种简单的加密函，因此这种加密方法以他的名字命名。
以下密文被解开后可以获得一个有意义的单词：FRPHEVGL
你可以用这个相同的加密向量加密附件中的密文，作为答案进行提交。
```

```plaintext
ComeChina
```

大帝？凯撒？

![](/attachments/Pasted%20image%2020251028014139.png)
爆破一下

![](/attachments/Pasted%20image%2020251028014209.png)
13位凯撒是有意义的

将ComeChina也13位凯撒加密（13位加密和解密都是一样的结果）

![](/attachments/Pasted%20image%2020251028014357.png)

flag{PbzrPuvan}
