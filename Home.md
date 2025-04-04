# Table of Contents
1. [Maps SDK for Android](#Maps-SDK-for-Android)
2. [Requirements](#Requirements)
3. [Use with Other Maps Tools](#Use-with-Other-Maps-Tools)
4. [Conditions](#Conditions)
5. [Telemetry Opt Out](#Telemetry-Opt-Out)

# Maps SDK for Android

The Maps SDK for Android is a library for embedding highly customized maps within Android applications.

## Select a Style for Your Application

Start with the expertly designed Maps Standard, Maps Standard Satellite, or any other Maps-designed styles that are optimized for various use cases, or design your own custom style in Maps Studio. You can even alter your map's style at runtime.

![Maps-guides-standard-usercases](https://docs.mapbox.com/android/assets/ideal-img/maps-guides-standard-usecases.92d97f8.960.png)

## Add Your Own Custom Data to the Map

Add your own custom data to the map. Whether you're adding markers to a map to include a store locator right in your app or creating compelling data visualizations, the Maps SDK gives you control over how you display data on your map. You can style map features at runtime based on data properties, user interaction or device settings.

# Requirements

The Maps SDK for Android requirements are:

- Apps must be built using Android SDK 21 or higher.
- Apps that use the NDK must be built using NDK 23. Other major versions of the NDK are not guaranteed to be compatible.
- Devices that support OpenGL ES 3.
- Apps developed with Kotlin must use version 1.6.0 or later.
- Use Java 8 or later for `sourceCompatibility` and `targetCompatibility`.

# Use with Other Maps Tools

Use the Maps SDK for Android with other Maps products. Mix and match other tools and plugins to create a location-savvy application to your exact specifications.

## Static Maps

The Maps SDK for Android includes methods to generate a static snapshot of an existing map within your application. Use the `MapSnapshotter` class to create a static raster image of a map, without having to make a request to another API.

# Conditions

## Attribution

You must include the Maps wordmark on any map that uses the Maps SDK for Android. You must display attribution on maps unless the map's data comes entirely from non-Maps sources.

You may adjust the position of the Maps wordmark and attribution notice, but they must stay visible on the map. You may also change the background and text color of the attribution notice to match your design aesthetics, but all information must be legible.

You may not otherwise alter the Maps wordmark or text attribution notice.

# Telemetry Opt Out

Maps Telemetry is a powerful location analytics platform included in this SDK. By default, the SDK sends unidentified location and usage data to Maps whenever the host app causes it to be gathered. The Maps Terms of Service require your app to provide users with a way to individually opt out of Maps Telemetry, which is provided automatically as part of the attribution control. If you hide the attribution control, you must provide an alternative opt out for your users to use.












