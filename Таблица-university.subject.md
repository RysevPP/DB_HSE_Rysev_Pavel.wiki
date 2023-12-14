# Таблица "Предметы" - university.subject    
  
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

### Атрибуты таблицы **university.subject**:

**idsubject** - ID предмета. Задаётся автоматически (AI).  
Тип данных: INT. PK, NN, UQ.    
    
**name** - название предмета. Задаётся вручную.  
Тип данных: VARCHAR(150). NN.     
  
**category** - категория предмета. Задаётся вручную.    
Тип данных: VARCHAR(64). NN.      
  
**idteacher** - ID преподавателя. Задаётся вручную.  
Тип данных: INT.     
FK_subject_teacher -> [university.teacher.idteacher](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.teacher). Тип связи: 1 : 1. Обновление / удаление: CASCADE / SET NULL.  