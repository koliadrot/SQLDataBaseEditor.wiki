Реализация работы с таблицами в .NET Framework-4.7.2 + WinForms с базой данных SQL.

### Порядок настройки:
1. Скачиваем проект, собираем в VisualStudio;

![image](https://github.com/koliadrot/SQLDataBaseEditor/assets/31155244/2a8bda60-fd5f-4741-9ec1-7730ba95ddd8)

2. Переходим в корневую папку скаченного проекта и идем в папку сборки Your_Path_To_Project\bin\(Debug или Release);
3. **Обязательно** добавляем конфигурационный файл [DataBaseConfigs](https://github.com/koliadrot/SQLDataBaseEditor/blob/master/DataBaseConfigs.json);
4. Редактируем необходимые под собственную таблицу:
   - Id - название таблицы;
   - RootPath - корневой путь до данных;
   - Table - имя таблицы как в SQL базе данных (dbo. не требуется);
   ![image](https://github.com/koliadrot/SQLDataBaseEditor/assets/31155244/b3e97c8f-cf4e-4843-bdb2-8ef4d668b7a3)
   - DataBaseSettings - Настройки подключения к базе данных SQL;
   - Entries - данные столбцов таблицы;

Тестирование проводилось на локальной MS SQL.
**ВАЖНО**:Настроить в файле **DataBaseConfigs** параметр `DataBaseSettings` в соответствии с своей базой данных.
[TableEditor.zip](https://github.com/koliadrot/SQLDataBaseEditor/files/11693288/TableEditor.zip)

### Скриншоты

![image](https://github.com/koliadrot/SQLDataBaseEditor/assets/31155244/14d39664-e5fc-47c4-917e-08a3675dcf55)

![image](https://github.com/koliadrot/SQLDataBaseEditor/assets/31155244/b53d21a5-c92e-4b53-a9c7-502d6816a401)

![image](https://github.com/koliadrot/SQLDataBaseEditor/assets/31155244/1c8bfb26-d29c-44d2-af70-b9d538399d73)





