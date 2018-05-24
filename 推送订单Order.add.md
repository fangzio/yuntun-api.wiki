请求参数：

订单：

序号|名称|类型|示例|是否必须|更多限制|描述
-|-|-|-|-|-|-
1|orderNo|string|ZMSO123456|是||订单号
2|recipient|string|朱小明|是||收货人
3|mobile|string|18855558888|是||联系方式
4|province|string|安徽省|是||收货省份
5|city|string|合肥市|是||收货城市
6|county|string|庐阳区|是||收货区县
7|address|string|XX大街1号|是||详细地址
8|IDCard|string|21100xxxx945|是||身份证
9|totalAmount|float|123.12|是|最多两位小数|供货总金额
10|orderTime|date|2018-01-01 12:01:01|是||订单时间
11|remark|string||否||备注
12|goods|array||是||订单商品

goods：

序号|名称|类型|示例|是否必须|更多限制|描述
-|-|-|-|-|-|-
1|sku|string|ZM100001|是||商品sku
2|quantity|int|2|是||数量
3|price|float|100.11|是|最多两位小数|价格

响应参数：

序号|名称|类型|示例|是否必须|描述
-|-|-|-|-|-
1|code|bool|true|是|返回码
2|message|string|创建订单成功|是|返回信息
3|data|array||否|返回数据

请求示例：

```json
{
    "orderNo": "ZMSO123456",
    "recipient": "朱小明",
    "mobile": "18855558888",
    "province": "安徽省",
    "city": "合肥市",
    "county": "庐阳区",
    "address": "XX大街1号",
    "IDCard": "211003199409070945",
    "totalAmount": 123.12,
    "orderTime": "2018-01-01 12:01:01",
    "remark": "备注",
    " goods ": [
        {
            "sku": "ZM100001",
            "quantity": 1,
            "price": 123.12
        }
    ]
}
```

响应示例：

```json
{
    "code": true,
    "message": "创建订单成功",
    "data": []
}
```