# Práctica 5 — Bomberman (Qt / C++)

Recreación del clásico **Bomberman** con interfaz gráfica desarrollada en **C++17 y Qt** (Widgets + Multimedia) como quinta práctica de Informática II.

Incluye sistema de juego completo: mapa con paredes y ladrillos destructibles, bombas con cuenta regresiva y explosión en cadena, enemigos con movimiento aleatorio, vidas, nivel, puntuación, puerta de salida por nivel, pantalla de inicio con animación, música y efectos de sonido, y ventana de récords.

## Contenido

| Archivo / carpeta | Responsabilidad |
|---|---|
| `main.cpp`, `VentanaJuego.cpp/.h` | Punto de entrada y menú principal (iniciar, récords, salir) |
| `Escena.cpp/.h` | Escena gráfica: mapa, temporizadores, nivel, puntuación, vidas y puerta |
| `Jugador.cpp/.h`, `Enemigo.cpp/.h`, `Entidad.cpp/.h` | Personaje, enemigos y lógica base de colisiones/animación |
| `Bomba.cpp/.h`, `Block.cpp/.h`, `Ladrillo.cpp/.h`, `Pared.cpp/.h` | Bombas, explosiones y bloques del mapa |
| `PanelInfo.cpp/.h` | HUD con tiempo, puntuación, vidas y nivel |
| `VentanaRecords.cpp/.h`, `VentanaPersonalizada.cpp/.h` | Ventana de récords y diálogos personalizados |
| `Resources.qrc`, `images/`, `sounds/`, `fuente/` | Sprites, audio y tipografía incrustados como recursos Qt |
| `Practica5_Bomberman.pro` | Proyecto qmake (Qt Widgets + Multimedia, C++17) |

Todos los recursos se cargan mediante el sistema de recursos de Qt (`:/images/...`, `:/sounds/...`, `:/fuente/...`), por lo que **no depende de rutas absolutas** y es portable.

## Compilación y ejecución

Requiere **Qt 5 o Qt 6** con los módulos `core`, `gui`, `widgets` y `multimedia`, y un compilador C++17.

Desde Qt Creator: abrir `Practica5_Bomberman.pro` y compilar/ejecutar.

Por terminal, desde la raíz del repositorio:

```bash
qmake Practica5_Bomberman.pro
make          # en Windows con MinGW: mingw32-make
./Practica5_Bomberman
```

## Controles

- **Flechas / WASD**: mover al personaje.
- **Espacio**: colocar una bomba.

## Evolución

Esta es la versión final y más completa del proyecto (recursos Qt, audio, pantallas y HUD). La implementación inicial de la práctica permanece en el historial de commits de Git, como registro del proceso de desarrollo.
