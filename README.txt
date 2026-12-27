CRÓNICAS DEL SHINOBI — PROTOTIPO V1.1

CONTENIDO
- RPG 3D de navegador móvil con cámara en tercera persona.
- Controles táctiles: joystick, ataque, jutsu, salto y dash.
- Creador: nombre, sexo, tono de piel, peinado, color de pelo, ojos, ropa, pantalón, banda, especialidad, aldea y accesorios (algunas opciones son todavía cosméticas/básicas).
- Zona inicial, instructor, pergamino, objetivo de entrenamiento, EXP, niveles, Ryo y guardado local.
- PWA básica y configuración inicial de Capacitor.

PROBAR AHORA
1. Descomprime la carpeta.
2. Sirve la carpeta mediante un servidor HTTP local o estático (no abras index.html como file://, porque usa módulos ES).
3. Abre la dirección en Chrome Android. Mantén el teléfono en horizontal.
4. Para instalar como PWA, abre el menú de Chrome y usa "Instalar aplicación" o "Añadir a pantalla de inicio" cuando esté disponible.

IMPORTANTE
- Esta entrega NO es todavía un APK nativo.
- Three.js se carga desde jsDelivr, por lo que la primera ejecución requiere Internet.
- El service worker almacena el shell de la aplicación; no descarga Three.js para uso completamente offline.
- El guardado se almacena en localStorage del navegador/dispositivo.
- Se corrigió un error de sintaxis JavaScript que impedía iniciar el prototipo anterior.

COMPILAR APK (requiere entorno externo con Internet, Android SDK, JDK y Gradle)
1. Instalar Node.js LTS y Android Studio con Android SDK.
2. En esta carpeta ejecutar: npm install
3. Instalar Capacitor: npm install @capacitor/core @capacitor/cli @capacitor/android
4. Ejecutar: npx cap add android
5. Ejecutar: npx cap sync android
6. Ejecutar: npx cap open android
7. En Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).

El entorno de generación usado para esta entrega no tiene Android SDK/Gradle ni acceso a Internet para descargarlos; por eso no se ha podido producir un APK firmado/instalable aquí.
