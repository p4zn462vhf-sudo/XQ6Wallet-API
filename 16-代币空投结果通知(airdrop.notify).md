# 代币空投结果通知(airdrop.notify)

**通知报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="165"></th><th width="162"></th><th width="67"></th><th width="103"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C (1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C (19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C (8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>orderAmt</td><td>代币空投数量</td><td>必填</td><td>N</td><td>代币空投数量</td></tr><tr><td>status</td><td>订单状态</td><td>必填</td><td>N</td><td>100:交易成功；-100:交易失败</td></tr><tr><td>payTime</td><td>空投完成时间</td><td>必填</td><td>C (19)</td><td>交易成功时返回 yyyy-MM-dd HH:mm:ss</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr></tbody></table>

注:  解析说明\
1、以data中status为判定商户代币空投是否成功（status = 100,代表空投交易成功；status = -100,代表空投交易失败；）

&#x20;**通知报文示例**&#x20;

{\
&#x20;   "cusUid": "48351",\
&#x20;   "data": "{\\"currency\\":\\"TTT\\",\\"extrasContent\\":\\"{\\\\\\"a\\\\\\":1111,\\\\\\"b\\\\\\":2222}\\",\\"merchOrderNo\\":\\"MB0280342697\\",\\"merchUid\\":48351,\\"orderAmt\\":\\"301.1\\",\\"orderNo\\":\\"2024051522173803077\\",\\"payTime\\":\\"2024-05-15 22:17:38\\",\\"remark\\":\\"交易成功\\",\\"status\\":100,\\"tradeDate\\":\\"20240515\\",\\"userName\\":\\"地在\\",\\"userNo\\":\\"xxx0408\\"}",\
&#x20;   "reqSn": "1715782658444",\
&#x20;   "signMsg": "XszwEOR0lZ/WjVQN9TintijQUNtMCcogbSTZkw3p/ZavNDcsVMxM1VAus/XhlqzYgXV3c+MXwtD3pb9egynXqNw5qITJefhnXmsDVf5sC7dmnyYcCVrHLjDXUj2vlblZKffRtXfId41v7Oxrf5nQ0QjmSP9+5MsUyjzZLFXdeVcrRM++BhhyTHOwNewZE4SKe26R8v0XD8LOw06Hk3Es8lVberV86ttgSQwOxNlZY96y1g19pvqR7mL5zI9mkw6L6tCKE4x4JrgvJ8noElqXmoNony1ikri35iyx5gfixdMPNWpRPgw204os1oYXWYFzqbkii6t5ixIzJW6z2LgXTA==",\
&#x20;   "transCode": "airdrop.notify",\
&#x20;   "version": "1.0"\
}
