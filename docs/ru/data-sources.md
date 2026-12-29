# Источники данных

Автор проекта: chel38.

Версия: 0.1.0-dev, сборка разработки. Публичный релиз пока отсутствует. [Состояние возможностей](features.md).

[English](../en/data-sources.md) | [Все разделы](README.md)

Лаунчер может читать JSON по HTTPS, локальный JSON и CSV. Источник задаётся в Studio, а пользователь разрешает доступ при запуске готового EXE.

## Настройка

1. Открыть проект и выбрать **Инструменты → Источники данных…**.
2. Нажать **Добавить**. Заполните ID, тип и адрес или путь. ID — уникальное имя для обращения из C#.
3. Для JSON укажите обязательные поля, например `players=Number`. Если ответ содержит отдельный булев признак успешности, укажите имя в колонке **Поле успеха**. Значение должно быть `true`.
4. Нажать **Сохранить**, затем сохранить проект.

![Настройка локального JSON в Studio](../images/data-sources-ru.png)

Диалог источников в проверочной сборке `0.1.0-dev`.

| Тип | Адрес или путь | Параметры |
| --- | --- | --- |
| `https-json` | Например, HTTPS-адрес API проекта | GET. Тайм-аут 1–60 с. Для JSON-объекта или массива объектов. |
| `local-json` | `status.json` | Относительный путь внутри каталога, который выберет пользователь. |
| `local-csv` | `news.csv` | UTF-8, первая строка — уникальные имена полей. Разделитель `,`, `;` или `tab`. Поля возвращаются строками. |

Размер входных данных — до 1 МиБ. Не сохраняйте ключи API или пароли в адресе. Предпросмотр макета не получает доступ к источникам.

## Пример с локальным JSON и кнопкой

Создать тестовый каталог вне проекта и файл `status.json` с содержимым:

```json
{"players":12}
```

Добавить источник `status`, тип `local-json`, путь `status.json`, поле `players=Number`. На странице создайте кнопку. Создать `src/SourceFeedback.cs` и вставьте код. Он обработает любую кнопку, которая вызывает сценарий, и изменит её подпись.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class SourceFeedback : ILauncherScript, ILauncherButtonHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;

    public async Task<bool> OnButtonAsync(ILauncherContext context,
        string pageId, string componentId, CancellationToken token)
    {
        if (context is not ILauncherDataSources sources) return false;
        var result = await sources.ReadDataAsync("status", token);
        string label = result.Outcome == LauncherDataOutcome.Success &&
            result.Data is { } data && data.TryGetProperty("players", out var players) &&
            players.TryGetInt32(out int count)
            ? $"Players: {count}" : result.Outcome.ToString();
        await context.SetComponentTextAsync(pageId, componentId, label, token);
        return true;
    }
}
```

Сохранить C# и проект, затем [соберите EXE](code-and-build.md). Запустить EXE, выбрать тестовый каталог и подтвердите чтение файла. По клику кнопка должна показать `Players: 12`. При отказе в доступе — `Denied`. Возврат `true` отменяет обычное действие этой кнопки.

## Результаты и ошибки

| Статус | Что означает |
| --- | --- |
| `Success` | Получены данные, прошедшие проверку |
| `Empty` | Источник пуст или сервер вернул 204 |
| `Denied` | Доступ не разрешён или путь запрещён |
| `InvalidResponse` | Неверный JSON/CSV, схема, тип поля или превышен лимит |
| `Unavailable` | Файл отсутствует, сетевое соединение не удалось или HTTP-ответ не поддерживается |
| `Timeout` | Истёк срок HTTPS-запроса |

Отмена через `CancellationToken` передаётся вызывающему коду. [Визуальные скалярные привязки](interactive-controls.md) доступны для текста, флажка, ползунка и индикатора. Динамические списки, кэширование и другие REST-методы пока в разработке.
