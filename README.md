<p align="center">
  <img src="assets/banner-noche.png" alt="Mar Agramonte. QA Automation y Backend Java. Del mostrador al backend, Palma de Mallorca. Cielo de noche con la luna sobre la silueta de Palma y la Catedral." width="100%">
</p>

<p align="center">
  Java 21 · Spring Boot · PostgreSQL · Docker · Playwright · Pruebas de API<br>
  Palma de Mallorca · Presencial, híbrido o remoto · Abierta a reubicarme · Incorporación inmediata
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/maragramonte/"><img src="https://img.shields.io/badge/LinkedIn-Ver_perfil-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Ver perfil de LinkedIn"></a>
  <a href="mailto:agramontecampos01@gmail.com"><img src="https://img.shields.io/badge/Email-Escríbeme-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar un email"></a>
  <a href="https://maragramonte.com/"><img src="https://img.shields.io/badge/Portfolio-Ver_proyectos-176B5B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visitar mi portfolio"></a>
  <!-- CV: cambiar el enlace del formulario por el PDF cuando esté listo -->
  <a href="https://forms.gle/dUs98Lvra13gpzT97"><img src="https://img.shields.io/badge/CV-Pídemelo-374151?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Pedir mi CV con un formulario"></a>
  <a href="https://www.instagram.com/m.agramonte_/"><img src="https://img.shields.io/badge/Instagram-Demos_en_vídeo-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Ver demos en vídeo en Instagram"></a>
</p>

## Del mostrador al backend

Dos pacientes intentan reservar la misma hora a la vez. Solo uno la consigue y el otro recibe un aviso claro. Eso lo programé yo y lo probé contra una base de datos real.

<p align="center"><img src="assets/concurrencia.gif" alt="Animación: dos pacientes pulsan Reservar a la vez para el martes 2 a las 10:30. PostgreSQL bloquea la fila del horario: A guarda su cita y recibe un 201. B entra después, ve la hora ocupada y recibe un 409 con el aviso «Esa hora se acaba de ocupar». Ninguna reserva doble." width="720"></p>

Antes de programar trabajé en recepción, administración y atención al cliente, y por eso lo primero que pienso es quién va a usar esto y qué se le puede romper.

Busco mi primer puesto como QA Automation o desarrolladora backend con Java 21 y Spring Boot. [Dejo las decisiones técnicas por escrito](https://github.com/maragramonte/dr-agramonte/blob/main/docs/DECISIONES-TECNICAS.md), con la alternativa que descarté. Uso la IA a diario, pero nada de lo que propone entra sin pruebas.

## Proyectos

En todos, GitHub Actions pasa las pruebas en cada cambio. Dr. Agramonte y Photo Palette llevan además E2E con Playwright y accesibilidad revisada con axe-core.

### [Dr. Agramonte](https://github.com/maragramonte/dr-agramonte) · [Demo](https://demo-dragramonte.maragramonte.com/)

<p align="center"><a href="https://demo-dragramonte.maragramonte.com/"><img src="assets/projects/dr-agramonte.jpg" alt="Página de inicio y agenda de reservas de Dr. Agramonte" width="900"></a></p>

Los pacientes de un internista de Palma reservan, cambian y cancelan su cita desde el móvil, sin llamar a la consulta. La demo usa datos ficticios.

- Bloqueo pesimista en PostgreSQL contra las reservas dobles, con una prueba de concurrencia que lo demuestra.
- Más de 130 pruebas de backend (unitarias, de API y con Testcontainers) y más de 40 E2E.
- Un revisor de pull requests en Python que usa la API de Claude, con 15 pruebas propias.

`Java 21` `Spring Boot 3.5` `PostgreSQL` `JWT` `Flyway` `Docker` `Playwright`

### [Photo Palette](https://github.com/maragramonte/photo-palette) · [Pruébala con una foto tuya](https://paleta.maragramonte.com/)

<p align="center"><a href="https://paleta.maragramonte.com/"><img src="assets/projects/photo-palette.jpg" alt="Portada de Photo Palette: la foto de un eclipse con una regla de color que mide lo que ocupa cada tono, y debajo sus colores vivos" width="900"></a></p>

Le das una foto y te devuelve sus colores principales, listos para una web: HEX, RGB, porcentaje y un bloque `:root` para copiar. La foto se analiza en memoria y no se guarda. Nació de mis fotos del cielo de noche.

- k-means escrito a mano, con un modo `vivos` que ignora sombras y ruido y ordena por saturación.
- Más de 90 pruebas, con un 97 % de cobertura de líneas en el código de la API, y más de 20 E2E en escritorio y móvil.
- Límites por IP con Bucket4j, semáforo de análisis y errores en ProblemDetail.

`Java 21` `Spring Boot 3.5` `Bucket4j` `Docker` `Render` `GitHub Pages` `Playwright`

### [Farmacia Agramonte](https://github.com/maragramonte/Farmacia-Agramonte) · [Web](https://farmacia.maragramonte.com/)

<p align="center"><a href="https://farmacia.maragramonte.com/"><img src="assets/projects/farmacia-agramonte.jpg" alt="Página principal de Farmacia Agramonte" width="900"></a></p>

La web de una farmacia de barrio real de El Born, en Barcelona. Los clientes ven el catálogo y mandan su encargo por WhatsApp, en castellano, catalán o inglés. Sin cookies ni frameworks.

- Un generador en Python crea 143 de sus 154 páginas a partir de dos JSON.
- El catálogo se importa del CSV del programa de gestión.
- Más de 200 pruebas con pytest vigilan el generador, el importador y los enlaces.

`Python` `pytest` `HTML` `CSS` `JavaScript` `GitHub Pages`

### También

- [Mi portfolio](https://github.com/maragramonte/mi-portfolio): React y Vite, en español e inglés. Más de 60 pruebas E2E en un Chrome real deciden si se publica. [Web](https://maragramonte.com/)
- [Proyectos de clase](https://github.com/maragramonte/proyectos-dam): concurrencia en Java con hilos, semáforos y sockets, y una app Android de tareas en Kotlin con SQLite.

## Experiencia

**Marlink Group (OmniAccess) · Prácticas de desarrollo y QA** · ene–mar 2026 · 400 h · Parc Bit, Palma  
Pruebas funcionales de la API de Ucopia con informes en Jira, validación de flujos E2E y scripts en Python para consultar SQL y MongoDB, en un equipo con SAFe.

## Stack

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=spring&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-25A162?logo=testcontainers&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

También: React, Flyway, SQL, MySQL, MongoDB, SQLite, APIs REST, JavaScript, HTML, CSS, Git, Linux, Docker Compose, Jira y Confluence.

---

DAM en CESUR Mallorca (2024–2026) · Español y catalán nativos · Inglés B2, con un año trabajando en Irlanda
