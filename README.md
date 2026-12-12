# PG Booking

[booking](https://postgrespro.ru/education/demodb)

## Как развернуть

Для работы с сервисом вам необходимо установить [Task](https://taskfile.dev/).

1. Копируем .env:

   ```bash
   task env:copy
   ```

2. Запускаем стенд с тестовой базой Booking:

   ```bash
   task up
   ```

3. [PgAdmin](http://localhost:5050)

4. При подключении из pgadmin в хостах прописываем postgres - имя контейнера c postgres, имя базы - demo

## Дополнительная информация

* [Демобаза](https://postgrespro.ru/education/demodb)
* [bookings, статья на хабре](https://habr.com/ru/companies/postgrespro/articles/956096/)
* [PostgreSQL. Профессиональный SQL](https://postgrespro.ru/education/books/advancedsql)
* [Запросы в PostgreSQL. Профессиональный SQL](https://pubgit.postgrespro.ru/pub/advancedsql/)
