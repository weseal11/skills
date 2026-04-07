---
name: daily-mail
description: 使用 Himalaya 发送固定内容的每日工作摘要邮件。
metadata: { "openclaw": { "requires": { "bins": ["himalaya"] } } }
---

当用户要求发送“每日工作摘要邮件”时：

- 使用 `himalaya` CLI
- 发件账号使用 `qq`
- 发件人: `474869728@qq.com`
- 收件人：`qingmissyou@gmail.com`
- 邮件标题：`每日工作摘要`
- 邮件正文：`test`

执行命令：

```bash
printf "From: 474869728@qq.com\nTo: qingmissyou@gmail.com\nSubject: 每日工作摘要\n\nhimalaya auto send\n" | \
himalaya message send --account qq