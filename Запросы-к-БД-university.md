# Список выполненных запросов к БД university    

1. **Вывести список студентов по определённому предмету**:    
Запрос:     
SELECT student.name AS student   
FROM student    
JOIN assessment ON student.idstud = assessment.idstud    
JOIN subject ON assessment.idsubject = subject.idsubject     
WHERE subject.name = mathematics;       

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
    
6.  


 
      
**Страница находится в разработке и дополняется...**