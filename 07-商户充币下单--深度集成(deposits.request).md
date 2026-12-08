# 商户充币下单--深度集成(deposits.request)

应用场景：钱包用户在商户系统创建的充币订单，向平台发起商户充币下单请求，平台受理下单返回确认充币链接，该接口适用于进行深度集成的商户。

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="163"></th><th width="161"></th><th width="86"></th><th width="105"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C (1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>currency</td><td>交易币种（代币）</td><td>必填</td><td>C (1,16)</td><td>参考交易币种字典</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userIp</td><td>用户IP地址</td><td>必填</td><td>C (1,64)</td><td>用户发起支付时的IP地址</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>userLevel</td><td>用户等级</td><td>非必填</td><td>N</td><td>用户等级，如：0、1、2、3、4、5、6、7、8、9等级</td></tr><tr><td>merchInfo</td><td>商户平台信息</td><td>可空</td><td>C (1,30)</td><td>用于在钱包充币页面展示商户平台</td></tr><tr><td>notifyUrl</td><td>交易结果通知地址</td><td>必填</td><td>C (1,128)</td><td>交易结果终态时根据该地址通知商户系统</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr></tbody></table>

**请求报文示例**

{&#x20;

&#x20;      "data":"{"merchUid":48351,"merchInfo":"商户信息","userLevel":99,"userNo":"1120","extrasContent":"{\\"a\\":1111,\\"b\\":2222}","merchOrderNo":"4813805310","userIp":"127.0.0.1","notifyUrl":"<http://127.0.0.1","currency":"TTT","orderAmt":54.47,"userName":"1120"}",&#x20>;

&#x20;     "cusUid":"48351",&#x20;

&#x20;     "transCode":"deposits.request",      &#x20;

"signMsg":"HauzduENQiV7WVotNpGTGjrGN3m4bx/oYDFgXpTvEqYY4IfgTs4LgulvyeqPHG2ccEGyJFZKSZ80TbupfWSfQ/5NasQ+BhEAlGgf4SiYCepxSuFqiU60Dz7bpSTPtFB3STe/iQNogsV0alsfGpPUtCCSPuRun9plB5bk8MZgm0g+c1iXOcdEH6xd4A+yo4VkkFrGnVz3P1zfmg8XPQCsuOVQgz1VbcHVHdjEoh+jal8/Be6ZXQcH6QLSKbgLZKZ76wV9CQ/FNIsYlqRWujRfGQqL2WpVdoPqrFznyr3ERlEdhLUkV6HrWquyoR/dW50L5FWTcKDnVGhMj5OduGaq7A==",&#x20;

&#x20;      "version":"01",&#x20;

&#x20;      "reqSn":"483511700644932447"&#x20;

}

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="164"></th><th width="141"></th><th width="79"></th><th width="107"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>userUid</td><td>用户UID</td><td>必填</td><td>N</td><td>用户UID</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C(19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C(8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>status</td><td>下单状态</td><td>必填</td><td>N</td><td>10:下单成功</td></tr><tr><td>url</td><td>确认充币链接</td><td>必填</td><td>C(1,1024)</td><td>确认充币链接</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，并且data中的status为10，代表商户充币下单受理成功(不代表交易成功)

2、retCode 为其它情况，代表商户充币下单失败

**响应报文示例**

{&#x20;

&#x20;      "transCode":"deposits.request",&#x20;

&#x20;      "version":"01", "cusUid":"48351",&#x20;

&#x20;      "reqSn":"483511700644932447",&#x20;

&#x20;      "retCode":"000000",&#x20;

&#x20;      "retMsg":"请求成功",&#x20;

&#x20;      "data":"{"extrasContent":"{\\"a\\":1111,\\"b\\":2222}","merchOrderNo":"4813805310","merchUid":48351,"orderAmt":54.47,"orderNo":"2023112217221290370","remark":"请求成功","status":10,"tradeDate":"20231122","url":"<http://127.0.0.1:19014/index?data=75607770E373551EA164B331784C7B49F154779C8AF5464DF1063072DED59BF25B7C3BB94776800FBA1ED7548631FC733F130BCCB37A86EFCFD5EE279E52B3A11D8C8F8E15B48916C104DEE25BB1F4BDBBA451EE7FAD51AEA29FD36378D300972FECC75B0A73F664F07BC6A0107014FBF08E4DBE51547512BC1ACE031D6B6189B3601DD2EBD73D522C8A71BEC695C97F5C637433D2F906713EBD40F708300D966B6DDF8DB826B9BD1256F5AEBD8582E8E6F36070AC9F0A09645F48F89E07E384E46CBB9A52815B945978AB1EEABBC936DED0552749196B3D40B9C61DCB45A6C1B3288F2C357127769BB91B483F96D195","userName":"1120","userNo":"1120","userUid":1004337}",&#x20>;

"signMsg":"cGCKUj3/iwUoxP/lN+/M+jsWyF2CwhSMk/LmyRX8VlhFJbIRV/6+UctLb9gEtCa4BQPQMyLIsgXL/5LjEdbMpq1ZL6Wr2KnYsIzgxYfpjZPqXi+g2ySxOo+pG/K0CxBK/CNoxSM+IbWwDPCzgM+8NWe09qg6fNc3GBpcGgt9kGQx2Xs3dc9BKrIJ8Cy0lU8ossu7Xt6G5NYKjL1AnYsFdGBt6a1DBrX8oEp8i93ntFeKsdakiLf04TbRj5QUwHsJ+uIGJENidY+rwJ8VsuzUhIMULupqMi3ffsFR/W9XkoSO95V7YhPq1JjGfOKaHu/+ZN922q8XGv+ReMcjT2JxgA=="&#x20;

}
