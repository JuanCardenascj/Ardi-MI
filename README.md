<!-- # ♻️ ARDI-MI - Administración Responsable de Desechos Integrales y Manejo Inteligente

![Logo de ARDI-MI](frontend/images/logo.png)

> **🔒 Repositorio Privado**  
> Este código es propiedad de ARDI-MI y no está disponible para uso público.  
> El acceso está restringido exclusivamente al equipo de desarrollo autorizado.

---

## 🏢 Sobre la Compañía

**ARDI-MI** es una empresa dedicada a la **recolección de residuos sólidos** en hogares y comunidades.  
Trabajamos bajo un modelo de suscripción, donde cada hogar o familia contratante tiene derecho a solicitar la recolección de sus desechos de manera ágil, responsable y sostenible.

Nuestro sistema tecnológico permite:

- Gestionar solicitudes de recolección desde los hogares.
- Administrar la flota de vehículos recolectores.
- Asignar rutas de recogida eficientes.
- Calcular puntos por reciclaje para fomentar la cultura ambiental.
- Generar reportes y estadísticas en tiempo real.

---

## 🧩 Funcionalidades del Sistema

### 👤 Para los Usuarios (Hogares)

- **Registro e inicio de sesión** con autenticación segura.
- **Crear solicitudes de recolección** seleccionando:
  - Tipo de residuo (orgánico, inorgánico, reciclable, peligroso)
  - Peso aproximado
  - Ubicación en mapa interactivo (arrastrando un marcador)
- **Historial de solicitudes** con estados: pendiente, aceptada, completada, rechazada.
- **Acumulación de puntos** por cada kg recolectado.
- **Gráfico de puntos** para visualizar el historial de aportes ambientales.
- **Notificaciones en tiempo real** sobre el estado de sus solicitudes.

### 🏭 Para la Empresa (ARDI-MI)

- **Panel administrativo** con vista general del sistema.
- **Gestión de solicitudes pendientes**: aceptar, rechazar o completar recolecciones.
- **Registro de peso real** al completar una recolección (asignación automática de puntos).
- **Gestión de vehículos recolectores**: CRUD completo (placa, marca, modelo, capacidad, tipo).
- **Gestión de usuarios registrados** en la plataforma.
- **Estadísticas visuales** con gráficos de estado de solicitudes.
- **Asignación de rutas** según disponibilidad de vehículos.

---

## 🛠️ Tecnologías Utilizadas

| Capa | Tecnología |
|------|------------|
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla), Leaflet (mapas), Chart.js, SweetAlert2, Toastify |
| **Backend** | Python, FastAPI, Uvicorn |
| **Base de Datos** | MySQL, SQLAlchemy (ORM) |
| **Autenticación** | JWT, bcrypt |
| **Geolocalización** | OpenStreetMap + Leaflet |

---

## 📁 Estructura del Proyecto
ARDI-MI/
├── frontend/ # Interfaz de usuario
│ ├── index.html
│ ├── script.js
│ ├── styles.css
│ └── images/
│
├── ardimi_api/ # Backend FastAPI
│ ├── app/
│ │ ├── auth/ # Autenticación JWT
│ │ ├── models/ # Modelos SQLAlchemy
│ │ ├── routes/ # Endpoints de la API
│ │ ├── schemas/ # Esquemas Pydantic
│ │ ├── database.py
│ │ └── main.py
│ ├── requirements.txt
│ ├── .env
│ └── database.sql
│
└── README.md

text

---

## 🖥️ Pantallas del Sistema

### Inicio de Sesión
![Pantalla de Login](frontend/images/DashBoard.jpeg)

### Dashboard del Usuario
![Dashboard Usuario](frontend/images/DashBoardUser.png)

### Creación de solicitud
![Formulario de solicitud](frontend/images/ardimi20261.jpeg)

### Dashboard de la Empresa
![Panel Empresa](frontend/images/Company.jpeg)

### Gestión de vehículos
![Vehículos](frontend/images/vehículos.jpeg)

--- -->

# ♻️ ARDI-MI - Administración Responsable de Desechos Integrales y Manejo Inteligente

![Docker Build CI](https://github.com/JuanCardenascj/Ardi-MI/actions/workflows/ci.yml)

Este proyecto implementa una solución completa de Integración Continua (CI/CD) para la empresa Ardi-MI. Utiliza **Docker** para la contenerización de microservicios, **Jenkins** como orquestador local, y **GitHub Actions** y **CircleCI** como servicios de CI en la nube, incluyendo la publicación automatizada de imágenes en **Docker Hub**.

## 📋 Tabla de Contenidos
1. [Requisitos Previos](#-requisitos-previos)
2. [Estructura del Proyecto](#-estructura-del-proyecto)
3. [Entrega 1: Ejecución Local con Docker](#-entrega-1-ejecución-local-con-docker)
4. [Entrega 2: Pipeline de Jenkins](#-entrega-2-pipeline-de-jenkins)
5. [Entrega 3: Integración Continua en la Nube (GitHub Actions y CircleCI)](#-entrega-3-integración-continua-en-la-nube-github-actions-y-circleci)
6. [Prueba de Comunicación Automatizada](#-prueba-de-comunicación-automatizada)
7. [Buenas Prácticas y Seguridad](#-buenas-prácticas-y-seguridad)
8. [Solución de Problemas (Troubleshooting)](#-solución-de-problemas-troubleshooting)

---

:package::package::package::package::package::package::package::package::package::package::package::package::package:

## 🛠️ Requisitos Previos

Para ejecutar este proyecto correctamente, asegúrate de tener instalado:
- **Docker Desktop** (Windows/Mac) o Docker Engine (Linux). *Es indispensable para levantar los contenedores.*
- **Git** para clonar el repositorio y gestionar el control de versiones.
- **Jenkins** (Opcional, solo si deseas ejecutar el pipeline localmente). Se incluye un `Dockerfile.jenkins` personalizado.

---

## 📁 Estructura del Proyecto

El repositorio está organizado de la siguiente manera:

```text
Ardi-MI/
├── .github/workflows/    # CI con GitHub Actions
├── .circleci/            # CI con CircleCI (publica en Docker Hub)
├── ardimi_api/           # Código fuente de la API (Python/FastAPI)
│   ├── Dockerfile        # Imagen base de la API
│   ├── main.py           # Lógica de endpoints y conexión a DB
│   └── requirements.txt  # Dependencias de Python
├── frontend/             # Interfaz de usuario
├── .env.example          # Plantilla de variables de entorno
├── CHANGELOG.md          # Historial de versiones (SemVer)
├── docker-compose.yml    # Orquestación de servicios (API + PostgreSQL)
├── Dockerfile.jenkins    # Imagen personalizada de Jenkins con Docker y Compose
├── Jenkinsfile           # Pipeline como código para Jenkins (CI/CD)
└── README.md             # Documentación principal del proyecto


🐳 Entrega 1: Ejecución Local con Docker
Para levantar el proyecto en tu entorno local, sigue estos pasos:

1. Clonar el repositorio
bash
git clone https://github.com/JuanCardenascj/Ardi-MI.git
cd Ardi-MI
2. Configurar variables de entorno
Copia el archivo de ejemplo y renómbralo. Nunca subas el archivo .env real al repositorio.

bash
cp .env.example .env
Abre el archivo .env y asigna valores seguros para DB_NAME, DB_USER y DB_PASSWORD.

3. Levantar los servicios
bash
docker compose up -d
4. Verificar el estado
bash
docker ps
Deberías ver dos contenedores corriendo: ardi_api (puerto 8000) y ardi_db (PostgreSQL 15).

5. Acceder a la API
La API estará disponible en http://localhost:8000. Puedes probar los endpoints en http://localhost:8000/docs.




⚙️ Entrega 2: Pipeline de Jenkins
El pipeline está definido como código en el archivo Jenkinsfile. Incluye las siguientes etapas:

Checkout: Clona el código desde GitHub.

Build: Construye las imágenes y aplica el etiquetado con docker tag usando el número de build.

Test: Levanta los contenedores y hace una petición POST usando Python para verificar la comunicación con la DB.

Post-actions: Limpia el entorno con docker compose down -v.

¿Cómo ejecutar Jenkins localmente?
Construir la imagen personalizada:

bash
docker build -t mi-jenkins-docker -f Dockerfile.jenkins .
Levantar el contenedor:

bash
docker run -d --name jenkins-ardi -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  mi-jenkins-docker
Obtener contraseña inicial:

bash
docker exec jenkins-ardi cat /var/jenkins_home/secrets/initialAdminPassword
Configurar el Job en http://localhost:8080: Tipo Pipeline, SCM Git, rama */main, script Jenkinsfile.



☁️ Entrega 3: Integración Continua en la Nube (GitHub Actions y CircleCI)
Esta entrega final consolida la plataforma integrando dos servicios de CI en la nube adicionales a Jenkins.

1. GitHub Actions (Primer servicio en la nube)
Configurado en .github/workflows/ci.yml. Se dispara automáticamente en cada push o pull request a la rama main. Su función es construir las imágenes y verificar que no haya errores de compilación.

2. CircleCI (Segundo servicio en la nube)
Configurado en .circleci/config.yml. Además de construir las imágenes, publica la imagen de la API en Docker Hub (juancardevs/ardi-api) con los tags latest y build-<número>.

Requiere las variables de entorno DOCKERHUB_USERNAME y DOCKERHUB_PASS configuradas en CircleCI.

3. Mejoras aplicadas a Jenkins (Retroalimentación)
Se aplicaron las mejoras sugeridas en la retroalimentación de la Entrega 2:

Seguridad: Uso de withCredentials para enmascarar la contraseña de la base de datos en los logs.

Trazabilidad: Uso de docker tag con la variable BUILD_NUMBER para etiquetar las imágenes.



🧪 Prueba de Comunicación Automatizada
Dado que la imagen de Python es ligera (no trae curl), el Jenkinsfile utiliza el propio intérprete de Python dentro del contenedor para hacer la prueba de ida y vuelta:

bash
docker exec ardi_api python -c "
import urllib.request, json
data = json.dumps({'tipo_residuo': 'prueba_jenkins', 'direccion': 'Calle Falsa 123'}).encode('utf-8')
req = urllib.request.Request('http://localhost:8000/solicitudes', data=data, headers={'Content-Type': 'application/json'})
try:
    response = urllib.request.urlopen(req)
    print('Status:', response.status)
except Exception as e:
    exit(1)
"
Si devuelve un Status 200, la API se comunicó exitosamente con PostgreSQL usando el nombre del servicio (db).



🔒 Buenas Prácticas y Seguridad
Credenciales protegidas: Las contraseñas y tokens NUNCA se escriben en el código. Se usan las credenciales de Jenkins (withCredentials) y variables de entorno en CircleCI.

Uso de plantillas: Se incluye un archivo .env.example para que otros desarrolladores sepan qué variables necesitan, mientras que el archivo .env real está en el .gitignore.

Red interna de Docker: Los contenedores se comunican a través de la red ardi_network usando DNS interno (ej. db) en lugar de IPs fijas.

Limpieza de entorno: El pipeline destruye sus propios recursos al terminar (docker compose down -v).

Versionado: Se implementó un CHANGELOG.md con versionado semántico (SemVer).



🚑 Solución de Problemas (Troubleshooting)
Error de permisos en el socket: Asegúrate de ejecutar el contenedor de Jenkins con -v /var/run/docker.sock:/var/run/docker.sock.

Error curl: command not found: Solucionado usando un script interno de Python en lugar de curl dentro de la imagen slim.

Error de variables de entorno: Verifica que el Jenkinsfile esté inyectando correctamente las variables DB_NAME, DB_USER y DB_PASSWORD antes de llamar a docker compose up.