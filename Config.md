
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

#Local Player Data directory | 本地玩家数据储存路径
data-dir-path=default

#玩家默认拥有的头衔设置
default-honors-settings {
    #是否启用默认拥有头衔功能 |enable default honors
    enable=true
    #玩家默认拥有头衔id列表 | honors id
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

#权限管理拥有的头衔 如果开启 插件自身自带指令将不能给予和移除玩家头衔了   只能给玩家权限来给予头衔
#if set true, you can't give player by NewHonorCommand .You can only give player honors by permission
permission-manage=false
```

## v2.5.x config
```
咕咕咕
```