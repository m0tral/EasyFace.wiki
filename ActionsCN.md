# EasyFace 跳转按钮控件（点击跳转）

更新于 (2023.05.31)  
适用于 `红米手表2` `红米手表2青春版` `红米手环Pro` `红米手表3` `小米手环7Pro` 系列


![image](https://github.com/m0tral/EasyFace/assets/46503130/4a4c3742-c80b-4479-9c96-b6b5cf62d53d)

## 如何使用

1. 加入`图片`控件进入表盘，使其作为点击区域
图片可以是透明图片（也可以不是~）  

2. 将控件名称设定成： `{0}[actionId]{1}`,  
其中 {1} 是前缀 `btn_` 此前缀必不可少

 {2} 是后缀 `_RGB` 或 `_RGBA` -> RGB => rgb565, RGBA => 带有alpha通道的32 bit RGB（可使用透明图片） 

例如上图所示: `btn_[weather]_RGBA`

3. 按钮控件ID可以为两种类型:  
3.1 JS小程序名称 (跳转到小程序)  
3.2 跳转至应用页面, 可以选择如下列表中的ID跳转插入:  

步数：`steps`

卡路里：`calories`

站立：`standing`

活动：`moving`

心率：`hrm`

血氧：`spo2`

压力：`stress`

天气：`weather`

闹钟：`alarm`

音乐：`music`


[返回首页](HomeCN)

