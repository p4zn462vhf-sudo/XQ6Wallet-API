# 商户代币空投查询 (airdrop.query)

应用场景：商户系统向平台发起对商户代币空投交易查询，平台返回当前商户代币空投订单的交易状态

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="158"></th><th width="101"></th><th width="68"></th><th width="92"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>可空</td><td>C(0,64)</td><td>与orderNo二选一</td></tr><tr><td>orderNo</td><td>平台单号</td><td>可空</td><td>C(0,19)</td><td>与merchOrderNo二选一</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>可空</td><td>C(0,8)</td><td>下单时返回的交易日期，格式:yyyyMMdd，只使用商户单号查询时，交易日期为必填</td></tr></tbody></table>

**请求报文示例**

{\
&#x20;   "data": "{\\"merchUid\\":48351,\\"orderNo\\":\\"2023120423350195017\\",\\"tradeDate\\":\\"20231204\\"}",\
&#x20;   "cusUid": "48351",\
&#x20;   "transCode": "airdrop.query",\
&#x20;   "signMsg": "k3N0mfdOjKmgefcZKauRkMow4nmcb2f0Zg+dubqiv4XFja3HFuSzkUlFb0Hs8v1vWMOmaWY9Y2OXa12mxtBU42cdE6t//+MoJkSRnN9LxCt6IKqb6iD1F05awGqWVOLTMMsLmeTTyXrfhr0VUp0wbXahJcwkLVYCw/ovMJ9ZwThH8OmQqeVv/WUNF/WAV7rZKaN2CWaEkzMoeOTl69vCJfLE2lo+t8tfUP2o83EKjnz8rGpGcS0BXLHU7ayx/zpbpNxJ/g20EFW7MWP2vGT0rJvtodwWnuchmZUafurK9gLxJwM2K/v8um+VXpTl7VK6mmnsWiaxLMycU0bb3k8Z6g==",\
&#x20;   "version": "01",\
&#x20;   "reqSn": "483511715782498083"\
}

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="158"></th><th width="138"></th><th width="72"></th><th width="108"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>merchOrderNo</td><td>商户单号</td><td>必填</td><td>C(1,64)</td><td>商户系统唯一订单号</td></tr><tr><td>orderNo</td><td>平台单号</td><td>必填</td><td>C(19)</td><td>平台唯一订单号</td></tr><tr><td>tradeDate</td><td>交易日期</td><td>必填</td><td>C(8)</td><td>平台下单日期，格式:yyyyMMdd</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C (1,32)</td><td>用户唯一标识</td></tr><tr><td>userName</td><td>用户真实姓名</td><td>必填</td><td>C (1,32)</td><td>用户真实姓名</td></tr><tr><td>orderAmt</td><td>代币空投数量</td><td>必填</td><td>N</td><td>代币空投数量</td></tr><tr><td>status</td><td>订单状态</td><td>必填</td><td>N</td><td>10:处理中; 100:交易成功；-100:交易失败</td></tr><tr><td>payTime</td><td>空投完成时间</td><td>可空</td><td>C(0,21)</td><td>交易成功时返回</td></tr><tr><td>extrasContent</td><td>扩展内容</td><td>可空</td><td>C (0,256)</td><td>预留扩展对象，没有则不传，扩展内容序列化后总长度不可超过256</td></tr><tr><td>remark</td><td>业务返回描述</td><td>必填</td><td>C(1,64)</td><td>业务返回描述</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表代币空投查询成功，以data中status为判定空投交易是否成功（status = 100,代表空投交易成功）

2、retCode 为000010，代表未查询到空投订单信息，可以判定交易失败

3、retCode 为其它情况，代表空投订单查询失败，请重新查询

&#x20;**响应报文示例**

{\
&#x20;   "transCode": "airdrop.query",\
&#x20;   "version": "01",\
&#x20;   "cusUid": "48351",\
&#x20;   "reqSn": "483511715782657962",\
&#x20;   "retCode": "000000",\
&#x20;   "retMsg": "请求成功",\
&#x20;   "data": "{\\"extrasContent\\":\\"{\\\\\\"a\\\\\\":1111,\\\\\\"b\\\\\\":2222}\\",\\"merchOrderNo\\":\\"MB9016145871\\",\\"merchUid\\":48351,\\"orderAmt\\":226.1,\\"orderNo\\":\\"2024051522145803073\\",\\"payTime\\":\\"2024-05-15 22:14:58\\",\\"remark\\":\\"交易成功\\",\\"status\\":100,\\"tradeDate\\":\\"20240515\\",\\"userName\\":\\"地在\\",\\"userNo\\":\\"xxxx0408\\"}",\
&#x20;   "signMsg": "UGU1cOtKXBlyqXibEXrh7FsIt1J2GFHyAdxQecfxbzOeDyLl/HGDHoSRE/nMyzcEL3gfllF6wYePUeCdMnSPJRyHW79t9cnaYtJ3O33RknaI2bLtzCAE/A/pi+QFWDzO+ZlKorUnsxEqJWQ0fWWjtUk/Lgm+NoZNvY6G54ICAYjhgFnyIijpz18e231XNqNFmhwmOMY+2sdU0dsmHngI0MkUJhx1n2FleltXqfjWOp10tFfPxsScQIDk7GyIye5qwQozfgObe3XrhKLukmMqyGGyaT+gSLICAVSTNQGh9vFxT056JpWHomb702csAG5dRTTKr2WRtc5x3g21x2IsdA=="\
}
