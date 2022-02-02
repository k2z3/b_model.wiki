## Описание
   
  Этот процесс запишет сообщение в журнал сообщений сервера TM1.
## Параметры процесса
  
|Параметр|Тип данных|По умолчанию|Текст подсказки|
   |---|:-:|:-:|---|
   |`pLogOutput`|N|`0`|НЕОБЯЗАТЕЛЬНО: записывать параметры и сводку действий в журнал сообщений сервера (логическое значение True = 1)|
   |`pLevel`|S||ОБЯЗАТЕЛЬНО: серьезность сообщения – INFO, DEBUG или ERROR|
   |`pMessage`|S||ОБЯЗАТЕЛЬНО: сообщение для отображения в журнале сообщений сервера TM1|
   ## Полные зависимости процесса
Процесс не имеет никаких зависимостей.

## Сниппет
```
    ExecuteProcess( '}b.server.writetomessagelog', 'pLogOutput', pLogOutput,
      'pStrictErrorHandling', pStrictErrorHandling,
    	'pLevel', '', 'pMessage', ''
    );
<<<<<<< HEAD
```

## Пример вызова
```
pLogOutput = 0 ; 
pStrictErrorHandling = 0 ; 
pMessage = 'test message' ; 

<<<<<<< HEAD
    ExecuteProcess( '}b.server.writetomessagelog', 'pLogOutput', pLogOutput,
      'pStrictErrorHandling', pStrictErrorHandling,
    	'pLevel', 'ERROR', 'pMessage', pMessage
    );
```

## Замечания
* Процесс выводит в лог дополнительную строку "}b.server.writetomessagelog завершился успешно"... что конечно не очень приятно. Если нужна просто строка в логе, то наверное лучше воспользоваться Logoutput ( 'ERROR' , pMessage ) .

![alt](}b.server.writetomessagelog.PNG)
=======
```
>>>>>>> parent of cfe84ff (Update)
=======
```
>>>>>>> parent of 52124c3 (Update)
