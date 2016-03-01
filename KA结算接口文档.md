## KA结算接口
### 1. 应收金额列表
- 请求方法：GET
- 资源地址：/frontend_api/v1/jiesuan
- 请求参数：无
- 正确返回示例
```javascript
{
  "ret": true,
  "data": [
    {
      "corp_id": "企业ID",
      "corp_name": "公司名称",
      "yue": 123456,
      "yingshou": 10000,
      "history": "2016-03-01 14:29:29"
    },
    {
      "corp_id": "企业ID",
      "corp_name": "公司名称",
      "yue": 123456,
      "yingshou": 10000,
      "history": "2016-03-01 14:29:29"
    }
  ]
}
```
- 错误返回示例
```javascript
{
  "ret": false,
  "error": "出错了,错误信息"
}
```