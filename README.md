# Control Desparasitaciones — Firebase

SPA + Firebase (Auth + Firestore). **Sin backend propio**. Datos sincronizados en la nube por usuario.

## Pasos
1. Crea un proyecto en [Firebase Console].
2. Activa **Authentication** (Google o Email/Password).
3. Activa **Cloud Firestore** (modo production).
4. Copia tu `firebaseConfig` en `firebase-config.js` (usa el `.sample` de ejemplo).
5. Sube a GitHub y despliega en Vercel.

## Desarrollo local
Solo abre `index.html` o sirve con un server estático.

## Reglas Firestore (mínimas)
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isOwner() { return request.auth != null && request.resource.data.ownerUid == request.auth.uid; }
    function sameOwner() {
      return request.auth != null &&
             resource.data.ownerUid == request.auth.uid;
    }
    match /{coll}/{doc} {
      allow read: if sameOwner();
      allow create: if isOwner();
      allow update, delete: if sameOwner();
    }
  }
}
```

## Colecciones
`queens`, `males`, `breedings`, `litters`, `kittens`, `meds`, `protocols`, `plans`, `events`, `activity`

- Cada documento incluye `ownerUid`.
- IDs reutilizan los que ya genera la app (uuid).

