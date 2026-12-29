# Игровые платформы

Автор проекта: chel38.

Версия: 0.1.0-dev, сборка разработки. Публичный релиз пока отсутствует. [Состояние возможностей](features.md).

[English](../en/platforms.md) | [Все разделы](README.md)

Профиль платформы задаёт клиент, обязательные файлы и аргументы. У каждого проекта может быть несколько профилей. Путь к установленному клиенту выбирается пользователем готового EXE.

## Настроить профиль

1. Открыть **Инструменты → Игровые платформы…**.
2. Нажать **Добавить** для своего клиента или **Шаблон SA-MP** для стандартного набора параметров.
3. Заполните строку и сохранить окно, затем сохранить проект.

![Игровые профили Studio](../images/platform-profiles-ru.png)

Профиль SA-MP из проверочной сборки `0.1.0-dev`.

| Поле | Пример и назначение |
| --- | --- |
| ID | `samp`, уникальное имя для C# |
| Название, версия | `SA-MP`, `0.3.7`. Версия — объявленные метаданные профиля. |
| EXE | `samp.exe`, относительный путь к клиенту |
| Файлы | `["gta_sa.exe","samp.dll"]`, обязательные относительные пути в JSON |
| Аргументы | `["{endpoint}","-n","{nickname}"]`, каждый элемент передаётся отдельно |
| Протокол | `none` для запуска без сетевого запроса, `samp` для UDP-статуса SA-MP |
| Правило ника | `generic` до 64 символов без управляющих символов или `samp` для стандартного ника SA-MP |
| Тайм-аут | 1–60 секунд для запроса статуса |

Переменные аргументов: `{host}` — IP/домен, `{port}` — порт, `{endpoint}` — адрес с портом, `{nickname}` — ник. Используйте JSON-массив строк, включая `[]`, когда аргументы или дополнительные файлы не нужны. Известные командные интерпретаторы запрещены.

## Проверка запуска без игры

Для учебной проверки создайте профиль `fixture`, укажите EXE `where.exe`, файлы `[]`, аргументы `["/?"]`, протокол `none`, правило ника `generic`. Это системная программа Windows, игра не требуется. Создать кнопку и файл `src/PlatformFeedback.cs`:

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class PlatformFeedback : ILauncherScript, ILauncherButtonHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;

    public async Task<bool> OnButtonAsync(ILauncherContext context,
        string pageId, string componentId, CancellationToken token)
    {
        if (context is not ILauncherPlatforms platforms) return false;
        var endpoint = new PlatformEndpoint("127.0.0.1", 7777);
        var result = await platforms.LaunchPlatformAsync("fixture",
            new PlatformLaunchRequest(endpoint, "Player_1"), token);
        await context.SetComponentTextAsync(pageId, componentId, result.ToString(), token);
        return true;
    }
}
```

[Соберите EXE](code-and-build.md), запустите и выбрать каталог системной программы (обычно `C:\Windows\System32`). Кликните кнопку и проверить показанные EXE и аргументы. Только после подтверждения запустится `where.exe`. Кнопка покажет `Success` при успешном старте или `Denied` при отказе. Сценарий обрабатывает каждую кнопку, поэтому использовать отдельный тестовый макет.

## Запрос статуса

В сценарии с ID профиля `samp` и протоколом `samp` вызовите `QueryPlatformAsync("samp", new PlatformEndpoint(host, port), token)`. Запрос требует отдельного разрешения при запуске. Результат `Success` содержит имя сервера, число игроков и вместимость в `Status`. При истечении времени возвращается `Timeout`, при отказе — `Denied`, при некорректном вводе — `InvalidRequest`, при другом сбое — `Failed`.

`LaunchPlatformAsync` проверяет необходимые файлы и подтверждает каждый запуск. `Success` означает старт процесса. Поддержка других протоколов, привязка профиля к визуальному действию кнопки и проверка реальных игровых клиентов ещё в разработке. [Источники данных](data-sources.md) можно использовать для конфигурируемых HTTPS/JSON и CSV.
