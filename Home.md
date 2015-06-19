# Разпиновка

![](https://habrastorage.org/files/f71/97e/fb2/f7197efb21b94df282466135973526a9.png)

# Подключение

## Упрощенное (Arduino в качестве UART)

![](https://habrastorage.org/files/62e/4aa/89a/62e4aa89a4de4cd687e15092ae662793.jpg)

## Подклюение через USB-TTL и Step-Down 5 to 3.3 V

![](https://habrastorage.org/files/85f/985/002/85f985002a7c4fec815805aa75c049ee.png)

(Не опробован на практике.)

## Правильное подключение

(Подходит для конечных устройств.)

Схема подключения ESP8266 (без автозагрузки прошивки, прошиваемся предварительно установив перемычку BURN и перезагрузив модуль):
![](https://habrastorage.org/files/e25/0ad/687/e250ad6874d3456db18a5e968163bbeb.jpg)

Схема подключения с поддержкой автозагрузки прошивки из Arduino IDE, UDK, Sming. Для Flash Download Tool и XTCOM_UTIL, возможно, потребуется отключение RTS/DTR. Если RTS и DTR вам отключать неудобно, то можно добавить в схему перемычки:
![](https://habrastorage.org/files/6cc/c5e/106/6ccc5e106ad9469ab48efc49ff23a11e.jpg)