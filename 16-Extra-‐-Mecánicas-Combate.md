
## Mecánicas del Combate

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
