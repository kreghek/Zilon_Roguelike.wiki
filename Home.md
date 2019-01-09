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

Для запуска бенчмарков, аналогично тестам, закинуть в Release\bin AppSettings.config
```xml
<add key="SchemeCatalog" value="[путь-к-проекту]\Zilon.Client\Assets\Resources\Schemes"/>
  <add key="BenchArtifactsPath" value="[путь-куда-будут-складироваться-отчёты]" />
  <add key="MonoRuntimeName" value="Mono 2018.3.0f2"/>
  <add key="MonoRuntimePath" value="C:\Program Files\Unity\Hub\Editor\2018.3.0f2\Editor\Data\MonoBleedingEdge\bin\mono.exe"/>
  <add key="IterationCount" value="10"/>
```



----
Чтобы из студии можно было генерировать тесты, нужно установить расширение студии Test Generator NUnit extension.