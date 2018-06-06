### Для работы необходима установка:

 * Git for windows - https://git-scm.com/download/win
 * TortoiseGit https://tortoisegit.org/

### Выгрузка репозитория:

1 - Выкачиваем репозиторий: Git Clone, в url указать https://github.com/KovtunovSergey/corefx/

2 - Настраиваем upstream. Правой кнопкой на папку репозитория, TortoiseGit - settings - git:
 * **remote**: upstream
 * **URL**: https://github.com/dotnet/corefx.git
 * **Tags**: Reachable
 * Нажать **Add New/Save**

### Для вливания изменений из upstream:

1 - Правой кнопкой на папку репозитория, TortoiseGit - Fetch:
 * **remote**: upstream

2 - Правой кнопкой на папку репозитория, TortoiseGit - Pull:
 * **remote**: upstream

3 - Разрешаем конфликты

4 - Заливаем изменения на origin: Правой кнопкой на папку репозитория, TortoiseGit - Push:
 * **remote**: origin

[Источник](https://www.arundhaj.com/blog/merging-upstream-repository-into-fork-tortoise-git.html)

### Указываем учётку для работы с GitHub:
Правой кнопкой на папку репозитория, TortoiseGit - Settings:
 * **Name**: [githubUserName]
 * **Email**: [githubEmailAddress]

[StackOverflow](https://stackoverflow.com/questions/14000173/tortoisegit-save-user-authentication-credentials)
_____________________
[Общие советы по работе](https://github.com/moneymanagerex/moneymanagerex/wiki/Working-with-Git-and-TortoiseGit-in-Windows)

[Работа с Wiki GitHub](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2)