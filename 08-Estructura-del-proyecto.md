
## Índice

- [Escenas del Juego](#escenas)
- [Entidades del Juego](#entidades)
- [Managers](#managers)

---

## **Escenas**

**Ruta**: `/frontend/src/scenes`

Las **Escenas** representan las distintas pantallas o contenidos del videojuego. Cada escena se puede exportar como una clase de JavaScript, lo que permite declarar su constructor y crear métodos personalizados. Las escenas suelen trabajar con los siguientes métodos:

- `preload()`: Carga los recursos necesarios para la escena.
- `create()`: Se ejecuta después de cargar los recursos, creando los objetos del juego.
- `update()`: Se llama en cada frame para ejecutar la lógica actualizada del juego.

### Escenas principales:

- **GameScene**: Escena principal del juego, donde se instancian elementos como el mapa, jugador, enemigos, objetos y colisiones.
- **InventoryScene**: Inventario del jugador, accesible con la tecla "I". Permite equipar, desequipar y actualizar estadísticas.
- **TrainingScene**: Escena para mejorar atributos del personaje, accesible con la tecla "E".
- **TeleportScene**: Permite al jugador teletransportarse a hogueras descubiertas.
- **CombatScene**: Maneja los combates por turnos, mostrando animaciones del jugador y enemigo.
- **BossScene**: Combates contra jefes, con un sistema en tiempo real basado en el patrón de ataque del jefe.

---

## **Entidades**

**Ruta**: `/frontend/src/entities`

Se ha creado una jerarquía de clases para evitar la repetición de código:

### Descripción de clases:

- **Entity**: Clase base para todas las entidades del juego. Define propiedades como posición, sprite y métodos comunes.
- **Player**: Controla al jugador, incluye métodos de interacción, movimiento, estadísticas, etc.
- **CombatEntity**: Base para entidades que participan en combate. Define hitbox, movimiento, seguimiento al jugador y eliminación.
- **Enemy**: Enemigos estándar. Hereda de CombatEntity y establece una hitbox común.
- **Boss**: Jefes de zona. Atributos especiales como velocidad, radio de interacción y hitbox personalizada.
- **NPC**: Clase para personajes no jugables. Incluye el método `interact()` para activar diálogos.
- **Trainer**: NPC que mejora las estadísticas del jugador mediante diálogos interactivos.
- **Fireplace**: Hoguera del juego. Permite descansar, curarse, teletransportarse y reiniciar enemigos.
- **Objects**: Maneja el comportamiento de los objetos en el suelo (loot, consumibles...).

---

## **Managers**

**Ruta**: `/frontend/src/managers`

Se utiliza una carpeta `Managers` para organizar las clases responsables de la lógica interna del juego.

- **Camera**: Control de cámara que sigue al jugador.
- **Controls**: Define las teclas de movimiento e interacción del jugador.
- **Dialog**: Gestiona los diálogos con NPCs. Permite mostrar texto, elegir opciones y ocultar diálogo automáticamente.
- **GameState**: Comunicación con el backend para guardar y cargar el progreso del jugador desde la base de datos.
- **Map**: Define las capas del mapa y gestiona los assets necesarios.
- **Sound**: Maneja la reproducción y detención de música y efectos de sonido.

---

