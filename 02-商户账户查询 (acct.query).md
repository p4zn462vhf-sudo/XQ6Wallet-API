# 商户账户查询 (acct.query)

应用场景：商户系统向平台发起商户的账户查询，平台返回被查询商户的所有账户余额数据

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="155"></th><th width="179"></th><th width="84"></th><th width="84"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>currency</td><td>币种（法币、代币）</td><td>必填</td><td>C(1,16)</td><td>币种</td></tr></tbody></table>

**请求报文示例**

{

&#x20;      "data": "{\\"merchUid\\":\\"42400\\",\\"currency\\":\\"CNY\\"}",

&#x20;      "cusUid": "42400",

&#x20;      "transCode": "acct.query",

&#x20;      "signMsg": "qA2kK+YGu6iHiWCWlWxy9f4XwbYTPGLWfKN7ktVqcjCoLYaL2DJqXjLRKZburvWcRpKmt9zeMEc4KakGf1+t9TORtoDsVmwjqsOToQyeMs3nX/zlPor+dOMmZjx8OsjhTD6P17x6biwFOR6//AigfPDTa/RZHLRFqAj0CFp7hBIYAiN41Ezp/RlPcFY1BPwP2AlV/mGxnsJWxd235SdjZ+U5pkDMzusNUEDRwHzg/TR1YCadCukAQl2ojco2hPQs9VdUQt48XELmJ1XL+5DEeofXdjjA94FDH8Dr/I39KEAxvkSvR/r3uQvrkq03MLzy9dLYqGWzqiGZ6m8lBMRjBw==",

&#x20;      "version": "01",

&#x20;      "reqSn": "424001698772391558"

}

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="162"></th><th width="178"></th><th width="71"></th><th width="87"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td>N</td><td>商户UID</td></tr><tr><td>currency</td><td>币种（法币、代币）</td><td>必填</td><td>C(1,16)</td><td>币种</td></tr><tr><td>availableAmt</td><td>可用余额</td><td>必填</td><td>N</td><td>可用余额</td></tr><tr><td>frozenAmt</td><td>冻结余额</td><td>必填</td><td>N</td><td>冻结余额</td></tr><tr><td>riskFrozenAmt</td><td>风险冻结余额</td><td>必填</td><td>N</td><td>风险冻结余额</td></tr><tr><td>updateTime</td><td>查询时间</td><td>必填</td><td>C(19)</td><td>查询时间，格式: yyyy-MM-dd HH:mm:ss</td></tr></tbody></table>

注:  解析说明\
1、retCode 为000000，代表账户查询成功

2、retCode 为其它情况，代表账户查询失败

**响应报文示例**

{

&#x20;      "cusUid": "42400",

&#x20;      "data":"{\\"merchUid\\":42400,\\"currency\\":\\"CNY\\",\\"availableAmt\\":-111959.43,\\"frozenAmt\\":160520.57,\\"riskFrozenAmt\\":0.0,\\"updateTime\\":\\"2023-11-01 01:13:12\\"}",

&#x20;      "reqSn": "424001698772391558",

&#x20;      "retCode": "000000",

&#x20;      "retMsg": "请求成功",

"signMsg":"Di1rcfkWayK1vnMNZ+t3PBEMJbcpf5KhleYYVrYzws3ytkLJvUoZsIdXWZAkl6BWX5WrPHPOpXK9ouzsamWZsVoKYXfYAeFahSXQ6EHhg2wwBmlq0DmqRC6knfhiDv/qJlOQNzzHfasqVbe1v9v0IqBviDpi2bxGlPsjdgTJ0l5PmWXpGDRLtdimlbN8BXgPKnLbU8RL0e4QUlE/MNeY2A46xuABWOvGOG+zIx+IwQI1Tpae45k9r9eGWTux5QCWVRTtdLCiGlnblJwmxynL3OYqFEVVtfGLcKSdCfxjQTWvDwKJz+lZnJVNLP9hKl5Pwqp2PCb9kb3JqJT1l14XYg==",

&#x20;      "transCode": "acct.query",

&#x20;      "version": "01"

}
