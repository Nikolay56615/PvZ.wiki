В качестве библиотек стоит использовать:
```
from build123d import *
from ocp_vscode import show
```
Чтобы в [**[build123d](https://github.com/gumyr/build123d)**](https://github.com/gumyr/build123d) получать файлы .stl, на гите можно посмотреть примеры кода для этой библиотеки. [**[ocp_vscode](https://github.com/bernhard-42/vscode-ocp-cad-viewer)**](https://github.com/bernhard-42/vscode-ocp-cad-viewer) визуализация модели в VScode - можно через гит просматривать stl файлы, но там долго.

Эти файлы нужно преобразовать в .gcode

Онлайн конвертеры бесполезны. Лучше скачать с гита [**[OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer)**](https://github.com/OrcaSlicer/OrcaSlicer) - на нем выбрать конкретный принтер, который стоит у вас.

Для печати тестовых моделей лучше брать **PLA** пластик, он биоразлагаем, дешев, но недолговечен, под солнцем недели две проживет. 

Для норм структуры использовать пластик с карбоном.

Предварительная настройка .gcode:
1. Сделать брим (доп пластик вокруг основания), чтобы при понижении температуры загибался он, а не углы заготовки

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/e1338930-02cc-44d0-89d2-a129461cc50e" />

2. Скругленные углы детали лучше делать

<img width="786" height="627" alt="image" src="https://github.com/user-attachments/assets/fd1df74c-04e1-4778-b8a4-3772b6b249c5" />


3. Там где no-brim нужно установить в 2 слоя

<img width="495" height="565" alt="image" src="https://github.com/user-attachments/assets/bdb85519-e9f4-4b43-af43-deaee2739199" />

<img width="896" height="944" alt="image" src="https://github.com/user-attachments/assets/4d5ecdab-2fd4-41f4-8588-c6399dd82cf9" />

<img width="821" height="846" alt="image" src="https://github.com/user-attachments/assets/0b6c229e-411f-41c6-a771-f824af16249e" />


Для хорошей печати в конуре:
1. Взять специальную флэшку, на нее закинуть .gcode
2. Нужно протереть подложку от жира - спиртом там (предпочтительнее), мыльной водой
3. Закрыть окна, чтобы пластик не остывал быстрее и не сгибался со стороны окна
4. Скорость печати выбрать Stable

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/6bab6ee4-9d3c-4ef0-be18-fa25b9c085ce" />


5. Температуру подложки 80 - чтобы пластик быстро не сгибался и не застывал.

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/535d0986-e885-4fbb-8e0c-ed5ae0531d72" />


6. Есть вентилятор - если делать мосты - то там 30 ставить (мосты, это если мы без опоры строим, пластика под ней). В противном случае принтер любит переходить на вентилятор, стоит ручками его отключить
7. Начинать печатать. Если какой-то пластик прикреплен на головке принтера, то можно ее счистить ручками/принтер попросить