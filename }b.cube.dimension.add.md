## Описание
   
 Этот TI добавляет измерение в уже построенный куб с возможностью сохранения данных.
     
**Вариант использования:** предназначен для разработки/прототипирования.
1. Перестроить существующий куб с дополнительным измерением без потери данных.
     
**Примечание:**
 Естественно, правильное имя целевого куба (`pCube`) является обязательным, иначе процесс будет прерван.
 Кроме того, допустимое имя нового измерения (`pDim`) является обязательным, иначе процесс будет прерван.
 Когда данные необходимо сохранить (используя `pIncludeData`), необходимо указать допустимый элемент (`pEle`), где хранить данные в новом измерении.
 Правило можно сохранить только как резервный файл или перезагрузить обратно.
## Параметры процесса
  
|Параметр|Тип данных|По умолчанию|Текст подсказки|
  |---|:-:|:-:|---|
  |`pLogOutput`|N|`0`|НЕОБЯЗАТЕЛЬНО: записывать параметры и сводку действий в журнал сообщений сервера (логическое значение True = 1)|
  |`pCube`|S||ОБЯЗАТЕЛЬНО: имя куба|
  |`pDim`|S||ОБЯЗАТЕЛЬНО: добавляемое измерение|
  |`pDimIndex`|N|`1`|ОБЯЗАТЕЛЬНО: Номер измерения нового измерения в кубе|
  |`pIncludeData`|N|`0`|НЕОБЯЗАТЕЛЬНО: если 1, то данные сохраняются (копируются через клонированный куб)|
  |`pEle`|S||ОБЯЗАТЕЛЬНО: если IncludeData flag =1: Элемент нового измерения, где хранить данные|
  |`pIncludeRules`|Numeric|`2`|Выгрузить и перезагрузить правило (0 = не сохранять правило, 1 = выгрузить правило, 2 = выгрузить правило и перезагрузить в новый куб)|
  |`pCtrlObj`|N|`0`|НЕОБЯЗАТЕЛЬНО: разрешить перезапись управляющих кубов (по умолчанию = 0)|
  |`pTemp`|N|`1`|НЕОБЯЗАТЕЛЬНО: удалить куб-клон (1 = удалить, 0 = не удалять)|
  ## Полные зависимости процесса
  
|Процесс|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |[`}b.cube.rule.manage`](}b.cube.rule.manage)|Y|N|
  |[`}b.cube.clone`](}b.cube.clone)|Y|N|
  |[`}b.cube.create`](}b.cube.create)|Y|N|
  |[`}b.cube.data.copy.intercube`](}b.cube.data.copy.intercube)|Y|N|
  |[`}b.cube.delete`](}b.cube.delete)|Y|N|
  |[`}b.hier.sub.create.bymdx`](}b.hier.sub.create.bymdx)|Y|N|
  |[`}b.cube.view.create`](}b.cube.view.create)|Y|N|
  |[`}b.cube.data.clear`](}b.cube.data.clear)|Y|N|
  |[`}b.cube.data.export`](}b.cube.data.export)|Y|N|
  |[`}b.hier.sub.create`](}b.hier.sub.create)|Y|N|
  |[`}b.hier.sub.exclude`](}b.hier.sub.exclude)|Y|N|
  

## Сниппет
```
    ExecuteProcess( '}b.cube.dimension.add', 'pLogOutput', pLogOutput,
      'pStrictErrorHandling', pStrictErrorHandling,
    	'pCube', '', 'pDim', '', 'pDimIndex', 1,
    	'pIncludeData', 0, 'pEle', '', 'pIncludeRules', 2,
    	'pCtrlObj', 0, 'pTemp', 1
	);
```

## Пример 
* Добавление измерения Version на первое место в кубе (с записью старых значений на элемент Version '1', и сохранением правил).
```
    ExecuteProcess( '}b.cube.dimension.add', 
    	'pCube', 'Cube1', 'pDim', 'Version', 'pDimIndex', 1,
    	'pIncludeData', 1, 'pEle', '1', 'pIncludeRules', 2,
    	'pCtrlObj', 1, 'pTemp', 1
	);
```
