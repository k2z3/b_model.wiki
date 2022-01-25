## Описание
   
 Этот процесс создаст альтернативную иерархию из консолидированного элемента и его дочерних элементов в иерархии по умолчанию.
     
**Случай использования:** предназначен для разработки, но может использоваться и в рабочей среде.
1. Создайте новую иерархию для тестирования.
2. Создайте новую иерархию, чтобы отразить новые потребности бизнеса.
     
**Примечание:**
 Допустимое имя исходного измерения (`pSrcDim`) и исходное подмножество (pSubset) являются обязательными, иначе процесс будет прерван.
 Если указано имя исходной иерархии (`pSrcHier`), оно должно быть допустимым, иначе процесс будет прерван.
     
**: предупреждение: Внимание: **
 - Целевая иерархия не может быть «конечной».
 - Если целевая иерархия уже существует, она будет перезаписана.
## Параметры процесса
  
|Параметр|Тип данных|По умолчанию|Текст подсказки|
  |---|:-:|:-:|---|
  |`pLogOutput`|Числовой|`0`|ДОПОЛНИТЕЛЬНО: записывать параметры и сводку действий в журнал сообщений сервера (логическое значение True = 1)|
  |`pSrcDim`|String||НЕОБХОДИМО: исходное измерение|
  |`pSrcHier`|String||ДОПОЛНИТЕЛЬНО: Исходная иерархия (пробел = то же имя, что и исходное измерение)|
  |`pConsol`|String||НЕОБХОДИМО: элемент Cons в исходном dim для создания корневого элемента в target|
  |`pTgtDim`|String||НЕОБЯЗАТЕЛЬНО: Целевое измерение (пусто = то же имя, что и исходное измерение)|
  |`pTgtHier`|String||НЕОБЯЗАТЕЛЬНО: целевая иерархия (пусто = то же имя, что и целевое измерение)|
  |`pAttr`|Числовой|`1`|ДОПОЛНИТЕЛЬНО: Включить атрибуты? (логическое значение 1=Истина)|
  |`pUnwind`|Числовой|`2`|ДОПОЛНИТЕЛЬНО: 0 = удалить все элементы, 1 = удалить существующие элементы, 2 = не изменять существующие элементы|
  |`pRemove`|Числовой|`0`|ДОПОЛНИТЕЛЬНО: удалить элементы cons из исходного кода? (1 = Да, 0 = Нет)|
  |`pAliasSwap`|String||ОБЯЗАТЕЛЬНО: Имя атрибута с именами, которые нужно поменять местами|
  ## Полные зависимости процесса
  
|Процесс|ВыполнитьПроцесс|ВыполнитьПроцесс|
  |---|:-:|:-:|
  |[`}bedrock.hier.sub.create`](}bedrock.hier.sub.create)|Y|N|
  |[`}bedrock.hier.create.fromsubset`](}bedrock.hier.create.fromsubset)|Y|N|
  |[`}bedrock.dim.attr.create`](}bedrock.dim.attr.create)|Y|N|
  |[`}bedrock.cube.data.copy`](}bedrock.cube.data.copy)|Y|N|
  |[`}bedrock.dim.attr.swapalias`](}bedrock.dim.attr.swapalias)|Y|N|
  |[`}bedrock.dim.attr.delete`](}bedrock.dim.attr.delete)|Y|N|
  |[`}bedrock.dim.delete`](}bedrock.dim.delete)|Y|N|
  |[`}bedrock.hier.unwind`](}bedrock.hier.unwind)|Y|N|
  |[`}bedrock.hier.emptyconsols.delete`](}bedrock.hier.emptyconsols.delete)|Y|N|
  |[`}bedrock.hier.sub.exclude`](}bedrock.hier.sub.exclude)|Y|N|
  |[`}bedrock.cube.data.clear`](}bedrock.cube.data.clear)|Y|N|
  |[`}bedrock.cube.view.create`](}bedrock.cube.view.create)|Y|N|
  |[`}bedrock.cube.data.export`](}bedrock.cube.data.export)|Y|N|
  |[`}bedrock.hier.sub.create.bymdx`](}bedrock.hier.sub.create.bymdx)|Y|N|