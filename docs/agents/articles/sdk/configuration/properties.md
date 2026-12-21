# Read and test application properties

Use `io.fluxzero.sdk.configuration.ApplicationProperties` in the handler that needs a deployment value. This
keeps the application's source precedence, placeholders, decryption and fixture overrides together. Do not add a
settings bean or a property utility per feature.

```java
String endpoint = ApplicationProperties.requireProperty("partner.receipt-url");
String caption = ApplicationProperties.getProperty("shop.caption", "My shop");
int maxItems = ApplicationProperties.getIntegerProperty("shop.max-items", 50);
```

`partner.receipt-url` can be supplied as `PARTNER_RECEIPT_URL`. The order of sources is in
`/docs/sdk/configuration`; SDK-owned names are in `/docs/sdk/configuration/property-names`.

## Validate where the value is used

`requireProperty` rejects an absent property, not an empty string. A default is also used only when a property is
absent. Reject blank text where it is invalid and parse durations, numbers or URLs before performing the operation.
A complete request URL and a base URL to which paths are appended have different contracts: the latter must not
contain a query or fragment. Keep that validation at the integration boundary that owns the URL.

<a id="inject-typed-settings"></a>

Read configuration from the active application in the local integration command or query; see
`/docs/sdk/manuals/web-requests`. Do not cache it in a process-global static field, which can mix applications and
bypass fixture overrides. A builder/configuration component must read its explicitly configured `PropertySource`
instead of another active application's source. Validate required configuration during bootstrap when the
application must refuse to start with invalid settings.

Do not read properties from `@Apply`. Model reconstruction must use the recorded input, not today's configuration.
If configuration determines a domain value, resolve that value before sending the command and record it in the
payload. Credentials stay in the integration boundary; they do not belong in domain payloads.

## Override the property in a behavior test

Supply the property on the fixture and invoke the real local integration command with JSON. Register an HTTP
stub at the configured URL and assert the resulting request and response. This proves that the operation uses the
property; a direct test of a settings constructor would not prove that connection.

```java
TestFixture.create(new PartnerStub())
        .withProperty("partner.receipt-url", "https://partner.test/receipts")
        .whenCommand("/receipts/send.json")
        .expectWebRequest(request -> request.getUrl().equals("https://partner.test/receipts"));
```

`PartnerStub` follows `/docs/sdk/testing/http-stubs`. Give independent tests for missing, blank and malformed
required values. Keep all other inputs valid so each test proves its intended rejection.

`withProperty(name, value)` is fixture-scoped and wins over ordinary sources. Values are converted with
`toString()`. Passing `null` removes the override; it may reveal a lower-priority source and does not force the
property to be absent.

## Shared module defaults

All classpath `application.properties` resources are merged. Shared defaults can live in a common module.
Conflicting keys depend on class-loader order and cause a warning; intentional overrides belong in a higher
priority source. A custom uber-JAR must merge overlapping property resources itself. Spring cannot recover a
resource discarded during packaging. Verify the packaged application's configuration when it depends on several
modules' defaults.

Feature-specific semantics stay with the feature: `/docs/sdk/entities/intercept-apply` describes current-input
checks, and `/docs/sdk/operations/search-maintenance` describes collection-value indexes and their override.
