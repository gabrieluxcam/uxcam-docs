---
title: Xamarin/MAUI Troubleshooting Guide
excerpt: Common issues and solutions for UXCam Xamarin and .NET MAUI integration
deprecated: false
hidden: false
metadata:
  title: 'Xamarin/MAUI Troubleshooting - UXCam'
  description: 'Troubleshooting guide for UXCam Xamarin and MAUI SDK integration'
  robots: index
next:
  description: ''
---

# Xamarin/MAUI Troubleshooting Guide

Common issues and solutions when integrating UXCam with Xamarin and .NET MAUI applications.

## Quick Diagnostics Checklist

Before diving into specific issues:

- [ ] Visual Studio is updated to latest version
- [ ] UXCam NuGet package is latest version
- [ ] Valid UXCam app key is configured
- [ ] iOS deployment target is 12.0+ / Android minSdkVersion is 24+ (MAUI package)
- [ ] Platform-specific initialization is correct

---

## Installation Issues

### NuGet Package Installation Fails

**Symptoms:**
```
Unable to resolve 'UXCam.Xamarin' for '.NETStandard,Version=v2.0'
```

**Solutions:**

1. **Update NuGet sources:**
   - Visual Studio > Tools > Options > NuGet Package Manager > Package Sources
   - Ensure nuget.org is listed and enabled

2. **Clear NuGet cache:**
```bash
dotnet nuget locals all --clear
```

3. **Restore packages:**
```bash
dotnet restore
```

### Platform-Specific Package Issues

**iOS missing native reference:**
```
Could not find UXCam framework
```

**Solution:**
1. Right-click iOS project > Manage NuGet Packages
2. Install `UXCam.Xamarin.iOS`

**Android missing binding:**
```
Java.Lang.NoClassDefFoundError: com/uxcam/UXCam
```

**Solution:**
1. Right-click Android project > Manage NuGet Packages
2. Install `UXCam.Xamarin.Android`

---

## Runtime Issues

### Sessions Not Appearing in Dashboard

**Symptoms:**
- App runs normally
- No sessions in UXCam dashboard

**Debugging Steps:**

1. **Verify initialization in platform projects:**

**Xamarin.iOS - AppDelegate.cs:**
```csharp
using UXCam.Xamarin.iOS;

public override bool FinishedLaunching(UIApplication app, NSDictionary options)
{
    System.Diagnostics.Debug.WriteLine("Initializing UXCam...");

    UXCam.OptIntoVideoRecordings();

    var config = new UXCamConfiguration("YOUR_APP_KEY");
    UXCam.StartWithConfiguration(config);

    System.Diagnostics.Debug.WriteLine("UXCam initialized");

    // ... rest of initialization
    return base.FinishedLaunching(app, options);
}
```

**Xamarin.Android - MainActivity.cs:**
```csharp
using Com.UXCam;
using Com.UXCam.Datamodel;

protected override void OnCreate(Bundle savedInstanceState)
{
    base.OnCreate(savedInstanceState);

    System.Diagnostics.Debug.WriteLine("Initializing UXCam...");

    var config = new UXConfig.Builder("YOUR_APP_KEY").Build();
    UXCam.StartWithConfiguration(config);

    System.Diagnostics.Debug.WriteLine("UXCam initialized");

    // ... rest of initialization
}
```

2. **Check output window** in Visual Studio for initialization messages

**Common Solutions:**

**Missing OptIntoVideoRecordings (iOS):**
```csharp
// Required for iOS screen capture
UXCam.OptIntoVideoRecordings();  // Add this before StartWithConfiguration
```

**Wrong namespace:**
```csharp
// iOS
using UXCam.Xamarin.iOS;  // Not just UXCam

// Android
using Com.UXCam;
using Com.UXCam.Datamodel;
```

### .NET MAUI Initialization

For MAUI, use the [UXCamDotNet](https://www.nuget.org/packages/UXCamDotNet) package and start UXCam once in `MauiProgram.cs`. The namespace is `Com.UXCam` on both platforms.

**MauiProgram.cs:**
```csharp
using Com.UXCam;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp<App>();

        UXCam.OptIntoVideoRecordings();
        var config = new UXCamConfiguration("YOUR_APP_KEY")
        {
            EnableIntegrationLogging = true // testing only
        };
        UXCam.Start(config);

        return builder.Build();
    }
}
```

> 🚧 `StartWithConfiguration` on iOS
>
> On iOS, `UXCam.StartWithConfiguration` requires a callback, so `UXCam.StartWithConfiguration(config)` does not compile in shared code. Use `UXCam.Start(config)`, or pass a callback: `UXCam.StartWithConfiguration(config, started => { })`.

### Turn on integration logging

Integration logging prints what the SDK does: whether it started, which app key it used, the server's answer, and the upload. Turn it on in test builds only.

```csharp
var config = new UXCamConfiguration("YOUR_APP_KEY")
{
    EnableIntegrationLogging = true
};
UXCam.Start(config);
```

Then run the app, open a few screens, and send the app to the background. Read the logs:

- **Android:** Logcat, filtered by `UXCam` (`adb logcat | grep UXCam`)
- **iOS:** the Xcode console or Console.app, lines starting with `[UXCam`

If nothing appears, `UXCam.Start` is not running. If the app key is rejected, check it matches the app on your dashboard, including the region suffix (for example `-us`).

---

## Screen Tagging Issues

### Screens Not Tagged Correctly

**Solution** - Manual screen tagging:

**Xamarin.Forms / MAUI:**
```csharp
public partial class HomePage : ContentPage
{
    protected override void OnAppearing()
    {
        base.OnAppearing();

#if __IOS__
        UXCam.Xamarin.iOS.UXCam.TagScreenName("Home");
#elif __ANDROID__
        Com.UXCam.UXCam.TagScreenName("Home");
#endif
    }
}
```

**Using DependencyService:**
```csharp
// Interface
public interface IUXCamService
{
    void TagScreen(string name);
}

// iOS Implementation
[assembly: Dependency(typeof(UXCamService))]
public class UXCamService : IUXCamService
{
    public void TagScreen(string name) => UXCam.TagScreenName(name);
}

// Android Implementation
[assembly: Dependency(typeof(UXCamService))]
public class UXCamService : IUXCamService
{
    public void TagScreen(string name) => Com.UXCam.UXCam.TagScreenName(name);
}

// Usage
DependencyService.Get<IUXCamService>().TagScreen("Home");
```

---

## Occlusion Issues

### Sensitive Data Visible

**iOS:**
```csharp
var sensitiveView = FindViewByName("CreditCardEntry");
if (sensitiveView != null)
{
    UXCam.OccludeSensitiveView(sensitiveView.GetNativeView());
}
```

**Android:**
```csharp
var sensitiveView = FindViewById<EditText>(Resource.Id.CreditCardEntry);
if (sensitiveView != null)
{
    Com.UXCam.UXCam.OccludeSensitiveView(sensitiveView);
}
```

**Occlude entire screen:**
```csharp
// iOS
UXCam.OccludeSensitiveScreen(true);

// Android
Com.UXCam.UXCam.OccludeSensitiveScreen(true);
```

---

## Build Issues

### Linker Errors

**Symptoms:**
```
MT2002: Failed to resolve UXCam.Xamarin.iOS
```

**Solution** - Update iOS linker behavior in project options:
- Right-click iOS project > Properties > iOS Build
- Set Linker behavior to "Link SDK assemblies only" or "Don't link"

### Android ProGuard

Add to `proguard.cfg`:
```proguard
-keep class com.uxcam.** { *; }
-dontwarn com.uxcam.**
```

### iOS Minimum Version

Update `Info.plist`:
```xml
<key>MinimumOSVersion</key>
<string>12.0</string>
```

Or in project settings:
- iOS Build > Deployment Target: 12.0

---

## Binding Issues

### Method Not Found

**Symptoms:**
```
System.MissingMethodException: Method 'UXCam.StartWithKey' not found
```

**Solution:**
The API may have changed between package versions. Check the [changelog](/docs/xamarin-changelog). Recent changes in UXCamDotNet:

- **1.1.5 (Android):** `OptIntoVideoRecording()` / `OptOutOfVideoRecording()` are renamed `OptIntoVideoRecordings()` / `OptOutOfVideoRecordings()`.
- **1.1.2 (Android):** `SetMultiSessionRecord` and `SetSessionProperty` are removed. Use `EnableMultiSessionRecord` on `UXCamConfiguration`.

To start UXCam in shared MAUI code:
```csharp
var config = new UXCamConfiguration("YOUR_KEY");
UXCam.Start(config);
```

---

## Debug Information Collection

When contacting support, include:

1. **Environment:**
   - Visual Studio version
   - Xamarin/.NET MAUI version
   - Target platforms and versions

2. **NuGet packages:**
```bash
dotnet list package
```

3. **Device logs:**
   - iOS: Xcode console (lines starting with `[UXCam`)
   - Android: `adb logcat | grep UXCam`
   - With `EnableIntegrationLogging = true` on the configuration

4. **Configuration:**
   - Initialization code
   - Project settings

---

## Contact Support

- **Email**: [team@uxcam.com](mailto:team@uxcam.com)
- **Documentation**: [Xamarin/MAUI Integration Guide](/docs/xamarin-maui)
- **Changelog**: [Version History](/docs/xamarin-sdk-changelog)
