# SoulsAdventure

**SoulsAdventure** es un juego de rol de acción inspirado en la saga *Dark Souls*, con mecánicas de juegos de rol como el combate por turnos. Desarrollado con JavaScript y Phaser 3. El juego dispone de combates contra enemigos, un mundo explorable, jefes desafiantes y un sistema de progresión de personaje.

## Índice

- [Escenas del Juego](#escenas)
- [Entidades del Juego](#entidades)
- [Managers](#managers)
- [Mecánicas del Juego](#mecánicas-del-juego)
- [Backend](#backend)

---

## Escenas

Ruta: `/frontend/src/scenes`

Cuando hablamos de **Escenas**, nos referimos a las diferentes pantallas o contenidos que se muestran en el videojuego. Además, se pueden exportar como clases de JavaScript, lo que permite declarar su constructor y crear métodos personalizados.

Las escenas suelen trabajar con los siguientes métodos:

- `preload()`: Se usa para cargar los recursos necesarios para la escena, como los assets.
- `create()`: Se ejecuta una vez que los recursos han sido cargados. Aquí se crean los objetos del juego y se inicializa todo.
- `update()`: Se llama en cada frame del juego. Aquí se ejecuta la lógica del juego que se actualiza constantemente (movimientos, colisiones, interacciones...).

Escenas principales del proyecto:

- **GameScene**: Escena principal, donde se declaran todas las instancias (Mapa, Player, Enemigos, Objetos y Colisiones).
- **InventoryScene**: Inventario del jugador. Se inicia al pulsar la tecla "I". Incluye métodos para equipar, desequipar, reemplazar y actualizar estadísticas.
- **TrainingScene**: Escena para mejorar atributos del personaje. Se accede interactuando con el *Trainer* (tecla "E").
- **TeleportScene**: Permite al jugador teletransportarse a hogueras descubiertas. Se accede al interactuar con una hoguera.
- **CombatScene**: Maneja los combates por turnos. Utiliza contenedores Phaser para mostrar animaciones de Player y Enemy.
- **BossScene**: Similar a CombatScene, pero con combates en tiempo real según el patrón de ataque del jefe.

---

## Entidades

Ruta: `/frontend/src/entities`

Para evitar repetición de código, se ha definido una jerarquía de clases con el siguiente árbol de herencia:

![image](https://github.com/user-attachments/assets/138f05f9-97dc-4509-8f3c-6efe7d1369b6)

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

## Managers

Ruta: `/frontend/src/managers`

Se utiliza una carpeta `Managers` para organizar las clases responsables de la lógica interna del juego.

- **Camera**: Control de cámara que sigue al jugador.
- **Controls**: Define las teclas de movimiento e interacción del jugador.
- **Dialog**: Gestiona los diálogos con NPCs. Permite mostrar texto, elegir opciones y ocultar diálogo automáticamente.
- **GameState**: Comunicación con el backend para guardar y cargar el progreso del jugador desde la base de datos.
- **Map**: Define las capas del mapa y gestiona los assets necesarios.
- **Sound**: Maneja la reproducción y detención de música y efectos de sonido.

---

## Mecánicas del Juego

### Atributos de Player

- **Salud**: Aumenta la vida máxima un 12% por cada punto.
- **Resistencia**: Mejora el bloqueo y reduce el daño recibido. Aumenta la efectividad de las pociones.
- **Fuerza**: Determina el daño base. Mejora ataques pesados y puede aturdir enemigos.
- **Velocidad**: Determina quién ataca primero. Aumenta precisión y evasión.

---

### Combate contra Enemigos

#### Iniciativa y Turnos

- **Inicio del combate**: Se compara la velocidad de jugador y enemigo.
- **Orden de ataque**: El personaje más rápido ataca primero.

#### Acciones del Jugador

![image](https://github.com/user-attachments/assets/57e8abd7-8fa7-4d88-ac9d-7479e6b78598)

- **Ataque Ligero**  
  - Rápido y preciso. Basado en la velocidad.  
  - Probabilidad de acierto:  
    ![image](https://github.com/user-attachments/assets/7803bd24-ab10-41fa-aacb-30a28b11b9e9)  
  - Daño:  
    ![image](https://github.com/user-attachments/assets/c340a5ac-1cdf-40af-92da-e5a46657400b)

  - Golpe Crítico:  
    ![image](https://github.com/user-attachments/assets/a4c0154c-24e5-4ddd-a322-c57f5ba0e347)  
    ![image](https://github.com/user-attachments/assets/419079ef-8a16-4837-90a2-38093833ffed)

- **Ataque Pesado**  
  - Lento pero poderoso. Basado en la fuerza.  
  - Probabilidad de acierto:  
    ![image](https://github.com/user-attachments/assets/09610775-fa9d-479e-95ea-61e250882979)  
  - Daño:  
    ![image](https://github.com/user-attachments/assets/5eff0e39-f493-46e2-a5fc-8d2ee6c9af55)

  - Efecto de Aturdimiento:  
    ![image](https://github.com/user-attachments/assets/455bbec1-6b9a-45ca-8705-d51261b706da)  
    Si se logra el aturdimiento, el enemigo pierde su próximo turno.  
    ![image](https://github.com/user-attachments/assets/632b92d2-8276-4989-877c-45503d40e5a4)

- **Bloqueo**  
  - Reduce el daño recibido.  
  - Probabilidad de bloqueo total basada en resistencia.  
  - Contraataque automático si el bloqueo es perfecto.  
  - Si no es total, se reduce el daño según resistencia.

- **Curación**  
  - Pociones que recuperan porcentaje de salud máxima.  
  - Efectividad aumentada con resistencia.

#### Acciones del Enemigo

- **Ataques básicos**: Basados en su fuerza.  
- **Aturdimiento**: Si están aturdidos, pierden su turno.

---

### Combate contra Bosses

A diferencia de los combates normales, los jefes requieren estrategias diferentes y tienen mecánicas exclusivas basadas en sincronización y *timing*.

#### Sistema de Combate No Basado en Turnos

- **Ciclo de Patrones**: Los jefes siguen un ciclo de ataque y cansancio, en lugar del sistema por turnos tradicional.
- **Sin turnos fijos**: El combate fluye continuamente, sin la estructura alternada de los combates normales.

#### Mecánica de Bloqueo por Sincronización

- **Barra de Sincronización**: Aparece una barra vertical en la que un marcador se mueve de abajo hacia arriba.
- **Zona de Sincronización**: El jugador debe presionar el botón de bloqueo cuando el marcador esté dentro de la zona verde.
- **Bloqueo Perfecto**: Si el *timing* es correcto, el jugador evita todo el daño.
- **Bloqueo Fallido**: Si se falla el *timing*, el jugador recibe daño completo.

#### Ventanas de Oportunidad

- **Estado de Cansancio**: Tras ciertos ataques, el jefe queda temporalmente vulnerable (*cansado*).
- **Ataques Oportunos**: Solo se debe atacar cuando el jefe está cansado.
- **Contraataques**: Atacar en momentos incorrectos provoca que el jefe contraataque con daño aumentado.

---

## Backend

El backend está construido con Node.js y Express, utilizando MongoDB como base de datos. La arquitectura sigue un patrón MVC (Modelo-Vista-Controlador) con una estructura modular que separa responsabilidades en carpetas específicas.

![image](https://github.com/user-attachments/assets/1fc20e98-6ac5-4525-b4d5-074811de7439)

### Modelo de Datos

El sistema utiliza un modelo de usuario simple con los siguientes campos:

- **username**: Nombre de usuario  
- **playerData**: Objeto que almacena los datos del juego  
- **lastLogin**: Fecha del último acceso *(default: fecha actual)*  
- **Campos automáticos**: timestamps (`createdAt`, `updatedAt`)

### Sistema de Autenticación

- Basado en **JSON Web Tokens (JWT)**
- El token se envía en el header `x-auth-token`
- Expiración de tokens: 7 días
- Middleware de autenticación:
  - `auth`: Para rutas API (bloquea acceso no autorizado)
  - `requireAuth`: Para rutas web (permite acceso pero con validación)

### API Endpoints

#### Rutas públicas

- `POST /api/users/register`: Registra un nuevo usuario  
  - Parámetros: `username`  
  - Retorna: token JWT y datos del usuario

#### Rutas protegidas (requieren token)

- `POST /api/users/save-data`: Guarda los datos del jugador  
  - Parámetros: Objeto con datos del jugador  
  - Retorna: confirmación y timestamp de guardado

- `GET /api/users/get-data`: Recupera los datos del jugador  
  - Retorna: `username` y `playerData`

- `GET /api/users/validate-token`: Valida si el token es válido  
  - Retorna: datos del usuario si el token es válido
