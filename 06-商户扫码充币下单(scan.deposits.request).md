# 商户扫码充币下单(scan.deposits.request)

应用场景：钱包用户在商户系统创建的扫码充币订单，向平台发起商户扫码充币下单请求，平台受理返回扫码充币链接，该接口适用于轻度对接的商户。

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="159"></th><th width="165"></th><th width="65"></th><th width="92"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C (1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userIp</td><td>用户IP地址</td><td>必填</td><td>C (1,64)</td><td>用户发起支付时的IP地址</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>userLevel</td><td>用户等级</td><td>可空</td><td>N</td><td>用户等级，如：0、1、2、3、4、5、6、7、8、9等级，不传默认为98</td></tr><tr><td>notifyUrl</td><td>交易结果通知地址</td><td>必填</td><td>C (1,128)</td><td>交易结果终态时根据该地址通知商户系统</td></tr></tbody></table>

**请求报文示例**

{&#x20;

"data":"{"merchUid":48351, "userLevel":99,"userNo":"1120","merchOrderNo":"4813805310","userIp":"127.0.0.1","notifyUrl":"<http://127.0.0.1","currency":"TTT","orderAmt":54.47,"userName":"1120"}",&#x20>;

"cusUid":"48351",&#x20;

"transCode":"scan.deposits.request",&#x20;

"signMsg":"HauzduENQiV7WVotNpGTGjrGN3m4bx/oYDFgXpTvEqYY4IfgTs4LgulvyeqPHG2ccEGyJFZKSZ80TbupfWSfQ/5NasQ+BhEAlGgf4SiYCepxSuFqiU60Dz7bpSTPtFB3STe/iQNogsV0alsfGpPUtCCSPuRun9plB5bk8MZgm0g+c1iXOcdEH6xd4A+yo4VkkFrGnVz3P1zfmg8XPQCsuOVQgz1VbcHVHdjEoh+jal8/Be6ZXQcH6QLSKbgLZKZ76wV9CQ/FNIsYlqRWujRfGQqL2WpVdoPqrFznyr3ERlEdhLUkV6HrWquyoR/dW50L5FWTcKDnVGhMj5OduGaq7A==",&#x20;

"version":"01",&#x20;

"reqSn":"483511700644932447"&#x20;

}

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="160"></th><th width="132"></th><th width="71"></th><th width="102"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>url</td><td>确认充币链接</td><td>必填</td><td>C(1,1024)</td><td>确认充币链接</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表商户扫码充币下单受理成功

2、retCode 为其它情况，代表商户扫码充币下单失败

**响应报文示例**

{&#x20;

"transCode": "scan.deposits.request",&#x20;

"version": "01",&#x20;

"cusUid": "48351",&#x20;

"reqSn": "483511728958665037",&#x20;

"retCode": "000000",&#x20;

"retMsg": "请求成功",&#x20;

"data": "{"merchOrderNo":"7984755206","merchUid":48351,"orderAmt":63.18,"remark":"请求成功","url":"<http://127.0.0.1:19010/home?param=eyJuYW1lIjoi5Zyw5ZyoIiwib3JkZXJBbXQiOiI2My4xOCIsInR5cGUiOiIzMSIsImtleSI6IjNjOTFiNjIyOWE4NDRhMDgyYTM4NmFlNDYxYzBiOGE2In0=","userName":"地在","userNo":"20241010"}",&#x20>;

"signMsg": "eH/M3vkQz4z9E71yWcQQPhPdgSlsSTfgkvdXLLF5K4boBelLArDRbJO126relXZ28cHLYSzJ40nz1VWwuLE6nvSNwYpLBVvDewrb3oik+4g4E+EKYD71L34JURV8hEY4l6d7X7t/EUSXWvympn9Qrwxd8fSEgiPl8gBChT06kRVabsK4yqa1WAe2A/VB5J57cyTjxsgNDZH0k5ZquK8o1t8vlvGYVjkcbjANGbn2cIJGLukVxt/9nDMJItgX28aiBdyVyUSIrLamg3uWYMXXosjg1TFe99r5ui4Sjrr6dn2YzEXPiArKJEn6DVf3pf0Ga0zW5krTQYQYHI0LixYctw=="&#x20;

}
