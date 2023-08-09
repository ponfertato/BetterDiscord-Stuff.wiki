## Установка
**Для установки данного репозитория вам необходимо:**
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/BetterDiscord-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord` (папки _plugins_ и _themes_)
2. Создать символьный ссылки на папки:
  *  _plugins_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord\plugins <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\plugins`
  *  _themes_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\AppData\Roaming\BetterDiscord\themes <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\themes`
3. Запустить Discord, зайти в настройки и включить необходимые плагины/темы

***

**Подробнее о наполнении вы можете прочитать на страницах [Плагины](https://github.com/ponfertato/BetterDiscord-Stuff/wiki/Plugins) и [Темы](https://github.com/ponfertato/BetterDiscord-Stuff/wiki/Themes)**