你好，以下是3D打印平台的接口说明，先使用post将stl文件上传上来，再弹出浏览器打开对应的页面即可，你看看能否适合在ParaCraft加入直接打印的功能。
 
 
李国强 
2016.11.29
深圳市爱致科技有限公司 
电话：0755-86959186 
传真：0755-26981996 
手机：13316819462 
地址：深圳市南山区科技园琼宇路特发信息科技大厦1401室
 
发件人： chenxj@idreamtech.com.cn
发送时间： 2016-12-09 18:05
收件人： 李国强
抄送： 林楷深; 郭周
主题： 共享制造平台 上传3D文件接口说明
 
共享制造平台上传3D文件接口说明：
 
- 1.共享制造平台域名：www.geekrit.com
- 2.上传3D文件说明：
 


```
所有请求相同点
请求类型 type: "POST"
请求数据格式 enctype="multipart/form-data"
具体的接口介绍
添加服务请求请求路径 url: "api/file/upload3DFile"
请求参数 file
请求参数介绍
参数名称
参数描述
参数类型
允许为空
file
表单name属性
file
非空
响应响应成功: { "status":200, data": { "file_id": uuid, "new_file_name": "201611141111406", "orign_file_name": "yuanzhui_1", "width": 10, "length": 10, "url": "www/uploads/temp/2016110289312359.stl" "volume": 1000, "height": 10, "surface": 600 }
请求失败: {"status":203,"message":"系统异常,请稍后再试"} {"status":204,"message":"关键参数不能为空"} {"status":204,"message":"Sorry, only obj,stl files are allowed"} {"status":204,"message":"Sorry, your file is too large"}
 
```

3.上传完3D文件成功后，在浏览器输入：`www.geekrit.com/client/upload3D?fileId=file_id`进入下单页面。
 
 
chenxj@idreamtech.com.cn
