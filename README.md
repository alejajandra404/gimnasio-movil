# Práctica 25 – El gimnasio de bolsillo: React Native y el APK

Como no tengo celular Android, todo lo probé en el emulador de Android Studio.

## Ejercicio 1: el catálogo

El catálogo en Expo Go:

![Catálogo](evidencias/practica-25/01-catalogo.png)

### ¿En qué se diferencia una app de React Native de una página web dentro de una app?

Una página web dentro de una app es como meter un navegador escondido en la app, que muestra HTML y CSS como cualquier página. En React Native no hay HTML ni navegador: el código de React corre dentro del teléfono y cada `<View>`, `<Text>` o `<Image>` se convierte en una pieza de pantalla de Android de verdad, la misma que usaría una app hecha en Kotlin. Por eso no pude usar `<div>`, `<p>` ni `<img>`, sino `<View>`, `<Text>` e `<Image>`, el `onClick` se volvió `onPress`, y en lugar de CSS los estilos van en un `StyleSheet`.

### ¿Qué archivos de React se reusaron sin cambios y por qué se pudo?

Se reusaron `tipos.ts`, `servicios/gimnasio.ts` y `hooks/useClases.ts`. En mi app de React los dos primeros se llaman `clase.ts` y `clasesServicio.ts`, pero tienen lo mismo. El `useClases.ts` del código base hace lo mismo que el mío, solo que está un poco más completo (por las prácticas pasadas), así que usé ese.

Se pudo porque ninguno de esos archivos dibuja nada en la pantalla: solo tienen los tipos de los datos, las llamadas a la API con axios y un hook con `useState` y `useEffect`, y todo eso funciona igual en React Native.

### ¿Por qué en el celular no sirve http://localhost:3000?

Porque `localhost` quiere decir que está en esta misma máquina. En la computadora apunta a la computadora, pero en el celular (o en el emulador) apunta al propio celular, y ahí no está corriendo el backend. Por eso en el `.env` está la IP de mi computadora en la red (`http://10.8.8.187:3000`). Antes de empezar abrí `http://10.8.8.187:3000/clases` y si salieron las clases.

## Ejercicio 2: el GPS y el APK

La distancia al gimnasio:

![Distancia al gimnasio](evidencias/practica-25/02-distancia-al-gimnasio.png)

Negando el permiso de ubicación:

![Sin permiso de ubicación](evidencias/practica-25/03-sin-permiso-ubicacion.png)

Los permisos de ubicación en el `AndroidManifest.xml` que generó `npx expo prebuild`:

![AndroidManifest con los permisos](evidencias/practica-25/04-androidmanifest-permisos.png)

El APK release con `gradlew assembleRelease`:

![BUILD SUCCESSFUL](evidencias/practica-25/05-build-successful.png)

La app instalada en el emulador:

![App instalada](evidencias/practica-25/06-app-instalada.png)

### ¿Qué agregó expo prebuild al AndroidManifest.xml y de dónde lo sacó?

Agregó los permisos de ubicación `ACCESS_COARSE_LOCATION` y `ACCESS_FINE_LOCATION`, que salen del plugin `expo-location` que viene en el `app.json`. También agregó el permiso `VIBRATE`, que sale del módulo `expo-haptics`, y `android:usesCleartextTraffic="true"`, que sale de `expo-build-properties` en el `app.json` y deja que la app use la API con `http://`. Además trae `INTERNET` y otros permisos que Expo pone siempre. 

### ¿Qué hace la app si se niega el permiso de ubicación y por qué es importante?

Si se niega, arriba sale "Sin permiso de ubicación" y ya no intenta leer el GPS, pero el catálogo sigue funcionando igual. Es importante porque cada persona decide si comparte su ubicación, y la distancia es solo un extra.

---

# Práctica 26 – Mi credencial del gimnasio: Ionic, Capacitor y el APK

El proyecto está en la carpeta `credencial/`. Como no tengo celular Android, la parte del teléfono la probé en el emulador de Android Studio.

## Ejercicio 1: la credencial

El error cuando el nombre tiene menos de 3 letras:

![Error del nombre](evidencias/practica-26/07-error-nombre.png)

La credencial con la foto de la webcam, después de recargar la página:

![Credencial en el navegador](evidencias/practica-26/08-credencial-navegador.png)

### ¿Qué hace Ionic y qué hace Capacitor? ¿Por qué se necesitan los dos?

Ionic son los componentes que hacen que la página se vea como una app de celular, como la barra de arriba (`ion-header`), los botones (`ion-button`) o los campos del formulario (`ion-input`, `ion-select`). Solo se encarga de cómo se ve. Capacitor es el que mete la página de Angular dentro de una app de Android para poder hacer el APK, y con sus plugins deja usar cosas del teléfono, como la cámara (`@capacitor/camera`) y guardar datos (`@capacitor/preferences`). Se necesitan los dos porque Ionic solo no se puede instalar ni usar la cámara del teléfono, y Capacitor solo metería la página pero se vería como una página web normal.

### ¿Qué hace Preferences.set en el navegador y qué hace en Android?

En el navegador guarda la credencial en el `localStorage`. Al recargar la página la credencial sigue ahí, y al darle Borrar credencial la clave desaparece.

En Android la guarda en el almacenamiento propio de la app, en un archivo `CapacitorStorage.xml` adentro del teléfono, con el mismo texto JSON. Por eso, aunque cierre la app y la vuelva a abrir, la credencial sigue ahí.

### ¿En qué se diferencia de la app de React Native (Práctica 25)?

En la Práctica 25 no había HTML, cada `<View>` o `<Text>` se convertía en una pieza de pantalla de Android de verdad. Aquí la app es una página web de Angular normal, con HTML y CSS, que Capacitor mete dentro de un navegador escondido adentro de la app. 

## Ejercicio 2: el APK

La copia de la web en `android/app/src/main/assets/public`, con el `index.html`:

![Carpeta assets/public](evidencias/practica-26/09-assets-public.png)

El APK generado en Android Studio con Generate APKs:

![Build successful](evidencias/practica-26/10-build-successful.png)

La app instalada en el emulador:

![App en el menú](evidencias/practica-26/11-app-menu.png)

Al pulsar Tomar foto se abre la cámara de Android:

![Cámara](evidencias/practica-26/12-camara.png)

La credencial con la foto de la cámara:

![Credencial en el teléfono](evidencias/practica-26/13-credencial-telefono.png)

### ¿Qué hay en android/app/src/main/assets/public/ y de dónde salió?

Ahí está la página de Angular ya compilada, el `index.html`, los archivos `.js`, el `.css`, el `avatar.svg` y el `favicon.ico`. Salió de la carpeta `dist/credencial/browser` que creó `ng build`, y `npx cap add android` la copió ahí. 

### ¿Por qué hay que correr npx cap sync después de cambiar el código?

Porque el APK no usa los archivos de `src/`, sino la copia que está en `assets/public`. Si cambio el código, primero `ng build` crea la versión nueva en `dist`, pero la copia de Android sigue siendo la vieja hasta `npx cap sync`, que la vuelve a copiar (y actualiza los plugins).
