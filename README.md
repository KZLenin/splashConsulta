Consultar sobre la implementación de una apk con ionic angular:
•	Icono personalizado
Normalmente una aplicación realizada con ionic, viene con el icon predeterminado de Capacitor

Para iniciar colocamos el siguiente comando:
npm install @capacitor/assets --save-dev
En la carpeta assets que debe estar en la carpeta raiz debemos tener las imágenes que vayamos a usar.
assets/
├── icon-only.png
├── icon-foreground.png
├── icon-background.png
├── splash.png
└── splash-dark.png

Los archivos de íconos deben tener al menos 1024 px x 1024 px.
Los archivos de pantalla de inicio deben tener al menos 2732 px x 2732 px.
Posterior a esto, se debe ejecutar el siguiente comando
npx capacitor-assets generate

 <img width="226" height="406" alt="image" src="https://github.com/user-attachments/assets/1a45310a-12aa-4d27-9ae6-5d026d0e1a8c" />

•	Splash Screen
El splash screen es la animación que podemos observar al abrir nuestra aplicación, y de igual manera ya viene predeterminado con el de Capacitor.
Para iniciar colocamos el siguiente comando:
npm install @capacitor/splash-screen.
Posterior a ello, Configuramos el archivo capacitor.config.ts agregando algo como:

plugins: {
  SplashScreen: {
    // ⏱ Tiempo que dura visible la pantalla de inicio (en milisegundos)
    launchShowDuration: 3000,

    // ✅ Indica si la pantalla debe ocultarse automáticamente después del tiempo anterior
    launchAutoHide: true,

    // 🎞️ Duración de la animación de desvanecimiento (fade out) al ocultar el splash
    launchFadeOutDuration: 3000,

    // 🎨 Color de fondo del splash screen (en formato hexadecimal ARGB: #AARRGGBB)
    // "#ffffffff" = blanco opaco
    backgroundColor: "#ffffffff",

    // 🖼️ Nombre del recurso de imagen del splash para Android
    // (por ejemplo, el archivo "splash.png" dentro de drawable)
    androidSplashResourceName: "splash",

    // 📏 Modo de ajuste de la imagen en la pantalla
    // CENTER_CROP: recorta la imagen para llenar toda la pantalla
    androidScaleType: "CENTER_CROP",

    // 🔄 Muestra un indicador de carga (spinner) mientras el splash está activo
    showSpinner: true,

    // ⚙️ Tamaño del spinner en Android ("small", "large", etc.)
    androidSpinnerStyle: "large",

    // ⚙️ Tamaño del spinner en iOS ("small", "large", etc.)
    iosSpinnerStyle: "small",

    // 🎨 Color del spinner
    spinnerColor: "#999999",

    // 🖥️ Hace que el splash ocupe toda la pantalla (oculta barra de estado y botones)
    splashFullScreen: true,

    // 🧭 Modo inmersivo (oculta también la barra de navegación en Android)
    splashImmersive: true,

    // 🧩 Nombre del diseño XML de Android usado como layout del splash
    // (normalmente se encuentra en android/app/src/main/res/layout/)
    layoutName: "launch_screen",

    // 💬 Si está en true, el splash se muestra como un "diálogo" modal encima de la app
    // útil para ciertos dispositivos o configuraciones de pantalla
    useDialog: true,
  },
},

Se puede modificar las propiedades al gusto del developer


AndroidManifest.xml

El archivo AndroidManifest.xml permite configurar permisos y comportamientos de la app en Android.
Se encuentra en:

android/app/src/main/AndroidManifest.xml


Algunas configuraciones importantes que pueden incluirse o modificarse
Tambien podemos forzar el splash Screen para que se vea en todos los dispositivos poniendo el SplashScreen en 0 y añadiendo como función en 
•	AndroidManifest.xml
