# Список выполненных запросов к БД university    

1. **Вывести список студентов по определённому предмету**:    
Запрос:     
SELECT student.name AS student   
FROM student    
JOIN assessment ON student.idstud = assessment.idstud    
JOIN subject ON assessment.idsubject = subject.idsubject     
WHERE subject.name = "Математика";       

2. **Вывести список предметов, которые преподаёт конкретный
преподаватель**:         
Запрос:          
SELECT subject.name AS subject   
FROM subject   
JOIN teacher ON subject.idteacher = teacher.idteacher   
WHERE teacher.name = 'Иванов И.И';  
    
3. **Вывести средний балл студента по всем предметам**:   
Запрос:    
SELECT student.idstud, student.name, student.surname, AVG(assessment.assessment) AS grade   
FROM student   
JOIN assessment ON student.udstud = assessment.idstud   
GROUP BY student.idstud, student.name, student.surname;   
    
4. **Вывести рейтинг преподавателей по средней оценке**:   
Запрос:   
SELECT teacher.idteacher, teacher.name, teacher.surname, AVG(assessment.assessment) AS grade   
FROM teacher   
JOIN subject ON teacher.idteacher = subject.idteacher   
JOIN assessment ON subject.idsubject = assessment.idsubject   
GROUP BY teacher.idteacher, teacher.name, teacher.surname   
ORDER BY grade DESC;   

5. **Вывести преподавателей, которые преподавали более 3 предметов за последний год**:    
Запрос:    
SELECT teacher.idteacher, teacher.name, teacher.surname, COUNT(DISTINCT assessment.idsubject) AS count   
FROM teacher   
JOIN subject ON teacher.idteacher = subject.idteacher   
JOIN assessment ON subject.idsubject = assessment.idsubject   
WHERE YEAR(assessment.date) = YEAR(CURDATE() - 1)   
GROUP BY teacher.idteacher, teacher.name, teacher.surname   
HAVING count > 3;  
    
6. **Определить предметы, по которым больше всего 2 в текущем семестре**:   
Запрос:   
SELECT subject.idsubject, subject.name AS sname, COUNT (CASE WHEN assessment.assessment = 2 THEN 1 ELSE NULL END) AS counts    
FROM subject   
JOIN assessment ON subject.idsubject = assessment.idsubject   
WHERE YEAR(assessment.date) = YEAR(CURDATE()) AND MONTH(assessment.date) = MONTH(CURDATE())   
GROUP BY   
subject.idsubject, sname   
ORDER BY counts DESC LIMIT 5;   
   
7. **Возможность определить группы, в которых средний балл выше, чем в других по аналогичным предметам**:   
Запрос:   
SELECT group.idgroup, group.number, AVG(assessment.assessment) AS grade   
FROM group   
JOIN student ON group.idgroup = student.idgroup   
JOIN assessment ON student.idstud = assessment.idstud   
JOIN subject ON assessment.idsubject = subject.idsubject   
GROUP BY group.idgroup, group.number   
ORDER BY grade DESC;   
   
8. **Вставка записи о новом студенте с его личной информацией**:   
Запрос:   
INSERT INTO student(idstud, name, surname, patronymic, birthday, tel, email, idgroup, idfaculty, zip, region, city, street_house) VALUES (15, "Рысев", "Павел", "Петрович", "1988-06-03", "89261111111", "pavel.r@gmail.com", 2, 1, "121456", "Владимирская обл.", "Владимир", "ул. Высоцкого, д. 25");   
   
9. **Обновление контактной информации преподавателя**:   
Запрос:   
UPDATE teacher   
SET email = "edu.petrov@hse.edu", tel = "89171111111"   
WHERE idteacher = 5;   
   
10. **Вставка новой записи об оценке**:   
Запрос:   
INSERT INTO assessment (assessment, date, idstud, idteacher, idsubject) VALUES (5, "2023-11-12", 2, 3, 1);    
    
11. **Удаление записи о предмете**:   
Запрос:   
DELETE FROM subject WHERE idsubject = 11;   
   
    
    
**Страница дополняется...**