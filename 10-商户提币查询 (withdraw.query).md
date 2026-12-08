# 商户提币查询 (withdraw\.query)

应用场景：商户系统向平台发起对商户提币下单、商户提币挂单交易查询，平台返回当前商户提币下单、商户提币挂单的交易状态。

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="162"></th><th width="115"></th><th width="69"></th><th width="97"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>可空</td><td>C(0,64)</td><td>与orderNo二选一</td></tr><tr><td>orderNo</td><td>平台单号</td><td>可空</td><td>C(0,19)</td><td>与merchOrderNo二选一</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>可空</td><td>C(0,8)</td><td>下单时返回的交易日期，格式:yyyyMMdd，只使用商户单号查询时，交易日期为必填</td></tr></tbody></table>

**请求报文示例**

{

&#x20;      "data": "{\\"merchUid\\":\\"42400\\",\\"orderNo\\":\\"2023110102163082318\\"}",

&#x20;      "cusUid": "42400",

&#x20;      "transCode": "withdraw\.query",

&#x20;      "signMsg": "0JpmZtFVRKY27s2f2bH0B5smaggw96n/JkFlRQYi7mk0xLJmJKQ25FpE7LLIl7tvXeSQiMPXuNK+bjnnWO1lcFnjmJvFB7EA6LylVHXi2BqZihU0jaMaUf4wPVM+C+cnNLHPTFP/U/yEG3vB95GDd3gHjrVSrryOX7X1gy1qZQStIUFtnRhWivGuTKciqReumOHa7ll8pfeFqiqtB3cBaEas+4Kg1t03pcpHitGB6lzcbQpssI7DKJp/cjqSZbh589k+nUpLLb4MolyyroJ0Z2xUIuAqeNW50SAbTsrJWI8JmUP4DD0OABpjJl4TWXbYxy+O2dcUZuCA+o1+vSTnHQ==",

&#x20;      "version": "01",

&#x20;      "reqSn": "424001698776547193"

}

**响应报文(接口业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="165"></th><th width="134"></th><th width="81"></th><th width="107"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C(19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C(8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>payAmt</td><td>实际交易数量</td><td>可空</td><td>N</td><td>实际交易数量，交易成功时返回</td></tr><tr><td>status</td><td>订单状态</td><td>必填</td><td>N</td><td>10:处理中; 100:交易成功；-100:交易失败</td></tr><tr><td>payTime</td><td>交易完成时间</td><td>可空</td><td>C(0,21)</td><td>交易成功时返回</td></tr><tr><td>recAddress</td><td>提币地址</td><td>可空</td><td>C (0,128)</td><td>提币地址，在进入钱包链接>我的>提币地址</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表提币查询成功，以data中status为判定交易是否成功（status = 100,代表提币交易成功，不代表提币的挂单到账，挂单是否到账，请关注提币到账确认链接中订单状态）

2、retCode 为000010，代表未查询到订单信息，可以判定交易失败

3、retCode 为其它情况，代表提币查询失败，请重新查询

**1.1.1.1   响应报文**

{

&#x20;      "cusUid": "42400",

&#x20;      "data":"{\\"merchUid\\":42400,\\"merchOrderNo\\":\\"MB7625514709\\",\\"orderNo\\":\\"2023110102163082318\\",\\"tradeDate\\":\\"20231101\\",\\"userNo\\":\\"9528\\",\\"userName\\":\\"张三\\",\\"orderAmt\\":900,\\"payAmt\\":900,\\"status\\":100,\\"payTime\\":\\"2023-11-01 02:16:30\\",\\"recAddress\\":\\"424001000372XCDDFFF80559CDBC51\\",\\"remark\\":\\"提币结果推送商户结果失败:出售挂单未下架\\"}",

&#x20;      "reqSn": "424001698776547193",

&#x20;      "retCode": "000000",

&#x20;      "retMsg": "请求成功",

"signMsg":"iShcU4n75YUaINaPRMpJfMgdSkphTo+GkJFIWcYXnHpxZ6f1xGd5N0sAoihE08i8TpquL8ZiHJbUXsFQ3+73sbE8WeWqnISj1VTu+sW4wZwaFZbnCi4068sjWcXoWJ4a/wd6LpRCfLa05EuUdVXYDoxEAS9KiWyVN2SRk8YL7CMVDRFx3bu6x1HmZ3Y5+No8QVTSSlctcIAe3DMnvRsHZvzfqc1ZmrXUmvqajwe3vBSqLANU894lqo9QiS+kIqGF7AlwVa3N0jnMYg2LIuVlKkfZMvBpeFdwlGKdtVfuiuJuVkNHg9OjhF5cEOucYlOjbzUW+I/fBRcTeNngTrxYCQ==",

&#x20;      "transCode": "withdraw\.query",

&#x20;      "version": "01"

}
