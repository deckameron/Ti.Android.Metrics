# Ti.Android.Metrics

A Titanium Android module that provides accurate measurements of Android UI elements including status bar, action bar, system navigation bar, and window insets. Supports all Android devices including those with notches, gesture navigation, and edge-to-edge displays.

![Titanium](https://img.shields.io/badge/Titanium-13.0+-red.svg) ![Platform](https://img.shields.io/badge/platform-Android-green.svg) ![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Maintained](https://img.shields.io/badge/Maintained-Yes-green.svg)

## Features

- Status bar height
- Action bar / Toolbar height
- System navigation bar height (buttons or gesture indicator)
- Bottom navigation view height
- Window insets (top, bottom, left, right) for edge-to-edge content
- Screen dimensions in dp
- Device type detection (phone/tablet)
- Orientation detection
- Notch/cutout detection
- Gesture navigation detection
- Android version detection

## Requirements

- Titanium SDK 13.1.1+
- Android API 21+ (Android 5.0+)

## Installation

### 1. Copy the module to your Titanium project
```bash
# Copy the compiled module to:
{YOUR_PROJECT}/modules/android/
```

### 2. Add to tiapp.xml
```xml
<modules>
    <module platform="android">ti.android.metrics</module>
</modules>
```

## API Documentation

### Methods

#### getHeights()

Returns a dictionary containing all UI measurements.

**Returns:** `Object`
```javascript
{
    statusBar: Number,              // Status bar height in dp
    actionBar: Number,              // Action bar / Toolbar height in dp
    systemNavigationBar: Number,    // System navigation bar height in dp
    bottomNavigation: Number,       // Bottom navigation view height in dp
    insetsTop: Number,              // Top window inset in dp
    insetsBottom: Number,           // Bottom window inset in dp
    insetsLeft: Number,             // Left window inset in dp
    insetsRight: Number,            // Right window inset in dp
    screenWidth: Number,            // Screen width in dp
    screenHeight: Number,           // Screen height in dp
    isLandscape: Boolean,           // True if device is in landscape
    isTablet: Boolean,              // True if device is a tablet
    hasNotch: Boolean,              // True if device has notch/cutout
    isGestureNavigation: Boolean,   // True if using gesture navigation
    androidVersion: Number          // Android API level (e.g., 33)
}
```

#### debug()

Returns detailed information about the activity and window hierarchy. Useful for troubleshooting.

**Returns:** `Object`
```javascript
{
    hasActivity: true,
    activityClass: "TiActivity",
    hasActionBar: true,
    hasDecorView: true,
    decorViewWidth: 1080,
    decorViewHeight: 2400,
    androidVersion: 33,
    manufacturer: "Google",
    model: "Pixel 7"
}
```

## Usage Examples

### Basic Usage
```javascript
const metrics = require('ti.android.metrics');

function updateLayout() {
    const m = metrics.getHeights();
    
    console.log('Status Bar Height:', m.statusBar);
    console.log('Action Bar Height:', m.actionBar);
    console.log('System Nav Bar Height:', m.systemNavigationBar);
    console.log('Bottom Navigation Height:', m.bottomNavigation);
    console.log('Window Insets Top:', m.insetsTop);
    console.log('Window Insets Bottom:', m.insetsBottom);
}

// Call when needed
updateLayout();
```

### Calculate Usable Screen Height
```javascript
const metrics = require('ti.android.metrics');

function getUsableHeight() {
    const m = metrics.getHeights();
    
    const usableHeight = m.screenHeight 
        - m.insetsTop 
        - m.insetsBottom;
    
    return usableHeight;
}

const contentHeight = getUsableHeight();
console.log('Available content height:', contentHeight);
```

### Responsive Layout with Orientation Changes
```javascript
const metrics = require('ti.android.metrics');

function adjustLayout() {
    const m = metrics.getHeights();
    
    // Adjust view based on orientation
    if (m.isLandscape) {
        myView.height = m.screenHeight - m.insetsTop - m.insetsBottom;
        myView.top = m.insetsTop;
    } else {
        myView.height = m.screenHeight - m.insetsTop - m.insetsBottom - m.actionBar;
        myView.top = m.insetsTop + m.actionBar;
    }
}

// Listen for orientation changes
Ti.Android.currentActivity.addEventListener('configurationChanged', adjustLayout);

// Initial layout
adjustLayout();
```

### Handle Gesture vs Button Navigation
```javascript
const metrics = require('ti.android.metrics');

const m = metrics.getHeights();

if (m.isGestureNavigation) {
    // Gesture navigation (smaller indicator, ~24dp)
    floatingButton.bottom = m.systemNavigationBar + 16;
} else {
    // Button navigation (buttons, ~48dp)
    floatingButton.bottom = m.systemNavigationBar + 8;
}
```

### Edge-to-Edge Content with Window Insets
```javascript
const metrics = require('ti.android.metrics');

const m = metrics.getHeights();

// Full screen content respecting safe areas
const contentView = Ti.UI.createScrollView({
    contentHeight: 'auto',
    top: m.insetsTop,
    bottom: m.insetsBottom,
    left: m.insetsLeft,
    right: m.insetsRight
});
```

### Adaptive Header for Notch Devices
```javascript
const metrics = require('ti.android.metrics');

function createHeader() {
    const m = metrics.getHeights();
    
    const header = Ti.UI.createView({
        top: 0,
        height: m.insetsTop + m.actionBar,
        backgroundColor: '#007AFF'
    });
    
    const title = Ti.UI.createLabel({
        text: 'My App',
        top: m.insetsTop,
        height: m.actionBar,
        textAlign: 'center',
        color: '#fff'
    });
    
    header.add(title);
    return header;
}
```

### Position Above Bottom Navigation
```javascript
const metrics = require('ti.android.metrics');

const m = metrics.getHeights();

const fab = Ti.UI.createButton({
    title: '+',
    width: 56,
    height: 56,
    // Position above bottom navigation + system nav bar
    bottom: m.bottomNavigation + m.systemNavigationBar + 16
});
```

### Check Device Capabilities
```javascript
const metrics = require('ti.android.metrics');

const m = metrics.getHeights();

// Check if device has notch/cutout
if (m.hasNotch) {
    console.log('Device has display cutout');
}

// Check if device uses gesture navigation
if (m.isGestureNavigation) {
    console.log('Device uses gesture navigation');
}

// Check if tablet
if (m.isTablet) {
    console.log('Running on tablet');
}

// Adjust UI based on Android version
if (m.androidVersion >= 31) {
    console.log('Android 12+ detected');
}
```

### Responsive Padding for Different Devices
```javascript
const metrics = require('ti.android.metrics');

const m = metrics.getHeights();

// Different padding for phones vs tablets
const horizontalPadding = m.isTablet ? 32 : 16;

const container = Ti.UI.createView({
    top: m.insetsTop,
    bottom: m.insetsBottom,
    left: m.insetsLeft + horizontalPadding,
    right: m.insetsRight + horizontalPadding
});
```

### Handle System UI Visibility Changes
```javascript
const metrics = require('ti.android.metrics');

function updateContentMargins() {
    const m = metrics.getHeights();
    
    // Adjust content when system UI visibility changes
    contentView.top = m.insetsTop;
    contentView.bottom = m.insetsBottom;
    
    // Account for system navigation bar
    if (m.systemNavigationBar > 0) {
        contentView.bottom = m.systemNavigationBar;
    }
}

// Call on activity resume
Ti.Android.currentActivity.addEventListener('resume', updateContentMargins);
```

## Troubleshooting

### Action Bar or System Navigation Bar returns 0

If you're getting 0 for action bar or system navigation bar heights, ensure you're calling `getHeights()` after the activity is fully created:
```javascript
// Wait for activity creation
Ti.Android.currentActivity.addEventListener('create', function() {
    setTimeout(function() {
        const metrics = require('ti.android.metrics');
        const m = metrics.getHeights();
        console.log(m);
    }, 100);
});
```

### Using the debug() method

If you're experiencing issues, use the `debug()` method to see the activity hierarchy:
```javascript
const metrics = require('ti.android.metrics');
const debugInfo = metrics.debug();
console.log(JSON.stringify(debugInfo, null, 2));
```

### Gesture Navigation Detection

The module detects gesture navigation by checking if the system navigation bar height is less than 30dp. This works for most devices but may need adjustment for specific manufacturers.


## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request