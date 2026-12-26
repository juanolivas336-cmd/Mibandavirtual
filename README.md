# Mi Banda Virtual — prototipo Android 0.1.0

Este es un proyecto Android Studio (Kotlin + WebView) que contiene un prototipo inicial de la interfaz y el motor de audio de prueba.

## Incluye
- Pantalla principal con estilo Balada y 90 BPM iniciales.
- Controles de volumen para batería, bajo, piano/órgano y pads.
- Generación básica de sonidos sintetizados para probar el acompañamiento.
- Captura del micrófono y medidor de nivel de entrada.
- Selector visual de salida de audio.
- Selección manual de acordes para el acompañamiento de prueba.

## Limitaciones importantes
Esta versión **no** reconoce todavía automáticamente los acordes de una guitarra polifónica ni sigue automáticamente los cambios de tempo del músico. El acompañamiento es una demostración sintetizada sencilla, no instrumentos sampleados de calidad comercial. El selector de salida no fuerza el enrutamiento: Android administra audífonos, altavoz y dispositivos externos.

## Cómo generar el APK
1. Instala Android Studio actualizado en una computadora.
2. Abre la carpeta `MiBandaVirtual` como proyecto existente.
3. Deja que Android Studio sincronice Gradle e instale los componentes del SDK si los solicita.
4. Conecta un teléfono Android con depuración USB o usa un emulador.
5. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio generará el APK en `app/build/outputs/apk/debug/`.

Requisitos del proyecto: Android Gradle Plugin 8.7.3, JDK 17 o compatible, Android SDK 35; mínimo Android 8.0 (API 26).

## Prueba de micrófono
En el teléfono, concede el permiso de micrófono cuando la aplicación lo solicite. Usa audífonos para evitar realimentación acústica. El nivel de entrada solo muestra señal; no implica reconocimiento de acordes.
