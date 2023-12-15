## Установка
**Для установки данного репозитория вам необходимо:**
### Windows
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/BetterDiscord-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord` (папки _plugins_ и _themes_)
3. Создать символьный ссылки на папки:
  *  _plugins_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord\data <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\data`
  *  _plugins_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord\plugins <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\plugins`
  *  _themes_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord\themes <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\themes`
4. Запустить Discord, зайти в настройки и включить необходимые плагины/темы

### Linux
#### Native
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/BetterDiscord-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `/home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/com.discordapp.Discord/config/BetterDiscord` (папки _plugins_ и _themes_)
3. Создать символьный ссылки на папки:
  *  _plugins_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/data /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.config/BetterDiscord`
  *  _plugins_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/plugins /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.config/BetterDiscord`
  *  _themes_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/themes /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.config/BetterDiscord`
4. Запустить Discord, зайти в настройки и включить необходимые плагины/темы
#### Flatpak
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/BetterDiscord-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `/home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/com.discordapp.Discord/config/BetterDiscord` (папки _plugins_ и _themes_)
3. Создать символьный ссылки на папки:
  *  _plugins_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/data /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/com.discordapp.Discord/data/BetterDiscord`
  *  _plugins_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/plugins /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/com.discordapp.Discord/config/BetterDiscord`
  *  _themes_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>/themes /home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/com.discordapp.Discord/config/BetterDiscord`
4. Запустить Discord, зайти в настройки и включить необходимые плагины/темы

**ВАЖНО!** Если ваш репозиторий находится не внутри контейнера вам необходимо выдать разрешение на использование папки вручную!!!

***

**Подробнее о наполнении вы можете прочитать на страницах [Плагины](https://github.com/ponfertato/BetterDiscord-Stuff/wiki/Plugins) и [Темы](https://github.com/ponfertato/BetterDiscord-Stuff/wiki/Themes)**