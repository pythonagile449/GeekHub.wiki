# Подготовка окружения
Установка и настройка PostgreSql и Django настолько простая в нашем случае, что вы можете ее сделать по [гайду](https://djbook.ru/examples/77/). Также прочтите немного [теории](https://ru.wikipedia.org/wiki/Поисковый_индекс).

# Индексирование в Django проекте
Индексирование бывает прямым и обратным. Например, если с помощью индексирования мы узнаём, что в левой части супермаркета есть баклажаны, картофель, помидоры и мармелад; в правой — мороженое, сухофрукты, мармелад и хлеб, то это прямой индекс.
Но что если нам нужно найти места, где есть мармелад? Придется пробегать циклом по всем местам и выбирать те, в которых имеется необходимый продукт.

Есть и другое решение. Продолжив читать книгу “Поиск. Индексы. И так далее” мы увидим, что нам может помочь обратный индекс. Он работает противоположно прямому, и после применения можно увидеть такую структуру:  
Помидоры — левая сторона, при входе  
Картофель — конец, левая сторона  
Мармелад — левая сторона, правая сторона  
Теперь мы точно знаем, где есть наш мармелад!

Возникает новый вопрос, как безболезненно внедрить эту “фичу” в наш Django проект?
Нашел решение. Благодаря разработчикам “постгреса”, сегодня есть простой в использовании GIN, который работает на основе обратного индекса.

Для использования его в “джанге” нужно всего лишь поставить psycorg и импортировать необходимые зависимости.  

Внедрение Gin индекса в существующее поле модели Movies:
![0_FuJKWUHe2SMF08CV](https://user-images.githubusercontent.com/50794380/126037373-30c9d2ca-0faf-47e1-a00d-268f3c81f1ae.png)

Тем самым мы проиндексировали поле title. Теперь давайте посмотрим, создался ли индекс внутри базы данных. Проверить можно командой:  
```
SELECT tablename, indexname, tablespace, indexdef  FROM pg_indexes WHERE tablename = ‘ваша таблица’;
```  

![0_ND3N6I7XLKhuRAJk](https://user-images.githubusercontent.com/50794380/126037477-67bcb1a2-8d6e-4dc5-acda-d5576f35da45.png)

Мы видим, что буквально с помощью одной строки кода мы упростили жизнь. И так, у нас есть проиндексированные данные, но как с ними работать? Будет ли работать ‘__icontains’, если просто указать необходимое поле в запросе?

Ответ: Да

Давайте разберем детально, почему.

# Работа с запросами

Выше мы уже определили модель Movies, давайте продолжим работать с ней же.
Посмотрите, как выглядит обычный запрос Django ORM и Sql.

Django  
обычный запрос, для поиска записей имеющих внутри себя <query>, используя filter.  
![1_OyRbyRYdF99G0dIL2a7lNQ](https://user-images.githubusercontent.com/50794380/126037564-05001638-8d37-4ff7-b5b4-a86567d7a7ad.png)

Sql  
```
SELECT vod_movies.title, vod_movies.release_date
FROM vod_movies
WHERE vod_movies.title like ‘%Kings%’;
```

Вывод
```
<QuerySet [<Movies: Kingsman: The Golden Circle>]>
```

Чтобы выполнить более сложный запрос, мы должны использовать три новых класса: _SearchVector, SearchQuery, SearchRank_.

# SearchVector
Можно использовать SearchVector для создания нашего запроса с использованием нескольких полей. Затем использовать <filter>.

Django  
запрос на поиск значения “Wilson” в полях title и summary.
![0_scEB1Jtu6xt23uBG](https://user-images.githubusercontent.com/50794380/126037672-887a154f-e81c-42dc-9375-e52105141139.png)

Sql
```
SELECT “vod_movies”.”title”, “vod_movies”.”release_date”, “vod_movies”.”summary”
to_tsvector(COALESCE(“vod_movies”.”title”, ) || ‘ ‘ || COALESCE(“vod_movies”.”summary”, ))
AS “search”
FROM “vod_movies”
WHERE to_tsvector(COALESCE(“vod_movies”.”title”, ) || ‘ ‘ ||
COALESCE(“vod_movies”.”summary”, )) @@ (plainto_tsquery(Wilson)) = true
```

Вывод  
```
<QuerySet [<Movies: Wilson>, <Movies: The Pursuit of Happyness>]>
```

Так мы нашли фильмы “Wilson” и “The Pursuit of Happiness”. В первом случае, слово “Wilson” содержится в названии, во втором, в описании картины (слово “Wilson” в описании ленты добавил лично, потому что было лень искать слово, которое будет удовлетворять запросу).

# SearchQuery
Бывает и такое, когда нужно сделать поиск по нескольким словам в базе данных. Представьте, вы ищете фильм в описании которого содержится фраза “good life”. SearchQuery позволит задать порядок этих слов в описании.

Django
Запрос на поиск фильма по фразе в полях title и summary
![0_d-BFXTcnCyKg9V9m](https://user-images.githubusercontent.com/50794380/126037733-6dae8ff9-a65c-486e-ad97-63e3fc0e9b51.png)

Sql
```
SELECT “vod_movies”.”title”, “vod_movies”.”release_date”
to_tsvector(COALESCE(“vod_movies”.”title”, ) || ‘ ‘ || COALESCE(“vod_movies”.”summary”, ))
AS “search”
FROM “vod_movies”
WHERE to_tsvector(COALESCE(“vod_movies”.”title”, ) || ‘ ‘ ||
COALESCE(“vod_movies”.”summary”, )) @@ ((plainto_tsquery(good) && plainto_tsquery(life))) = true
```

Вывод:  
```
<QuerySet [<Movies: Locke>]>
```

Описание фильма “Locke” на сайте  
![0_bfLCWhKkUkoRIu8S](https://user-images.githubusercontent.com/50794380/126037766-c81e6fe8-a1e8-4854-893f-d9ff6d0f6a35.png)

# SearchRank  
Думаю, лучшее в данной статье — это SearchRank, так как он дает возможность посмотреть, насколько каждый элемент удовлетворяет запросу.

Только представьте, что вы хотите найти фильм, но не помните его названия. Все что вы помните — это то, что в названии были слова “Girl” и “Tattoo”. Могу Вас обрадовать SearchRank отлично справится с задачей: найдёт и отсортирует по степени “схожести” результат.

Django  
запрос на поиск фильма по ключевым словам в поле title.  
![1_jXef4PjU2IKkyME2E_uxXQ](https://user-images.githubusercontent.com/50794380/126037788-34a973c2-ea5d-4da4-9be4-9388b070c05d.png)

Sql  
```
SELECT “vod_movies”.”title”,
ts_rank(to_tsvector(COALESCE(“vod_movies”.”title”, )), (plainto_tsquery(Girl) || plainto_tsquery(Tattoo)))
AS “rank”
FROM “vod_movies” ORDER BY “rank” DESC
```

Вывод  
```
<QuerySet [(u’The Girl with the Dragon Tattoo’, 0.0607927), (u’Inside Girl’, 0.0303964), (u’Kingsman: The Golden Circle’, 0.0)]
```