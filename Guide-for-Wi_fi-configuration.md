****Если Wi‑Fi еще не настроен (NO_SSID)****
BOOT вообще не нужен. После reset ESP сама поднимет сеть:

PvZ-Gateway

Открывать:

http://192.168.4.1/

Настраивать:

tenant

Wi‑Fi SSID

Wi‑Fi password

Нажать Save. ESP ****не перезагрузится сама****. После проверки, нажать Reboot gateway.


****Если Wi‑Fi уже настроен, но нужно поменять tenant/Wi‑Fi****

сделать reset;

в первые 5 секунд успеть зажать BOOT примерно на 1 секунду;

появится PvZ-Gateway;

открыть http://192.168.4.1/;

поменять настройки;

нажать Save;

когда готово, нажать Reboot gateway.

****Если Wi‑Fi настроен, но подключение к роутеру не удалось****

ESP 30 секунд пробует подключиться, потом сама открывает окно сайта.

Пример конфиг файла

<img width="811" height="259" alt="image" src="https://github.com/user-attachments/assets/c13eeae8-562e-4d45-a938-e71a67c38aa6" />

Вид страницы

<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/edca59c1-fe41-42f9-8364-7afb018aeb49" />

Также возможна тестовая проверка пинга и статуса
