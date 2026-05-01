# UDLAP Parking – Firebase Setup Guide

## 🔥 Firestore Security Rules
Paste these rules in Firebase Console → Firestore → Rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Users can only read/write their own profile
    match /usuarios/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }

    // Parking zones: anyone authenticated can read, only server/admin writes
    // (In production, use Cloud Functions to update spots atomically)
    match /estacionamientos/{zonaId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null; // Relax for dev; restrict in prod
    }

    // Reservations: user can read/write only their own
    match /reservaciones/{resId} {
      allow read, write: if request.auth != null && resource.data.uid == request.auth.uid;
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }

    // Reports: authenticated users can create
    match /reportes/{repId} {
      allow create: if request.auth != null;
      allow read: if false; // Only admin reads
    }
  }
}
```

## 📁 Firestore Collections Structure

### `usuarios/{uid}`
```json
{
  "uid": "firebase_uid",
  "nombre": "Emiliano Saucedo",
  "idInstitucional": "171234",
  "email": "emiliano@udlap.mx",
  "tipo": "estudiante",
  "vehiculo": "coche",
  "color": "Rojo",
  "placas": "ABC-1234",
  "discapacidad": false,
  "creadoEn": "ISO date string",
  "reservaActiva": null | { resId, zonaId, cajonId, zonaNombre, expiraEn }
}
```

### `estacionamientos/{zonaId}` (E2, E3, E5, E6)
```json
{
  "id": "E2",
  "nombre": "Central (E2)",
  "cajones": 16,
  "discapacitados": ["P15", "P16"],
  "motos": ["P13", "P14"],
  "bicicletas": ["P11", "P12"],
  "cajonesList": [
    { "id": "P1", "estado": "libre", "reservadoPor": null, "reservadoEn": null, "expiraEn": null },
    ...
  ]
}
```

### `reservaciones/{resId}`
```json
{
  "uid": "firebase_uid",
  "zonaId": "E2",
  "zonaNombre": "Central (E2)",
  "cajonId": "P3",
  "estado": "activa | cancelada | expirada",
  "creadoEn": "ISO date",
  "expiraEn": "ISO date",
  "finalizadoEn": "ISO date | null"
}
```

### `reportes/{repId}`
```json
{
  "uid": "firebase_uid",
  "nombre": "Emiliano Saucedo",
  "tipo": "ocupado | error | otro",
  "descripcion": "...",
  "zona": "E2",
  "cajon": "P3",
  "creadoEn": "ISO date"
}
```

## 🚀 Firebase Auth Configuration
- Enable **Email/Password** authentication in Firebase Console → Authentication → Sign-in method

## 📁 File Structure
```
udlap-parking/
├── index.html          ← Login/Register
├── home.html           ← Map + Parking grid
├── settings.html       ← User settings
├── css/
│   └── styles.css
├── js/
│   ├── firebase_config.js  ← Firebase init + exports
│   ├── auth.js             ← Login/Register logic
│   ├── app.js              ← Home page logic
│   └── settings.js         ← Settings logic
└── img/
    └── Mapa-udlap.png
```

## ⚠️ Production Notes
- Use **Cloud Functions** to handle reservation expiration server-side (don't rely only on client timer)
- Enable **Firebase App Check** for security
- Set up **Firestore indexes** for compound queries on `reservaciones` (uid + creadoEn)
