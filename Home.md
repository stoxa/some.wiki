# Этапы поднятия пролижения:

### Создание табы (PosgreSql)

`create table contact(id int, name varchar(255), constraint PK_ID primary key (id))`

**Готовим тестовые данные:**

`CREATE SEQUENCE serial START 1;`

`--Функция которая заполняет таблицу рандомными значениями
Create or replace function fillTestData(counter int) returns int as `
`$$`
`begin`
`while counter>0 loop`
`insert into contact`
`select nextval('serial'), random_string(10);`
`counter:=counter-1;`
`end loop;`
`return 0;`
`end ;`
`$$ language plpgsql;`

`select fillTestData(10000)`

### Параметры запуска:
Заполнить урл и данные по коннекту к БД
`java -jar demo-0.0.1-SNAPSHOT.jar --spring.datasource.url=jdbc:postgresql://localhost:5432/YOURDB --spring.datasource.username=USERNAME --spring.datasource.password=PASSWORD`


### Пример запроса :

`http://localhost:8080/hello/contacts/nameFilter=^r.*$`

**Ответ**

`{`
    `"contacts": [`
        `{`
            `"id": 2288530,`
            `"name": "Vnbu9HbQfv"`
        `},`
        `{`
            `"id": 2288531,`
            `"name": "dLTsSU2Bmm"`
        `},`
        `{`
            `"id": 2288532,`
            `"name": "9Z3Dwn5V3h"`
        `},`
        `{`
            `"id": 2288533,`
            `"name": "aXVCTeT559"`
        `},`
        `{`
            `"id": 2288534,`
            `"name": "0iUTawxc8l"`
        `}`
    `]`
`}`

**Ответ при некорректном указании фильтра(рег выражение не валидно)**
`{`
    `"errText": "incorrect regexp"`
`}`

***

**Пояснения:**
Исходя из структуры БД и поставленной задачи при росте кол-ва записей увеличивается нагрузка на базу. В связи с этим принято решение доставать данные для анализа из базы итерационно (пачками по 1000) и последовательно к какждой пачке применять регулярное выражение переданной в качестве фильтра на вход сервиса




