# Lía — Android (Kotlin + Compose)
Camina con Lía. Prototipo en desarrollo. Complementa tu bastón, no lo sustituye.

## Antes de abrir
> **Este código se escribió sin compilarlo** (no había Android SDK). Es normal que Android Studio marque algunos imports o ajustes menores en la primera compilación.

1. Android Studio (Ladybug o más nuevo), JDK 17.
2. Copia `local.properties.example` a `local.properties`; pon `sdk.dir` y `MAPS_API_KEY` (Maps SDK + Directions API).
3. Descarga el modelo (ver `app/src/main/assets/LEEME_MODELOS.md`).
4. Run en un celular real (la cámara no funciona bien en emulador).
5. Base de datos en la nube (opcional por ahora): `backend/001_esquema_y_semilla.sql`, una sola vez.

## Qué funciona y qué es solo interfaz
Ver la sección final de `docs/ARQUITECTURA.md` y el mensaje de entrega.
Pruebas: `./gradlew testDebugUnitTest`.
