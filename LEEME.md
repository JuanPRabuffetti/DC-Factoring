# DC FACTORING - app Android (Capacitor)

Calculadora de descuento de cheques con el logo de DC FACTORING y el botón
"Generar PDF para el cliente" (el PDF se comparte desde el celular, por ejemplo por WhatsApp).

## Opción A: sacar el APK sin instalar nada (GitHub)

1. Entrá a github.com con tu cuenta y creá un repositorio nuevo (privado está bien).
2. Subí TODO el contenido de esta carpeta al repositorio, incluida la carpeta oculta `.github`
   (botón "Add file" > "Upload files", arrastrando todo).
3. Entrá a la pestaña **Actions**, elegí "Construir APK" y tocá **Run workflow**.
4. Cuando termine (5 a 10 minutos), abrí esa ejecución y descargá **DC-FACTORING-apk**
   (es un zip que adentro tiene `app-debug.apk`).
5. Pasá el APK al Samsung (WhatsApp, cable o Drive), abrilo y aceptá "Instalar apps de origen desconocido".

## Opción B: compilar en una computadora con Android Studio

1. Instalá Node.js 22 o más nuevo y Android Studio.
2. En esta carpeta: `npm install` y después `npx cap sync android`.
3. Abrí la carpeta `android` con Android Studio y elegí Build > Build APK(s).
   El archivo queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Cambiar algo de la calculadora

Se edita `www/index.html`. Después hay que volver a correr `npx cap sync android` y compilar de nuevo
(en la opción A, alcanza con subir el archivo cambiado: el APK se arma solo).
