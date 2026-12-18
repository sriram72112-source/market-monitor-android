# Market Monitor — Android starter

This is a privacy-first Android Studio starter project. It is source code, not an installable APK.

## What it does
- Requests only Internet access.
- Has a single app screen for a real market-data provider connection.
- Records provider timestamps and observed update intervals.
- Does not read other installed apps, screen contents, contacts, photos, messages, files, or personal databases.
- Does not contain simulated prices. Until a real provider is configured, it shows `No live feed connected`.

## Important data-feed limitation
For Indian exchange real-time data, use an appropriately licensed exchange feed or authorized vendor. NSE describes real-time Level 1/2/3 and tick-by-tick feeds, plus 1-minute/5-minute snapshots; availability and terms depend on subscription and display medium. See:
https://betanseapi.nseindia.com/static/market-data/real-time-data-subscription

International data also requires a provider whose exchange coverage and display rights match the app. Do not scrape TradingView, Moneycontrol, NSE app, or other apps.

## Build
1. Install Android Studio on a computer.
2. Create a new **Empty Activity (Jetpack Compose)** project using package `com.example.marketmonitor`, minimum SDK 26.
3. Replace/add the files in this starter according to their paths.
4. Add the dependencies listed below to the app module.
5. Connect a provider implementation in `MarketDataRepository.kt`.
6. Build and install the APK from Android Studio.

## Dependencies to add to app/build.gradle.kts
```kotlin
dependencies {
    implementation("androidx.work:work-runtime-ktx:2.10.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
}
```

## Collection behaviour
- While the app is open, a provider implementation may stream or poll at the provider's permitted interval.
- WorkManager periodic work is for background refresh and has a minimum interval of 15 minutes; it is not suitable for tick-level collection.
- Android may defer background work for battery and system health.
- Never put provider secret keys in a mobile app. Use a small backend that stores secrets and returns authorized market data.

## Safety
This starter is for market observation and learning, not trading execution or personalized buy/sell recommendations. It does not place orders.

## Branding
The generated Market Monitor logo is included at `design/Market_Monitor_Logo.png` and `app/src/main/res/drawable/market_monitor_logo.png`. It is included as an in-app drawable; adaptive launcher icon generation can be added in Android Studio's Image Asset tool.
