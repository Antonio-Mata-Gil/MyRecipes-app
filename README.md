# MyRecipes 🍽️

MyRecipes es una aplicación de recetas desarrollada con Angular, Ionic y Capacitor. Se puede ejecutar en el navegador durante el desarrollo y compilar como aplicación Android con Android Studio.

## Requisitos

- Node.js y npm
- Android Studio, con Android SDK instalado
- Un emulador Android configurado en Android Studio o un dispositivo Android conectado por USB

## Descargar e instalar dependencias

Clona el repositorio y entra en la carpeta del proyecto:

```bash
git clone https://github.com/Antonio-Mata-Gil/MyRecipes-app.git
cd MyRecipes-app
npm install
```

La aplicación utiliza Firebase. Antes de compilar, copia la carpeta `environments` en la raíz de `src/`. Debe contener estos dos archivos:

- `environment.ts`
- `environment.prod.ts`

Ambos archivos deben contener las variables de entorno con la configuración de Firebase necesaria para el proyecto.

## Ejecutar en el navegador

Inicia el servidor de desarrollo:

```bash
npm start
```

Abre [http://localhost:4200](http://localhost:4200). Para detenerlo, pulsa `Ctrl+C` en la terminal.

## Compilar y abrir en Android Studio

El proyecto Android ya está incluido en la carpeta `android/`. Desde la raíz del proyecto, ejecuta:

```bash
npm run android:open
```

Este comando compila la aplicación web, sincroniza los archivos con Capacitor y abre el proyecto Android en Android Studio. También se puede ejecutar cada paso por separado:

```bash
npm run build
npm run cap:sync
npm run cap:open
```

En Android Studio:

1. Espera a que termine la sincronización de Gradle.
2. Selecciona un emulador o conecta un dispositivo con la depuración USB activada.
3. Pulsa **Run** (▶) para instalar e iniciar la aplicación.

Cada vez que cambies el código web, vuelve a ejecutar `npm run android:build` para compilarlo y sincronizarlo antes de ejecutar la app desde Android Studio.

## Generar e instalar un APK de prueba

En Android Studio, selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**. El APK de depuración se genera en:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

También se puede generar desde la terminal en Windows:

```powershell
cd android
.\gradlew.bat assembleDebug
```

Instala el APK en un dispositivo de prueba transfiriendo el archivo e iniciándolo desde Android, o usa Android Studio para ejecutarlo directamente. Android puede solicitar autorización para instalar aplicaciones de esa fuente.

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm start` | Ejecuta el servidor de desarrollo Angular. |
| `npm run build` | Compila la aplicación web. |
| `npm test` | Ejecuta las pruebas unitarias. |
| `npm run android:build` | Compila la aplicación y sincroniza Android con Capacitor. |
| `npm run android:build:prod` | Compila para producción y sincroniza Android. |
| `npm run android:open` | Compila, sincroniza y abre el proyecto en Android Studio. |
| `npm run cap:sync` | Sincroniza los cambios web y los plugins con Android. |
