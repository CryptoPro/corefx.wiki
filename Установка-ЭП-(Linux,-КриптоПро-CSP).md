1. Копируем директорию с контейнером закрытого ключа в /var/opt/cprocsp/keys/<Имя пользователя>/
2. Получаем имя контейнера: `/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn`
3. Устанавливаем корневой сертификат: `/opt/cprocsp/bin/amd64/certmgr -inst -store root -file <Имя корневого  сертификата>.cer` 
4. Устанавливаем сертифкат пользователя: `/opt/cprocsp/bin/amd64/certmgr -inst -file <Сертификат пользователя>.cer -cont <Имя контейнера из п.2>`
5. Проверяем контейнер с закрытым ключем: `/opt/cprocsp/bin/amd64/csptest -keyset -check -cont '\\.\HDIMAGE\<Имя контейнера из п.2>'`