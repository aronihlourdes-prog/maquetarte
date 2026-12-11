# MaquetArte – proyecto Android (Capacitor)

Requisitos: Node 18+, Android Studio (JDK 17), cuenta de Google Play Console.

## Probar
    npm install
    npm run sync          # compila el CSS y copia www/ a Android
    npx cap open android  # abre Android Studio; pulsa Run

## Publicar en Play Store
1. Android Studio > Build > Generate Signed App Bundle (AAB). Crea tu keystore y GUARDALA con su clave (sin ella no puedes actualizar la app).
2. Activa "Play App Signing" al subir el .aab en Play Console.
3. Cambia `versionCode` / `versionName` en android/app/build.gradle en cada actualizacion.
4. Iconos: Android Studio > clic derecho en res > New > Image Asset (usa el logo M de MaquetArte).
5. Ficha de la tienda: politica de privacidad (URL), capturas, y Seguridad de los datos = "No se recopilan ni comparten datos".

## Seguridad incluida
- Cero permisos en el manifiesto (sin INTERNET, camara, ubicacion, etc.).
- Contenido 100% local: React, Tailwind y fuentes empaquetados, sin CDN.
- CSP estricta (solo recursos propios, sin scripts inline, sin red).
- allowBackup=false, trafico HTTP en claro bloqueado, depuracion web desactivada.
- Navegacion externa bloqueada (allowNavigation vacio).
- Release con minify + shrinkResources.
