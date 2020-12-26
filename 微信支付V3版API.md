| 接口名称  | 请求/响应  |  适合对象|官方文档|
| ------------ | ------------ | ------------ |------------ |
|  获取微信平台证书 | CertificatiesDownloadRequest   CertificatiesDownloadResponse|  |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=14_2)  | 
|  上传图片，得到图片url | IUploadManager.UploadFileAsync(string path)| 直连商户 服务商 渠道商 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/apiv3/open/pay/chapter4_7.shtml)  | 
|  上传图片，得到图片MediaId| IUploadManager.GetMediaIdAsync(string path)| 服务商，直连商户,电商平台 |[微信支付文档](https://pay.weixin.qq.com/wiki/doc/apiv3/wxpay/tool/chapter3_1.shtml) | 
 