# 🎮 Forge2D Game - Juego de Física 2D

Juego de física 2D con Flutter, Flame y Forge2D. Lanza alienígenas contra enemigos usando drag-to-shoot.

![Flutter](https://img.shields.io/badge/Flutter-3.9.2+-02569B) ![Flame](https://img.shields.io/badge/Flame-1.33.0-FF6D00) ![Forge2D](https://img.shields.io/badge/Forge2D-0.14.2+-4CAF50)

## 🎯 Objetivo
Eliminar todos los enemigos golpeándolos con velocidad > 35 unidades.

## ✨ Características
- ✅ Mecánica Drag-to-Shoot con indicador visual
- ✅ Física realista (gravedad, fricción, rebote)
- ✅ 4 colores de alienígenas, 5 tipos de ladrillos
- ✅ Sistema de colisiones con detección de impacto
- ✅ Regeneración automática del jugador
- ✅ Multiplataforma (Android, iOS, Web, Desktop)

## 🛠 Stack Tecnológico
```yaml
Flutter: ^3.9.2
Flame: ^1.33.0              # Motor de juegos 2D
Flame Forge2D: ^0.19.2+1    # Física
Forge2D: ^0.14.2+1          # Motor Box2D
flame_kenney_xml: ^0.1.1+17 # Spritesheets
xml: ^6.6.1
equatable: ^2.0.7
```

## 🏗 Arquitectura

### Componentes Principales

**1. MyPhysicsGame** (`game.dart`)
- Gravedad: Vector2(0, 10)
- Cámara: 800×600 fija
- Gestiona ciclo de vida y victoria

**2. Player** (`player.dart`)
- Tamaño: 5×5, forma circular
- Estático → Dinámico al lanzar
- Impulso: dragDelta × -50
- Auto-eliminación: 5s, fuera de pantalla, inactivo

**3. Brick** (`brick.dart`)
- 5 tipos: explosive, glass, metal, stone, wood
- 8 tamaños: 70×70 hasta 220×220
- 3 estados de daño: none, some, lots
- Propiedades físicas variables

**4. Enemy** (`enemy.dart`)
- 8 variantes: 4 colores × 2 tipos (normal/boss)
- Eliminación por impacto: velocidad > 35
- ContactCallbacks para detectar colisiones

**5. Ground** (`ground.dart`)
- Estático, fricción 0.3
- Línea horizontal en parte inferior

**6. Background** (`background.dart`)
- Sprite ajustado a cámara

**7. BodyComponentWithUserData** (`body_component_with_user_data.dart`)
- Clase base para sistema de colisiones
- Establece userData en cuerpos físicos

## 🎲 Mecánicas

### Secuencia de Inicio
```
1. Background + Ground + Player
2. 5 Bricks (500ms entre cada uno)
3. Espera 2s
4. 3 Enemies (1s entre cada uno)
```

### Ciclo de Juego
```
1. Jugador arrastra alienígena
2. Línea naranja muestra trayectoria
3. Suelta → Lanza (impulso aplicado)
4. Colisiona con enemigos/ladrillos
5. Eliminación → Nuevo jugador aparece
6. Sin enemigos → "You win!"
```

### Sistema de Colisiones
```dart
// Enemy detecta impacto
beginContact(other, contact) {
  var velocity = |velocityA - velocityB|;
  if (velocity > 35) removeFromParent();
}
```

## 📦 Instalación

```bash
# Clonar e instalar
git clone <repo>
cd forge2d_game
flutter pub get

# Ejecutar
flutter run -d chrome      # Web
flutter run -d windows     # Windows
flutter run -d android     # Android
```

## 📁 Estructura
```
lib/
├── main.dart
└── components/
    ├── game.dart                           # Clase principal
    ├── player.dart                         # Jugador controlable
    ├── enemy.dart                          # Enemigos
    ├── brick.dart                          # Ladrillos
    ├── ground.dart                         # Suelo
    ├── background.dart                     # Fondo
    └── body_component_with_user_data.dart  # Base para colisiones

assets/
├── spritesheet_aliens.xml
├── spritesheet_elements.xml
├── spritesheet_tiles.xml
└── images/
    ├── colored_grass.png
    ├── spritesheet_aliens.png
    ├── spritesheet_elements.png
    └── spritesheet_tiles.png

bin/
└── generate_brick_file_names.dart  # Generador de mapeos
```

## ⚙️ Física

### Configuración
- **Gravedad**: 10 m/s² hacia abajo
- **Mundo**: 80×60 unidades (centro en 0,0)
- **Zoom**: 10 (escala Box2D)

### Propiedades por Tipo
| Material | Densidad | Fricción |
|----------|----------|----------|
| Glass | 0.5 | 0.2 |
| Wood | 0.25 | 0.6 |
| Player | 0.75 | 0.5 |
| Metal | 1.0 | 0.4 |
| Stone | 2.0 | 1.0 |

### Tipos de Cuerpos
- **Static**: Ground (no se mueve)
- **Dynamic**: Brick, Enemy, Player lanzado
- **Restitución**: 0.4 (rebote moderado)

## 🎨 Assets

### Sprites
- **Jugadores**: 4 colores × round
- **Enemigos**: 4 colores × (square + suit)
- **Ladrillos**: 5 materiales × 8 tamaños × 3 daños = 200+ combinaciones
- **Tiles**: grass.png para suelo

### Generación de Mapeos
```bash
dart run bin/generate_brick_file_names.dart
```
Analiza XML y genera función `brickFileNames()` con pattern matching.

## 🎮 Cómo Jugar

1. **Espera** a que aparezcan ladrillos y enemigos
2. **Arrastra** el alienígena para apuntar
3. **Suelta** para lanzar
4. **Golpea** enemigos con suficiente fuerza (>35)
5. **Gana** eliminando todos los enemigos

## 🔧 Desarrollo

### Herramientas
- `generate_brick_file_names.dart`: Genera mapeo de sprites
- Hot reload: `r` en terminal
- Hot restart: `R` en terminal

### Debugging
```bash
flutter run --debug
flutter run --profile
flutter run --release
```

## 📝 Notas Técnicas

### Sistema de Coordenadas
- Origen: Centro (0, 0)
- Y positivo: Hacia abajo
- Rango útil Box2D: 0.1m - 10m

### Optimizaciones
- Spritesheets XML (carga eficiente)
- Sin debug rendering (solo sprites)
- Resolución fija con letterboxing
- Pattern matching para 200+ sprites

### Patrones de Diseño
- **ECS**: Entity Component System (Flame)
- **Observer**: ContactCallbacks para colisiones
- **Factory**: Generación aleatoria de componentes

## 🐛 Solución de Problemas

**Pantalla negra**: Verifica que assets estén en `pubspec.yaml`
**Colisiones no detectadas**: Todos los componentes deben usar `BodyComponentWithUserData`
**Lag en web**: Usa `flutter run --release -d chrome`

## 📄 Licencia

Assets de [Kenney.nl](https://kenney.nl) bajo licencia CC0.

---

Desarrollado siguiendo un curso de Forge2D/Flame con actualizaciones a versiones modernas.
