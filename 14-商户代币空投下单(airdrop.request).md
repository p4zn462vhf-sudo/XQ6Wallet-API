# 商户代币空投下单(airdrop.request)

应用场景：商户系统创建代币空投订单，向平台发起商户代币空投下单请求。

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="160"></th><th width="164"></th><th width="66"></th><th width="109"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C (1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr><tr><td>orderAmt</td><td>代币空投数量</td><td>必填</td><td>N</td><td>代币空投数量</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>用户唯一标识</td></tr><tr><td>userIp</td><td>用户IP地址</td><td>必填</td><td>C (1,64)</td><td>用户发起时的IP地址</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户真实姓名</td></tr><tr><td>notifyUrl</td><td>交易结果通知地址</td><td>必填</td><td>C (1,128)</td><td>交易结果终态时根据该地址通知商户系统</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr></tbody></table>

**请求报文示例**

{\
&#x20;   "data": "{\\"merchUid\\":48351,\\"userNo\\":\\"xxx0408\\",\\"extrasContent\\":\\"{\\"a\\":1111,\\"b\\":2222}\\",\\"merchOrderNo\\":\\"MB6208745649\\",\\"userIp\\":\\"127.0.1.2\\",\\"notifyUrl\\":\\"<http://127.0.0.1\\\\",\\\\"currency\\\\":\\\\"TTT\\\\",\\\\"orderAmt\\\\":135.1,\\\\"userName\\\\":\\\\"地在\\\\"}",\\>
&#x20;   "cusUid": "48351",\
&#x20;   "transCode": "airdrop.request",\
&#x20;   "signMsg": "ELvrtkYf90ReZgrZJSbkDkoUQbLcl03FBh/t80+SbxWmF/5Ggt2uSOmB/E99t+OPRbooNZ/D3QZt8QWWYGs8TH/2IH6zaK3jvJZ57ZQzbeZe7/F844kj3LlDOwr8Q5N0TBHQjbMtMnhR6laVP6HO08nCIF94W98aJNO2pdeBXuBe8Tg+707HyDSLfE2j2bHqzBRSwJBFQ/pSE7ODK6S/LkOk9CHwSEWYtJrB3U+QJYKDH8m4IFzhf18XxOZQ7v7Z05iIvt1D+sPNgAuv/XYfTbvE449xDLKp0akpkhAgvpHWS8OlH6Jg8YsmzWtmP8F9ySx1saw6jOykXAaFHueWuQ==",\
&#x20;   "version": "01",\
&#x20;   "reqSn": "483511715782404830"\
}

&#x20;**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="163"></th><th width="130"></th><th width="69"></th><th width="101"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C(19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C(8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>orderAmt</td><td>代币空投数量</td><td>必填</td><td>N</td><td>代币空投数量</td></tr><tr><td>status</td><td>下单状态</td><td>必填</td><td>N</td><td>10:下单成功; -100:下单失败</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，并且data中的status为10，代表代币空投下单受理成功(不代表交易成功)

1、retCode 为000000，并且data中的status为-100，代表代币空投下单失败(代表交易失败)

2、retCode 为其它情况，请以”商户代币空投查询”中的结果来判定交易是否成功

**响应报文示例**

{\
&#x20;   "transCode": "airdrop.request",\
&#x20;   "version": "01",\
&#x20;   "cusUid": "48351",\
&#x20;   "reqSn": "483511715782657945",\
&#x20;   "retCode": "000000",\
&#x20;   "retMsg": "请求成功",\
&#x20;   "data": "{\\"extrasContent\\":\\"{\\"a\\":1111,\\"b\\":2222}\\",\\"merchOrderNo\\":\\"MB0280342697\\",\\"merchUid\\":48351,\\"orderAmt\\":301.1,\\"orderNo\\":\\"2024051522173803077\\",\\"remark\\":\\"请求成功\\",\\"status\\":10,\\"tradeDate\\":\\"20240515\\"}",\
&#x20;   "signMsg": "Od1MxyYZhHWTLdV5LN/3bhmT43RINh1N+HPMhqzpOjmaqd8kt2acH9wHpfparlExaMKEYXWv1nFz2yyod1voohYmyjceVizrMWmqjKbnJTOVyoIyr+vlMlpV62DpLIMQ876K1dlJO4bf69CtknENyOFdeWr+jY+ix0ZRLVWoqaw0daZlvNABFraYIEhL2X1OotRkxgO/r7pCXlpWoUcrl4h07jbzSPTZtjuHkbDWu4Ia5BUoCByiYNw+52UaGI0OdU1Qwv3vYt7kYs+Fnxd6bqRH8PjWiJfYYX09/CeYOuR9uKvgyWokTg8guStsXg340pdf8IUT4TBNEbOwVxbMCw=="\
}
