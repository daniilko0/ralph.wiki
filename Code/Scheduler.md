# Документация по модулю Scheduler (rev 6.2.0)

## Класс Date

Маленький вспомогательный класс, предоставляющий данные о дате на момент инициализации в формате ГГГГ-ММ-ДД.
Имеет поля `today`, `tomorrow`, `day_after_tomorrow`, содержащие сегодняшнюю, завтрашнюю и послезавтрашнюю даты соответственно.

`self.today`  
property, `type:str`.  
[Реализация](https://github.com/dadyarri/ralph/blob/d4fb6f33481e63b98a002c9ce64f99a89fae7a0e/scheduler.py#L20)  
Возвращает сегодняшнюю дату

`self.tomorrow`  
property, `type:str`.  
[Реализация](https://github.com/dadyarri/ralph/blob/d4fb6f33481e63b98a002c9ce64f99a89fae7a0e/scheduler.py#L25-L29)  
Возвращает послезавтрашнюю дату, если сегодня суббота, и завтрашнюю дату в любой другой день

`self.day_after_tomorrow`  
property, `type:str`.  
[Реализация](https://github.com/dadyarri/ralph/blob/d4fb6f33481e63b98a002c9ce64f99a89fae7a0e/scheduler.py#L20)
Возвращает послезавтрашнюю дату