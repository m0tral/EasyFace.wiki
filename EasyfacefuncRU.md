**Доступные функции в EasyFace для часов Gen2 и новее**  
![worked](https://github.com/m0tral/EasyFace/assets/57414291/5ab8415b-abd4-4d0a-982b-1648633d1329)  
Контейнеры не поддерживаются  
Weather icon делаем с помощью ImageList и DataSource - Weather type (icon)  
Day of week icon делаем с помощью ImageList и DataSource - Week  
Часы не поддерживают вывод расстояния в км на циферблат, поэтому используем следующий обходной путь:  
![image](https://github.com/m0tral/EasyFace/assets/57414291/306e2afd-5db3-48bb-a62f-780f508f8895)  
Делаем ImageList с DataSource - Current Step Count с данными картинками(показывает расстояние каждые 500 шагов, с некоторой погрешностью)  
Пример кода: [distance_km.txt](https://github.com/m0tral/EasyFace/files/11506552/distance_km.txt)  
DataSRC для MB8PRO для виджетов: [dataSrc_list.txt](https://github.com/m0tral/EasyFace/files/12708306/dataSrc_list.txt)


