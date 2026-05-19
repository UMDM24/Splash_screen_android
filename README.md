# Módulo de Inicialización y Splash Screen (Fase Inicial)

## Contexto de Ingeniería y Decisiones Arquitectónicas
Este módulo gestiona el punto de entrada de la aplicación (`MainActivity`) y la capa de presentación inicial. En lugar de depender de la API de Splash Screen nativa de Android 12+ o de sistemas de navegación complejos (Navigation Component), la arquitectura actual resuelve la transición de pantallas mediante el manejo de **estados declarativos** directamente en el árbol de Jetpack Compose, priorizando un control manual y fluido de la interfaz en la inicialización.

Además, en este punto del ciclo de vida, se realiza la instanciación temprana del helper de la base de datos (`dbHelper`), dejándolo listo en memoria para las futuras vistas.

## Lógica de Estado y Efectos Secundarios
El control del flujo operativo se divide en dos mecanismos clave:

1.  **Enrutamiento Condicional por Estado:** El renderizado de la UI depende de la variable de estado mutable `showSplash`. Mientras su valor sea `true`, el motor de Compose dibuja exclusivamente el componente `SplashScreen`. Cuando el callback actualiza el estado a `false`, se destruye la pantalla de carga y se da paso al bloque del contenido principal (actualmente en reserva/comentado).
2.  **Ejecución Asíncrona (Corrutinas):** Para evitar bloquear el hilo principal (Main Thread) de la interfaz, el temporizador de la pantalla de carga se envuelve en un bloque `LaunchedEffect`. Esto lanza una corrutina segura y consciente del ciclo de vida del Composable, ejecutando un `delay` de 3000 milisegundos (3 segundos) antes de invocar la función de orden superior `onTimeout`.

## Estructura de la Interfaz (UI)
El diseño del `SplashScreen` está construido de manera puramente declarativa utilizando contenedores de la librería estándar de Compose:
* **Surface:** Actúa como el lienzo raíz, ocupando el 100% de la pantalla (`fillMaxSize()`) y aplicando el color de fondo predeterminado del tema del sistema (`MaterialTheme.colorScheme.background`).
* **Box:** Contenedor de disposición que calcula las coordenadas necesarias para centrar su contenido de manera absoluta en ambos ejes (`Alignment.Center`).
* **Image:** Renderiza el logotipo de la aplicación leyendo directamente los recursos locales del proyecto (`R.drawable.ic_launcher_foreground`), con dimensiones restringidas a `200.dp`.

## Restricciones Técnicas Actuales
* **Carga Simulada:** El tiempo de visualización del Splash Screen es un tiempo estático de espera (`hardcoded`). Actualmente no reacciona a operaciones asíncronas reales (como la validación de integridad de la base de datos SQLite antes de abrir la UI principal).
* **Recursos Gráficos:** El compilador asume la existencia del archivo `ic_launcher_foreground` en el directorio local de recursos (`res/drawable`).
