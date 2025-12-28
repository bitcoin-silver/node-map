# BitcoinSilver Node Map

Real-time visualization of BitcoinSilver network nodes on an interactive world map.

## Architecture

**Secure Setup:**
- Frontend: GitHub Pages (public, static HTML)
- Backend: Your existing BTCS backend at `~/work/wallet/backend`
- RPC Credentials: Kept safe on backend server (never exposed publicly)

## Features

- 🌍 Interactive world map showing all connected nodes
- 📍 Individual markers for each peer with actual geolocation
- 🏷️ Version and IP type labels (IPv4/IPv6)
- 📊 Network statistics (total nodes, countries, avg ping)
- 🔄 Auto-refresh every 30 seconds
- 📱 Mobile responsive
- 🔒 Secure: RPC credentials never exposed to public

## Setup

### 1. Backend (Already Done!)

The `/api/peers` endpoint has been added to your existing backend at:
`~/work/wallet/backend/src/server.js`

**Dependencies installed:**
- ✅ `geoip-lite` - For IP geolocation

### 2. Update Frontend API URL

Edit `index.html` line 249 and change:
```javascript
const API_URL = 'https://your-backend-url.com/api/peers';
```

To your actual backend URL, for example:
```javascript
const API_URL = 'https://btcs-api.yourdomain.com/api/peers';
```

### 3. Deploy Frontend to GitHub Pages

```bash
cd ~/work/bitcoinsilver/node-map
git init
git add .
git commit -m "Add BitcoinSilver node map"
git remote add origin https://github.com/bitcoinsilver/node-map.git
git push -u origin main
```

Then enable GitHub Pages:
- Go to repository Settings → Pages
- Source: `main` branch, `/` (root) folder
- Save

### 4. Enable CORS on Backend

Make sure your backend allows requests from GitHub Pages. In your backend's CORS config, allow:
```
https://bitcoinsilver.github.io
```

## Local Testing

```bash
cd ~/work/bitcoinsilver/node-map
python3 -m http.server 8000
# Visit: http://localhost:8000
```

## How It Works

1. Frontend (GitHub Pages) makes request to `/api/peers`
2. Backend receives request, calls Bitcoin RPC `getpeerinfo`
3. Backend adds geolocation (lat/lon) using `geoip-lite`
4. Backend returns JSON with peer data
5. Frontend displays markers on map

## API Endpoint

**GET** `/api/peers`

Returns:
```json
{
  "peers": [
    {
      "addr": "1.2.3.4:5678",
      "country": "US",
      "countryCode": "US",
      "lat": 37.7749,
      "lon": -122.4194,
      "network": "ipv4",
      "subver": "/BitcoinSilver:1.0.0/",
      "pingtime": 0.123,
      "inbound": false
    }
  ],
  "count": 1
}
```

## Technologies

- **Leaflet.js** - Interactive maps
- **geoip-lite** - Server-side IP geolocation
- **BitcoinSilver RPC** - Node peer data
- **Express.js** - Backend API

## Security

✅ RPC credentials kept server-side
✅ Public frontend only calls your API
✅ CORS protection
✅ Rate limiting on backend

## License

MIT
