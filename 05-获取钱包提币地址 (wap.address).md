# 获取钱包提币地址 (wap.address)

应用场景：商户系统向平台发起获取H5钱包提币地址请求，平台返回对应钱包H5提币地址。

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="141"></th><th width="163"></th><th width="75"></th><th width="97"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,20)</td><td>发起请求的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>发起请求的用户真实姓名</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr></tbody></table>

**请求报文示例**

{

&#x20;      "data":"{\\"merchUid\\":\\"42400\\",\\"userNo\\":\\"9527\\",\\"userName\\":\\"张三\\",\\"currency\\":\\"CNY\\"}",

&#x20;      "cusUid": "42400",

&#x20;      "transCode": "wap.address",

"signMsg":"w4RnasO0wQjwk2g5duZbIPoDZU3RGdhat0Xv3giimOgI8uIQlZDMbjkO2zCCL8qOmUuD+mcntZUkJzztSkaGM/fP3QHaplIWn41QIJ7aDZ5atOMDO4R10xD7HpTPkXgP8xLoeq9HHmRCxIcGEdFmrGUMDqglbtii7MjglQo+mpaIFKKwDEOzNwan4xNdM7s74Z7XITRT/PIEfDCNguy92xERc24aafA26QATi1rJkAFXASI7h9wrHb9EYFLNNwbyi/YLGllwSV8U8+v+XJ+BS0Sx6pSxJx3C+ESYSFhlaE/oT5/QHppRntl1+py510yGji3YvDgpGON6zKjOxbnb9Q==",

&#x20;      "version": "01",

&#x20;      "reqSn": "424001698774299034"

}

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="142"></th><th width="133"></th><th width="93"></th><th width="104"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,20)</td><td>发起请求的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>发起请求的用户真实姓名</td></tr><tr><td>recAddress</td><td>APP提币地址</td><td>必填</td><td>C (1,32)</td><td>提币地址</td></tr><tr><td>userUid</td><td>用户UID</td><td>必填</td><td>N</td><td>用户UID</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表获取钱包提币地址成功

2、retCode 为其它情况，代表获取钱包提币地址失败

**响应报文示例**

{

&#x20;      "cusUid": "42400",

"data":"{\\"merchUid\\":42400,\\"userNo\\":\\"9527\\",\\"userName\\":\\"张三\\",\\"recAddress\\":\\"424001000372XCDDFFF80559CDBC51\\",\\"currency\\":\\"CNY\\",\\"userUid\\":\\"9527111\\",}",

&#x20;      "reqSn": "424001698774299034",

&#x20;      "retCode": "000000",

&#x20;      "retMsg": "请求成功",

"signMsg":"eswFdIg4etv6B+yRLMk7NgAx+ncmANu/2LL1rXEfbWd4Qd3mFU4FzOch3+6FntenJJoJfzJ7iPS/SzjzvPakT+7GxmTGCvto9SlZ8vpt40cN6Dfck4M1Bae1OU/AG8x0uPyT8Mq5ue12hqKaP6dlJJwsQkQUopN1HVHgVHEkYmQAuBEjPoQRrNzUbsNf0E4sVXa1I9GcM2+ayq6PFY57PwVNVoC4P7vViKKJgXG+oC05+5NTO93Ias6STn+4Au++LdkFGrlD/t2bQptqiCqPDaQyEjVHqybkpaBYHo7l16tX7Zj4D2eKdl6Qd4GE+gWewaSSxmKcW/+gQ7Nt7haq4A==",

&#x20;      "transCode": "wap.address",

&#x20;      "version": "01"

}
