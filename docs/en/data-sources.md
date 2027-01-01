# Data sources

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/data-sources.md) | [All guides](README.md)

A launcher can read public JSON and CSV over HTTP/HTTPS, local files and permitted custom C# sources. Configure a source in Studio and approve access when starting the exported EXE.

## Configure a source

1. Open a project and choose **Tools → Data sources…**.
2. Click **Add**. Enter the ID, kind and URL or path. The ID is the unique name used in C#.
3. For JSON, enter required fields such as `players=Number`. If the response contains a separate boolean success flag, enter its name in **Success field**. It must be `true`.
4. Click **Save**, then save the project.

![Source configuration and test in Studio](../images/data-transport-http-en.png)

Source dialog in development build `0.1.0-dev`.

| Kind | URL or path | Parameters |
| --- | --- | --- |
| `https-json` / `http-json` | Public project API endpoint | GET. Timeout 1–60 s. Plain HTTP is for public data only. |
| `https-csv` / `http-csv` | Public table endpoint | GET; CSV with a header row. |
| `custom` | C# provider ID | Custom protocol through explicitly approved author code. |
| `local-json` | `status.json` | Relative path inside the directory selected by the user. |
| `local-csv` | `news.csv` | UTF-8, first row contains unique field names. Delimiter `,`, `;` or `tab`. Fields are returned as strings. |

Input data is limited to 1 MiB. Keep API keys and passwords out of URLs. Saved-layout preview receives no source access.

## Example with a local JSON file and a button

Create a test directory outside the project, containing `status.json`:

```json
{"players":12}
```

Add a source named `status`, kind `local-json`, path `status.json`, field `players=Number`. Add a button to a page. Create `src/SourceFeedback.cs` and insert the code. It handles any button that invokes the script and changes its caption.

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

Save the C# file and project, then [build the EXE](code-and-build.md). Start the EXE, choose the test directory and approve the file read. Clicking the button should display `Players: 12`. If permission is refused, it displays `Denied`. Returning `true` suppresses the button's configured action.

## Results and errors

| Outcome | Meaning |
| --- | --- |
| `Success` | Validated data is available |
| `Empty` | Source is empty or the server returned 204 |
| `Denied` | Permission was refused or the path is prohibited |
| `InvalidResponse` | Invalid JSON/CSV, schema, field type or size |
| `Unavailable` | File missing, connection failed or HTTP response unsupported |
| `Timeout` | Read or request exceeded its deadline |

Caller cancellation via `CancellationToken` propagates. [Scalar visual bindings](interactive-controls.md) are available for text, checkbox, slider and progress. Read retries and caching are available. Data submission and account authorization are separate integrations.

## Multiple properties from one source

1. Select the component on the canvas. Open **Bind properties to data** in its properties.
2. Choose a source and a field path. `status.players` means `players` inside the `status` object.
3. Select text, visibility, availability, opacity, color, progress, toggle or slider value. The available properties depend on the component.
4. Choose number, percent, date, time or text format. Set a prefix, suffix, decimal places, multiplier, offset or fallback if needed.
5. Paste a small JSON sample, select **Test value**, assign the binding and save. Sample testing does not connect to the network.

```json
{"players":1234.5,"progress":75,"active":true,"color":"#25C57A"}
```

For example, `players` with a number format and prefix `Players: ` displays `Players: 1,234.5` in English. `progress` updates the bar to 75%. `active` must be a true Boolean, not a string. Colors use HEX. An incompatible value uses the configured fallback; without one, the original appearance or value is restored. A numeric fallback uses the same multiplier and offset.

![Property binding and sample test](../images/typed-binding-en.png)

## Data-driven list, table and chart

Add a list, menu, tabs, table or chart. Open **Dynamic data rows**. Set the source, array path (`rows` or `$` for a root array), label, ID and value fields. Values appear beside list labels, in table cells or on the chart. Chart values must be numeric. Optional equality filtering, sorting direction and a limit of 100 rows are available. IDs should be unique and stable to retain the selected server after a refresh.

```json
{"rows":[{"id":"a","name":"North","count":15,"active":true,"icon":"server"},{"id":"b","name":"South","count":5,"active":true,"icon":"server"}]}
```

| Setting | Example |
| --- | --- |
| Array | `rows` |
| ID | `id` |
| Label | `name` |
| Value | `count` |
| Filter | `active`, `true` |
| Sort | `count`, descending |
| Icon | `icon` field, key `server` |

Choose icons from the local library and assign them to keys manually. Image URLs from responses are never downloaded automatically. The sample test shows the number of rows and first values. The exported launcher reads only authorized sources. For CSV, use `$` and column names.

![Dynamic rows editor](../images/dynamic-rows-en.png)

![Live data in the launcher](../images/typed-data-preview.png)

## Conditional layout

Open **Conditional layout** in the component properties. A rule can check window width, the active language, a request result or an already received typed value of another component. Select a comparison and result: show, hide, change order inside a panel, the panel layout or column count. The first matching rule takes priority; without a match, original layout is used. Hidden elements are removed from automatic panel layout. A missing value is not treated as zero.

Example: on a successful request, hide “Loading”; when progress exceeds 50, show “Ready” and move it to the start of its panel. Width uses pixels, e.g. 640. Language uses a locale such as `ru-RU`. Use a decimal point in numeric values.

![Conditional layout](../images/conditional-layout-en.png)

## Exported launcher languages

1. Open **Launcher languages** in page properties. Add locale codes `ru-RU`, `en-US`, `es-ES`. Choose the default language.
2. Add the key `welcome` and translations `Добро пожаловать`, `Welcome`, `Bienvenido`. Check missing translations and save. Missing translations fall back to the default language, then original text. Studio's own language is independent.
3. Select a heading, button, label or toggle. Open **Link translation** and choose a key. Input placeholders, choice labels and page names can be linked too. User-entered text is not translated.
4. Create a button with **Next language** or **Choose language**, selecting a target locale. Choose a Preview language from page properties without changing the project's default.
5. Save, check Preview, build EXE, and verify switching retains the entered nickname and selected server. New requests use the active locale for number/date formatting.

![Translation table](../images/launcher-languages-en.png)

![Translation key link](../images/translation-link-en.png)

![Launcher in Russian](../images/localized-ru.png)

![The same launcher in Spanish](../images/localized-es.png)

Network connections, real game servers, user authentication and API methods are separate acceptance work. Blueprint variables and actions expand in the next visual logic step.

When a page is copied, internal condition references are remapped to the copied components. An untransferred source leaves the condition inactive. A project template retains the language table, but does not transfer data grants, addresses or secrets. Configure sources again.


## Test a connection before building

Select a source row and click **Test source**. Confirm the endpoint or choose a folder. The actual response, HTTP status, attempts, elapsed time and failure reason are shown. Stop cancels the read. The test saves neither the chosen folder, permission nor payload to the project. It always reads fresh data. The example uses a localhost test server and needs no game.

![Application-level rejection](../images/data-transport-error-en.png)

HTTP 200 means a response was delivered. If the response contains `success: false` or lacks a required field, its values are not used. Example:

```json
{"success": false, "players": 12}
```

This is not a successful result. `Failure` identifies the reason: schema, application rejection, response limit, HTTP status, network or deadline. In C# check `Outcome`, `Failure` and `HttpStatus` before reading `Data`. `Attempts` is the number of attempts, `ElapsedMilliseconds` is the time to read, not ping; `FromCache` and `ReadAtUtc` indicate a fresh cache entry and the original read time.

- Retries: 0–2 extra attempts for transient network failures, 408, 429 or 5xx within a single deadline. Format errors and application rejections are not retried. A server asking for a long delay returns an error instead of endless requests.
- Cache: 0–300 seconds, in memory for the current run. Only validated successful data is cached; expired data is not presented as fresh. Manual tests bypass cache.
- Plain HTTP is not encrypted. Never put passwords, tokens, keys or private data in URLs or project files. Use your own secure server API for accounts and databases rather than shipping database credentials. Authorization and payment actions are separate integrations.
- The response is limited to 1 MiB, JSON depth 32, CSV at most 10,000 rows. Requests use no redirects, automatic cookies or credentials.

## Custom protocol for advanced users (API 1.4)

Create a custom C# source. Enter provider ID `my-provider` as its location, with source ID `custom-status`. Add `src/MyProvider.cs`:

```csharp
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

[LauncherDataProvider("my-provider")]
public sealed class MyProvider : ILauncherDataSourceProvider
{
    public ILauncherDataSource CreateDataSource(string sourceId) => new Source();
    private sealed class Source : ILauncherDataSource
    {
        public Task<LauncherDataResult> ReadAsync(CancellationToken token)
        {
            token.ThrowIfCancellationRequested();
            using var doc = JsonDocument.Parse("{\"players\":12}");
            return Task.FromResult(new LauncherDataResult(
                LauncherDataOutcome.Success, doc.RootElement.Clone()));
        }
    }
}
```

This returns example data. Implement your own protocol inside `ReadAsync`, validate the response and observe cancellation. Use the same `ReadDataAsync("custom-status", token)` or visual binding. The host requires exactly one provider matching the ID and requests permission to execute its code before creating the source. Safe layout Preview does not execute author C#; test the built EXE. This is trusted user code, not a sandbox. A custom protocol is not verified until its author implements and tests it.

## Pick fields without typing a path

1. Open Data sources, select a source and click Test source. A small successful response stays in memory for the currently open project.
2. Click Configure fields. Add required fields or import them from the response. Boolean accepts both true and false; choose an exact true or false type if necessary. The separate success field requires true.
3. Test the source again after changing its schema. Select a canvas component, open its binding and click Pick field from response. Choose a value by type and example; the path fills automatically.
4. For a list, table or chart open automatic data rows. The “…” buttons by paths pick an array and its row fields (ID, label, value, sort and filter). `$` means the root array.
5. Test the example, assign and save. If no tested example is available, paste JSON into the field picker. Opening the editor sends no request. The sample is not written to project files or EXE.

![Required field configuration](../images/data-mapping-schema-en.png)

![Pick a field from an actual response](../images/data-mapping-field-en.png)

![Configured visual binding](../images/data-mapping-binding-en.png)

![List mapping](../images/data-mapping-rows-en.png)

Dotted paths (`status.players`) and slash paths work together. `/news.title` is the exact key `news.title`; `news.title` is the nested field `title` under `news`. Slash and tilde characters in keys are escaped automatically.

## Automatic refresh

In the source row, Auto, s: 0 disables automatic refresh; 5–3600 seconds sets the interval. Only permitted sources used by the active page are refreshed. A source without an automatic interval is not read again by that timer. Leaving a page or closing the window stops its automatic refresh. Manual refresh and initial page load still work. Source cache is respected: for a new request each period, use zero cache or a shorter interval. On failure, configured fallback or error state is used instead of stale data. Safe Preview does not start automatic network refresh. Checked in a standalone EXE on test data, a real five-second timer and independent static source.


## Accounts and requests to your own site (SDK 1.5)

The launcher owner's server verifies the username and password and issues a limited token. Studio does not connect a public launcher directly to a database with administrator credentials. Use the author's own HTTPS service; never put server secrets in the project.

| Action | Method | Example path |
|---|---|---|
| Sign in | POST | /login |
| Register | POST | /register |
| Recover password | POST | /recover |
| Profile | GET | /profile |
| Refresh session | POST | /refresh |
| Sign out | POST or DELETE | /logout |

1. Add username and password input controls. Set the second control to Password.
2. Open Service and account setup, specify the HTTPS origin and add an operation.
3. Select an action, method, path, optional success field and the response fields permitted for display. Map request fields to controls. A password cannot be a constant.
4. Select Test service. Use test data only. Mutating requests require separate confirmation. The test session is not saved. Match JSON field names to the server's documentation.
5. Select Service operation for a button and choose the operation. For the profile, add an Account operation result source with the operation ID, then bind /display to a text control. The account-session source exposes sign-in state.
6. In Blueprint select Execute service operation and connect the success and failure branches. The C# SDK uses the same contract.

![Service setup](../images/service-setup-en.png)

![Operation fields](../images/service-operation-en.png)

![Service test](../images/service-test-en.png)

![Blueprint](../images/service-blueprint-en.png)

![Profile in the standalone test EXE](../images/service-launcher-en.png)

Example login response: `{"success":true,"access_token":"<server value>","refresh_token":"<server value>","expires_in":600,"display":"Player"}`. Token field names are configurable. Only selected, non-secret response fields are available to controls. Sessions expire and local session state is removed on sign-out. When the player consents to remembering sign-in, Windows protects the session for the current user. Handle denial, expiration or errors explicitly.

Advanced C# example:

```csharp
if (context is ILauncherServiceRequests service)
{
    var result = await service.ExecuteConfiguredServiceAsync("profile", cancellationToken);
    if (result.Outcome == LauncherServiceOutcome.Success)
    {
        // Display permitted result fields.
    }
}
```

Safe Preview does not perform account requests. The standalone EXE was checked with an isolated test service; test the owner's real site separately. HTTP 401 requires sign-in, 403 means access denied, 429 means rate-limited. Never retry a state-changing request automatically: the service may have accepted it before the response was lost.


## Site news and request history

RSS and Atom are feed addresses a site publishes for news. The launcher reads a feed as a list. A JSON source can also provide an array of articles.

1. Under Data sources add RSS/Atom (HTTPS) and enter the feed URL. Choose HTTP only for public information; data is unencrypted.
2. Select Test and inspect the response.
3. Add a list to a page, open dynamic rows, select the source, then Fill news card fields. RSS/Atom fills /items, /id, /title, /description, /date, /image and /link. For JSON, choose your own fields.
4. Enable news cards. Configure sorting, filtering, row limit and empty/error text.
5. If images are needed, specify their HTTPS origin (e.g. https://example.invalid/). The player must permit downloads from that origin. PNG and JPEG have size limits; unavailable and unsupported images leave an empty placeholder. Links open in a browser after a click and confirmation.
6. Set an automatic refresh interval or add a Refresh data button. Successful refreshes reflect changed and removed articles. Failed requests show an error, not old content presented as fresh.

![Feed test](../images/news-source-en.png)

![Card setup](../images/news-rows-en.png)

![Standalone launcher: initial news](../images/news-launcher-initial-en.png)

![Standalone launcher: updated news](../images/news-launcher-updated-en.png)

### WebSocket

Select WSS to receive a message from an owned server. The address must supply JSON text. The launcher opens the permitted connection, reads one bounded message, closes it and validates the schema. This is not a permanent background subscription. Unencrypted WS is intended only for public test data and has a separate warning. C# and Blueprint use the same source.

### Request history

Request history shows only this project's actions: source, service origin without full path or parameters, GET/WS or account action, UTC time, outcome, HTTP status, attempts, cache, elapsed time and received bytes when available. It contains no passwords, tokens, request or response bodies. Up to 100 recent records are held in current-session memory. Add a Request history button in a launcher if desired.

![Studio test history](../images/news-journal-en.png)

![Standalone request history](../images/news-launcher-journal-en.png)

Verified: owned loopback RSS feed, article insertion/edit/removal, WSS/WS configuration, local unencrypted WebSocket connection, safe Preview, standalone EXEs. Test the owner's live site and images separately. The size field shows actual read bytes when available; cached and 304 responses are not represented as a new transfer.


## Package progress (SDK 1.6)

Package transfer progress source at location current exposes percentage, throughput, time, relative file name and success indicators. [Configure game files](tools.md).

![File status](../images/package-launcher-ready-en.png)

## Checkout through your own backend

Available only after configuring an authenticated HTTPS account service. Studio does not become a payment provider, store card details or charge money. Live payments require a separate provider integration.

1. Configure a sign-in operation in your account service.
2. Open Launcher checkout and enable it. Enter the provider name and exact permitted HTTPS checkout origins. The YooKassa example supplies addresses only; your contract and secrets stay on your backend.
3. Enter paths on your API, e.g. `/payments/create` and `/payments/status`. Select Generate two operations from contract.
4. Add an offer: ID `coins`, name "100 coins", amount 100.00, currency RUB. Fraction digits are automatic (RUB — 2, JPY — 0, KWD — 3). Unsupported codes are rejected. A listed code does not imply a provider supports that currency. Your backend determines the price by ID.
5. On the payment button, add the Open checkout Blueprint node and pass text `coins`. Success means checkout is available, not that money was received.
6. On another button add Check payment with the same ID. Only `Succeeded` means the backend confirmed the payment. Credit funds only on the backend. Handle cancellation, refund, pending and error separately.

| API request | Input | Response |
|---|---|---|
| POST /payments/create | offer_id, request_id | ok, offer_id, order_id, account_ref, amount_minor, currency, status, checkout_url |
| POST /payments/status (or GET) | order_id | ok, offer_id, order_id, account_ref, amount_minor, currency, status |

Both requests require a valid account session. `amount_minor` is the integer minor-unit amount (kopecks for RUB). `request_id` is the idempotency key; the same key returns the same order. `status` is pending, succeeded, canceled, failed or refunded. Open checkout only at an explicitly permitted HTTPS origin. A checkout link is not proof of payment.

The backend must verify account ownership, fixed price, currency, provider status and protected exactly-once crediting. Never put API keys, card details or secrets in a project/EXE. On a network failure, retry the same check, do not credit funds. When the player signs out or signs in again, the in-memory attempt becomes unavailable. Use a separate author API for order history and recovery after restart.

C# uses the same contract:
```csharp
if (context is ILauncherPayments payments)
{
    var opened = await payments.BeginCheckoutAsync("coins", cancellationToken);
    // CheckoutReady: checkout opened; no payment confirmed.
    var status = await payments.CheckPaymentAsync("coins", cancellationToken);
    // Succeeded: backend confirmed payment. Only the backend credits funds.
}
```

[YooKassa documentation](https://yookassa.ru/developers/payment-acceptance/getting-started/quick-start) and [payment notifications](https://yookassa.ru/developers/using-api/webhooks). Use a test merchant and verify payments with the provider API on the backend; do not trust a notification without reconciliation. Ordinary Preview cannot initiate an actual checkout.

![Checkout setup](../images/hosted-checkout-en.png)

![Unauthenticated test result: checkout unavailable](../images/hosted-checkout-exe.png)

Confirm currency availability with the provider. [ISO 4217 reference (SIX)](https://www.six-group.com/en/products-services/financial-information/market-reference-data/data-standards.html?printout=1).
