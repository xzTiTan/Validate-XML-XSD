# Validate-XML-XSD

Windows-приложение для проверки XML-документов по схемам XSD.

Личный проект для практических задач и обмена инструментами с сообществом. Автономная сборка одним EXE запланирована; готовая portable-версия пока не опубликована.

## Как пользоваться

1. Выбрать XML-файл кнопкой **Open File XML**.
2. Выбрать схему кнопкой **Open File XSD**.
3. Нажать **Validate**. Результат проверки появится в журнале и отдельном окне сообщения.

Внешний вид текущей версии:

<img width="504" height="328" alt="Окно Validate-XML-XSD" src="https://github.com/user-attachments/assets/a12690d1-1b7a-44ff-b3a7-a13920263a94" />

## Исходники и сборка

Приложение написано на C# с Windows Forms и использует .NET 8. Проект находится в `WinFormsApp1/Validate_XML_XSD.csproj`.

Для разработки и сборки на Windows нужен .NET 8 SDK:

```powershell
dotnet build .\Validate_XML_XSD.sln -c Release
dotnet run --project .\WinFormsApp1\Validate_XML_XSD.csproj
```

## Ближайшая доработка

- Явно показывать выбранные XML и XSD; при отмене диалога сохранять прежний выбор.
- Сделать сообщения о результате короче и удобнее для чтения.
- Выпускать автономный EXE, запускаемый без отдельной установки .NET.

Проверка соответствия XML схеме не заменяет проверку бизнес-правил документа.

## Другие скриншоты текущей версии

[Выбор файлов](https://github.com/user-attachments/assets/6401d576-6615-4018-ad8f-083afcc72ab0) · [Результат проверки](https://github.com/user-attachments/assets/6443d828-b7a9-4637-8f7a-1f907c2b5d42) · [Пример 4](https://github.com/user-attachments/assets/7b118cff-cff2-4767-9549-76166514ab89) · [Пример 5](https://github.com/user-attachments/assets/d1737e00-c56b-4ade-abac-65b47ec4b9e5) · [Пример 6](https://github.com/user-attachments/assets/d0e1280c-c655-4ff4-a974-5b8aca6dad21)