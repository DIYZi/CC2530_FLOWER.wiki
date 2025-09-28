# Zigbee датчик влажности почвы

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER.jpg"/>
<br><br>
</div>

История создания оригинального проекта уходит корнями в далекий 2011 год, в американский штат Oregon.

Разработчик [***Robert Quattlebaum***](https://github.com/darconeous) сделал [***Capacitive Soil Moisture Sensor v0.0***](https://github.com/darconeous/soil-moisture-sensor) на базе контроллера ATTINY25-10S.


Спустя 3 года на базе проекта V0.0 родился сильно переработанный проект для Arduino, и дали ему имя [***Capacitive Soil Moisture Sensor V1.0***](https://github.com/Arduinolibrary/DFRobot_Capacitive_Soil_Moisture_Sensor).

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_OLD.jpg"/>
<br><br>
</div>

Ожидаемо что еще через год, проектом заинтересовались китайцы и естественно в продаже появился всем известный [***Capacitive Soil Moisture Sensor v1.2***](https://aliexpress.ru/item/1005008502196705.html) (на фото выше). Данный сенсор добавили в поддержку в ESPHOME и TASMOTA для ESP модулей. Главный его недостаток был в том, что требовалось постоянное питание для ESP модуля и датчик соединялся с модулем тремя проводами. Фактически вся система была проводной хотя имела wifi связь.

Далее в 2020 году китайский сенсор попал в руки российскому разработчику **Jager** и на его основе он сделан проект платы [***Zigbee датчика влажности почвы V1***](https://modkam.ru/2020/08/03/sensor-vlazhnosti-pochvy-zigbee/), следом почти сразу появилась переработанная им же [***V2 версия***](https://github.com/diyruz/flower). Прошивку для этого датчика написал [***@Anonymas***](https://t.me/anonymass) с открытым исходным кодом. Главное достоинство этого датчика стало то, что он был беспроводным и работал от двух батареек ААА.

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_V1.jpg"/>
<br><br>
</div>

В начале 2021 года **Jager** представил обновленный проект [***Zigbee датчика влажности почвы V3***](https://modkam.ru/2021/02/21/sensor-vlazhnosti-pochvy-zigbee-versija-3/), к сожалению, с запретом коммерческого использования! Минимальный заказ плат в сборе из Китая составлял 10 плат, и если пользователь проекта хотел себе сделать 1-3-5 датчиков, остальные он даже продать не имел права! Но разработчик вправе накладывать любые ограничения на свои проекты, это его творение.

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_V3.jpg"/>
<br><br>
</div>

И так как свято место пусто не бывает, начали активно размножаться ремейки проекта от **Jager**.

## Доктор, я чем-то болею?

Изначально все проекты страдали одной общей детской болячкой. Емкостные электроды всегда располагались на поверхности печатной платы под паяльной маской и буквально от малейшего повреждения маски лак покрытия облазил с последующим разрушением медных дорожек! На фото ниже наглядно показан результат коррозии.  

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_BAG.jpg"/>
<br><br>
</div>

Решение было найдено достаточно быстро, и другие разработчики стали изготавливать плату датчика не 2х-слойной, а 4х-слойной. Соответственно, электроды, находясь внутри между слоев платы, не подвержены электрической коррозии.

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_4S.jpg"/>
<br><br>
</div>

## Зачем родила ты меня?

Так как проект V3 от **Jager** закрыт для коммерции, и хотелось, чтобы датчик не облазил через 6-12 мес. использования - я просто сделал свой релиз платы. Насколько хорошо у меня получилось, судить Вам.

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_PCB.jpg"/>
<br>
внешний вид моего релиза датчика и послойный разрез, на котором видно, что электроды теперь внутри платы
<br><br>
</div>

Для использования датчика не только в цветочных горшках, а еще в клумбах/теплицах, я увеличил длину ножа сенсора. А также сделал компактный корпус, который можно напечатать на 3D принтере (защищен от полива сверху).

Оставалась единственная проблема, это не стабильно работающая прошивка от старого проекта V1-V3 **Jager**.

За исправление этой прошивки взялся известный разработчик-программист [***EfektaLab***](https://t.me/EfektaLab). К сожалению, старую прошивку исправить не получилось и он написал новую именно под проект [***DIYRuZ Flower***](https://github.com/smartboxchannel/Plant-Watering-Sensor-Zigbee/tree/main/DIYRUZ%20FLOWER_ALTERNATIVE_FIRMWARE) с большим функционалом и экономичностью потребления питания!

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_POWER1.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_POWER2.jpg"/>
<br><br>
</div>

## Питание и подключение датчика к системам умного дома.

Датчик питается от 3V батарейка формата CR2450 (средняя емкость 550мАч) и потребление данного датчика во сне не превышает 1.3мкА.

Проведено тестирование в течении 10 часов, датчик стабильно посылает репорты каждые 3 минуту по дефолтной настройке (результат на скрине выше 36000 сек). Результаты замеров энергопотребления дали очень хорошие результаты. Расчетный срок работы датчика на дефолтных настройках и качественной CR2450 составляет более 2 лет!

На плате датчика влажности почвы установлен сенсор света PTSM и сенсор температуры DS18B20. Сенсор BME280 в моем проекте не установлен и не предусмотрен!

Для инициализации режима спаривания устройства требуется сделать любое из этих действий:

1. расположите датчик как можно ближе к координатору
2. включите режим сопряжение (join) на координаторе
3. вставьте новую батарейку
4. нажать и удерживать кнопку, через секунду загорится светодиод, потухнет либо при начале входа в сеть, (в среднем через 6-8 секунд) либо через 15 секунд, что будет означать что датчик не нашел открытой сети (датчик выйдет из процедуры джойна). После того как светодиод потух, кнопку можно отпустить. Если вы отпустите кнопку в любой момент, то просто потухнет светодиод, и будет завершена процедура джойна.
6. после окончания интервью, что бы прилетели первые данные нажмите однократно кнопку репорта

***Если устройство не передает информацию или в last seen Вы видите, что оно долго не откликается, произведите повторное спаривание.***

Датчик полностью поддерживается в: 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/Egony_Flower.html)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)(только стандартные кластеры)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=376)
* [***SPRUT HUB***](https://wiki.spruthub.ru/)

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_Z2M1.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_Z2M2.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_Z2M3.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_Z2M4.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_ZHA_HOMED.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_SLS.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FLOWER/blob/main/images/CC2530_FLOWER_SPRUT.jpg"/>
<br><br>
</div>

## Вопросы, ответы, советы.

**Внимание**

* ВСЕ значения, которые передает датчик, приблизительные, датчик влажности почвы - это не высокоточный измерительный прибор, а показометр, который помогает принять решение о необходимости полива
* датчик не втыкать в грунт глубже 5 риски на ноже сенсора
* корпуса датчиков напечатаны на 3D принтере и не являются полностью герметичными! Полив сверху допустим, но рекомендую избегать!
* использование данных датчиков в открытом грунте допустимо при хорошей герметизации (нижней части печатного корпуса)
* если устройство начало жрать батареи, значит оно или криво сопряжено, или постоянно ищет сеть из-за недостаточного покрытия, или внутрь попала влага

## Видео гайд про этот датчик, а также вся документация

[![CC2530_FLOWER](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=5vtsYPe8TCY)  <sup>**- подробный видео обзор на предыдущую реализацию датчика V2 от Модкам**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/CC2530_FLOWER/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/soil_moisture_sensor_cc2530-pcb) <sup>**- Full open source project on EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/CC2530_FLOWER/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!
