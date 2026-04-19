# Smartwatch Integration Guide for Health Alert System

## Overview
Integrate real-time vital data from smartwatches to automatically trigger personalized health alerts without manual input.

## Supported Integration Methods

### 1. **Google Fit API** (Android Wear, Fitbit, Samsung Watch)
- **Best for**: Android ecosystem
- **Data Available**: Heart rate, oxygen level, steps, calories, sleep, location
- **OAuth 2.0 Authentication**
- **Real-time**: Push notifications available

**Setup**:
```javascript
// Install Google Fit API library
npm install @react-oauth/google axios

// Configuration needed:
// - Create OAuth 2.0 credentials in Google Cloud Console
// - Scopes: https://www.googleapis.com/auth/fitness.heart_rate.read
//          https://www.googleapis.com/auth/fitness.location.read
```

### 2. **Apple HealthKit** (Apple Watch)
- **Best for**: iOS ecosystem
- **Data Available**: Heart rate, oxygen (SpO2), elevation, location, ECG, temperature
- **Real-time**: Background delivery possible
- **Requires**: Native Swift code or web wrapper

### 3. **Web Bluetooth API** (Direct Connection)
- **Best for**: Cross-platform smartwatches with Bluetooth
- **Advantages**: Works directly in browser, no backend needed
- **Data**: Depends on smartwatch model
- **Browsers**: Chrome, Edge (not Safari on iOS)

```javascript
// Scan for nearby Bluetooth devices
async function scanSmartwatch() {
  try {
    const device = await navigator.bluetooth.requestDevice({
      filters: [
        { services: ['heart_rate'] },
        { services: ['battery_service'] },
      ]
    });
    return device;
  } catch (error) {
    console.error('Bluetooth error:', error);
  }
}
```

### 4. **Fitbit API**
- **Best for**: Fitbit users
- **Data Available**: Heart rate, oxygen, steps, sleep, location
- **Authentication**: OAuth 2.0
- **Rate limit**: 150 requests per hour

### 5. **Samsung Health API**
- **Best for**: Samsung devices
- **Data Available**: Heart rate, steps, sleep, oxygen
- **Platform**: Android only
- **Backend Integration**: Requires Samsung Developer Account

### 6. **Garmin Connect API**
- **Best for**: Garmin sports watches
- **Data Available**: Heart rate, elevation, activity data
- **OAuth**: OAuth 1.0a

---

## Implementation Architecture

### System Flow:
```
Smartwatch Device
    ↓ (Wearable API/Bluetooth)
Cloud Service / Browser API
    ↓ (Real-time data sync)
Backend Server (Node.js)
    ↓ (Process vital data)
Alert Logic Engine
    ↓ (Compare with conditions)
User Notification
    ↓ (Browser/Push notification)
Mobile App
```

### Data Pipeline:
1. **Data Collection**: Smartwatch → API/Bluetooth
2. **Normalization**: Convert to standard format
3. **Validation**: Check data integrity
4. **Comparison**: Match with user's health conditions
5. **Alert Generation**: Create personalized alerts
6. **Delivery**: Send notifications in real-time

---

## Recommended Implementation (Google Fit + Web Bluetooth)

### Option A: Google Fit (Cloud-based, Persistent)

**Advantages**:
- Works across devices
- Real-time data sync
- Automatic data collection
- Works even when app is closed

**Challenges**:
- Requires backend server
- OAuth setup
- API quotas

**Cost**: Free tier available

### Option B: Web Bluetooth (Direct, Immediate)

**Advantages**:
- No backend required
- Instant data
- Privacy (local device)
- No API quotas

**Challenges**:
- Limited browser support (Chrome/Edge only)
- Must stay on page for continuous connection
- Device must be nearby
- Not all smartwatches support it

---

## Step-by-Step Implementation

### Step 1: Add Smartwatch Connection UI

```html
<div class="form-group">
  <label>Connected Devices:</label>
  <button id="connectSmartwatch" class="btn-submit">
    Connect Smartwatch
  </button>
  <div id="connectedDevice" style="margin-top: 10px;"></div>
</div>
```

### Step 2: Web Bluetooth Connection

```javascript
class SmartwatchConnector {
  constructor() {
    this.device = null;
    this.characteristic = null;
  }

  async connect() {
    try {
      const device = await navigator.bluetooth.requestDevice({
        acceptAllDevices: false,
        filters: [
          { services: ['heart_rate'] },
        ]
      });

      this.device = device;
      const server = await device.gatt.connect();
      const service = await server.getPrimaryService('heart_rate');
      this.characteristic = await service.getCharacteristic('heart_rate_measurement');

      // Start listening to heart rate changes
      this.characteristic.addEventListener('characteristicvaluechanged', 
        e => this.handleHeartRateChange(e));
      
      await this.characteristic.startNotifications();
      
      return {
        name: device.name,
        connected: true
      };
    } catch (error) {
      console.error('Bluetooth connection error:', error);
      throw error;
    }
  }

  handleHeartRateChange(event) {
    const value = event.target.value;
    const heartRate = value.getUint8(1);
    
    // Update health data
    healthData.heartRate = heartRate;
    
    // Trigger alert check
    if (userLocation) {
      checkAlerts(userLocation.lat, userLocation.lng);
    }
  }

  disconnect() {
    if (this.device && this.device.gatt.connected) {
      this.device.gatt.disconnect();
    }
  }
}
```

### Step 3: Google Fit Integration (Backend)

```javascript
// Node.js backend - server.js
const express = require('express');
const { google } = require('googleapis');
const app = express();

const oauth2Client = new google.auth.OAuth2(
  process.env.GOOGLE_CLIENT_ID,
  process.env.GOOGLE_CLIENT_SECRET,
  process.env.GOOGLE_REDIRECT_URI
);

app.get('/auth/google', (req, res) => {
  const scopes = [
    'https://www.googleapis.com/auth/fitness.heart_rate.read',
    'https://www.googleapis.com/auth/fitness.location.read'
  ];
  
  const url = oauth2Client.generateAuthUrl({
    access_type: 'offline',
    scope: scopes,
  });
  
  res.json({ authUrl: url });
});

app.get('/vital-data', async (req, res) => {
  try {
    const fitness = google.fitness({
      version: 'v1',
      auth: oauth2Client
    });

    const now = new Date();
    const oneDayAgo = new Date(now.getTime() - 24*60*60*1000);

    const response = await fitness.users.dataset.aggregate({
      userId: 'me',
      requestBody: {
        aggregateBy: [
          {
            dataTypeName: 'com.google.heart_rate.bpm',
            dataSourceId: 'derived:com.google.heart_rate.bpm:com.google.android.gms:merge_heart_rate_bpm'
          }
        ],
        bucketByTime: { durationMillis: 60000 }, // 1 minute buckets
        startTimeMillis: oneDayAgo.getTime(),
        endTimeMillis: now.getTime()
      }
    });

    const heartRateData = response.data.bucket[response.data.bucket.length - 1];
    const latestHeartRate = heartRateData.dataset[0].point[0].value[0].fpVal;

    res.json({
      heartRate: Math.round(latestHeartRate),
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Step 4: Real-time Data Polling

```javascript
// Client-side - Poll vital data every 30 seconds
async function startVitalDataSync() {
  setInterval(async () => {
    try {
      const response = await fetch('/vital-data');
      const data = await response.json();
      
      healthData.heartRate = data.heartRate;
      
      // Update display
      document.getElementById('heartRate').value = data.heartRate;
      
      // Check alerts with new data
      if (userLocation) {
        checkAlerts(userLocation.lat, userLocation.lng);
      }
    } catch (error) {
      console.error('Failed to sync vital data:', error);
    }
  }, 30000); // Every 30 seconds
}
```

---

## Comparing Options

| Feature | Web Bluetooth | Google Fit | Apple HealthKit | Fitbit API |
|---------|---------------|-----------|-----------------|-----------|
| **Setup Complexity** | Easy | Medium | Hard | Medium |
| **Backend Required** | No | Yes | Yes/No | Yes |
| **Real-time** | Yes | Delayed | Yes | Delayed |
| **Cross-platform** | Limited | Android | iOS | All |
| **Privacy** | Excellent | Good | Excellent | Good |
| **Cost** | Free | Free | Free | Free |
| **Browser Support** | Chrome/Edge | Chrome/Firefox | Limited | All |

---

## Recommended Implementation Path

### Phase 1 (Immediate): Web Bluetooth
- Easy to implement
- No backend needed
- Works with most Bluetooth smartwatches
- Start with this for testing

### Phase 2 (Short-term): Google Fit
- Broader device support
- Automatic background sync
- Better real-time capabilities
- Add backend service

### Phase 3 (Long-term): Multi-platform
- Add Apple HealthKit for iOS
- Add Fitbit API for Fitbit users
- Create device abstraction layer
- Universal vital data handler

---

## Enhanced Alert Logic with Smartwatch Data

```javascript
// Updated checkAlerts function with vital thresholds
function checkAlerts(lat, lng) {
  const alerts = [];
  
  // Enhanced oxygen level check (from smartwatch)
  if (healthData.oxygen < 95) {
    alerts.push({
      type: 'danger',
      message: `CRITICAL: Oxygen level is ${healthData.oxygen}%. Seek immediate medical attention.`,
      severity: 'critical'
    });
  }

  // Heart rate anomaly detection
  if (healthData.heartRate > 120 || healthData.heartRate < 50) {
    alerts.push({
      type: 'warning',
      message: `ALERT: Abnormal heart rate detected (${healthData.heartRate} bpm). Consult a doctor.`,
      severity: 'high'
    });
  }

  // Combined risk assessment
  if (userProfile.conditions.includes('asthma') && 
      aqi >= 4 && 
      healthData.oxygen < 98 &&
      healthData.heartRate > 100) {
    alerts.push({
      type: 'danger',
      message: 'SEVERE COMBINED RISK: High AQI + Low Oxygen + Elevated Heart Rate. SEEK MEDICAL HELP.',
      severity: 'critical'
    });
  }

  return alerts;
}
```

---

## Security & Privacy Considerations

1. **Data Encryption**: Always use HTTPS
2. **OAuth 2.0**: Use secure authentication
3. **Local Storage**: Encrypt sensitive data
4. **Permissions**: Only request necessary permissions
5. **Data Retention**: Don't store unnecessary vital data
6. **User Control**: Allow users to disconnect/delete data

---

## Next Steps

1. Choose integration method (I recommend Web Bluetooth for quick start)
2. Test with available smartwatch
3. Add UI for device pairing
4. Implement data normalization layer
5. Update alert logic with vital thresholds
6. Deploy backend if using cloud APIs

**Would you like me to implement any of these options in your project?**
