#### 登录
入参  

```
{
	account: // 帐号 手机号码
	password // 密码
	verify // 验证码
}

```

出参  

```
{
	code: 0 // 0为登录成功 其它值为错误 	
	message: "PASSWORD_ERROR" // 登录错误时一般需要说明错误原因 PASSWORD_ERROR: 帐号或密码错误 VERIFY_ERROR:验证码
}

```

#### 注册

入参  
 
```
{
	inviteCode: 'xxx' // 邀请码
	account: // 帐号 手机号码
	password // 密码
	verify // 验证码
}  
```

出参  

```
{
	code: "SUCCESS", // SUCCESS为登录成功 其它值为错误 
	message: "PASSWORD_ERROR" // 登录错误时一般需要说明错误原因 PASSWORD_ERROR: 帐号或密码错误 VERIFY_ERROR:验证码
}

```

#### 个人信息  

入参  
  
  
``` 
{
	avatar: "", // 头像
	nick: "", // 昵称
	sex: "male" // 性别 male男性 female女性
	birthday: "" // 生日
	
}
```

出参  

```
{
	code: "SUCCESS", // SUCCESS为成功 其它值为错误 
	message: "SEX_NOT_SET" // 错误时一般需要说明错误原因
}

```

#### 获取偶像表列

包括查询、默认推荐接口

出参  

```
[
	{
		id: "", //明星id 用于开启历程使用
		avatar: "http://xxx", // 头像
		name: "周杰伦", // 明星名字
		fansNum: 100 // 多少人开启该明星
	}
]

```

#### 开启历程

入参  
  
  
``` 
{
	id: "", // 明星id
	date: "" // 陪伴时间
	
}
```  

出参  

```
{
	code: "SUCCESS", // SUCCESS为成功 其它值为错误 
	message: "" // 错误时一般需要说明错误原因
}

```

#### 获取历程信息  

入参  
  
  
``` 
{
	// 待定
	
}
``` 
 
出参  

```

{
	coverImg: "", // 封面图片
	star: {
		id: "", // 明星id
		avatar: "", // 明星头像
		name: "" // 明星名称
	},		
	followTime: "", // 关注时间
	totalRecordNum: "", // 总记录条数
	outlay: "", // 支付费用
	mileage: "", // 里程数
	section: [
		{
			id: 0, // 事件分类ID
			type: "", // 事件类型
			name: "", // 事件名
			coverImg: "", // 事件封面
			recordNum: 100 // 事件记录数
		}
	]
	
}

```

#### 事件记录列表  

时间倒序返回该类型下对应的事件列表

入参  
  
``` 
{
	id: 0, // 事件分类ID
	
}
``` 

出参  

```
{
	now: 123456789, // 服务端准备的当前时间 用于客户端的对比 毫秒
	list: [
		{
			id: 0, // 事件ID
			distanceDay: "", // 陪伴多久产生的
			content: "", // 内容
			images: [], // 图片列表
			date: 123456789, // 毫秒 事件发生时间
			outlay: "", // 支付费用
			mileage: "", // 里程数
			from: "", // 从哪里出发
			to: "", // 到哪里去的
			evidence: [] // 凭证列表 一般为图片
		}
	]
}

```

#### 单个事件记录


入参  
  
``` 
{
	id: 0, // 事件ID
	
}
``` 

出参  

```
{
	now: 123456789, // 服务端准备的当前时间 用于客户端的对比 毫秒
	detail: {
			id: 0, // 事件ID
			distanceDay: "", // 陪伴多久产生的
			content: "", // 内容
			images: [], // 图片列表
			date: 123456789, // 毫秒 事件发生时间
			outlay: "", // 支付费用
			mileage: "", // 里程数
			from: "", // 从哪里出发
			to: "", // 到哪里去的
			evidence: [] // 凭证列表 一般为图片
		}
}

```


#### 设置支出
入参  

``` 
{
	id: 0, // 事件ID,
	list: [
		{
			name: "门票", // 支出事件名称 
			coast: 123 // 支出花费
		}
	]
		
}
``` 


#### 计算里程
入参  

``` 
{
	id: 0, // 事件ID,
	position: {
		latitude: 114.114, // 估计纬度
		longitude：// 估计经度
		altitude：// 估计高度
		accuracy：// 所提供的以米为单位的经度和纬度估计的精确度
		altitudeAccuracy：// 所提供的以米为单位的高度估计的精确度
		heading： // 宿主设备当前移动的角度方向，相对于正北方向顺时针计算
		speed：// 以米每秒为单位的设备的当前对地速度
	}
	
}
``` 



#### 上传凭证

入参  
  
``` 
{
	id: 0, // 事件ID,
	images: []
	
}
``` 



#### 发布事件


入参  
  
``` 
{
	id: 0, // 事件分类ID,
	content: "", // 内容
	images: [], // 图片列表 最多9张？
	time: 123456789, // 时间 毫秒
	position: {
		latitude: 114.114, // 估计纬度
		longitude：// 估计经度
		altitude：// 估计高度
		accuracy：// 所提供的以米为单位的经度和纬度估计的精确度
		altitudeAccuracy：// 所提供的以米为单位的高度估计的精确度
		heading： // 宿主设备当前移动的角度方向，相对于正北方向顺时针计算
		speed：// 以米每秒为单位的设备的当前对地速度
	}
	
}
``` 
