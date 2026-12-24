# Práctica 5 — Bomberman (Qt / C++)

Implementación del juego **Bomberman** con interfaz gráfica, desarrollada en **C++17 con Qt Widgets** y configurada con **CMake**.

## Requisitos

- CMake 3.16 o superior
- Qt 5 o Qt 6 (módulo `Widgets`)
- Compilador C++17

## Compilación y ejecución

```bash
cmake -S . -B build
cmake --build build
./build/Practica_5        # en Windows: .\build\Debug\Practica_5.exe
```

También puede abrirse directamente como proyecto CMake en Qt Creator.

## Estructura

| Archivo | Responsabilidad |
|---|---|
| `main.cpp`, `mainwindow.cpp/.h`, `mainwindow.ui` | Punto de entrada y ventana principal |
| `personaje.cpp/.h` | Personaje controlado por el jugador |
| `bomba.cpp/.h` | Bombas y su lógica de detonación |
| `enemigos.cpp/.h` | Enemigos del tablero |
| `imgs/` | Recursos gráficos (rutas relativas, sin depender de rutas absolutas del equipo original) |

> La carpeta `build/` y el archivo `CMakeLists.txt.user` (artefactos generados por el entorno) fueron retirados del repositorio y se ignoran mediante `.gitignore` para no volver a versionar compilaciones.
