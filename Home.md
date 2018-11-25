sqlite

* https://habr.com/post/181239/
* https://devtribe.ru/p/unity/sqlite
* https://github.com/ErikEJ/SqlCeToolbox
* http://www.sqlite.org/download.html

----

Для тестов

Поместить в Debug/bin файл

`AppSettings.config`

```
<?xml version="1.0" encoding="utf-8" ?>
<appSettings>
  <add key="SchemeCatalog" value="C:\PROJECTS\Zilon_roguelike\Zilon.Client\Assets\Resources\Schemes"/>
</appSettings>
```


----
Чтобы из студии можно было генерировать тесты, нужно установить расширение студии Test Generator NUnit extension.