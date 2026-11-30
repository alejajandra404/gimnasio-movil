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
