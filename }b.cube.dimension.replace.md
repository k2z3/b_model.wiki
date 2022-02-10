## Описание
   
 Этот TI удаляет измерение и добавляет еще одно в существующий куб с возможностью сохранения данных.
     
**Вариант использования:** предназначен для разработки/прототипирования.
1. Перестроить существующий куб после удаления одного измерения и добавления другого без потери всех данных.
     
**Примечание:**
 Естественно, действительное имя куба (`pCube`) обязательно, иначе процесс прервется.
 Кроме того, допустимые имена измерений (`pSrcDim` и `pTgtDim`) являются обязательными, иначе процесс будет прерван.
 Когда данные необходимо сохранить (используя `pIncludeData`), необходимо указать допустимый элемент (`pEle`) в новом измерении, где хранить данные. Данные суммируются из исходного измерения.
 Правило можно сохранить только как резервный файл или перезагрузить обратно.
## Параметры процесса
  
|Параметр|Тип данных|По умолчанию|Текст подсказки|
  |---|:-:|:-:|---|
  |`pLogOutput`|N|`0`|НЕОБЯЗАТЕЛЬНО: записывать параметры и сводку действий в журнал сообщений сервера (логическое значение True = 1)|
  |`pCube`|S||ОБЯЗАТЕЛЬНО: Куб|
  |`pSrcDim`|S||ОБЯЗАТЕЛЬНО: Заменяемое измерение|
  |`pTgtDim`|S||ОБЯЗАТЕЛЬНО: Измерение замены|
  |`pIncludeData`|N|`0`|ОБЯЗАТЕЛЬНО: если 1, то данные сохраняются (копируются через клонированный куб)|
  |`pEle`|S||ОБЯЗАТЕЛЬНО: Если pIncludeData =1: Элемент в целевом измерении для загрузки данных |
  |`pIncludeRules`|N|`0`|ОБЯЗАТЕЛЬНО: выгрузить и перезагрузить правило (0 = не сохранять правило, 1 = выгрузить правило, 2 = выгрузить правило и перезагрузить в новый куб)|
  |`pCtrlObj`|N|`0`|ОБЯЗАТЕЛЬНО: Разрешить перезапись управляющих кубов|
  |`pTemp`|N|`1`|ОБЯЗАТЕЛЬНО: удалить куб-клон (1 = удалить, 0 = не удалять)|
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
    ExecuteProcess( '}b.cube.dimension.replace', 'pLogOutput', pLogOutput,
      'pStrictErrorHandling', pStrictErrorHandling,
    	'pCube', '', 'pSrcDim', '', 'pTgtDim', '',
    	'pIncludeData', 0, 'pEle', '',
    	'pIncludeRules', 0,
    	'pCtrlObj', 0, 'pTemp', 1
	);
```

## Пример
* Замена измерения Version на измерение Scenario, с перезаписью всех данных на элемент 'F' и сохранением правил.
```
    ExecuteProcess( '}b.cube.dimension.replace',
    	'pCube', 'Cube1', 'pSrcDim', 'Version', 'pTgtDim', 'Scenario',
    	'pIncludeData', 1, 'pEle', 'F',
    	'pIncludeRules', 2,
    	'pCtrlObj', 1, 'pTemp', 1
	);
```