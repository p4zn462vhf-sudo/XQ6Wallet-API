# 提币结果通知(withdraw\.notify)

**通知报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="160"></th><th width="103"></th><th width="67"></th><th width="109"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C (1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C (19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C (8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>payAmt</td><td>实际交易数量</td><td>必填</td><td>N</td><td>实际交易数量，交易成功时返回</td></tr><tr><td>status</td><td>订单状态</td><td>必填</td><td>N</td><td>100:交易成功；-100:交易失败</td></tr><tr><td>payTime</td><td>交易完成时间</td><td>必填</td><td>C (19)</td><td>交易成功时返回 yyyy-MM-dd HH:mm:ss</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr><tr><td>remark</td><td>业务返回描述</td><td>可空</td><td>C (0,64)</td><td>业务返回描述</td></tr></tbody></table>

注:  解析说明\
1、以data中status为判定提币是否成功（status = 100,代表提币交易成功，不代表提币的挂单到账，挂单是否到账，请关注提币到账确认链接中订单状态）

**通知报文示例**

{

&#x20;      "cusUid": "54453",

"data":"{\\"merchUid\\":54453,\\"merchOrderNo\\":\\"MB5850674588\\",\\"currency\\":\\"CNY\\",\\"orderNo\\":\\"2023102710333381795\\",\\"tradeDate\\":\\"20231027\\",\\"userNo\\":\\"sell006\\",\\"userName\\":\\"张三\\",\\"orderAmt\\":\\"1000\\",\\"payAmt\\":\\"1000\\",\\"status\\":100,\\"payTime\\":\\"2023-10-27 10:33:59\\",\\"remark\\":\\"交易成功\\"}",

&#x20;      "reqSn": "1698480682805",

"signMsg":"OULVSZR2aWIutwDKk9rNjGUPBxYT8+UJaCY0yeilcPYu1a4kY2h5TjT6QQARVwEa3ajzXP0RYxiO04E8WXNNzJ7d01EKNSR+jtgf7Mp3t0ka9LXoZq6f/zYUUALONYXRJR6mFw+bcFm6EG6wneHzu3DoFlhP52SLxgjSv6HhrQa/vzcLsaRzDUuRHxCxs1fA5RH++meWCI3nyL7ax5BdLIWrC9UBAcsVoVXTmboGj3v3/GRloKntwg04WqLCMZlkKY+tnxNqpVEyiGnSRZ/q99+iMbrMfJPfevt96mWV+ynQIYsOQ9iDahxtmJQ6iGcT2zuKGF2+hLPPhUUQYUIcbQ==",

&#x20;      "transCode": "withdraw\.notify",

&#x20;      "version": "1.0"

}
