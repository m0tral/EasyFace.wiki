**Available features in EasyFace for Gen2 watches and newer**
![worked](https://github.com/m0tral/EasyFace/assets/57414291/5ab8415b-abd4-4d0a-982b-1648633d1329)
Containers are not supported
We create a Weather icon using ImageList and DataSource - Weather type (icon)
We make Day of week icon using ImageList and DataSource - Week
The watch does not support displaying the distance in km on the watch face, so we use the following workaround:

![image](https://github.com/m0tral/EasyFace/assets/57414291/306e2afd-5db3-48bb-a62f-780f508f8895)
We make an ImageList with DataSource - Current Step Count with these pictures (shows the distance every 500 steps, with some error)
Example code: [distance_km.txt](https://github.com/m0tral/EasyFace/files/11506552/distance_km.txt)
DataSRC for MB8PRO for widgets: [dataSrc_list.txt](https://github.com/m0tral/EasyFace/files/12708306/dataSrc_list.txt)