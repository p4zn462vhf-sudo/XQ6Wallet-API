# 商户充币查询 (deposits.query)

应用场景：商户系统向平台发起对商户充币查询，平台返回当前商户充币下单的交易状态。

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="165"></th><th width="108"></th><th width="76"></th><th width="94"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>可空</td><td>C(0,64)</td><td>与orderNo二选一</td></tr><tr><td>orderNo</td><td>平台单号</td><td>可空</td><td>C(0,19)</td><td>与merchOrderNo二选一</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>可空</td><td>C(0,8)</td><td>下单时返回的交易日期，格式:yyyyMMdd，只使用商户单号查询时，交易日期为必填</td></tr></tbody></table>

**请求报文示例**

{&#x20;

&#x20;        "data":"{"merchUid":48351,"merchOrderNo":"3972002317","tradeDate":"20231121"}",&#x20;

&#x20;        "cusUid":"48351",&#x20;

&#x20;        "transCode":"deposits.query",&#x20;

"signMsg":"oUYuivXudSFFjQQwB5XkZH6FOJcDHONodZ47u8jLSWBrPYh5VDE/xx96nFX3wFauNjKzHt/U4hjLDW3hHYn8QnLT66P6fLzuRH+fZqRtubO236UrbksSPB8Xm3SVFXf7fBvjOUIEnkYsdOmsUehLUZEZWinYi3sy9b1ecodBTGYldW4OiKvjgOtkoMAI/WKay02vx3ZP0tSQAwk7J+ScIT2zUUrcfm76b1e64nPjnzT3TqwwPZM9CUO7Ihf+azscgHyhf3rfix1ctVkR5W4xog7zd/7t+zc8vtpu5fJZAuM1yPeQggh9Zm7HzULQUeto34iV7KYuIF6yFK1GFOzFqA==",&#x20;

&#x20;        "version":"01",&#x20;

&#x20;        "reqSn":"483511700644801603"&#x20;

}

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="166"></th><th width="132"></th><th width="76"></th><th width="96"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C(19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C(8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>发起支付的用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户付款账户的真实姓名</td></tr><tr><td>orderAmt</td><td>下单数量</td><td>必填</td><td>N</td><td>下单数量</td></tr><tr><td>payAmt</td><td>实际交易数量</td><td>可空</td><td>N</td><td>实际交易数量，交易成功时返回</td></tr><tr><td>status</td><td>订单状态</td><td>必填</td><td>N</td><td>10:处理中; 100:交易成功；-100:交易失败</td></tr><tr><td>payTime</td><td>交易完成时间</td><td>可空</td><td>C(0,21)</td><td>交易成功时返回</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表商户充币查询成功，以data中status为判定交易是否成功（status = 100,代表商户充币交易成功）

2、retCode 为000010，代表未查询到订单信息，可以判定交易失败

3、retCode 为其它情况，代表充币查询失败，请重新查询

**响应报文示例**

{&#x20;

&#x20;          "transCode":"deposits.query",&#x20;

&#x20;          "version":"01",&#x20;

&#x20;          "cusUid":"48351",&#x20;

&#x20;          "reqSn":"483511700644932460",&#x20;

&#x20;          "retCode":"000000",&#x20;

&#x20;          "retMsg":"请求成功",&#x20;

&#x20;"data":"{"extrasContent":"{\\"a\\":1111,\\"b\\":2222}","merchOrderNo":"2582887329","merchUid":48351,"orderAmt":182.37,"orderNo":"2023112217215290368","payAmt":0,"remark":"请求成功","status":10,"tradeDate":"20231122","userName":"gsd1120","userNo":"gsd1120"}",&#x20;

"signMsg":"aDOtZRtZeib33GjOEOn4GfGJ6NOJCIIe4+7XqEaTRKLjhFv/UObdgCvNLNpHrRVW3S3+PBcAU1uSa8fwxAj0/gBhiFTyXbrdMi9y4zfXTX5fwYYSpx/p9Z2e/Cwf2YfuqFFD+oqFcoDv1ujdHO/neIBfk2NiZp327pvxd23layryNUz97/grYH18qzV+M+npRLDrRxwfNrdWIC/sadFDtT7az8fpvZq8XWTpRLygDN6XHDMeWvOe3q3NnzXVl7nbyjVZNH3bNGlvjYtYpXl8lFukICZnJQeun3g5QpVfAHrw6JGz8NnBiRBFapHsdqAnuZTU2ATALX/QqXg7GHOCnw=="&#x20;

}
