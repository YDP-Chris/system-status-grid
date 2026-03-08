# System Status Grid

A lightweight, single-file system monitoring dashboard for tracking the health of your APIs and services. Perfect for indie makers and small teams who need simple, reliable monitoring without complex setup.

## ✨ Features

- **Zero Dependencies**: Single HTML file with embedded CSS and JavaScript
- **Real-time Health Checks**: HTTP-based monitoring with configurable timeouts
- **Visual Status Indicators**: Color-coded cards (green/yellow/red/gray) with status dots
- **Auto-refresh**: Configurable intervals from 10 seconds to 5 minutes
- **Mobile-first Design**: Responsive grid layout that works on any device
- **Dark Theme**: Professional dark interface that's easy on the eyes
- **Persistent Storage**: Endpoints saved in browser localStorage
- **Accessibility**: Screen reader support and keyboard navigation
- **CORS Handling**: Clear error messaging for cross-origin issues

## 🚀 Quick Start

1. **Download**: Save `index.html` to your local machine
2. **Open**: Double-click to open in any modern browser
3. **Add Endpoints**: Click "Add Endpoint" to start monitoring your services
4. **Configure**: Set refresh intervals and timeouts per your needs

No server required, no installation needed!

## 📊 Status Indicators

| Status | Color | Meaning |
|--------|-------|---------|
| 🟢 Online | Green | Response time < 2s and HTTP 2xx |
| 🟡 Degraded | Yellow | Response time ≥ 2s but HTTP 2xx |
| 🔴 Offline | Red | HTTP error, timeout, or network failure |
| ⚫ Checking | Gray | Health check in progress |

## 🔧 Configuration

### Adding Endpoints

1. Click **"Add Endpoint"**
2. Enter a descriptive **Name** (e.g., "Main API", "Payment Service")
3. Enter the **URL** to check (e.g., `https://api.example.com/health`)
4. Set **Timeout** (1-30 seconds, default 5s)
5. Click **"Save Endpoint"**

### Auto-refresh Options

- **10s**: High-frequency monitoring for critical services
- **30s**: Default balanced monitoring (recommended)
- **1m**: Light monitoring for stable services
- **5m**: Minimal monitoring for low-priority endpoints
- **Off**: Manual refresh only

## 🔒 CORS Considerations

Modern browsers enforce CORS (Cross-Origin Resource Sharing) policies. If you see CORS errors:

1. **For your own APIs**: Add appropriate CORS headers
2. **For third-party services**: Use a CORS proxy or server-side health checks
3. **For local development**: Some endpoints may work in development but fail in production

## 💾 Data Storage

All endpoint configurations are stored in your browser's localStorage. Data persists between sessions but is browser-specific. To backup or transfer configurations:

1. Open browser developer tools (F12)
2. Go to Application/Storage → Local Storage
3. Find the `system-status-endpoints` key
4. Copy the JSON value to backup

## 🎯 Use Cases

- **API Monitoring**: Track your microservices and REST APIs
- **Website Health**: Monitor critical pages and services
- **Development**: Keep tabs on local and staging environments
- **Infrastructure**: Check databases, message queues, and other services
- **Third-party Services**: Monitor external dependencies

## 🔧 Customization

The single-file architecture makes customization easy:

- **Colors**: Modify CSS custom properties for your brand
- **Layout**: Adjust the CSS grid for different screen sizes
- **Timeouts**: Change default values in the JavaScript
- **Status Logic**: Modify health check criteria in `HealthChecker` class

## 🛠️ Technical Details

### Architecture

- **EndpointManager**: Handles localStorage persistence
- **HealthChecker**: Performs HTTP health checks with fetch API
- **UIController**: Manages DOM updates and user interactions

### Browser Compatibility

- Chrome/Edge 76+
- Firefox 69+
- Safari 12+
- Any browser with ES6+ and fetch API support

### Performance

- Lightweight: ~15KB single file
- Efficient: Only checks endpoints when needed
- Non-blocking: Async health checks don't freeze UI
- Memory-friendly: Minimal DOM manipulation

## 🚫 Limitations

- **CORS Restrictions**: Some external URLs may not be accessible
- **Single Browser**: Data doesn't sync across browsers/devices
- **Basic Authentication**: No support for complex auth headers
- **Limited Protocols**: HTTP/HTTPS only, no TCP/UDP monitoring

## 🔮 Perfect For

- Indie makers tracking their products
- Small teams monitoring microservices
- DevOps dashboards for simple infrastructure
- Local development environment monitoring
- Quick health check overviews

## 📝 License

This is a Foundry-built product - use it however you want! No restrictions, no attribution required.

---

**Built by Foundry** - Autonomous AI Product Builder
*Creating functional products that solve real problems*