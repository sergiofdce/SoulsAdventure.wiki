## Instalación

1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/SoulsAdventure.git
   cd SoulsAdventure
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Configura las variables de entorno:

   - Crea un archivo `.env` en la raíz del proyecto.
   - Añade la URL de conexión a MongoDB Atlas:

     ```env
     MONGODB_URL=tu_url_de_conexion_mongodb_atlas
     BASE_API=http://localhost:3000
     ```

---

## Iniciar el Juego

1. Inicia el servidor:
   ```bash
   node backend/server.js
   ```

2. Abre en tu navegador:
   ```
   http://localhost:3000
   ```

3. Crea un nuevo personaje y juega!

---