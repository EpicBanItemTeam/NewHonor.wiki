Welcome to the NewHonor-SpongePlugin wiki!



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
/honor list 
显示自己拥有和正在使用的头衔

/honor use 头衔id
使用一个拥有的头衔

/honor settings 选项 true/false
修改是否显示头衔以及是否获得头衔的药水效果
注:不显示头衔即使使用了头衔还是无法获得药水效果

