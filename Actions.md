# EasyFace Actions (Tap zones)

Actual (16.05.2023)  
for Redmi Watch 3, Mi Band 8


![image](https://github.com/m0tral/EasyFace/assets/46503130/4a4c3742-c80b-4479-9c96-b6b5cf62d53d)

## How it to use

1. Insert an image as tap zone area.  
It can be a transparent image.  

2. Set name as following `{0}[actionId]{1}`,  
where {1} is prefix `btn_` - required  
where {2} is postfix `_RGB` or `_RGBA` -> RGB => rgb565, RGBA => 32bit RGB with alpha channel (transparent)  
example as on picture: `btn_[weather]_RGBA`

3. actionId can be 2 types:  
3.1 JerryScript app name (runs the app)  
3.2 goto page action, can be set from the following list:  

`steps`
`calories`
`standing`
`moving`
`hrm`
`spo2`
`stress`
`weather`
`alarm`
`music`

[Back to main](HomeEN)

