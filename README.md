<div align="center">

# 💬 ChatMe

**A real-time messaging app built with Flutter, GetX and Firebase.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GetX](https://img.shields.io/badge/State-GetX-8A2BE2?style=flat-square)

</div>

<!-- SCREENSHOTS: add 3-4 images in /screenshots and paste the gallery here -->

## ✨ Features

- **Google Sign-In** with Firebase Authentication
- **Real-time one-to-one chat** powered by Cloud Firestore
- **Image messages** with full-screen photo viewer
- **Contacts list** and **user profile**
- Onboarding / welcome flow
- **Route middlewares** for auth guards
- Multi-language support via GetX translations

## 🏗️ Architecture

Every screen follows a modular **GetX pattern**: `view` · `controller` · `state` · `bindings`

```
lib/
├── common/   # entities, routes, middlewares, services, store, utils, widgets, langs
└── pages/    # welcome · signin · application · contacts · message · chat · profile
```

## 🧱 Tech stack

`get` · `cloud_firestore` · `firebase_auth` · `google_sign_in` · `firebase_storage` · `image_picker` · `photo_view` · `flutter_screenutil`

## 🚀 Getting started

```bash
git clone https://github.com/mohamedwagdy581/chat_me.git
cd chat_me
flutter pub get
# Add your own Firebase project config
flutter run
```

## 👤 Author

**Mohamed Wagdy**, Flutter & iOS Developer · [GitHub](https://github.com/mohamedwagdy581) · [Email](mailto:mohamedwagdy2030@outlook.com)
