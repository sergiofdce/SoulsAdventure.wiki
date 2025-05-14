### Problemas con animaciones en `CombatScene` y `BossScene`

**Problema:**  
Se intentó implementar animaciones de assets dentro de la escena de combate, pero debido al desconocimiento técnico de Phaser, no se sabía que era posible crear un contenedor interno (`Phaser.Container`) exclusivamente para dichas animaciones.

**Consecuencia:**  
Las animaciones seguían activas incluso después de terminar el combate, ya que el contenedor no se eliminaba correctamente. Esto generaba un acumulamiento de contenedores invisibles, lo que eventualmente causaba un error en el navegador por superar el límite de elementos activos.

**Solución aplicada:**  
Se creó un contenedor específico para las animaciones de assets, y se añadió una lógica para destruir el contenedor manualmente una vez finalizadas las animaciones. Esto evitó fugas de memoria y errores por exceso de elementos.

---

### Reorganización de lógica en `Managers`

**Problema:**  
Al desarrollar los diálogos con NPCs, surgieron complicaciones para reconocer y diferenciar los diálogos de distintos personajes, ya que la lógica de interacción estaba dispersa y era difícil de mantener.

**Solución aplicada:**  
Se decidió reorganizar el código creando una carpeta `Managers` para encapsular y centralizar la lógica del juego. En particular, se implementó una clase dedicada a gestionar los diálogos (`DialogManager`), lo que permitió:

- Asociar cada NPC con su propio diálogo de forma clara.
- Facilitar la extensión del sistema de diálogos con elecciones y secuencias.

**Resultado adicional:**  
A raíz de esta mejora, se procedió a **reestructurar toda la jerarquía de entidades** (`Player`, `NPC`, `Enemy`, `Boss`, etc.) para seguir un modelo más lógico de herencia y organización por carpetas. Esto permitió:

- Evitar duplicación de código entre entidades similares.
- Establecer una arquitectura clara y coherente.
- Facilitar futuras ampliaciones y mantenimiento del proyecto.
