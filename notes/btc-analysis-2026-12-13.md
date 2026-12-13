Ledger 12 月 11 日发布[安全公告](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)：如果曾用低于 2.6.0 版的 Ledger 设备端 Bitcoin 应用，从 Taproot 账户转出过比特币，应把整个账户视为可能受影响，按设备型号尽快迁移资金。只收过、没转出过的 Taproot 账户不在此次影响范围内。公告给的是披露日期，没有公布具体发生时间或受影响账户数。

## 先确认账户类型，再看有没有转出

打开 Ledger Wallet 的账户页，查看比特币账户旁的标签。标为 Taproot 的账户才需要继续排查；其收款地址以 `bc1p` 开头。接着看转账历史：从该账户发出的转账、兑换和卖出都算。如果确实转出过，但记不清当时设备端应用的版本，Ledger 建议按受影响处理。现在已经升级，不代表过去用旧版转出过的账户不需要迁移。[官方自查指南](https://support.ledger.com/article/Do-I-have-a-Taproot-account-How-to-check)

按公告，原生隔离见证（Native SegWit）、嵌套隔离见证和传统账户不受这次公告影响。只收未发的 Taproot 账户不需要为此转移余额；首次转出前应先更新应用。Ledger 说明助记词本身不受这项问题影响。这是针对特定 Ledger 应用使用情形的提醒，不是比特币网络要求所有 Taproot 用户换地址。

## 需要迁移时，先看设备型号

- **Nano S Plus、Nano X、Nano Gen5、Flex、Stax**：先经官方 Ledger Wallet 把设备上的 Bitcoin 应用更新至 2.6.0，再迁移受影响账户的资金。厂商建议转到用已更新设备生成新助记词的钱包；至少也要转到不同账户。换成同一个 Taproot 账户里的下一个地址不够。
- **旧款 Nano S（不带 Plus）**：没有 2.6.0 版应用可更新。Ledger 建议，若该 Taproot 账户曾转出过资金，直接按公告转到原生隔离见证（`bc1q`）账户，不要继续使用原 Taproot 账户。

两条路径都要在设备屏幕上核对收款地址。只从官方 Ledger Wallet 更新，不要在网页输入助记词，也不要发给自称客服的人。后续若有型号或处置范围变化，以 [Ledger 官方公告](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)为准。

*资料截止 2026 年 12 月 13 日 12:30（北京时间）。*
