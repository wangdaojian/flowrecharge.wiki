#### 获取产品列表

1. 请求：

    * URI：http://server:port/api/v1/product/list
    * method: POST
    * param:

|字段|类型|是否必填|备注|
|----|----|--------|-----|
|pageNum|int|否|默认为1|
|pageSize|int|否|默认为10|
|account|string|是|下游账号|
|nonce|string|是|随机字符串|
|sign|string|是|请求参数签名，具体查看签名|

2. 响应

````json
{
    "code": 200,
    "msg": "请求成功",
    "data": {
        "pageSize": 2,
        "total": 2,
        "pageNum": 1,
        "rows": [
            {
                "productId": 30,
                "proudctCode": "AD3CCE27AFFE1DB9012FDB57B2CD220F",
                "flowValue": 1,
                "flowType": 1,
                "marketPrice": 1,
                "discount": 1,
                "status": true,
                "operatorCode": 1,
                "provinceCode": "140000",
                "cityCode": "000",
                "productType": 1
            },
            ...
        ],
        "totalPages": 1
    }
}
````

3. data数据格式说明

|字段|类型|描述|
|---|-----|----|
|totalPages|int|总页数|
|total|int|总记录数|
|pageSize|int|没页显示记录数|
|pageNum|int|当前页数|
|rows|list|分页返回的数据|

返回每条记录各个字段说明

|字段|类型|描述|
|---|-----|----|
|productId|int| 产品id |
|flowValue|int| 流量面值 |
|proudctCode|string| 产品编码 |
|status| boolean | 状态：true->启用   false->未启用|
|discount|int| 折扣 |
|marketPrice|int| 市场价格|
|flowType|int| 流量类型 |
|operatorCode|int|运营商code 1->移动   2->联通   3->电信 |
|productType|int|产品组类型 1->全国包可漫游 2->省包不可漫游|
|provinceCode|int|省份code |
|cityCode|int|城市code|
           
