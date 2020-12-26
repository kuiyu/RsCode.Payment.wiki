
境内普通商户

| 接口名称  | 请求/响应  |  适合对象|官方文档|
| ------------ | ------------ | ------------ |------------ |
|  企业付款 | client.SendAsync<TransfersResponse>(new TransfersRequest()) | 境内普通商户|[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=14_2)  |
|  查询企业付款 | client.SendAsync<TransferQueryResponse>(new TransferQueryRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=14_3)|
|  企业付款到银行卡API | client.SendAsync<PayBankResponse>(new PayBankRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=24_2 ) |
|  查询企业付款银行卡API | client.SendAsync<PayBankQueryResponse>(new PayBankQueryRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=24_3 ) |
|  获取RSA加密公钥 | client.SendAsync<PublicKeyQueryResponse>(new PublicKeyQueryRequest())  | 境内普通商户|[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=24_7&index=4 ) |
|  现金红包-发放普通红包 | client.SendAsync<RedpacketSendResponse>(new RedpacketSendRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon.php?chapter=13_4&index=3 ) |
|  现金红包-发放裂变红包 | client.SendAsync<RedpacketGroupSendResponse>(new RedpacketGroupSendRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon.php?chapter=13_5&index=4 ) |
|  现金红包-查询红包记录 | client.SendAsync<RedpacketQueryResponse>(new RedpacketQueryRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon.php?chapter=13_6&index=5)|
|  小程序红包-发放红包接口 | client.SendAsync<MpRedpacketQueryResponse>(new MpRedpacketQueryRequest()) | 境内普通商户 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon.php?chapter=18_2&index=3)|


服务商

| 接口名称  | 请求/响应  |  适合对象|官方文档|
| ------------ | ------------ | ------------ |------------ |
|  现金红包-发放普通红包 | client.SendAsync<RedpacketSendResponse>(new RedpacketSendRequest()) |服务商 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon_sl.php?chapter=18_2&index=3)  |
|  现金红包-发放裂变红包 | client.SendAsync<RedpacketGroupSendResponse>(new RedpacketGroupSendRequest()) |服务商 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon_sl.php?chapter=18_2&index=3 ) |
|  现金红包-查询红包记录 | client.SendAsync<RedpacketQueryResponse>(new RedpacketQueryRequest()) |服务商 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon_sl.php?chapter=13_6&index=5 )|
|  小程序红包-发放红包接口 | client.SendAsync<MpRedpacketQueryResponse>(new MpRedpacketQueryRequest())|服务商  |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/cash_coupon_sl.php?chapter=13_6&index=5) |

