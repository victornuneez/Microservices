# Microservices | Gestor de tareas y recordatorios

Proyecto académico desarrollado en Python para practicar la arquitectura de microservicios, la comunicación entre APIs REST, la autenticación con JWT y el manejo de fallos mediante el patrón Circuit Breaker.

El sistema permite registrar usuarios, iniciar sesión, gestionar sus tareas y consultar o generar recordatorios sobre las tareas pendientes. Cada servicio se ejecuta de manera independiente y administra su propia base de datos SQLite.

## Arquitectura

```mermaid
flowchart TD
    C[Cliente] --> A[Autenticación :5000]
    C --> T[Tareas :5001]
    C --> N[Recordatorios :5002]
    T -->|Validar JWT| A
    N -->|Validar JWT| A
    N -->|Consultar tareas| T
    A --> DB1[(SQLite: usuarios)]
    T --> DB2[(SQLite: tareas)]
    N --> DB3[(SQLite: recordatorios)]
```

| Servicio | Puerto | Responsabilidad | Base de datos |
| --- | --- | --- | --- |
| Autenticación | 5000 | Registro, inicio de sesión y validación de JWT | `auth_service.db` |
| Tareas | 5001 | Crear, listar, completar y eliminar tareas del usuario autenticado | `tasks.db` |
| Recordatorios | 5002 | Consultar tareas pendientes y guardar recordatorios | `notificacion.db` |

Los servicios se comunican mediante HTTP y JSON. El cliente obtiene un JWT al iniciar sesión y lo envía en el encabezado `Authorization: Bearer <token>` para acceder a tareas y recordatorios.

## Tecnologías

- **Python 3:** lógica de los servicios.
- **Flask:** APIs REST.
- **SQLite3:** almacenamiento independiente por servicio.
- **PyJWT:** generación y validación de tokens con una duración de una hora.
- **Werkzeug:** hash y verificación de contraseñas.
- **Requests:** comunicación HTTP entre servicios.
- **python-dotenv:** configuración de la clave secreta mediante variables de entorno.

## Circuit Breaker

El servicio de recordatorios utiliza un Circuit Breaker independiente para autenticación y otro para tareas. Su objetivo es evitar que se sigan enviando peticiones a un servicio que está fallando.

| Estado | Comportamiento |
| --- | --- |
| CLOSED | Permite las peticiones normalmente. |
| OPEN | Bloquea las peticiones tras alcanzar tres fallos consecutivos. |
| HALF_OPEN | Después de diez segundos, permite comprobar si el servicio se recuperó. Si la prueba tiene éxito, vuelve a CLOSED; si falla, vuelve a OPEN. |

Las llamadas internas usan un timeout de cinco segundos. Los errores de conexión y las respuestas HTTP 5xx se contabilizan como fallos en el Circuit Breaker. Los tokens inválidos se distinguen de los servicios no disponibles.

## Endpoints

| Servicio | Método | Ruta | Descripción |
| --- | --- | --- | --- |
| Autenticación | POST | `/register` | Registrar un usuario. |
| Autenticación | POST | `/login` | Obtener un JWT. |
| Autenticación | POST | `/validate` | Validar un JWT enviado en el cuerpo JSON. |
| Tareas | POST | `/tasks` | Crear una tarea. |
| Tareas | GET | `/task` | Listar las tareas del usuario. |
| Tareas | PUT | `/tasks/<task_id>/complete` | Marcar una tarea como completada. |
| Tareas | DELETE | `/tasks/<task_id>` | Eliminar una tarea. |
| Recordatorios | POST | `/recordatorios` | Generar y guardar un mensaje con la cantidad de tareas pendientes. |
| Recordatorios | GET | `/tasks/pendientes` | Consultar las tareas pendientes. |

Las rutas de tareas y recordatorios requieren un JWT. Los recordatorios se generan bajo demanda; no se envían automáticamente por correo ni mediante notificaciones push.

## Estructura del proyecto

```text
Microservices/
├── auth_service/
│   ├── app.py
│   └── database.py
├── task_service/
│   ├── app.py
│   └── database.py
├── notification_service/
│   ├── app.py
│   ├── circuit_breaker.py
│   └── database.py
├── scriptautenticacion.py
├── scriptTareas.py
├── scriptrecordatorios.py
├── requirements.txt
└── README.md
```

## Instalación y ejecución local

### 1. Clonar el repositorio y crear un entorno virtual

```bash
git clone https://github.com/victornuneez/Microservices.git
cd Microservices
python -m venv venv
```

Activar el entorno virtual en Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

En Linux o macOS:

```bash
source venv/bin/activate
```

### 2. Instalar las dependencias

```bash
python -m pip install -r requirements.txt
```

### 3. Configurar la clave JWT

Crear un archivo `.env` en la raíz del proyecto con una clave privada propia:

```env
JWT_CLAVE_SECRETA=reemplazar_por_una_clave_aleatoria
```

Para generar una clave aleatoria, ejecutar `python -c "import secrets; print(secrets.token_hex(32))"` y copiar el resultado en la variable. No publicar el archivo `.env`.

### 4. Iniciar los tres servicios

Abrir tres terminales desde la raíz del repositorio y activar el entorno virtual en cada una. Ejecutar un bloque por terminal:

**Terminal 1: autenticación**

```bash
cd auth_service
python app.py
```

**Terminal 2: tareas**

```bash
cd task_service
python app.py
```

**Terminal 3: recordatorios**

```bash
cd notification_service
python app.py
```

Los servicios inicializan sus tablas SQLite si no existen. Como las rutas de las bases de datos son relativas, ejecutarlos desde sus respectivas carpetas mantiene la ubicación prevista de cada archivo.

## Pruebas manuales

Con los tres servicios activos, abrir una cuarta terminal en la raíz, activar el entorno virtual y ejecutar:

```bash
python scriptautenticacion.py
python scriptTareas.py
python scriptrecordatorios.py
```

Los scripts envían peticiones HTTP y muestran los códigos de estado y respuestas JSON. Utilizan un usuario de ejemplo definido en el código; si ya está registrado, el registro puede devolver 400 y el inicio de sesión continuar si las credenciales coinciden.

**Importante:** `scriptTareas.py` completa y elimina la primera tarea devuelta por la API. Usar una base de datos de pruebas y un usuario sin tareas importantes. El script no es una suite automatizada de aserciones.

También se pueden probar las rutas mediante Postman o Thunder Client:

1. Enviar `POST http://127.0.0.1:5000/register` con un JSON que contenga `username` y `password`.
2. Enviar las mismas credenciales a `/login` y copiar el valor de `token`.
3. Enviar el JWT mediante `Authorization: Bearer <token>` a las rutas de tareas y recordatorios.
4. Para crear una tarea, enviar `POST http://127.0.0.1:5001/tasks` con `Content-Type: application/json` y un cuerpo como `{"tarea": "Aprender microservicios"}`.
5. Comprobar el estado del Circuit Breaker deteniendo un servicio del que dependen los recordatorios, realizando solicitudes autenticadas y reiniciando el servicio para verificar su recuperación.

## Alcance

Proyecto académico orientado al aprendizaje de APIs REST, separación de responsabilidades y tolerancia a fallos. Se ejecuta localmente con los servidores de desarrollo de Flask; no es una aplicación desplegada en producción.
