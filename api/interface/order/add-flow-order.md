#### 下订单

1. 请求：

    * URI：http://server:port/api/v1/order/create
    * method: POST
    * param:

|字段|类型|是否必填|备注|
|----|----|--------|-----|
|account|string|是|下游账号|
|mobile|string|是|手机号码|
|flow|int|是|流量值，单位KB，例如100M 就是 100*1024, 默认只有100M、500M固定的|
|orderNo|string|是|下游系统订单号，主要用于回调, 会自动追加到回调URL中|
|range|int|是|流量包漫游范围。 0：全国漫游、1：省内漫游(有些客户也叫本地包)|
|notifyUrl|string|是|下游商户接收平台回调HTTP接口地址(需要以http://打头)|
|sign|string|是|签名|

2. 响应

```json
{
    "code": 200,
    "msg": "请求成功",
    "data": "sadasdfasdfasdfsafasdf"// 点单号
}
```
