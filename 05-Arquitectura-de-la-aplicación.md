### Arquitectura lógica

La aplicación sigue una arquitectura cliente-servidor clásica:

- **Cliente (Front-end)**: Ejecuta el videojuego en el navegador usando Phaser 3 y JavaScript. Se encarga de la interacción con el usuario, la lógica del juego, el renderizado de mapas, combates, inventario y NPCs.
- **Servidor (Back-end)**: Desarrollado con Node.js y Express. Gestiona la lógica de persistencia, maneja peticiones de login, guardado/carga de partida, y operaciones con la base de datos.
- **Base de datos (MongoDB)**: Almacena los datos persistentes como usuarios, estadísticas del jugador, progreso, inventario y configuraciones.

### Arquitectura física

- El **cliente** se ejecuta en cualquier navegador moderno (Google Chrome, Firefox, etc.).
- El **servidor** puede desplegarse en un servicio como Railway, Heroku, Render o bien en un servidor propio.
- La **base de datos MongoDB** se aloja en MongoDB Atlas.

### Diagrama de arquitectura

![diagrama](https://github.com/user-attachments/assets/f40403cc-f618-407d-9521-bed45ead4814)
