# FleetFlow Android SDK

The FleetFlow Android SDK gives you a native Kotlin client for authentication, API requests, realtime messaging, and diagnostics in one package.

Use this SDK when you want to integrate FleetFlow features directly in your Android app without manually building OAuth flows, request signing, or websocket handling.

## Before you jump in

Have these ready:

- OAuth client ID
- Redirect URI configured for your Android app
- FleetFlow API key (when needed for your use case)

## Installation

The Android SDK is published to Maven Central. If your project does not already include Maven Central, add it like so:

```kotlin
repositories {
    google()
    mavenCentral()
}
```

Add the FleetFlow SDK to your app module:

```kotlin
dependencies {
    implementation("io.fleetflow:fleetflow-android-sdk:{VERSION}")
}
```

## Custom authentication URL

Pass the optional `authenticationURL` origin to use a verified FleetFlow custom authentication domain. Use an HTTP(S) origin without a path, query, fragment, or credentials; a trailing slash is accepted. Omit it (or pass `nil`/`null`) to keep the default authentication host.

```kotlin
FleetFlow.shared(context).configure(
    baseURL = "fleetflow.io",
    clientID = "your-client-id",
    redirectURI = "your-app://auth-callback",
    authenticationURL = "https://auth.example.com"
)
```

The SDK saves this setting across launches and uses it for hosted login, native authentication, token exchange, and token refresh. API hosts and the OAuth issuer/audience remain derived from `baseURL`, so changing the authentication origin preserves existing tokens.

## Authentication

Use the activity-based overload for FleetFlow's hosted OAuth experience:

```kotlin
FleetFlow.shared(context).login(activity)
```

To open the hosted flow with Google or Apple already selected, use the
provider-specific overload. The provider exchange and verified-email account
linking remain on FleetFlow's authentication service:

```kotlin
val fleetFlow = FleetFlow.shared(context)
fleetFlow.login(activity, SocialLoginProvider.GOOGLE)
fleetFlow.login(activity, SocialLoginProvider.APPLE)
```

The hosted flow runs in a regular Custom Tab, so provider SSO and the hosted
page's **Last used** indicator can carry across login attempts. When the
authorization server or provider returns an OAuth error (for example
`access_denied`), `login` throws an `APIError` whose message is the
`error_description` (or the `error` code when no description is sent).

Apps can also present a native email-code UI. The SDK completes OAuth with
authorization code + PKCE and securely stores the resulting session:

```kotlin
val fleetFlow = FleetFlow.shared(context)
fleetFlow.sendLoginCode(email)
fleetFlow.login(email, oneTimeCode = code)
```

The native flow uses the authentication methods and organization boundary of
the configured OAuth client. It does not expose or store a password in the app.

Check which in-app methods an email can use before showing UI:

```kotlin
val methods = fleetFlow.loginMethods(email)
// methods.email, methods.passkey, methods.passkeyRegistration
```

### Provider-token sign-in (Google, Apple)

Obtain the provider's ID token in your app (for example Google via Credential
Manager's `GetGoogleIdOption` / Sign in with Google) and hand it to the SDK. FleetFlow
verifies the token server side and completes OAuth (authorization code + PKCE) in app.
If you requested the token with a nonce, pass the same nonce. The SDK itself does not
depend on Google Play Services for this.

```kotlin
fleetFlow.login(
    SocialLoginProvider.GOOGLE,
    idToken = googleIdTokenCredential.idToken,
    nonce = nonce,               // optional
    firstName = googleIdTokenCredential.givenName,
    lastName = googleIdTokenCredential.familyName,
    email = googleIdTokenCredential.id
)
```

### Passkeys

Passkeys use Android Credential Manager (`androidx.credentials`, with the Play
services provider for Android 13 and lower). Sign in with an existing passkey:

```kotlin
fleetFlow.loginWithPasskey(activity, email)
```

Offer passkey creation right after an email-code sign-in, while the short-lived
session from `login(email, oneTimeCode)` is still held, and release it when the user
finishes or skips:

```kotlin
fleetFlow.login(email, oneTimeCode = code)
if (fleetFlow.loginMethods(email).passkeyRegistration) {
    runCatching { fleetFlow.createPasskey(activity, name = "My phone") } // completes setup on success
}
fleetFlow.finishNativePasskeySetup() // safe to call when already finished
```

If the user dismisses the passkey sheet, these calls throw an `APIError` with the
message `passkey_cancelled` (`PASSKEY_CANCELLED_ERROR`).

Passkey requirements:

- The authentication host (the relying party, e.g. `auth.fleetflow.io` or your
  `authenticationURL` host) must serve `/.well-known/assetlinks.json` listing your app's
  package name and signing certificate fingerprint with the
  `delegate_permission/common.handle_all_urls` and
  `delegate_permission/common.get_login_creds` relations.
- The FleetFlow authentication server must accept your app's
  `android:apk-key-hash:<base64url SHA-256 of the signing certificate>` WebAuthn origin.

## API keys and organization context

The `apiKey` passed to `configure` is the default. After `selectOrganization(...)`
or `selectPartner(...)`, requests use that context's API key, also after a relaunch
and a later `configure` call. `clearAPIContext()` (and logout) switch back to the
configured key.

GET requests that pass `email` and `password` send them only as an HTTP Basic
`Authorization` header, never in the URL.

## Realtime and thread WebSockets

The realtime, customer threads and organization thread sockets reconnect
automatically with exponential backoff (realtime from 1s, threads from 2s, doubling
up to 60s with jitter). The delay resets after a successful connection or a manual
disconnect. `onRealtimeWebSocketDisconnect` fires for both dropped connections and
`disconnectRealtimeWebSocket()`. `connectThreadsWebSocket` and
`connectToOrganizationThreadWebSocket` call exactly one of `onConnected` / `onFailure`
per connect request, for its initial outcome: `onConnected` when the socket first
opens, `onFailure` when it can't be opened (`api_key_not_configured`,
`not_authenticated` or a connection error). Reconnects don't call them again. Logout
closes all sockets.

`connectThreadsWebSocket` also takes `extraQuery`, query parameters added to the socket
URL on every (re)connect (`X-Api-Key` and `Authorization` stay the SDK's own):

```kotlin
sdk.connectThreadsWebSocket(
    threadUUID = uuid,
    extraQuery = mapOf("include_kinds" to "call"),
    onMessage = { message -> /* ... */ }
)
```

## Session storage and backups

The SDK stores session tokens only in encrypted storage (`FleetFlow.secure.xml`,
backed by an Android Keystore key). If that storage is temporarily unreadable the
SDK keeps the session and retries before the next request instead of signing out.

Keystore keys are never included in backups, so a restored `FleetFlow.secure.xml`
can't be decrypted; the SDK then discards it and the user signs in again. Exclude
the file from backups in your app to avoid that. With `android:fullBackupContent`
(Android 11 and lower):

```xml
<full-backup-content>
    <exclude domain="sharedpref" path="FleetFlow.secure.xml" />
</full-backup-content>
```

With `android:dataExtractionRules` (Android 12+), add the same `<exclude>` under
both `<cloud-backup>` and `<device-transfer>`.

## Parity

The iOS and Android SDKs implement the same behavior as of 2.0.0. Only the API
shapes differ where each platform has its own idiom.

Behavior that is identical on both platforms includes:

- **Errors:** `APIError.message` is a stable snake_case code for SDK-generated
  errors (for example `invalid_response`, `invalid_token`, `token_exchange_failed`,
  `api_key_not_configured`, `not_authenticated`, `threads_websocket_not_connected`,
  `organization_thread_websocket_not_connected`), or the server's message for API
  errors. `request` and multipart uploads map responses the same way: a non-JSON
  error page is `invalid_response` with its HTTP status, a final 498 is
  `invalid_token` with `httpCode` 498. Native sign-in validation errors
  (for example "Enter a valid email address.") are user-facing text on both platforms.
- **Profile and vehicles:** customer users load `account` and their vehicles from
  customer-api in the API version their token was issued for (v5 today); organization
  users load `account` and the organization's vehicles from organization-api v1.
  Without a stored token API and version the profile is cleared and nothing is loaded.
  `loadFromCache()` publishes the cached profile, vehicles and selection without a
  network request. The previous selection is kept when it still
  exists, otherwise the first vehicle (sorted by UUID) is selected. The selected
  vehicle loads its details and `products`; a failing products request keeps the
  vehicle with an empty `products` list, a failing vehicle request clears it.
- **Thread sockets:** each connect request reports its initial outcome exactly
  once (opened, or failed to open). Automatic reconnects (exponential backoff from
  2s up to 60s) don't report again; messages keep arriving through `onMessage`, and
  sending while disconnected throws `*_websocket_not_connected`. A new connect
  request replaces the previous one and drops its pending callback.
- **Realtime outbox:** `queueRealtimeWebSocketMessage` keeps a message in memory
  until the realtime socket takes it, connecting when needed and sending queued
  messages in order whenever the socket opens, so samples recorded while the socket
  is down (for example in the background) aren't lost. `flushRealtimeWebSocketOutbox`
  waits up to a timeout for the queue to drain (for example before an API call that
  depends on the queued samples), and `pendingRealtimeWebSocketMessageCount` reports
  what is still queued. The queue keeps at most `realtimeWebSocketOutboxLimit`
  messages (20,000, oldest dropped first) and is cleared on sign-out.
  `sendRealtimeWebSocketMessage` still sends once and fails when the socket is down.
- **Diagnostics:** the SDK's own app-session starts (enabling diagnostics,
  returning to the foreground, sign-in) are best effort: a failure is logged, never
  fails that flow, and no app session is stored.

Platform-idiomatic differences:

| | iOS | Android |
|---|---|---|
| Async model | `async throws`, `@Published` properties | `suspend` functions, `StateFlow`s |
| Hosted login | Native Apple authentication sheet (`ASWebAuthenticationSession`); Sign in with Apple uses the system sheet | Custom Tabs; forward the redirect with `FleetFlow.handleOAuthRedirect(uri)` |
| Token storage | Keychain (`kSecAttrAccessibleAfterFirstUnlock`) | `EncryptedSharedPreferences` backed by the Android Keystore |
| Push token | `setAPNSToken` | `setFCMToken` |
| Thread socket callbacks | `completion: (Result<Void, Error>)` | `onConnected` / `onFailure` |
| Customer threads socket | `connectToThreadsWebSocket` / `disconnectFromThreadsWebSocket` | `connectThreadsWebSocket` / `disconnectThreadsWebSocket` |
| `startAppSession` | `async throws` (direct callers see the error) | `suspend`, swallows the error (no crash in a background scope) |
| API builders | Dynamic members for any API (`customer("v5").vehicles(uuid).get()`) | `customer`, `organization`, `partner`, `admin`, `orchestrator` with `path(...)` |
| Error text | `APIError.message` (also `errorDescription`) | `APIError.message` |
| Realtime outbox flush | `flushRealtimeWebSocketOutbox(timeout:)` in seconds; a message leaves the queue once the socket confirms sending it | `flushRealtimeWebSocketOutbox(timeoutMs)`; a message leaves the queue once OkHttp's socket accepts it into its own send queue |

Android also has `connectVehicleWebSocket` / `disconnectVehicleWebSocket` /
`writeVehicleStream` aliases for the realtime socket. iOS also has
`loginWithApple()` as a shortcut for `login(with: .apple)`.

## Optional products: threads, threads UI, articles and rides

Support conversations, help-centre articles and ride recording ship as separate artifacts, so apps that
don't use them don't link them. They have the same version as the core SDK:

```kotlin
dependencies {
    implementation("io.fleetflow:fleetflow-android-sdk:{VERSION}")
    // Models, stores, REST and the realtime socket for threads (no UI).
    implementation("io.fleetflow:fleetflow-android-threads:{VERSION}")
    // Jetpack Compose components for threads (brings threads and articles along).
    implementation("io.fleetflow:fleetflow-android-threads-ui:{VERSION}")
    // Help-centre articles: models, fetching and a Compose block renderer.
    implementation("io.fleetflow:fleetflow-android-articles:{VERSION}")
    // Ride recording (brings Google Play services location along).
    implementation("io.fleetflow:fleetflow-android-rides:{VERSION}")
}
```

The core SDK has no Compose dependency; `threads-ui` and `articles` use Compose 1.7 or later.
The SDK ships components, not screens: apps compose their own list, thread and welcome screens.

### Threads (`fleetflow-android-threads`)

Package `com.fleetflow.sdk.threads`. Every request and the socket ask for call logs
(`include_kinds=call`).

- `FFThreadListStore(sdk)`: `state: StateFlow<FFThreadListState>` (`threads` sorted by last
  activity, `isLoading`, `error`, `hasLoaded`); `load()`, `refresh()`, `delete(uuid)`.
- `FFThreadStore(sdk, threadUUID)`: one conversation; `null` starts a new one (the server
  creates it with the first message and `state.threadUUID` is set). `state: StateFlow<FFThreadState>`
  has `messages` (oldest first, including messages being sent and the assistant reply being
  streamed), `visibleMessages`, `displayTitle`, `thread`, `isAssistantTyping`, `assistantName`,
  `isAgentTyping`, `vehicleSelection`, `connection`, `isEmptyConversation` (show your welcome
  view only then).
  - `start()` / `stop()` / `dispose()`, `load()`
  - `send(text, attachments)` (optimistic, `client_message_id`; failed messages show
    `FFThreadMessageSendState.Failed`), `retry(messageId)`, `discard(messageId)`
  - `composerTextChanged(text)` reports typing, `selectVehicle(uuid)`, `close()`
  - `recordingURL(call, FFCallRecordingSource.Voicemail | Recording(index))`: signed mp3 link
- Models: `FFThread`, `FFThreadStatus`, `FFThreadMessage` (`role`, `kind`, `text`, `sender`,
  `attachments`, `call`, `sendState`), `FFThreadAttachment`, `FFCallLog` (voicemail, recordings,
  transcript). Decoding is lenient: unknown roles, kinds and statuses decode as `Unknown(raw)`.
- `FFThreadReducer.reduce(state, FFThreadEvent.parse(json))` is the pure event reducer the store
  uses; `FFThreadText` has `stripCitations`, `previewText`, `htmlToPlainText` and the call titles.
- `FFOutgoingAttachments.fromUri(context, uri)` reads a picked file (photos are re-encoded as JPEG).

```kotlin
val store = FFThreadStore(sdk, threadUUID = null)
store.start()
store.send("My brakes squeak")
// later
store.dispose()
```

### Threads UI (`fleetflow-android-threads-ui`)

Package `com.fleetflow.sdk.threads.ui`. Components: `FFThreadMessageRow`, `FFMessageBubble`,
`FFAttachmentGrid` / `FFAttachmentView`, `FFArticleCard`, `FFFileAttachmentCard`, `FFImagePreview`,
`FFCallLogCard`, `FFAudioPlayerView`, `FFTypingIndicator`, `FFComposer`, `FFThreadRow`, and
`rememberFFThreadStore(sdk, uuid)` (starts and disposes the store with the composition).
Theme them with `LocalFFThreadsTheme provides FFThreadsTheme.dark(accent)` (defaults follow the
system dark mode); `FFThreadsTheme.strings` overrides any string (built in: en, nl, de, fr, es) and
`FFThreadsTheme.language` picks the language of the built-in strings for apps with their own language
setting (`articleStrings` and `language` carry over to `articleTheme`).
Provide `LocalFFFilePreviewer` to show downloaded file attachments in the app (for example an in-app PDF
viewer); without one, or when it returns false, they open in a viewer app.
Links to help-centre articles (`article:<uuid>` or any URL ending in `articles/<uuid>`) go to
`onOpenArticle`, other links to an in-app browser tab unless you pass `onOpenURL`:

```kotlin
CompositionLocalProvider(
    LocalFFThreadsTheme provides FFThreadsTheme.dark(),
    LocalFFThreadLinkHandler provides FFThreadLinkHandler(onOpenArticle = { uuid -> openArticle(uuid) })
) {
    val store = rememberFFThreadStore(sdk, threadUUID)
    val state by store.state.collectAsState()
    var text by remember { mutableStateOf("") }
    Column {
        LazyColumn(Modifier.weight(1f)) {
            val messages = state.visibleMessages
            items(messages.size) { index ->
                FFThreadMessageRow(
                    messages[index],
                    recordingProvider = store,
                    showsSenderName = ffStartsSenderRun(messages.getOrNull(index - 1), messages[index]),
                    onRetry = { store.retry(it.id) }
                )
            }
            if (state.isAssistantTyping) item { FFTypingIndicator(label = state.assistantName) }
        }
        FFComposer(
            value = text,
            onValueChange = { text = it; store.composerTextChanged(it) },
            onSend = { store.send(text); text = "" }
        )
    }
}
```

**Animated conversations with a custom composer**

Keep one `val motion = remember(store) { FFThreadComposerMotion() }` per conversation.
Use `FFThreadMessageList(state, store, motion, Modifier.weight(1f))` in place of the lazy
column above. Put the outer column in a `Box` with `FFThreadSendOverlay(motion)` as its last child.
Report the text field and attachment strip bounds in window coordinates to `motion.textFrame`
and `motion.photoStrip`. Pass the ID returned by `store.send` and the trimmed message to
`motion.sentText(id, text)` for text-only sends.

Enable `stackPhotos` on `FFThreadsTheme` for swipeable multi-photo messages. Mixed attachments
and failed sends keep the grid. For a separate upload request, set `motion.postingPhotosID`
to the message's client ID before posting. On success call `motion.sentPhotos` with that ID
and small thumbnails before clearing the strip. Clear the pending ID on failure. Set
`animateMessages` to false to disable message transitions.

File attachments are downloaded to the cache and opened through a `FileProvider` the module
declares (`${applicationId}.fleetflow.threads.fileprovider`); nothing to add to your manifest.

### Articles (`fleetflow-android-articles`)

Package `com.fleetflow.sdk.articles`. `FFArticleStore(sdk)` (`anonymous = true` for apps without a
signed-in customer) has `article(uuid)`, `collections()`, `collection(uuid)`, `search(query)` and
`submitReview(uuid, stars)`. `FFArticle.blocks(language)` picks the content in the language, then
English, then the first one. `FFArticleContentView(article)` renders the blocks (label, markdown
text, image, YouTube and direct video, file, divider) with `LocalFFArticlesTheme` (its `strings` and
`language` work like the threads theme's); put it in your own scrolling screen. `rememberFFArticle(store, uuid)` loads one. `FFMarkdownText` and
`LocalFFLinkHandler` (the same handler as `LocalFFThreadLinkHandler`) are shared with threads UI.

```kotlin
when (val state = rememberFFArticle(articleStore, uuid)) {
    is FFArticleLoadState.Loaded -> FFArticleContentView(state.article, Modifier.verticalScroll(rememberScrollState()))
    is FFArticleLoadState.Failed -> Text(state.message.orEmpty())
    FFArticleLoadState.Loading -> CircularProgressIndicator()
}
```

### Rides (`fleetflow-android-rides`)

Package `com.fleetflow.sdk.rides`. `FFRideRecorder.shared(context)` records the rides of a signed-in
customer on one of their vehicles. It decides when to collect (movement, cycling activity, a
connected bike reporting speed), uploads location, speed, battery and bike readings over the
realtime socket and tells the server when a ride starts and ends. It is a recorder: the server makes
the final cut of every ride from the uploaded samples, so the rides you read back from
`vehicles/{uuid}/rides` are the truth and can differ from the live values (start and end time,
distance, a ride split in two or dropped).

- `start(vehicleUUID)`: record rides for this vehicle automatically. Call it from
  `Application.onCreate` (so recording resumes when Android wakes the app in the background), when
  the app comes to the foreground, when the vehicle changes and after a permission was granted. It
  also ends a ride an earlier process left open. `stop()` when the customer signs out or withdraws
  consent.
- `state: StateFlow<FFRideRecorderState>`: `phase` (`Idle`, `Candidate`, `Recording`, `Ending`),
  `isRecording`, `vehicleUUID`, `rideUUID`, `startedAt`, `distanceMeters`, `speedKmh`,
  `isExplicitRide`, `missingPermissions`, `lastError`. Live and provisional.
- `beginRide(vehicleUUID)` starts a ride at once (the rider pressed start, navigation began);
  `stopExplicitRide()` ends it; `endRide()` ends whatever is being recorded.
- A bike connected over Bluetooth: `bikeConnected(vehicleUUID)`, `bikeDisconnected(vehicleUUID)`,
  `recordBikeSpeed(kmh)`, `recordBattery(percent)`, `recordOdometer(meters)`,
  `recordBikeTelemetry(field, value)` (`ride_telemetry` field names such as `cadence`), and
  `bikeIsNearby()` every few seconds while connected.
- `rideEndedElsewhere(vehicleUUID, rideUUID)` when your app ended a ride through the API itself.
  `isRecordingRide(vehicleUUID, rideUUID)` says whether this phone is recording that ride.
- `listener: FFRideRecorderListener` (every method optional): `rideStarted`, `rideEnded(FFRecordedRide)`,
  `foregroundServiceNeeded(needed)`, `locationRecorded`, `placeAnchors()` (places such as home and
  work, used to notice a departure and to end a ride at the place; call `placeAnchorsChanged()` when
  they change), `breadcrumb` and `error` for your diagnostics.

```kotlin
val rides = FFRideRecorder.shared(context)
rides.listener = object : FFRideRecorderListener {
    override fun foregroundServiceNeeded(needed: Boolean) {
        if (needed) RideService.start(context) else RideService.stop(context)
    }
    override fun rideEnded(ride: FFRecordedRide) { /* refresh the ride list */ }
}
rides.start(vehicleUUID)
```

While the rider stands still the recorder uploads one location and speed every 10 seconds instead of
every fix (a moving fix, at 3 km/h or 10 m from the last uploaded one, is always uploaded), and a
bike reading that repeats (speed 0, the same battery level) is not uploaded each time.

With no bike connected, a ride is not started while Android's activity recognition says the rider is
walking or running (or in a car); cycling does not have to be recognised. The server can still mark a
ride recorded without a bike connection as `confirmation: "unconfirmed"` for the app to ask about.

Consent, permissions and notifications are the app's. The recorder never shows UI:

- Start it only for a customer who agreed to ride recording.
- Declare and request `ACCESS_FINE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` and `ACTIVITY_RECOGNITION`
  (`FFRideRecorder.requiredPermissions`), then call `start` again. Without location nothing is
  recorded; without background location and activity recognition rides are only noticed while the
  app is open or a bike is connected. `state.missingPermissions` says which are missing.
- Recording in the background needs a foreground service of type `location`, which the SDK does not
  ship because its notification is yours. Declare one (`FOREGROUND_SERVICE` and
  `FOREGROUND_SERVICE_LOCATION` permissions, `android:foregroundServiceType="location"`), and start
  and stop it from `foregroundServiceNeeded`.
- The module's manifest adds one non-exported receiver (`FFRideRecorderReceiver`) for location,
  activity and geofence events; nothing to add for it.

### Using a local SDK checkout

Publish every module to the folder `build/repo` and put it first in the app's repositories:

```bash
cd packages/android-sdk
./gradlew publishAllPublicationsToLocalSdkRepository   # or publishToMavenLocal for ~/.m2
```

```kotlin
// settings.gradle.kts of the app
dependencyResolutionManagement {
    repositories {
        maven { url = uri("/path/to/FleetFlow/packages/android-sdk/build/repo") } // or mavenLocal()
        google()
        mavenCentral()
    }
}
```

The local artifacts use the version in `VERSION`, so they shadow the published version of the
same number. Apps on the same Android Gradle Plugin version as the SDK can instead include the
build (the module names differ from the artifact names, so substitute them explicitly):

```kotlin
includeBuild("/path/to/FleetFlow/packages/android-sdk") {
    dependencySubstitution {
        substitute(module("io.fleetflow:fleetflow-android-sdk")).using(project(":"))
        substitute(module("io.fleetflow:fleetflow-android-threads")).using(project(":threads"))
        substitute(module("io.fleetflow:fleetflow-android-threads-ui")).using(project(":threads-ui"))
        substitute(module("io.fleetflow:fleetflow-android-articles")).using(project(":articles"))
        substitute(module("io.fleetflow:fleetflow-android-rides")).using(project(":rides"))
    }
}
```

## Analytics

Shows the app's users on the Analytics page (Live View) in FleetFlow: who is in the app right now, where they are
(from their IP address, which isn't stored), which screens they look at and how far they get towards a purchase. No
signed-in customer is needed; the app is added to the organization's analytics on its first session.

```kotlin
val fleetFlow = FleetFlow.shared(context)
fleetFlow.enableAnalytics()   // once, after configure(); remembered on the next launch

fleetFlow.trackScreen("Vehicle")
fleetFlow.trackEvent("add_to_cart", mapOf("product" to "Battery 500"))
fleetFlow.trackEvent("begin_checkout")
fleetFlow.trackEvent("purchase", mapOf("order" to "1042"))
```

A session starts when the app comes to the foreground, stays live with a heartbeat every 30 seconds and ends when it
goes to the background (coming back within 30 minutes continues it). `add_to_cart`, `begin_checkout` and `purchase`
show under Customer behavior. `disableAnalytics()` stops it.

## Full documentation

Start with the official docs at the **Android SDK** tab:

- https://account.fleetflow.io/developer/docs?sdk=android

## Model combination images

Use a signed-in customer token and the same tenant's API key to resolve an active catalog image.
Organization requests require the corresponding model image permissions.
Each combination specifies a configuration UUID and a complete map of option group keys to value UUIDs.

```kotlin
val query = mapOf("configuration" to "pro", "options" to mapOf("color" to "red"))
val preview = sdk.customer("v5").path("models", modelUuid, "image").get(query)
val images = sdk.organization("v1").path("models", modelUuid, "images")
val rows = images.get(mapOf("configuration_uuid" to configurationUuid, "missing" to true))
val combinations = listOf(mapOf(
    "model_configuration_uuid" to configurationUuid,
    "selected_option_values" to mapOf("color" to redValueUuid)
))
images.postMultipart(jpeg, mapOf("combinations" to org.json.JSONArray(combinations).toString()))
images.post(mapOf("source_configuration_uuid" to configurationUuid, "model_configuration_uuid" to targetUuid))
images.delete(mapOf("combinations" to combinations))
```
