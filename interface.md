[TOC]

---
# SmartHome 接口文档
---



##interface 
### 1.1 log 用户登陆

   描述:
   
	用户登陆
   入参:
   
   	userName 	用户名
   	tel			手机号码
   	passWord	密码
   出参:
   
### 1.2 register 用户注册

   描述:
   
	用户注册
   入参:
   
   	userName 	用户名
   	tel			手机号码
   	passWord	密码
   出参:
### 1.3 getLogList 获取错误码列表
   描述:
   
	获取错误码列表
   入参:
   
   出参:
   
### 1.4 deleteLog 删除错误码
   描述:
   
	删除错误码
   入参:
   
   出参:

   
##samrtHome

### 2.1 addInterFace 添加接口

描述:

入参:

出参:

### 2.2 修改接口信息 replaceInteface

描述:

入参:

出参:
### 2.3获取接口列表 getInterFaceList

描述:

入参:

出参:
### 2.4 获取接口信息 getInterFaceInfo
描述:

入参:

出参:
### 2.5 获取接口入参数列表 getInputValueList
描述:

入参:

出参:
### 2.6 获取接口出参数列表 getInputValueList
描述:

入参:

出参:
### 2.7 添加接口参数列表 addParametervalue
描述:

入参:

出参:

### 2.8 根据参数id删除参数 deleteParameter
描述:

入参:

出参:
### 2.9 获取会员列表 getMemberList
描述:

入参:

出参:
###2.10 获取会员信息 getMemberInfo
描述:

入参:

出参:
###2.11 修改会员信息 replaceMemberInfo
描述:

入参:

出参:
	

##FCAnalyse

### 3.1 获取3D数据 getFC3DData
描述:

入参:

出参:
### 3.2 获取最后一期福彩3D数据 getLastFCData
描述:

入参:

出参:
### 3.3 根据出球号或时间获取福彩3D数据 getFCDatabyOutData
描述:

入参:

出参:
### 3.4 获取频率表归纳数据 recommendData
描述:

入参:

出参:
### 3.5获取推荐的号码 getRecommendCode
描述:

入参:

出参:
### 3.6获取遗漏数据 getOmitData
描述:

入参:

出参:
### 3.7 获取对应出球时间的频率 getFrequencyData
描述:

入参:

出参:
### 3.8 根据频率值获取对应比重数据 getFC3DDataBalance
描述:

入参:

出参:
### 3.9 设置频率比重 replaceFC3DDataBalance
描述:

入参:

出参:

##socketInterface

### 4.1 更新3D数据 upLoadData
描述:

入参:

出参: