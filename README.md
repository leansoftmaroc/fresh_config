# 🧩 Fresh Config

Centralized **remote configuration** repository for the **Fresh Express Palettes** project.  
This repository provides dynamic key–value pairs used by the mobile app and backend services — allowing you to update constants and parameters **without redeploying the app**.

---

## 🌍 Overview

The configuration file is hosted as a simple JSON document, accessible publicly (or privately) via GitHub.  
The Flutter app fetches it at startup to load environment variables such as:

- API endpoints  
- Session handling keys  
- Date/time formats  
- Maintenance flags  
- Minimum supported app version  

---

## 📁 Repository Structure

```
fresh_config/
│
├── config.json        # Main configuration file
└── README.md          # Documentation
```

---

## ⚙️ Example `config.json`

```json
{
  "session_key": "session_id",
  "session_date_key": "Expires",
  "session_date_format": "EEE, dd MMM yyyy HH:mm:ss",
  "api_base_url": "https://api.freshexpress.ma",
  "maintenance_mode": false,
  "min_app_version": "1.0.0"
}
```

You can extend this file with any new parameters you want to control remotely.

---

## 🚀 Accessing the Config

In your Flutter app, simply fetch it using **Dio** or **http**:

```dart
import 'package:dio/dio.dart';

Future<Map<String, dynamic>> fetchRemoteConfig() async {
  const url = 'https://raw.githubusercontent.com/leansoftmaroc/fresh_config/main/config.json';
  final response = await Dio().get(url);
  return Map<String, dynamic>.from(response.data);
}
```

Then use it:
```dart
final config = await fetchRemoteConfig();
print(config['api_base_url']);
```

---

## 🧠 Usage in Auth System

The app uses this config to dynamically determine:
- Which cookie key to read (`session_key`)
- Which field contains expiry date (`session_date_key`)
- How to parse date format (`session_date_format`)

Example:
```dart
final sessionKey = config['session_key'];
final dateFormat = config['session_date_format'];
```

---

## 🔐 Security Notes

- Keep the repository **public** only if it contains non-sensitive parameters.
- For sensitive or production-only configs, make it **private** and access via:
  - GitHub API with token
  - Your own backend proxy endpoint

---

## 🧰 Maintenance

To update values:
1. Edit `config.json`
2. Commit your changes  
3. Push to GitHub  
   ```bash
   git add config.json
   git commit -m "🔧 Updated session date format"
   git push origin main
   ```
4. Clients will fetch the new config automatically next time they start the app.

---

## 👨‍💻 Maintained By
**LeanSoft Maroc**  
🧠 Project Lead: Mohamed Motaouakkel  
🌐 [leansoftmaroc.com](https://leansoftmaroc.com)

---

© 2025 LeanSoft Maroc – All rights reserved.
