# 钱包余额查询 (wap.balance)

应用场景：商户系统向平台发起钱包余额查询，平台返回被查询钱包余额数据

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="138"></th><th width="136"></th><th width="80"></th><th width="102"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>currency</td><td>币种（代币）</td><td>必填</td><td>C(1,16)</td><td>币种</td></tr></tbody></table>

**请求报文示例**

{&#x20;

&#x20;        "data":"{"merchUid":48351,"userNo":"1120","currency":"TTT","userName":"1120"}",  &#x20;

&#x20;        "cusUid":"48351",&#x20;

&#x20;        "transCode":"wap.balance",&#x20;

"signMsg":"WKmrn+NrjIi991ltPJcHZTKUD4MK//4TDg9phYAcm5GplqXMs7TBqoM56rktPIUTxfEmaQ/iNczyxQ8wJGLoelYq9up0z17of2unipJ0nhrnsa8qboiDn6aGtTaPmzOSO6lAZ7hj1pDsfAQtj9YAaZhwBepU5PQa9daOoySFFxGbEVW2HUkPEQF1U9a1a9TFlOc/M+1AltV3tn2lxXo5dOssS8/ktn7G/KKLCvJF96qY2ILiVKO/pPpJV1MNynt5qj4R1kEC71if0B91nEICVOntVQFzdbHAYe2ApeRt9DgGmNb+p7/lY0LbPzioExP5CXPhcse6LGstCUq334F9SA==",&#x20;

&#x20;       "version":"01",&#x20;

&#x20;       "reqSn":"483511700644561873"&#x20;

}

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="143"></th><th width="136"></th><th width="76"></th><th width="105"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>currency</td><td>币种（代币）</td><td>必填</td><td>C(1,16)</td><td>币种</td></tr><tr><td>balanceAmt</td><td>余额</td><td>必填</td><td>N</td><td>余额</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表钱包余额查询成功

2、retCode 为其它情况，代表钱包余额查询失败

**响应报文示例**

{&#x20;

&#x20;        "transCode":"wap.balance",&#x20;

&#x20;        "version":"01",&#x20;

&#x20;        "cusUid":"48351",&#x20;

&#x20;        "reqSn":"483511700644561873",&#x20;

&#x20;        "retCode":"000000",&#x20;

&#x20;        "retMsg":"请求成功",&#x20;

"data":"{"balanceAmt":522.9,"currency":"TTT","merchUid":48351,"userName":"1120","userNo":"1120"}",&#x20;

"signMsg":"h+JBv3MAqvDG+K+BjCpv9GPl7UBH3lJOtESkeRjwRUt4UzOMlBN5m8InlkoWYDzhRn8vGbbOzsWI8a//Kirly/tKjOurOF2XjHiTMVbmrnHTytE4G8+EHFQO80wxWV+lDy5IaIQTPqZzlUTJRvupY1RwyrFNYMpxoTKjNgHu+U3XsQ0n94dLy+FngY3EKjl/Sr42BxzNMGpgcZZC/S0UtB37ny0TehAypZrGR+9WaLsTe/OAT7QdDMbBi2KS4whPuN9HgtUehBaTJl1sigf6BKWOWt+2QiIkrhDxeDG6x8RhBbzwmDlt7TvIghMfiv6M3GhREvc5Bq85oJT8P0uHCw=="&#x20;

}
