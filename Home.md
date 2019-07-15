Welcome to the XQuickEnergy wiki!  
### 如何下载
![图片：如何下载Github的release文件](https://github.com/pansong291/Pictures/raw/master/github/pansong291/XQuickEnergy/HowToDownloadGithubAssets.jpg)
### 激活与失效
有Xposed环境，安装好模块后，重启手机，进入支付宝，打开蚂蚁森林界面。  
如果弹出对话框告诉你正在偷取能量，那么软件即可正常使用；  
如果没有任何反应，那么要么是没激活，要么是失效了。  
激活问题自行解决；  
失效问题先看模块支不支持你所安装的支付宝版本，[v1.0.1](https://github.com/pansong291/XQuickEnergy/releases/tag/v1.0.1)及以前是一个版本区，[v1.0.2](https://github.com/pansong291/XQuickEnergy/releases/tag/v1.0.2)至[v1.0.4](https://github.com/pansong291/XQuickEnergy/releases/tag/v1.0.4)是一个版本区，[v1.0.5](https://github.com/pansong291/XQuickEnergy/releases/tag/v1.0.5)至目前[最新版](https://github.com/pansong291/XQuickEnergy/releases)是一个版本区，能不能正常使用请自测。关于以后的支付宝版本升级，如果发现模块失效，请到[issues](https://github.com/pansong291/XQuickEnergy/issues)进行反馈，能不能适配就看运气了。
### 目录与文件
sd卡目录：默认是/storage/emulated/0，或者是/mnt/sdcard，或者是/sdcard  
配置文件目录：sd卡目录/Android/data/pansong291.xposed.quickenergy  
配置文件：配置文件目录/config.json  
id列表文件：配置文件目录/friendId.list  
log文件：配置文件目录/energy.log

### 配置文件
配置文件是一个json格式文本，不知道json请自学。  
最简单的配置如下所示：  
```java
{
    "helpFriend":true,
    "showMode":"dialog",
    "recordLog":false,
    "dontCollectList":[],
    "dontHelpList":[]
}
```
`"helpFriend"`是帮好友收取能量的开关，`true`为开启，`false`为关闭。  
`"showMode"`是展示模式，目前可填值只有`"dialog"`和`"toast"`。`"dialog"`为展示对话框，`"toast"`为展示Toast提示。  
`"recordLog"`是记录日志文件的开关，`true`为开启，`false`为关闭。  
`"dontCollectList"`是不偷取能量的好友名单，里面填用户id，不知道什么是用户id请继续往下看，其填写形式是个数据列表，给个参考范例：  
```java
"dontCollectList":[
    12345678910,
    10987654321,
    11223344556,
    13457892461
]
```
`"dontHelpList"`是不帮助收取的好友名单，填法同上。  
配置文件总览：  
```java
{
    "helpFriend":true,
    "showMode":"dialog",
    "recordLog":true,
    "dontCollectList":[
        12345678910,
        10987654321,
        11223344556,
        13457892461
    ],
    "dontHelpList":[
        12345678910,
        10987654321,
        11223344556
    ]
}
```

### id列表文件
id列表文件是收集到的用户id，只有偷取或帮收能量的好友才能获取到用户名，所以只有偷取或帮收能量时，id列表文件才会进行收集用户id。以文本方式打开这个文件就能看到用户id，请不要随意修改这个文件。  
id列表文件示例：  
```java
12345678910:*明(135****9342)
10987654321:*红(726***@qq.com)
11223344556:*小智(171****9840)
13457892461:*段离(h5z***@sina.com)
```

### 关于启动蚂蚁森林界面
android中有一种页面内跳转协议叫做`URL Scheme`，方便app页面内的跳转。  
其中跳转到支付宝蚂蚁森林界面的scheme为`alipays://platformapi/startapp?appId=60000002`。  
在这个scheme里，支付宝使用appId这个参数来指定要打开的界面，这里的`60000002`就代表着`蚂蚁森林`的界面。更多的appId范例请参考[AppIdMap.txt](https://github.com/pansong291/XQuickEnergy/blob/master/AppIdMap.txt)文件，其中`?`和`null`表示未知；`args error`表示参数错误，需要其它更详细的参数；`new`表示新添加的还未测试的appId。

网页调用示例：  
[https://ds.alipay.com/?scheme=alipays://platformapi/startapp?appId=60000002](https://ds.alipay.com/?scheme=alipays://platformapi/startapp?appId=60000002)  

安卓java代码调用示例：  
```java
Intent intent = new Intent();
intent.setAction(Intent.ACTION_VIEW);
intent.setData(Uri.parse("alipays://platformapi/startapp?appId=60000002"));
startActivity(intent);
```
Shell 命令调用示例：  
```
am start -a android.intent.action.VIEW -d alipays://platformapi/startapp?appId=60000002
```