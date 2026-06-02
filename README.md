# Examen Mínimo 2 - Android (Cliente)

**Proyecto:** Tower Defense - Funcionalidad de Equipos y Grupos

Este repositorio contiene el código de la aplicación cliente para Android que implementa la nueva funcionalidad de equipos y grupos para el videojuego Tower Defense.

## Implementación Android

### 1. Modelos
* **Clases de Datos:**
  * `Team.java`: Modela el objeto Equipo con su avatar (`avatar`), nombre (`name`) y puntos (`points`).
  * `TeamInfoResponse.java`: Modela la estructura de respuesta detallada que asocia al usuario con su equipo y miembros asignados.
  * `Member.java`: Representa a los integrantes del equipo con su nombre (`name`) y nivel (`level`).

### 2. Retrofit Client & API REST
* **ApiService.java**: Contiene la definición de llamadas de red correspondientes para comunicarse con el Backend Grizzly:
  * `@GET("teams/ranking")` para recuperar la clasificación y listado de todos los equipos.
  * `@PUT("teams/join/{teamName}/{userName}")` para unir al usuario identificado a un equipo existente de su elección.
  * `@GET("teams/user/{userName}/team")` para consultar los detalles del equipo del usuario autenticado y su lista de integrantes.
* **RetrofitClient.java**: Configurado con la dirección loopback IP de red `http://10.0.2.2:8080/dsaApp/` para traducir correctamente las peticiones del emulador hacia la máquina física (localhost).

### 3. UI (Interfaz de Usuario)
* **TeamsActivity**: Muestra la lista completa de equipos disponibles en un `RecyclerView`. Cada fila (maquetada con `row_team.xml` y `activity_teams.xml`) tiene un diseño premium oscuro, con fondo transparente, bordes dorados, avatares de escudos de casas de Hogwarts y el botón verde **`UNIRSE`**.
* **MyTeamActivity**: Permite visualizar los detalles del equipo al que se pertenece (cargado de forma dinámica mediante `row_member.xml` y `activity_my_team.xml`). Muestra a los compañeros con su nivel de juego (`harry`, `hermione`, `ron`) e incluye al usuario autenticado (`aka18`).
* Se reutilizó el fondo oficial `@drawable/tower_bg` y el logotipo del juego (`@drawable/combined_logo`) para crear una estética visual impactante e integrada.

### 4. Navegación
* Se añadieron botones directos e independientes **`EQUIPOS`** y **`MI EQUIPO`** en el panel principal (`InicioLoginActivity` y su layout `activity_inicio_login.xml`) situados debajo de "INVENTARIO" para lanzar las actividades de forma ágil.

---

## Evidencias de Funcionamiento
Las capturas que documentan el comportamiento de la interfaz y demuestran el cumplimiento completo de las tareas se ubican en la carpeta [CAPTURA/](file:///CAPTURA/):
1. **`captura 1.png`**: Vista de inicio/menú de usuario mostrando los botones `EQUIPOS` y `MI EQUIPO`.
2. **`captura 2.png`**: Vista del listado y ranking de equipos con su botón unirse de forma premium.
3. **`captura 4.png`**: Vista del equipo Slytherin mostrando correctamente a los compañeros de equipo y al usuario ingresado (`aka18`).

---

## Estado del Proyecto
- [x] El proyecto Android compila correctamente y no tiene errores de dependencias.
- [x] La integración completa de Retrofit permite realizar todas las operaciones y comunicarse con la API.
- [x] El diseño es responsivo, dinámico y estéticamente superior.
