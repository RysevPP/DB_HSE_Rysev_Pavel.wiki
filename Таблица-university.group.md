# Таблица "Группы" - university.group   
  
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

### Атрибуты таблицы **university.group**:

**idgroup** - ID группы. Задаётся автоматически (AI).  
Тип данных: INT. PK, NN, UQ.    
    
**number** - номер группы. Задаётся вручную.  
Тип данных: VARCHAR(45). NN, UQ.  
  
**yearadmission** - дата начала учёбы. Задаётся вручную.    
Тип данных: DATE. NN.   
  
**idelder** - ID старосты. Задаётся вручную.  
Тип данных: INT.  
FK_group_student -> [university.student.idstud](https://github.com/RysevPP/DB_HSE_Rysev_Pavel/wiki/Таблица-university.student). Тип связи: 1 : 1. Обновление / удаление: CASCADE / SET NULL.  

**direction** - направление подготовки. Задаётся вручную.  
Тип данных: VARCHAR(45). NN.  

**specialization** - специальность. Задаётся вручную.  
Тип данных: VARCHAR(100). NN.  