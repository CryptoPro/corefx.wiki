## Установка Bash
1. Откройте Settings -> Update and Security -> For developers (или в Поиске наберите - Использование функций разработчика)
2. Выберите Developer Mode
![Developer Mode](https://seanthegeek.net/wp-content/uploads/2017/06/dev_mode.png)
## Установка подсистемы Windows для Linux
1. В поиске наберите “Turn Windows features on or off” или “Включение или отключение компонентов Windows”
2. Выберите Windows Subsystem for Linux или Подсистема Windows для Linux
3. Нажмите Ok
![WSL](https://seanthegeek.net/wp-content/uploads/2017/06/windows_features.png)
## Установка Ubuntu 18.04
1. Скачайте и установите дистрибутив Ubuntu из Microsoft Store - [Ubuntu 18.04](https://www.microsoft.com/ru-ru/store/p/ubuntu-1804/9n9tngvndl3q)
2. После окончания установки и создания пользователя Unix введите в командной строке Ubuntu:

`sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get upgrade -y && sudo apt-get dist-upgrade -y && sudo apt-get autoremove -y`

3. В командной строке Ubuntu введите: `sudo apt-get install x11-apps`
4. В командной строке Windows введите:  `bash`
5. Установите X-Server для Windows - [VcXsrv](https://sourceforge.net/projects/vcxsrv/)
6. Запустите XLaunch, выберите One large window и Display number = 0
![XLaunch](https://cloud.githubusercontent.com/assets/9023392/16714798/99794dd6-468b-11e6-9030-c1e7f70cc4e9.png)
7. Запустите bash и выполните `echo "export DISPLAY=localhost:0.0" >> ~/.bashrc`
8. В bash выполните `. ~/.bashrc`
9. В bash выполните `xeyes` - в VcXsrv должны появиться глаза :)
![xeyes](https://seanthegeek.net/wp-content/uploads/2017/06/xeyes-bash-ubuntu-windows-10.png)
10. В командной строке Ubuntu выполните `sudo apt-get install ubuntu-desktop`
11. В командной строке Ubuntu выполните `sudo apt-get install unity`
12. В командной строке Ubuntu выполните `sudo apt-get install compiz-core`
13. В командной строке Ubuntu выполните `sudo apt-get install compizconfig-settings-manager`
14. В командной строке Ubuntu выполните `sudo apt-get update`
15. В командной строке Ubuntu выполните `sudo apt-get upgrade`
16. В bash выполните `sudo ccsm` и в окне запущенного VcXsrv выполните следующие настройки:
![CCSM](https://xakep.ru/wp-content/uploads/2017/02/114045/CCSM_settings.jpg)

**В секции General (Общие):**
* Commands (Команды)
* Composite
* Copy to texture
* OpenGL

**В секции Desktop (Рабочий стол):**
* Ubuntu Unity Plugin

**В секции Utility (Утилиты):**
* Compiz Library Toolbox

**В секции Window Management (Управление окнами):**
* Place Windows (Переместить окно)
* Resize Window (Изменение размеров окна)
* Scale (Масштабировать)
* Snapping Windows

**В секции Image Loading (Загрузка изображения):**
* PNG
17. Нажмите Close
18. В bash выполните `sudo compiz` и в окне запущенного VcXsrv станет доступен графический интерфейс Ubuntu
![Ubuntu](https://cloud.githubusercontent.com/assets/9023392/16715587/97626d8c-46a1-11e6-9271-c5c921e0e4fb.png)
