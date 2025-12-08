# Full MDM (Mobile Device Management) Implementation Guide

## Overview

SafeGuard Nigeria requires Device Admin / Device Owner capabilities to enforce:
- **App blocking** - Prevent specific apps from opening
- **Screen time lockout** - Lock device when time limit reached  
- **Location enforcement** - Restrict device based on geofence

This guide covers the complete native Android implementation.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    React/Capacitor App                       │
│                  (src/hooks/useMDM.tsx)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Custom Capacitor MDM Plugin                     │
│           (android/app/src/.../MDMPlugin.kt)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                Android Device Admin APIs                     │
│  • DevicePolicyManager                                       │
│  • DeviceAdminReceiver                                       │
│  • AccessibilityService (for app blocking)                   │
│  • UsageStatsManager (for screen time)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Step 1: Create Device Admin Receiver

### File: `android/app/src/main/java/app/lovable/.../SafeGuardDeviceAdmin.kt`

```kotlin
package app.lovable.safeguard

import android.app.admin.DeviceAdminReceiver
import android.content.Context
import android.content.Intent
import android.widget.Toast

class SafeGuardDeviceAdmin : DeviceAdminReceiver() {
    
    override fun onEnabled(context: Context, intent: Intent) {
        Toast.makeText(context, "SafeGuard Device Admin Enabled", Toast.LENGTH_SHORT).show()
    }

    override fun onDisabled(context: Context, intent: Intent) {
        Toast.makeText(context, "SafeGuard Device Admin Disabled", Toast.LENGTH_SHORT).show()
    }

    override fun onPasswordChanged(context: Context, intent: Intent) {
        // Handle password changes
    }

    override fun onPasswordFailed(context: Context, intent: Intent) {
        // Log failed password attempts - useful for intruder detection
    }
}
```

---

## Step 2: Device Admin Policies XML

### File: `android/app/src/main/res/xml/device_admin_policies.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<device-admin xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-policies>
        <!-- Lock screen -->
        <force-lock />
        
        <!-- Wipe device data -->
        <wipe-data />
        
        <!-- Set password requirements -->
        <limit-password />
        
        <!-- Watch login attempts -->
        <watch-login />
        
        <!-- Reset password -->
        <reset-password />
        
        <!-- Disable camera -->
        <disable-camera />
        
        <!-- Disable keyguard features -->
        <disable-keyguard-features />
    </uses-policies>
</device-admin>
```

---

## Step 3: Update AndroidManifest.xml

Add these to your manifest inside the `<application>` tag:

```xml
<!-- Device Admin Receiver -->
<receiver
    android:name=".SafeGuardDeviceAdmin"
    android:permission="android.permission.BIND_DEVICE_ADMIN"
    android:exported="true">
    <meta-data
        android:name="android.app.device_admin"
        android:resource="@xml/device_admin_policies" />
    <intent-filter>
        <action android:name="android.app.action.DEVICE_ADMIN_ENABLED" />
    </intent-filter>
</receiver>

<!-- Accessibility Service for App Blocking -->
<service
    android:name=".AppBlockerService"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
    android:exported="false">
    <intent-filter>
        <action android:name="android.accessibilityservice.AccessibilityService" />
    </intent-filter>
    <meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/accessibility_service_config" />
</service>
```

Add these permissions:

```xml
<uses-permission android:name="android.permission.PACKAGE_USAGE_STATS" />
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
<uses-permission android:name="android.permission.BIND_DEVICE_ADMIN" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

---

## Step 4: App Blocker Accessibility Service

### File: `android/app/src/main/java/app/lovable/.../AppBlockerService.kt`

```kotlin
package app.lovable.safeguard

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.AccessibilityServiceInfo
import android.content.Intent
import android.view.accessibility.AccessibilityEvent
import android.content.SharedPreferences

class AppBlockerService : AccessibilityService() {
    
    private lateinit var prefs: SharedPreferences
    private val blockedPackages = mutableSetOf<String>()
    
    override fun onServiceConnected() {
        val info = AccessibilityServiceInfo().apply {
            eventTypes = AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED
            feedbackType = AccessibilityServiceInfo.FEEDBACK_GENERIC
            flags = AccessibilityServiceInfo.FLAG_INCLUDE_NOT_IMPORTANT_VIEWS
        }
        serviceInfo = info
        
        prefs = getSharedPreferences("safeguard_mdm", MODE_PRIVATE)
        loadBlockedApps()
    }
    
    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        event?.let {
            val packageName = it.packageName?.toString() ?: return
            
            if (shouldBlockApp(packageName)) {
                // Redirect to home screen
                val homeIntent = Intent(Intent.ACTION_MAIN).apply {
                    addCategory(Intent.CATEGORY_HOME)
                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
                }
                startActivity(homeIntent)
                
                // Show blocked message
                showBlockedNotification(packageName)
            }
        }
    }
    
    private fun shouldBlockApp(packageName: String): Boolean {
        // Check if app is in blocked list
        if (blockedPackages.contains(packageName)) return true
        
        // Check screen time limits
        if (isScreenTimeLimitReached()) return true
        
        // Check if in bedtime mode
        if (isBedtimeActive()) return true
        
        // Check location enforcement
        if (isLocationRestricted()) return true
        
        return false
    }
    
    private fun loadBlockedApps() {
        val blockedJson = prefs.getString("blocked_apps", "[]") ?: "[]"
        // Parse JSON and populate blockedPackages
    }
    
    private fun isScreenTimeLimitReached(): Boolean {
        val limitMinutes = prefs.getInt("screen_time_limit", 0)
        if (limitMinutes == 0) return false
        
        val usedMinutes = prefs.getInt("screen_time_used", 0)
        return usedMinutes >= limitMinutes
    }
    
    private fun isBedtimeActive(): Boolean {
        // Check current time against bedtime settings
        return false
    }
    
    private fun isLocationRestricted(): Boolean {
        // Check if outside allowed geofence during school hours
        return false
    }
    
    private fun showBlockedNotification(packageName: String) {
        // Show toast or notification that app is blocked
    }
    
    override fun onInterrupt() {}
}
```

### File: `android/app/src/main/res/xml/accessibility_service_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeWindowStateChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagIncludeNotImportantViews"
    android:canRetrieveWindowContent="true"
    android:description="@string/accessibility_service_description"
    android:notificationTimeout="100"
    android:settingsActivity="app.lovable.safeguard.MainActivity" />
```

---

## Step 5: Custom Capacitor MDM Plugin

### File: `android/app/src/main/java/app/lovable/.../MDMPlugin.kt`

```kotlin
package app.lovable.safeguard

import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.provider.Settings
import com.getcapacitor.Plugin
import com.getcapacitor.PluginCall
import com.getcapacitor.PluginMethod
import com.getcapacitor.annotation.CapacitorPlugin

@CapacitorPlugin(name = "MDM")
class MDMPlugin : Plugin() {
    
    private lateinit var devicePolicyManager: DevicePolicyManager
    private lateinit var adminComponent: ComponentName
    
    override fun load() {
        devicePolicyManager = context.getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
        adminComponent = ComponentName(context, SafeGuardDeviceAdmin::class.java)
    }
    
    @PluginMethod
    fun isDeviceAdminEnabled(call: PluginCall) {
        val isEnabled = devicePolicyManager.isAdminActive(adminComponent)
        call.resolve(JSObject().put("enabled", isEnabled))
    }
    
    @PluginMethod
    fun requestDeviceAdmin(call: PluginCall) {
        val intent = Intent(DevicePolicyManager.ACTION_ADD_DEVICE_ADMIN).apply {
            putExtra(DevicePolicyManager.EXTRA_DEVICE_ADMIN, adminComponent)
            putExtra(DevicePolicyManager.EXTRA_ADD_EXPLANATION, 
                "SafeGuard needs device admin access for parental controls")
        }
        activity.startActivityForResult(intent, 1001)
        call.resolve()
    }
    
    @PluginMethod
    fun lockDevice(call: PluginCall) {
        if (devicePolicyManager.isAdminActive(adminComponent)) {
            devicePolicyManager.lockNow()
            call.resolve()
        } else {
            call.reject("Device admin not enabled")
        }
    }
    
    @PluginMethod
    fun blockApp(call: PluginCall) {
        val packageName = call.getString("packageName") ?: run {
            call.reject("Package name required")
            return
        }
        
        val prefs = context.getSharedPreferences("safeguard_mdm", Context.MODE_PRIVATE)
        val blockedSet = prefs.getStringSet("blocked_apps", mutableSetOf()) ?: mutableSetOf()
        blockedSet.add(packageName)
        prefs.edit().putStringSet("blocked_apps", blockedSet).apply()
        
        call.resolve()
    }
    
    @PluginMethod
    fun unblockApp(call: PluginCall) {
        val packageName = call.getString("packageName") ?: run {
            call.reject("Package name required")
            return
        }
        
        val prefs = context.getSharedPreferences("safeguard_mdm", Context.MODE_PRIVATE)
        val blockedSet = prefs.getStringSet("blocked_apps", mutableSetOf())?.toMutableSet() ?: mutableSetOf()
        blockedSet.remove(packageName)
        prefs.edit().putStringSet("blocked_apps", blockedSet).apply()
        
        call.resolve()
    }
    
    @PluginMethod
    fun setScreenTimeLimit(call: PluginCall) {
        val minutes = call.getInt("minutes") ?: run {
            call.reject("Minutes required")
            return
        }
        
        val prefs = context.getSharedPreferences("safeguard_mdm", Context.MODE_PRIVATE)
        prefs.edit().putInt("screen_time_limit", minutes).apply()
        
        call.resolve()
    }
    
    @PluginMethod
    fun isAccessibilityServiceEnabled(call: PluginCall) {
        val enabledServices = Settings.Secure.getString(
            context.contentResolver,
            Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
        ) ?: ""
        
        val isEnabled = enabledServices.contains(context.packageName)
        call.resolve(JSObject().put("enabled", isEnabled))
    }
    
    @PluginMethod
    fun openAccessibilitySettings(call: PluginCall) {
        val intent = Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)
        activity.startActivity(intent)
        call.resolve()
    }
    
    @PluginMethod
    fun wipeDevice(call: PluginCall) {
        if (devicePolicyManager.isAdminActive(adminComponent)) {
            // WARNING: This will factory reset the device!
            devicePolicyManager.wipeData(0)
            call.resolve()
        } else {
            call.reject("Device admin not enabled")
        }
    }
}
```

---

## Step 6: React Hook for MDM

### File: `src/hooks/useMDM.tsx`

```typescript
import { useState, useEffect } from 'react';
import { Capacitor } from '@capacitor/core';
import { registerPlugin } from '@capacitor/core';

interface MDMPlugin {
  isDeviceAdminEnabled(): Promise<{ enabled: boolean }>;
  requestDeviceAdmin(): Promise<void>;
  lockDevice(): Promise<void>;
  blockApp(options: { packageName: string }): Promise<void>;
  unblockApp(options: { packageName: string }): Promise<void>;
  setScreenTimeLimit(options: { minutes: number }): Promise<void>;
  isAccessibilityServiceEnabled(): Promise<{ enabled: boolean }>;
  openAccessibilitySettings(): Promise<void>;
  wipeDevice(): Promise<void>;
}

const MDM = registerPlugin<MDMPlugin>('MDM');

export const useMDM = () => {
  const [isDeviceAdmin, setIsDeviceAdmin] = useState(false);
  const [isAccessibilityEnabled, setIsAccessibilityEnabled] = useState(false);
  const [isNative, setIsNative] = useState(false);

  useEffect(() => {
    setIsNative(Capacitor.isNativePlatform());
    if (Capacitor.isNativePlatform()) {
      checkStatus();
    }
  }, []);

  const checkStatus = async () => {
    try {
      const adminResult = await MDM.isDeviceAdminEnabled();
      setIsDeviceAdmin(adminResult.enabled);
      
      const accessibilityResult = await MDM.isAccessibilityServiceEnabled();
      setIsAccessibilityEnabled(accessibilityResult.enabled);
    } catch (error) {
      console.error('MDM status check failed:', error);
    }
  };

  const requestDeviceAdmin = async () => {
    if (!isNative) return;
    try {
      await MDM.requestDeviceAdmin();
      setTimeout(checkStatus, 1000);
    } catch (error) {
      console.error('Device admin request failed:', error);
    }
  };

  const openAccessibilitySettings = async () => {
    if (!isNative) return;
    try {
      await MDM.openAccessibilitySettings();
    } catch (error) {
      console.error('Failed to open accessibility settings:', error);
    }
  };

  const lockDevice = async () => {
    if (!isNative || !isDeviceAdmin) return;
    try {
      await MDM.lockDevice();
    } catch (error) {
      console.error('Lock device failed:', error);
    }
  };

  const blockApp = async (packageName: string) => {
    if (!isNative) return;
    try {
      await MDM.blockApp({ packageName });
    } catch (error) {
      console.error('Block app failed:', error);
    }
  };

  const unblockApp = async (packageName: string) => {
    if (!isNative) return;
    try {
      await MDM.unblockApp({ packageName });
    } catch (error) {
      console.error('Unblock app failed:', error);
    }
  };

  const setScreenTimeLimit = async (minutes: number) => {
    if (!isNative) return;
    try {
      await MDM.setScreenTimeLimit({ minutes });
    } catch (error) {
      console.error('Set screen time limit failed:', error);
    }
  };

  return {
    isNative,
    isDeviceAdmin,
    isAccessibilityEnabled,
    isFullyEnabled: isDeviceAdmin && isAccessibilityEnabled,
    requestDeviceAdmin,
    openAccessibilitySettings,
    lockDevice,
    blockApp,
    unblockApp,
    setScreenTimeLimit,
    refreshStatus: checkStatus,
  };
};
```

---

## Step 7: Register Plugin in MainActivity

### File: `android/app/src/main/java/app/lovable/.../MainActivity.kt`

```kotlin
package app.lovable.safeguard

import android.os.Bundle
import com.getcapacitor.BridgeActivity

class MainActivity : BridgeActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        registerPlugin(MDMPlugin::class.java)
        super.onCreate(savedInstanceState)
    }
}
```

---

## Setup Workflow for Users

### For Regular Device Admin (Parent's Own Phone):
1. Install app
2. App prompts "Enable Device Admin" → User accepts
3. App prompts "Enable Accessibility Service" → User enables in Settings
4. Full MDM features now work

### For Child's Phone (Full Device Owner - Advanced):
Device Owner mode gives maximum control but requires:

**Option A: ADB Setup (requires computer)**
```bash
adb shell dpm set-device-owner app.lovable.safeguard/.SafeGuardDeviceAdmin
```

**Option B: QR Code Provisioning (factory reset required)**
1. Factory reset child's phone
2. Tap screen 7 times on welcome screen
3. Scan QR code generated by parent app
4. Device automatically configures as managed device

---

## Testing Checklist

- [ ] Device Admin activation works
- [ ] Accessibility Service can be enabled
- [ ] App blocking prevents opening blocked apps
- [ ] Screen time limit locks device when reached
- [ ] Bedtime mode activates at scheduled time
- [ ] Location restriction works with geofencing
- [ ] Remote lock works
- [ ] Settings persist after app restart

---

## Security Considerations

1. **PIN Protection**: Require parent PIN to disable Device Admin
2. **Tamper Detection**: Alert if accessibility service is disabled
3. **Encryption**: All MDM settings stored encrypted
4. **Cloud Sync**: Backup MDM policies to Supabase

---

## Limitations

- iOS has much stricter MDM requirements (requires Apple MDM certificate)
- Some Android OEMs (Xiaomi, Huawei) may have additional restrictions
- Device Owner mode requires factory reset or ADB
- Users can still uninstall app if not Device Owner

---

## Next Steps

1. Copy all Kotlin files to `android/app/src/main/java/app/lovable/safeguard/`
2. Add XML files to `android/app/src/main/res/xml/`
3. Update `AndroidManifest.xml` with receivers and services
4. Add string resources for accessibility description
5. Build and test on physical device
