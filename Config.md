
#enable updateCheck\
check-update=false 

#compatibleUChat and the PlaceHolder is {newhonor}\
compatibleUChat=false

#change the dir that data save in\
data-dir-path=default

#display honor in player head\
displayHonor=false

#enable default listener to add honor while displaying honor\
force-enable-default-listener=false

#choose the language \
lang="en_US"

#add placeholder to PAPI and placeholderID:newhonor      (%newhonor%)\
usePAPI=false



## v2.0.0 config

```
#sql settings  | sql设置
SQL-settings {
    address=address
    database=database
    enable=false
    password=password
    port=3306
    update-encoding=latin1
    user=user
}
#check plugins has new version | 检查插件是否有新的正式版本
check-update=false

#UChat compatible | 兼容UChat 提供占位符
compatibleUChat=false

#Local Player Data directory | 本地玩家数据储存路径
data-dir-path=default

#玩家默认拥有的头衔设置
default-honors-settings {
    #是否启用默认拥有头衔功能 |enable default honors
    enable=true
    #默认头衔id | honors id
    honors=[
        default,
        otherHonorID
    ]
}

#利用scoreboard在头顶和tab显示头衔 | use scoreboard display honor on the head & tab
displayHonor=true

#启用默认加头衔的代码 即使开启了displayHonor功能 | force enable default listener to show honor when enabled displayHonor
force-enable-default-listener=true

#语言 | llanguage
lang="zh_CN"

#适用nucleus变量
nucleus-placeholder=false

#使用PAPI变量 | use PlaceHolder API
usePAPI=true
```