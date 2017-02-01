# 服务器端交互协议 #

## 1.文档内容概述 ##
	此文档为冰豆服务器端API接口交互协议文档。包括的主要API如下：
### 1.1用户服务 ###
请求方为客户端，即提供的服务是针对移动端，包括IOS和ANROID
请求方为服务端，即提供的服务是针对服务端
### 1.2支付服务 ###
请求方为客户端，即提供的服务是针对移动端，包括IOS和ANROID
请求方为服务端，即提供的服务是针对服务端
### 1.3 使用接口前的准备 ###
提供资料：业务名称、服务器IP（如果您是服务器端调用）
申请后我们提供的资料：REQUEST_SOURCE_INDEX、加密KEY和签名KEY、SDK平台的APP ID

## 2.API服务接口概述 ##
<table>
<tr>
<td>序号</td>
<td>服务名称</td>
<td>服务URL</td>
<td>备注</td>
</tr>
<tr>
<td>1</td>
<td>用户服务（提供给服务端）</td>
<td>http://IP/user_server/server</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td>用户服务（提供给客户端）</td>
<td>http://IP/user_server/client</td>
<td></td>
</tr>
</table>

## 3.协议概述 ##
<table>
<tr>
<td>项目</td>
<td>内容</td>
</tr>
<tr>
<td>返回格式</td>
<td>JSON</td>
</tr>
<tr>
<td>数据编码</td>
<td>UTF-8</td>
</tr>
<tr>
<td>请求方式</td>
<td>POST
包括5部分：
method=方法名，param=加密后的json对象，version=协议版本（目前为1.0），sign=数据签名，request_source_index=请求来源（需要和SDK服务器端同事申请）
</td>
</tr>
<tr>
<td>请求和响应字段名称要求</td>
<td>英文全为小写，单词用户下划线分割，如app_id</td>
</tr>
<tr><td>备注</td><td></td></tr>
<tr><td>响应数据格式</td>
<td>{
    "return_code": "",
    "error_message": "",
    "result": ""
}
result_code为返回的状态码，error为错误信息
值	描述
1000	正确回复码，解析result结果便可
1001	错误回复码，参数或业务错误
1002	错误回复码，服务器内部错误
1003	错误回复码，令牌验证失败  
注：请求结果请做解密，即先base64解码，再AES解密
</td></tr>
<tr><td>请求地址</td><td>测试域名：   http://intra.bingdou.tv:8090</td></tr>
</table>


## 4.加密和签名 
### 4.1加密
SDK服务器的加密方式为可选，可以根据不同的客户端和服务器端进行各自的加密方式定制，如果没有这方面需求，SDK提供了默认的加密方式。默认算法：AES128加密，填充类型为ECB/PKCS5Padding，加密后的数据做BASE64编码。
注：在接收到支付SDK接口返回的报文后，也需要按照加密的逆向方式进行解密
### 4.2签名
	SDK服务器的签名算法为MD5，需要用上面未加密的JSON请求参数 + 定义好的签名KEY做MD5的hash；MD5的最终结果采用32位的小写为统一标准；
注：加密的KEY和签名的KEY需要和SDK服务端同事申请
## 5.请求协议及相应协议
### 5.1请求param部分中公共部分描述
<table>
<tr>
<td>请求来源</td>
<td>param公共部分</td>
<td>备注</td>
</tr>
<tr>
<td>客户端</td>
<td>{
   "device_info": { //设备信息
        "mac": "",  //mac地址，类型：字符串
        "imei": "",  //设备号，类型：字符串
        "imsi": "",  //SIM卡号，类型：字符串
        "net_type": "", //联网类型，类型：字符串
        "os": 1,   //操作系统，ANDROID：1，IOS：2，类型：int
        "os_version": "", //操作系统版本号，类型：字符串
        "brand": "",   //手机品牌，类型：字符串
        "model": "",  //手机机型，类型：字符串
        "base_band":"",//基带信息，类型：字符串
         "kernel":"", //内核信息，类型：字符串
         "lac":"",//位置区域码，类型：字符串
          "cell_id":"",//基站编号，类型：字符串
        "ios_info": {  //ios信息
            "udid": "", //类型：字符串
            "open_udid": "", //类型：字符串
            "idfa": "", //类型：字符串
            "idfv": "", //类型：字符串
"ios_model": 0, // ipad：0，iphone：1，类型：int
"breakout": 1 //是否是越狱设备，0：不是，1：是
        },
        "android_info": {
            "android_id": "", //类型：字符串
            "android_serial_number": "" //序列号，类型：字符串
        }
    },
    "other_info": {
        "app_id": "", //SDK平台分配的唯一ID，类型：字符串
        "package_name": "",  //包名，类型：字符串
        "sdk_version": "",  //SDK版本号，类型：字符串
        "channel": "",   //渠道号，类型：字符串
        "app_version": "",  //集成SDK的应用版本号，类型：字符串
        "client_time": 1457146799 //客户端时间戳，类型：int，1970-1-1到现在的秒数
}
…… //其余协议内容 
}
</td>
<td></td>
</tr>
<tr>
<td>服务端</td>
<td>
{
"app_id":"", //SDK平台分配的唯一ID，类型：字符串（服务器端调用必须传，客户端不需要此字段，客户端已经包含在了公共部分）
"channel": "",   //渠道号，如果没有不需要传，类型：字符串
…… //其余协议内容
}
</td>
<td></td>
</tr>
</table>

## 5.2具体协议
### 5.2.1 用户中心
5.2.1.1用户登录 <br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>login</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "account":"",//用户账号，可以是登录名、手机、邮箱，类型：字符串
  "password":"", //密码，类型：字符串
  "token":"" //令牌，类型：字符串，如果需要自动登录功能，需要传（自动登录功能只支持客户端调用）
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {
        "user_id": 123,//用户主键ID（某些场景会用到，建议优先用cpid_or_id，如果需要用此字段，请和SDK同学确认），类型：int
        "cpid_or_id": "123或cpd1234", //用户唯一对外ID，类型：字符串
        "login_name": "", // 登录名，类型：字符串
        "mobile": "", //手机号，类型：字符串
        "email": "", //邮箱，类型：字符串
        "money": 100, //金额，单位元，类型：float
        "virtual_money":10,//游戏币余额，单位元，类型：float
        "safe_level": 0,//用户安全等级，0：低，1：中，2：高，类型：int
        "level_id": 0,	//账户类型等级，0：游客身份，1：账号登录，2：绑定了邮箱，3：绑定了手机号，4：绑定了手机号和邮箱，5：第三方授权账号，类型：int
        "vip_level": 0, //vip等级，0为不是vip，类型：int
        "vip_up_need_money": 0, //升级VIP需要的金额，单位元，类型：float
        "next_vip_level_money": 0, //下一个VIP等级需要到达的金额，单位元，类型：float
        "user_recharge_money":0, //用户总充值金额，单位元，类型：float
        "nick_name":"", //昵称，类型：字符串
        "token":"", //令牌，类型：字符串
        "v_token":"", //CP验证的令牌，只有CP需要，类型：字符串
"is_support_virtual_money ": 0, //是否支持游戏币（客户端请求需要），0：不支持，1：支持，类型：int
"unread_message_num": 1 //未读消息数量（客户端请求需要），类型：int     
    }
}

5.2.1.2  用户注册<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>register</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "login_name":"",//用户账号，可以是用户名、邮箱或手机号，用户名限制：4-20数字或字母，不能为纯数字，类型：字符串
  "password":"" //密码，密码限制：6-20数字或字母，类型：字符串
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {
        "user_id": 123,//用户主键ID（某些场景会用到，建议优先用cpid_or_id，如果需要用此字段，请和SDK同学确认），类型：int
        "cpid_or_id": "123或cpd1234", //用户唯一对外ID，类型：字符串
        "login_name": "", // 登录名，类型：字符串
        "mobile": "", //手机号，类型：字符串
        "email": "", //邮箱，类型：字符串
        "money": 100, //金额，单位元，类型：float
        "virtual_money":10,//游戏币余额，单位元，类型：float
        "safe_level": 0,//用户安全等级，0：低，1：中，2：高，类型：int
        "level_id": 0,	//账户类型等级，0：游客身份，1：账号登录，2：绑定了邮箱，3：绑定了手机号，4：绑定了手机号和邮箱，5：第三方授权账号，类型：int
        "vip_level": 0, //vip等级，0为不是vip，类型：int
        "vip_up_need_money": 0, //升级VIP需要的金额，单位元，类型：float
        "next_vip_level_money": 0, //下一个VIP等级需要到达的金额，单位元，类型：float
        "user_recharge_money":0, //用户总充值金额，单位元，类型：float
        "nick_name":"", //昵称，类型：字符串
        "token":"", //令牌，类型：字符串
        "v_token":"", //CP验证的令牌，只有CP需要，类型：字符串
"is_support_virtual_money ": 0, //是否支持游戏币（客户端请求需要），0：不支持，1：支持，类型：int
"unread_message_num": 1 //未读消息数量（客户端请求需要），类型：int     
    }
}

5.2.1.3 获取用户信息<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>get_user_info</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "account":"" //用户账号，可以是用户名、邮箱或手机号或CP ID，类型：字符串
  "token":"" //令牌，类型：字符串
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {
        "user_id": 123,//用户主键ID（某些场景会用到，建议优先用cpid_or_id，如果需要用此字段，请和SDK同学确认），类型：int
        "cpid_or_id": "123或cpd1234", //用户唯一对外ID，类型：字符串
        "login_name": "", // 登录名，类型：字符串    
        "mobile": "", //手机号，类型：字符串
        "email": "", //邮箱，类型：字符串
        "money": 100, //金额，单位元，类型：float
        "virtual_money":10,//游戏币余额，单位元，类型：float
        "safe_level": 0,//用户安全等级，0：低，1：中，2：高，类型：int
        "level_id": 0,	//账户类型等级，0：游客身份，1：账号登录，2：绑定了邮箱，3：绑定了手机号，4：绑定了手机号和邮箱，5：第三方授权账号，类型：int
        "vip_level": 0, //vip等级，0为不是vip，类型：int
        "vip_up_need_money": 0, //升级VIP需要的金额，单位元，类型：float
        "next_vip_level_money": 0, //下一个VIP等级需要到达的金额，单位元，类型：float
        "user_recharge_money":0, //用户总充值金额，单位元，类型：float
        "nick_name":"", //昵称，类型：字符串
        "token":"", //令牌，类型：字符串
        "v_token":"", //CP验证的令牌，只有CP需要，类型：字符串
	"unread_message_num": 1, //未读消息数量（客户端请求需要），类型：int
	"is_need_update": 0, //账号是否需要升级，0：不需要，1：需要，类型：int
    }
}

5.2.1.4 注销 <br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>logout</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "account ":"", //用户账号，可以是用户登录名或者CPID，类型：字符串
  "token":"" //令牌，类型：字符串
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {}
}

5.2.1.5 修改密码<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>modify_password</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "account":"", //用户账号，可以是用户登录名或者CPID，类型：字符串
  "old_password":"", //老密码，密码限制：6-20数字或字母，类型：字符串
  "new_password":"", //新密码，密码限制：6-20数字或字母，类型：字符串
 "token":"" //令牌，类型：字符串
 "validation_code":"" //验证码，类型：字符串，如果用户绑定了手机绑定手机号，此验证码是手机验证码，如果用未绑定手机号，但绑定了邮箱，则是邮箱的验证码，此2种情况需要传
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {}
}

5.2.1.6 发送验证码<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>send_code</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "phone_or_email":"", //邮箱或者手机号，类型：字符串
  "type":1, //下发类型，1：绑定，2：忘记密码，3：手机号注册，5：修改密码，6：手机号登录，类型：int
  "account":"", //用户账号，可以是用户登录名或者CPID，绑定类型、修改密码类型时传，类型：字符串
 "token":"" //令牌，绑定类型、修改密码类型时必须传，其他类型不传，类型：字符串
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {}
}

5.2.1.8 忘记密码<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>lost_password</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "phone_or_email":"", //邮箱或者手机号，类型：字符串
  "validation_code":"", //验证码，类型：字符串
  "password":"", //密码，密码限制：6-20数字或字母，类型：字符串
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {}
}

5.2.1.9 手机号注册<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>phone_register</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "mobile ":"",//手机号，类型：字符串
  "password":"", //密码，密码限制：6-20数字或字母，类型：字符串
 "code":""//验证码
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
同用户注册返回

5.2.1.10 手机号登录<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>phone_login</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "mobile ":"",//手机号，类型：字符串
  "code":""//验证码
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
同用户登录返回

5.2.1.11 主播认证<br/>
所属服务：用户服务
支持情况：服务器端 / 客户端
请求：
<table>
<tr>
<td>名称</td>
<td>说明</td>
<td>备注</td>
</tr>
<tr>
<td>method</td>
<td>请求方法名</td>
<td>certificate_user</td>
</tr>
<tr>
<td>param</td>
<td>请求参数</td>
<td>
{
   …… //公共部分
  "account":"",//用户账号，可以是登录名、手机、邮箱，类型：字符串
  "token":"" //令牌，类型：字符串，如果需要自动登录功能，需要传（自动登录功能只支持客户端调用）
}
</td>
</tr>
<tr>
<td>version</td>
<td>客户端版本</td>
<td>如：1.0，服务器端不需要传</td>
</tr>
<tr>
<td>request_source_index</td>
<td>来源</td>
<td>需要和SDK服务器端同事申请</td>
</tr>
<tr>
<td>sign</td>
<td>数据签名</td>
<td></td>
</tr>
</table>
响应:
{
    "return_code": "1000", //状态码
    "error_message": "", //错误信息
    "result": {}
}