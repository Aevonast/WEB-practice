# Запросы и ответы Postman CLI

Результаты запуска 12 декабря 2026 года. В ответе ЦБ показаны строки для USD и EUR.

## Запросы из задания

### Курсы ЦБ. 14 января 2025

```http
GET https://www.cbr.ru/scripts/XML_daily.asp?date_req=14/01/2025
```

**200 OK**

```text
<ValCurs Date="14.01.2025" name="Foreign Currency Market">
  <Valute ID="R01235">
    <NumCode>840</NumCode>
    <CharCode>USD</CharCode>
    <Nominal>1</Nominal>
    <Name>Доллар США</Name>
    <Value>102,7081</Value>
    <VunitRate>102,7081</VunitRate>
  </Valute>
  <Valute ID="R01239">
    <NumCode>978</NumCode>
    <CharCode>EUR</CharCode>
    <Nominal>1</Nominal>
    <Name>Евро</Name>
    <Value>104,8556</Value>
    <VunitRate>104,8556</VunitRate>
  </Valute>
</ValCurs>
```

### Создать сотрудника Alex Practice

```http
POST https://dummy.restapiexample.com/api/v1/create

{
  "name": "Alex Practice",
  "salary": "55000",
  "age": "24"
}
```

**302 Found**

```text
Location: https://dummy.restapiexample.com/cgi-sys/suspendedpage.cgi
```

### Создать сотрудника Nina Practice

```http
POST https://dummy.restapiexample.com/api/v1/create

{
  "name": "Nina Practice",
  "salary": "68000",
  "age": "28"
}
```

**302 Found**

```text
Location: https://dummy.restapiexample.com/cgi-sys/suspendedpage.cgi
```

### Получить список сотрудников

```http
GET https://dummy.restapiexample.com/api/v1/employees
```

**302 Found**

```text
Location: https://dummy.restapiexample.com/cgi-sys/suspendedpage.cgi
```

## Повторение сценария на DummyJSON

### Создать пользователя Alex Practice

```http
POST https://dummyjson.com/users/add

{
  "firstName": "Alex",
  "lastName": "Practice",
  "age": 24
}
```

**201 Created**

```text
{
  "id": 209,
  "firstName": "Alex",
  "lastName": "Practice",
  "age": 24
}
```

### Создать пользователя Nina Practice

```http
POST https://dummyjson.com/users/add

{
  "firstName": "Nina",
  "lastName": "Practice",
  "age": 28
}
```

**201 Created**

```text
{
  "id": 209,
  "firstName": "Nina",
  "lastName": "Practice",
  "age": 28
}
```

### Получить список пользователей

```http
GET https://dummyjson.com/users?limit=5&select=id,firstName,lastName,age
```

**200 OK**

```text
{
  "users": [
    {
      "id": 1,
      "firstName": "Emily",
      "lastName": "Johnson",
      "age": 29
    },
    {
      "id": 2,
      "firstName": "Michael",
      "lastName": "Williams",
      "age": 36
    },
    {
      "id": 3,
      "firstName": "Sophia",
      "lastName": "Brown",
      "age": 43
    },
    {
      "id": 4,
      "firstName": "James",
      "lastName": "Davis",
      "age": 46
    },
    {
      "id": 5,
      "firstName": "Emma",
      "lastName": "Miller",
      "age": 31
    }
  ],
  "total": 208,
  "skip": 0,
  "limit": 5
}
```
