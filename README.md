# 🎉 Festividades

**App multiplataforma para consultar, guardar y organizar las festividades de distintos países.**
Proyecto final del CFGS de Desarrollo de Aplicaciones Multiplataforma (DAM) · CIFP Juan de Herrera, Valladolid · 2025.

![Pantallas de la app: bienvenida, inicio de sesión y lista de países](capturas.jpg)

▶️ [Ver vídeo de la app](https://drive.google.com/file/d/144cV3cduDdhbd3hLNRtqk94vVRAJVSnH/view?usp=share_link) · 📄 [Memoria del proyecto](https://github.com/user-attachments/files/20409751/2DAM_PROY_Yunevych_Karyna.pdf) · 📊 [Presentación](https://github.com/user-attachments/files/20409753/2DAM-PRES_.Yunevych_Karyna.pdf)

---

## ¿Por qué esta app?

La movilidad internacional no para de crecer, y conocer las festividades locales ayuda a integrarse en un país nuevo. Muchas personas que emigran o viajan no conocen las fechas ni las tradiciones del lugar al que llegan, y no existía una app sencilla para consultarlas, guardarlas y organizarlas.

**Para quién:** viajeros, personas expatriadas y cualquiera con vínculos interculturales.

## Funcionalidades

- 🌍 **Consulta de festividades** de distintos países, con su nombre y fecha.
- ⭐ **Favoritos:** guarda las festividades que más te interesan.
- 📅 **Calendario personal:** añade festividades a tu propio calendario y consúltalas por fecha.
- 👤 **Cuentas de usuario:** registro e inicio de sesión con email; cada usuario tiene su propio espacio.
- ✉️ **Verificación por email:** la cuenta no se activa hasta confirmar el correo.
- ⚙️ **Gestión de la cuenta:** cerrar sesión y eliminar la cuenta.

## Tecnologías

| | |
|---|---|
| **App** | Flutter · Dart |
| **Backend** | Firebase Authentication · Cloud Firestore |
| **Calendario** | [table_calendar](https://pub.dev/packages/table_calendar) |
| **Validación** | [email_validator](https://pub.dev/packages/email_validator) |
| **Metodología** | Scrum |

## Estructura

```
lib/
├── main.dart
├── pantallas_principales/   # bienvenida, inicio de sesión y registro
└── menu/                    # países, festividades, favoritos, calendario y cuenta
```

Los datos se guardan en Firestore:

- `countries/{país}/holidays` → festividades de cada país
- `users/{uid}/favorites` → favoritos de cada usuario
- `users/{uid}/calendar` → calendario personal de cada usuario

## Cómo ejecutarla

Necesitas [Flutter](https://docs.flutter.dev/get-started/install) (SDK 3.7 o superior).

```bash
git clone https://github.com/karynayunevych/app_festividades.git
cd app_festividades
flutter pub get
flutter run
```

La app usa un proyecto de Firebase. Para conectarla a tu propio proyecto, configúralo con [FlutterFire CLI](https://firebase.google.com/docs/flutter/setup): `flutterfire configure`.

---

## 🇬🇧 In English

**Festividades** is a cross-platform Flutter app to browse public holidays from different countries, save favourites and organise them in a personal calendar. It uses Firebase Authentication (with email verification) and Cloud Firestore. It was my final project for the Higher Vocational Diploma in Multiplatform App Development (DAM), built with Scrum.

---

👩‍💻 **Karyna Yunevych** · [Portfolio](https://karynayunevych.github.io) · [LinkedIn](https://www.linkedin.com/in/karynayunevych)
