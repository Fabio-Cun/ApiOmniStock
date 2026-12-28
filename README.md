# ApiOmniStock

API REST desarrollada con ASP.NET Core para la gestión de inventario, clientes, productos, usuarios, roles, ventas y movimientos de stock.

## Diagrama general

```mermaid
flowchart LR
    Client["Cliente / Swagger"] --> API["OmniStock.Api<br/>Controllers y CORS"]
    API --> App["OmniStock.Aplicacion<br/>DTOs y servicios"]
    App --> Infra["OmniStock.Infraestructura<br/>Repositorio y Entity Framework"]
    Infra --> DB[("MariaDB / MySQL")]
    Domain["OmniStock.Dominio<br/>Entidades del negocio"] --> App
    Domain --> Infra
```

La API expone controladores HTTP y documenta sus operaciones con Swagger. La capa de aplicación contiene la lógica de negocio y los DTOs; la infraestructura implementa el acceso a datos mediante Entity Framework Core y repositorios. El proyecto de dominio define las entidades compartidas del sistema.

## Funcionalidades

- Gestión de clientes.
- Gestión de categorías y productos.
- Control de inventario con entradas, salidas, ajustes y alertas de bajo stock.
- Registro de ventas y detalle de productos vendidos.
- Consulta de reportes de ventas.
- Gestión de usuarios y roles.
- Registro e inicio de sesión.

## Tecnologías

- .NET 10
- ASP.NET Core Web API
- Entity Framework Core 9
- Pomelo MySQL Provider
- MariaDB / MySQL
- Swagger / OpenAPI
- Docker

## Estructura del proyecto

```text
ApiOmniStock/
├── OmniStock.Api/             # API, controladores, configuración y Dockerfile
├── OmniStock.Aplicacion/      # Servicios, interfaces y DTOs
├── OmniStock.Dominio/         # Entidades del dominio
├── OmniStock.Infraestructura/ # DbContext, repositorios y modelos de EF
└── ApiOmniStock.slnx          # Solución
```

## Requisitos

- .NET SDK 10.0
- MariaDB o MySQL
- Docker opcional

## Configuración

El proyecto carga las variables de entorno desde `OmniStock.Api/.env`.

Cree o edite ese archivo con una cadena de conexión válida:

```dotenv
ASPNETCORE_ENVIRONMENT=Development
MYSQL_CONNECTION_STRING=server=localhost;port=3306;database=InventarioOmnistock;user=USUARIO;password=CONTRASENA
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:4200
```

`ALLOWED_ORIGINS` es opcional y acepta una lista separada por comas. Cuando no está configurada, la API permite cualquier origen.

La base de datos debe existir y contener las tablas esperadas por el `OmniStockDbContext`. Este repositorio no incluye una carpeta de migraciones de Entity Framework.

## Ejecución local

Desde la raíz del repositorio:

```bash
dotnet restore ApiOmniStock.slnx
dotnet run --project OmniStock.Api/OmniStock.Api.csproj
```

El perfil HTTP usa:

- API: `http://localhost:5294`
- Swagger UI: `http://localhost:5294/swagger`

Para el perfil HTTPS:

- API: `https://localhost:7240`
- Swagger UI: `https://localhost:7240/swagger`

## Ejecución con Docker

Desde la raíz del repositorio:

```bash
docker build -t apiomnistock -f OmniStock.Api/Dockerfile .
docker run --rm -p 8080:8080 \
  -e MYSQL_CONNECTION_STRING='server=HOST;port=3306;database=InventarioOmnistock;user=USUARIO;password=CONTRASENA' \
  -e ALLOWED_ORIGINS='http://localhost:3000' \
  apiomnistock
```

Con esta configuración, Swagger estará disponible en `http://localhost:8080/swagger`.

## Principales endpoints

| Recurso | Ruta base |
| --- | --- |
| Clientes | `/api/Cliente` |
| Inventario | `/api/Inventario` |
| Login y registro | `/api/Login` |
| Productos | `/api/Productos` |
| Roles | `/api/Rol` |
| Usuarios | `/api/Usuarios` |
| Ventas | `/api/Ventas` |

El detalle de parámetros y respuestas está disponible en Swagger al ejecutar la aplicación.
