Welcome to the NewHonor-SpongePlugin wiki!

## 插件使用注意事项&说明
* &为颜色代码符号
* default头衔为玩家默认一直拥有并且默认使用的头衔(无法take)
* 需要使用并且显示头衔才会拥有头衔的药水效果
* honor.conf的头衔下的getMessage节点可以设置获得头衔时全服广播信息
* {newhonor} 表示头衔实际使用效果   在getMessage节点下{playername}代表玩家名字

* 基本权限节点
* newhonor.use
* newhonor.settings

* 管理员用权限节点
* newhonor.admin

## 服主基础食用方法:
### 1.创建头衔
/honor admin add 头衔id 头衔效果
来创建一个头衔

### 2.修改头衔(不存在则创建)
/honor admin set 头衔id 头衔效果

### 3.给一个药水效果组设置一个药水效果
注:一个药水效果组可以有多个药水效果
/honor effects set 药水组id 药水效果id 药水效果等级
不存在则创建该药水效果组  
/honor effects list 列出所有可以使用的药水效果

### 4.给一个头衔设置一个药水效果组
/honor admin effects 头衔id 药水效果组id


## 玩家食用方法:
输入/honor 食用
允许加点配料

