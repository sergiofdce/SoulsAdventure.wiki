## Pruebas y validaciones

Durante el desarrollo de *SoulsAdventure*, se llevaron a cabo distintas pruebas para asegurar la funcionalidad y estabilidad del proyecto.

### Validaciones manuales

Se realizaron pruebas constantes a lo largo de todas las fases del desarrollo:

- **Pruebas de jugabilidad**: Verificación manual del movimiento del jugador, ataques, interacciones con NPCs, funcionamiento del inventario, zonas y transiciones.
- **Revisión visual**: Comprobación del correcto renderizado de sprites, capas del mapa, posiciones y animaciones.
- **Pruebas de flujo completo**: Se jugó el juego de principio a fin en múltiples ocasiones para asegurarse de que todos los sistemas funcionaran en conjunto (guardar, combate, subida de nivel, NG+, etc.).
- **Depuración**: Se utilizó una consola de trucos y cambios directos en la base de datos para realizar pruebas rápidas (activar eventos, teletransportarse, obtener ítems...).

### Archivo `constants.js`

Para facilitar el balanceo del juego y mantener la coherencia en las mecánicas de combate y progresión del personaje, se creó un archivo llamado `constants.js`. En este archivo se centralizaron todas las constantes numéricas relevantes, como:

- Atributos base y daño de distintos ataques
- Costes de experiencia para subir de nivel
- Valores de curación de pociones


### Tests automatizados

Aunque no se realizó una batería extensa de tests automatizados debido a la naturaleza visual del proyecto, se implementaron algunas pruebas básicas:

- **Pruebas unitarias simples**: Para comprobar funciones clave del backend como el guardado de datos, validación de credenciales o carga de partidas.
- **Validación de integridad de datos**: Se comprobaron manualmente desde la base de datos los datos guardados y cargados por el jugador, asegurando coherencia entre el frontend y el backend.

