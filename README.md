# Fútbol Game - Android (Java)

Juego de fútbol simple para Android escrito en **Java**.

## Cómo se juega
- Toca la pantalla para mover al jugador (círculo azul con el número 10).
- Choca el balón con el jugador para chutarlo.
- Mete el balón en la portería amarilla (parte superior) para marcar goles.
- El marcador se muestra abajo.

## Estructura del proyecto
```
FutbolGame/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/futbol/
│       │   ├── MainActivity.java
│       │   └── GameView.java      ← lógica del juego + dibujo
│       └── res/
├── build.gradle
├── settings.gradle
├── gradle.properties
└── .github/workflows/build.yml    ← GitHub Actions
```

## Compilar localmente
1. Abre el proyecto en Android Studio.
2. Espera a que Gradle sincronice.
3. Pulsa Run o genera el APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Compilar con GitHub Actions
1. Sube este proyecto a un repositorio de GitHub.
2. Ve a la pestaña **Actions**.
3. Ejecuta el workflow **Build APK** (o haz push a `main`).
4. Cuando termine, descarga el artefacto **FutbolGame-APK**.

## Requisitos
- Android 7.0 (API 24) o superior
- Java 17

## Personalización rápida
- Cambia colores en `GameView.java` (método `initPaints`).
- Ajusta velocidad del jugador o del balón modificando `playerSpeed` y la fuerza del choque.
- Añade más jugadores o portería rival si quieres ampliar el juego.
