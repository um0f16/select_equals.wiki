# Lesson#1
* WHERE  и его использование
* Операторы сравнения
* Операторы логического объединения
* Порядок выполнения

## WHERE и его использование

**WHERE**   
Служит для ограничения выбираемых строк из результирующей выборки (таблицы, или нескольких таблиц)  

> SELECT *|{[DISTINCT] column|expression [alias],...} FROM table [WHERE condition(s)]; 

Замечания по используемой нотации:  
| - обозначает ИЛИ  
{ ... } - обозначает группировку  
[ ... ] - обозначает необязательность в использовании   
, ... - означает перечисление предыдущего элемента столько сколько нужно  

Пример:
```sql
SELECT last_name, salary FROM employees WHERE salary = 1000;
```

## Операторы сравнения
```sql
WHERE condition(s);
```
Операторы сравнения используются для определения ограничений (condition(s)).
Общее правило - ты выбираешь столбцы, по которым хочешь наложить какое-либо ограничение, а дальше с помощью операторов сравнения устанавливаешь ограничение на значение в столбце, тем самым отбирая нужные тебе строки.  
**Важно помнить операторы сравнения работают по-разному для разных типов данных столбцов**

Операторы сравнения бывают следующие:
* =
* !=
* <
* \>
* <=
* \>=
* <>
* IN
* BETWEEN (value) AND (value)
* LIKE
* IS NULL
* IS NOT NULL

### Равенство (=)
**Сравнение числовых столбцов**
```sql
--Пример использования
SELECT last_name, salary FROM employees
WHERE salary = 10000; --работает
SELECT last_name, salary FROM employees
WHERE salary = '10000'; --не работает, числовое поле сравнивается со строкой
```
```sql
--использование арифметики в сравнении
SELECT last_name, salary
FROM employees
WHERE salary/10 = department_id*10;
```
**Сравнение строковых столбцов**
```sql
--Пример использования
SELECT last_name
FROM employees
WHERE job_id='SA_REP';

/*
Коварство регистра
WHERE job_id=SA_REP
WHERE job_id='Sa_Rep'
WHERE job_id='sa_rep'

Использование Конкатенаций
WHERE 'A '||last_name||first_name = 'A King'
WHERE first_name||' '||last_name = last_name||' '||first_name
WHERE 'SA_REP'||'King' = job_id||last_name
WHERE job_id||last_name ='SA_REP'||'King'
*/
```
**Сравнение временных столбцов**
```sql
SELECT employee_id FROM job_history WHERE start_date ='01-JAN-99';
SELECT employee_id FROM job_history WHERE start_date = end_date;
SELECT employee_id FROM job_history WHERE start_date ='01-JAN-2001';
SELECT employee_id FROM job_history WHERE start_date ='01-JAN-01';

SELECT start_date, employee_id
FROM job_history
WHERE start_date + 1 = '25-MAR-06';
```

### Операторы <,\>,<=,>=
```sql
SELECT last_name, salary FROM employees
WHERE salary > 5000;
SELECT last_name, salary FROM employees
WHERE salary < 3000;
SELECT last_name, salary FROM employees
WHERE salary <= 3000;
```

### Операторы !=,<>

### Оператор IN
TBD
### Оператор BETWEEN AND
TBD
### Оператор LIKE
TBD
### Операторы IS NULL, IS NOT NULL
TBD

## Операторы логического объединения
### Оператор AND
TBD
### Оператор OR
TBD
### Оператор NOT
![](https://user-images.githubusercontent.com/7369720/83572094-9e894c00-a531-11ea-84ab-c79a74d20909.png)
### Взаимодействие операторов
![logical operators](https://user-images.githubusercontent.com/7369720/83571290-2cfcce00-a530-11ea-8db5-c095c667c8f3.png)


## Порядок выполнения операторов


![](https://user-images.githubusercontent.com/7369720/83572760-d04ee280-a532-11ea-8307-24136837c5ec.png)