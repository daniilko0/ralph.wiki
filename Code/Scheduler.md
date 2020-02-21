<!-- omit in toc -->
# Документация по модулю Scheduler (rev 6.2.0)

- [Класс `Date`](#Класс-date)
	- [Свойство `today`](#Свойство-today)
	- [Свойство `tomorrow`](#Свойство-tomorrow)
	- [Свойство  `day_after_tomorrow`](#Свойство-day_after_tomorrow)
- [Класс `Schedule`](#Класс-schedule)
	- [Метод `is_exist`](#Метод-is_exist)
	- [Метод `get_raw`](#Метод-get_raw)
	- [Метод `parse`](#Метод-parse)
	- [Метод `send`](#Метод-send)

## Класс `Date`

Маленький вспомогательный класс, предоставляющий данные о дате на момент инициализации в формате ГГГГ-ММ-ДД.

### Свойство `today`

Хранит сегодняшнюю дату.

`:param:no`  
`:returns:str`

**Реализация:**
```python
self.today = datetime.today().strftime("%Y-%m-%d")
```

### Свойство `tomorrow`

Хранит послезавтрашнюю дату, если сегодня суббота, и завтрашнюю дату в любой другой день

`:param:no`  
`:returns:str`.  
**Реализация:**
```python
@property
def tomorrow(self):
	if datetime.today().weekday() == 5:
		return self.day_after_tomorrow
	return datetime.strftime(datetime.now() + timedelta(1), "%Y-%m-%d")
```

### Свойство  `day_after_tomorrow`  

Возвращает послезавтрашнюю дату

`:param:no`  
`:returns:str`.  

**Реализация:**
```python
self.day_after_tomorrow = datetime.strftime(
	datetime.now() + timedelta(2), "%Y-%m-%d"
)
```

## Класс `Schedule`

### Метод `is_exist`

Проверяет наличие расписания, основываясь на плашках "Расписание отстутствует" и "Расписание составлено, но не опубликовано".

`:param:no`  
`:returns:bool`

**Реализация:**
```python
def is_exist(self) -> bool:
	soup = self.get_raw()
	warn = soup.find_all("div", {"class": "msg warning"})
	err = soup.find_all("div", {"class": "msg error"})
	if warn or err:
		self.log.log.info("Расписание отсутствует.")
		return False
	return True
```

### Метод `get_raw`

Получает объект BeautifulSoup, содержащий весь HTML-код страницы с расписанием.

`:param:no`  
`:returns:BeautifulSoup`

**Реализация:**
```python
 def get_raw(self):
        request = requests.get(
            f"http://rating.ivpek.ru/timetable/timetable/show?gid={self.gid}&date"
            f"={self.date}"
        )
        try:
            if request.status_code != 200:
                self.log.log.error(
                    "Подключение неудачно. Автоматический повтор через 5 секунд."
                )
                raise requests.exceptions.ConnectionError
        except requests.exceptions.ConnectionError as e:
            self.log.log.error(msg=e)
            self.get_raw()
        else:
            soup = BeautifulSoup(request.text, "lxml")
            return soup
```

### Метод `parse`

Форматирует веб-страницу в читаемое расписание

`:param:no`  
`:returns:str`

**Реализация:**
```python
 def parse(self):
        soup = self.get_raw()
        for span in soup.find_all("span", {"class": "ldur"}):
            span.decompose()
        for br in soup.find_all("br"):
            soup.br.insert_before(" ")
            br.decompose()
        schedule_html = soup.find_all("table", {"class": "tbl"})[1]
        sch = []
        rows = schedule_html.find_all("tr")
        for row in rows:
            cols = row.find_all("td")
            cols = [el.text.strip() for el in cols]
            sch.append([el for el in cols if el])
        sch = [el for el in sch if len(el) > 1]

        msg = ""
        replacements = {
            "Лекция": "(Л)",
            "Лабораторная работа": "(Л/Р)",
            "Зачет": "(З)",
            "Диф. зачет": "(ДифЗ)",
            "Диф.зачет": "(ДифЗ)",
            "Экзамен": "(Э)",
            "(английский язык)": "",
        }
        for i in range(len(sch)):
            for j in range(len(sch[i])):
                item = sch[i][j]
                for k, v in replacements.items():
                    item = re.sub(k, v, item)
                if re.findall("Иностранный язык", item):
                    lesson = re.compile(r"(?<=\()\D+(?=\))").findall(item)
                    item = (
                        f"Английский язык ({lesson[1]}) "
                        f"Кузнецова И.Н/Коротина М.А. 12/13а"
                    )
                    sch[i][j + 1] = ""
                msg += f"{item} "
            msg += "\n"
        if not msg:
            self.log.log.info("Расписание отсутствует.")
            return False
        date = datetime.strptime(self.date, "%Y-%m-%d").strftime("%d.%m.%Y")
        msg = f"Расписание на {date}:\n{msg}"
        return msg
```

### Метод `send`

Отправляет расписание подписчикам рассылки и в активную беседу

`:param:no`  
`:returns:no_return`

**Реализация:**
```python
def send(self):
	sch = self.parse()
	if sch:
		db = Database(os.environ["DATABASE_URL"])
		subscribers = db.fetch_subcribers("schedule")
		bot.send_message(msg=sch, pid=bot.cid)
		bot.send_mailing(ids=subscribers, msg=sch)
```