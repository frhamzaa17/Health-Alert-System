# How to Connect Your Smartwatch

## 📱 Prerequisites

### Browser Requirements
- **Chrome** (version 56+) - ✅ Best support
- **Edge** (Chromium-based) - ✅ Works
- **Android Firefox** - ⚠️ Limited support
- **Safari** - ❌ NOT supported (iOS/Mac)

### Device Requirements
- Smartwatch with Bluetooth
- Device (phone/computer) with Bluetooth 4.0+
- Smartwatch must support **Heart Rate Service** (standard Bluetooth)

## 🔗 Step-by-Step Connection

### 1. **Make Smartwatch Discoverable**
   - Put your smartwatch in pairing mode
   - Usually: Hold button for 3-5 seconds
   - Look for a Bluetooth icon on watch screen

### 2. **On Your Computer/Phone**
   - Make sure Bluetooth is enabled on your device
   - Go to the Alert System website
   - Click "**Connect Smartwatch**" button

### 3. **Select Your Device**
   - A popup will show available devices
   - Look for your smartwatch model name
   - Click to select it

### 4. **Allow Permissions**
   - Browser will ask for Bluetooth permissions
   - Click "Allow" or "Pair"
   - Confirm pairing on smartwatch if prompted

### 5. **Success!**
   - Button will turn green: ✓ Connected
   - Heart rate data will update automatically

---

## 🔧 Troubleshooting

### "Connection failed" Error

**Problem 1: Bluetooth not available**
```
Solution:
1. Check browser - must use Chrome or Edge
2. Enable Bluetooth on your device
3. Restart browser
```

**Problem 2: Smartwatch not discoverable**
```
Solution:
1. Restart smartwatch
2. Ensure it's in pairing/discovery mode
3. Check smartwatch battery (must be >20%)
4. Move closer to device
```

**Problem 3: Web Bluetooth disabled**
```
Solution:
1. Check if Bluetooth is blocked by browser
2. Go to: chrome://flags (Chrome)
3. Search: "Web Bluetooth"
4. Make sure it's "Enabled"
5. Restart browser
```

**Problem 4: "Not Supported" Error**
```
Solution:
1. Switch to Chrome or Edge browser
2. Update to latest browser version
3. Use Windows/Android/Mac (not iOS web)
```

---

## 📋 Compatible Smartwatches

| Brand | Model | Status | Notes |
|-------|-------|--------|-------|
| **Apple** | Apple Watch Series 4+ | ✅ | Requires iPhone via Bluetooth |
| **Samsung** | Galaxy Watch 3+ | ✅ | Best experience |
| **Fitbit** | Most models | ✅ | Sense, Versa, Inspire |
| **Garmin** | Most sport watches | ✅ | Epix, Fenix, Vivomove |
| **Huami** | Amazfit series | ✅ | GTR, GTS, Bip |
| **Polar** | Sport watches | ✅ | Grit X, Vantage |
| **Google** | Wear OS | ✅ | Ticwatch, Mobvoi |
| **Mi Band** | Band 4+ | ⚠️ | Limited support |

---

## 🎮 Testing Without a Real Smartwatch

If you don't have a smartwatch:

### Option 1: Use Simulator (Recommended)
- Click "**Use Test Smartwatch**" button
- Simulates realistic heart rate data
- Perfect for testing alerts

### Option 2: Manual Testing
- Enter health data manually
- Still see all alert functionality
- No Bluetooth needed

### Option 3: Browser DevTools Simulator
- Advanced users only
- Requires Chrome Extensions

---

## 🔄 Connection Data Flow

```
Your Smartwatch
        ↓ (Bluetooth LE)
Your Device (Phone/Computer)
        ↓ (Web Bluetooth API)
Chrome/Edge Browser
        ↓ (Reads Heart Rate)
Alert System Website
        ↓ (Updates vital data)
Triggers Health Alerts
```

---

## 🔐 Security & Privacy

- ✅ Data stays on your device (no cloud storage)
- ✅ No data sent to servers
- ✅ Bluetooth is encrypted
- ✅ Browser-local processing only
- ✅ Your privacy is protected

---

## 📝 Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Not supported" | Wrong browser | Use Chrome/Edge |
| Can't find device | Not in pairing mode | Put watch in discovery mode |
| Disconnects randomly | Bluetooth range | Stay within 10 meters |
| Heart rate shows 0 | Watch needs time | Wait 10 seconds after pairing |
| No heart rate sensor | Incompatible device | Check smartwatch specs |

---

## ✅ Quick Checklist

Before connecting:
- [ ] Using Chrome or Edge browser
- [ ] Bluetooth is enabled on device
- [ ] Smartwatch is charged (>20%)
- [ ] Smartwatch is in pairing mode
- [ ] You're on the Alert System website
- [ ] No other app is using the smartwatch

---

## 🆘 Still Not Working?

Try these in order:

1. **Refresh Page**
   - Press F5 or Ctrl+R
   - Try connecting again

2. **Restart Smartwatch**
   - Hold power button until shutdown
   - Wait 10 seconds
   - Power back on
   - Try connecting

3. **Clear Browser Cache**
   - Ctrl+Shift+Delete
   - Clear all data
   - Refresh page

4. **Use Test Mode**
   - Click "Use Test Smartwatch"
   - Verify system works
   - Then try real smartwatch again

5. **Check Browser Console**
   - Press F12
   - Look for error messages
   - Share error with support

---

## 📱 Which Option Should You Use?

### I have a smartwatch: 
→ **Connect Real Device** (best experience)

### I don't have a smartwatch:
→ **Click "Use Test Smartwatch"** (test all features)

### Testing the system:
→ **Start with Test Mode**, then real device

### Want to understand how it works:
→ **Manual Input Mode** (enter data yourself)

---

## 🎯 Next Steps

1. Get your smartwatch in pairing mode
2. Open Chrome/Edge on your computer/phone
3. Go to the Alert System
4. Click "Connect Smartwatch"
5. Select your device from the list
6. Watch heart rate update automatically! ✅
