# Пакет 02 · SQL снаружи и внутри

**Цель:** перестать бояться SQL и научиться писать запросы, которые ORM не выражает —
агрегаты, оконные функции, `GROUP BY`.

**Ветка:** `packet/02-sql` · **Время:** 6–8 ч

## Теория (3 ч)

- JOIN (INNER/LEFT), `GROUP BY` + `HAVING`, подзапросы, CTE (`WITH`).
- Оконные функции: `ROW_NUMBER()`, `RANK()`, `SUM() OVER (PARTITION BY ...)`.
- [sql-ex.ru](https://sql-ex.ru/) — 30–40 задач, обязательно руками.

## Задачи

- [ ] 1. Подключиться к БД через `psql` в контейнере: `docker exec -it nest-lab-db psql -U lab -d nest_lab`. Написать 5 запросов: топ компаний по числу вакансий, медиана зарплат, вакансии без зарплаты, дубликаты по `company+title`, доля remote.
- [ ] 2. **`GET /api/vacancies/stats`** — агрегат через `prisma.$queryRaw`: `{ total, remoteShare, byCompany: [{ company, count, avgSalaryFrom }] }`. Типизировать результат (`$queryRaw<Row[]>`, не `any`).
- [ ] 3. **`GET /api/vacancies/:id/similar`** — 3 вакансии той же компании с близкой зарплатой (`ABS(salary_from - $1) < 30000`), одним запросом.
- [ ] 4. Разобрать, во что Prisma превращает `findMany` с `include`: включить `DEBUG=prisma:query` и посмотреть SQL.
- [ ] 5. **Эксперимент: инъекция (15 мин).** Сделай заведомо плохой вариант `/stats` с `$queryRawUnsafe`
  и склейкой строки (`... WHERE company = '${company}'`). Попробуй сломать его запросом
  `?company=' OR 1=1 --`. Убедись, что вернулось всё. Перепиши на `Prisma.sql` с `${company}`
  и проверь, что инъекция больше не проходит. В PR это не коммить — пришли вывод в чат.

> Подсказка к п.2: `count(*)` в PostgreSQL — это `bigint`, а `avg(int)` — `numeric`. Подумай,
> что каждый из них станет в JSON после `JSON.stringify` и где это рванёт.

## Критерии приёмки

- [ ] `/stats` не делает N+1: один запрос, а не запрос на каждую компанию
- [ ] `$queryRaw` типизирован, `any` отсутствует
- [ ] Умеешь объяснить, чем `WHERE` отличается от `HAVING`

## Вопросы, на которые умеешь отвечать

- Почему `LEFT JOIN` + условие в `WHERE` превращается в `INNER JOIN` и как этого избежать?
- Что делает `ROW_NUMBER() OVER (PARTITION BY company ORDER BY salary_from DESC)`?
- Чем `$queryRaw` опасен и как параметризовать значения?
