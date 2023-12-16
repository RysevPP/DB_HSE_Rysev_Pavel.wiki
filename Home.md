На страницах проекта представлена БД "Университет", написанная на MySQL при помощи MySQL Workbench 8.0.34.

EER диаграмма БД:
![](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/blob/main/Снимок%20экрана%202023-12-17%20000102.png)
    
БД представляет из себя 7 таблиц (сущностей): "Студенты", "Преподаватели", "Предметы", "Оценки", "Группы", "Факультеты" и "Кафедры", соединённые между собой 10 внешними ключами. 7 из 10 ключей в виде "один ко многим", а 3 в виде "один к одному". Движок БД - InnoDB.   

В таблицах "Студенты" и "Преподаватели" предусмотрена защита от повторного ввода:    
ALTER TABLE university.student ADD unique studindex (name, surname, birthday),       
ALTER TABLE university.teacher ADD unique teachindex (name, surname, birthday).    
В таблице "Оценки" также проверяется корректность ввода оценки:    
ALTER TABLE assessment ADD CONSTRAINT CHECK (assessment BETWEEN 0 AND 6).

### Содержание технического описания     
[Таблица "Студенты"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.student)    
[Таблица "Преподаватели"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.teacher)    
[Таблица "Предметы"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.subject)    
[Таблица "Оценки"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.assessment)   
[Таблица "Группы"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.group)    
[Таблица "Факультеты"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.faculty)    
[Таблица "Кафедры"](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.department)     
[Запросы к БД](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Запросы-к-БД-university)    
