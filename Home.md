Welcome to the Slovak hydrometeorological institute INSPIRE & OpenData project wiki!

**Team:**
Peter Hanečák, Kathi Schleidt, Tomáš Kliment

**Description:**
Project re-using meteorological data from Slovak hydrometeorological institute with aim to provide data as Open Data via CSV files as well as (INSPIRE aligned) services. The OGC SensorThings API, which has been proposed as an alternative download service within INSPIRE for the provision of measurement data, was utilized for data provision. In addition this project built a simple web map application based on this service, allowing the users to display stations on the map with information about the measurements and their values. Finally, the project is utilising the data to display them in graph representation.

**Used data resources:**
* Meteorological data available from Slovak hydrometeorological institute
* Open street map

**Used technologies:**
* [SensorThings API](https://github.com/FraunhoferIOSB/SensorThingsServer)
* [Data scraper/harvester](https://morph.io/soit-sk/scraper-shmu-observations)
* Open Layers

**Additional info:**
* [Presentation](https://docs.google.com/presentation/d/19pMuDhH_grsPXN91-ifQOG5laebJgrK2vKkRTSauLKI/edit?usp=sharing)
* [Data scraper/harvester service](https://morph.io/soit-sk/scraper-shmu-observations)
* [INSPIRE download service](http://5.189.139.50:8080/SensorThingsServer-1.0_SKMETEO/v1.0)
* [Web map app](http://klimeto.com/projects/2017/danubehack/app/map.html)
* [Frauenhofer IOSB SensorThings API](https://github.com/FraunhoferIOSB/SensorThingsServer )

Parameters description:
* obs_stn ... kod stanice {code of station}
* cccc    ... 4-znakovy kod stanice (ICAO) {4letter ICAO code of station}
* name    ... nazov stanice {name of station}
* lat     ... poloha stanice {lat of station}
* lon     ... poloha stanice {lon of station}
* elev    ... nadmorska vyska terenu stanice {elevation of station}
* date    ... cas pozorovania v UTC {time of measurement}
* ta_2m   ... teplota vzduchu v 2m v [°C] {air temperature in 2m height in [°C]}
* pa      ... stanicny tlak v [hPa] {pressure}
* rh      ... relativna vlhkost v [%] {relative humidity}
* pr_1h   ... uhrn zrazok za 1 hodinu k terminu pozorovania v [mm] {1 hour precipitaion for the time of measurement}
* ws_avg  ... rychlost vetra [m/s] {wind speed}
* wd_avg  ... smer vetra [°] {wind direction}






