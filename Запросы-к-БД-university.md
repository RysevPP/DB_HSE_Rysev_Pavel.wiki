# Список выполненных запросов к БД university    

1. **Вывести список студентов по определённому предмету**:    
Запрос:     
SELECT student.name AS student   
FROM student    
JOIN assessment ON student.idstud = assessment.idstud    
JOIN subject ON assessment.idsubject = subject.idsubject     
WHERE subject.name = mathematics       

2. **Вывести список предметов, которые преподаёт конкретный
преподаватель**:         
Запрос:          
SELECT subject.name AS subject   
FROM subject   
JOIN teacher ON subject.idteacher = teacher.idteacher   
WHERE teacher.name = 'Иванов И.И'    
      
      
**Страница находится в разработке и дополняется...**