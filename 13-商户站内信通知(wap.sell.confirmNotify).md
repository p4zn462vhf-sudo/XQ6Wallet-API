# 商户站内信通知(wap.sell.confirmNotify)

**通知报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="158"></th><th width="132"></th><th width="86"></th><th width="94"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>advertNo</td><td>挂单单号</td><td>必填</td><td>C(19)</td><td>挂单单号</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C(1,32)</td><td>用户唯一标识</td></tr><tr><td>confirmTime</td><td>确认截止时间</td><td>必填</td><td>C(19)</td><td>确认截止时间，格式yyyy-MM-dd HH:mm:ss</td></tr><tr><td>msg</td><td>站内信消息</td><td>必填</td><td>C(64)</td><td>站内信消息</td></tr></tbody></table>

注:  解析说明

商户收到站内信通知后，由商户系统向用户展示站内信消息，并引导用户进入钱包，在钱包系统中确认出售挂单是否到账

**通知报文示例**

{

"cusUid":"19438","

data":"{"confirmTime":"2024-04-15 12:10:22","merchOrderNo":"2024041510483000952","merchUid":19438,"msg":"DDB钱包有一笔到账，请您确认查收","userNo":"sell002"}","

reqSn":"1713153922478","

signMsg":"0LkLJ4faThh3JD5O6lA9RGI0o0AOuR0GouxLW00tiA/SnG7wHeL3W6GfPs1Ra7HXXaEZtyxD2FjhVjJvky8C4N+93+LmLzZeZT2eWXmuuIBLdoh6cQ6bGh6Rd/5K3a4XOtsOT5tJ7AyV4xtLCZy1RIh76NsQOjfhQ631zmLjmmGA096svUGGKsOINNlZcIyK8UJlPTombhEicvdsS/JDuzub+vQwNAxUPuMOigaHHQ3u+gE3GArP8AKsEOp1ny4lY2vOYCMjrEWVkQh7ocA8aCuP0VlQ6Ql8m8nyudkGGtrYm1AL1YIk1TCFNfzmWrJhWGHsVtbRmHwShf4XS1f6jw==",

"transCode":"wap.sell.confirmNotify",

"version":"1.0"

}
