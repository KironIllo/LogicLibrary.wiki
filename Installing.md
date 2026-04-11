# Установка пакета

Для начала необходимо добавить источник (вместо github можно написать свое название)

    dotnet nuget add source --store-password-in-clear-text --name github https://nuget.pkg.github.com/KironIllo/index.json
***
Дальше можно добавить библиотеку

    dotnet add package KirillOst.LogicLibrary

Получение в проекте через

    using LogicLib;
    LogicClass logicClass = new LogicClass();