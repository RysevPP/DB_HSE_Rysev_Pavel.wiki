# Таблица "Оценки" - university.assessment  

Сокращения по тексту:
  
**PK** - первичный ключ  
**NN** - не null  
**UQ** - уникальный ключ  
**AI** - автоматическое приращение  
**FK** - внешний ключ  
**1 : 1** - тип связи "один к одному"  
**1 : n** - тип связи "один ко многим"  
**n : m** - тип связи "многие ко многим"  
____

### Атрибуты таблицы **university.assessment**:

**idassessment** - ID номер оценки студента. Задаётся автоматически (AI).  
Тип данных: INT. PK, NN, UQ.  
  
**assessment** - оценка. Задаётся вручную.  
Тип данных: INT.  

**ofset** - зачёт. Задаётся вручную.  
Тип данных: VARCHAR(20).     
  
**date** - дата оценки. Задаётся вручную.  
Тип данных: DATE. NN.  
  
**idstud** - ID номер студента, получившего оценку. Задаётся вручную.  
Тип данных: INT.    
FK_assessment_student -> [university.student.idstud](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.student#таблица-universitystudent). Тип связи: 1 : n. Обновление / удаление: CASCADE / SET NULL.  
  
**idteacher** - ID номер преподавателя, который вёл предмете и поставил оценку. Задаётся вручную.  
Тип данных: INT.    
FK_assessment_teacher -> [university.teacher.idteacher](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.teacher). Тип связи: 1 : n. Обновление / удаление: CASCADE / SET NULL.  

**idsubject** - ID номер предмета, по которому получена оценка. Задаётся вручную.  
Тип данных: INT.   
FK_assessment_subject -> [university.subject.idsubject](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.subject). Тип связи: 1 : n. Обновление / удаление: CASCADE / SET NULL.