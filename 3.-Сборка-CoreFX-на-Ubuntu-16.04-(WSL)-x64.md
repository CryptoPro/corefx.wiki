1. Устанавливаем подсистему Windows для Linux

2. Устанавливаем Ubuntu 16.04 - https://www.microsoft.com/ru-ru/p/ubuntu-1604/9pjn388hp8c9

3. Последовательно выполняем:
* sudo apt-get update
* sudo apt-get install git clang-3.9 cmake make libc6-dev libssl-dev libkrb5-dev libcurl4-openssl-dev zlib1g-dev
* sudo apt-get install libunwind8 libicu55 curl
* sudo git clone https://github.com/KovtunovSergey/corefx/
* sudo apt-get install debootstrap
* sudo apt-get install qemu-user-static (на случай сборки под другие платформы, используя build-rootfs.sh)
* sudo apt-get install lldb-3.8
* sudo apt-get upgrade
* cd ~/corefx
* sudo ./build.sh 

**P.S.** Перед последним шагом, спасибо Роскомнадзору, запускаем любой внешний VPN, ибо без него не скачивается dotnet cli...

