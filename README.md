# TodoFrenos

Sistema web para el taller mecánico Todo Frenos. Los clientes registran sus vehículos, piden citas y compran productos. El personal del taller atiende las citas, hace las inspecciones y lleva los pedidos, los empleados y las planillas.

Es un proyecto académico hecho en equipo.

## Funcionalidades

- Registro, inicio de sesión y roles (`User`, `Mecanico` y `Admin`) con ASP.NET Core Identity.
- Vehículos por cliente.
- Citas: el cliente las solicita y el taller las acepta, rechaza o cancela.
- Inspecciones de vehículos, con descarga en PDF.
- Productos, categorías y carrito de compras.
- Pedidos pendientes, retrasados y entregados. Una tarea diaria de Hangfire revisa los retrasos.
- Empleados, nóminas y planillas, con descarga en PDF.
- Citas con proveedores.
- Chat de preguntas frecuentes con respuestas predefinidas. El proyecto incluye el paquete `OpenAI`, pero el chat no llama a ese servicio.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Plataforma | .NET 8, C# |
| Web | ASP.NET Core MVC, Razor Pages (Identity), Bootstrap, jQuery |
| API | ASP.NET Core Web API, Swagger (Swashbuckle 6.6.2), Hangfire 1.8.15 |
| Datos | SQL Server, Entity Framework Core 8 |
| PDF | Select.HtmlToPdf.NetCore 24.1.0 |

## Estructura

```
BaseTierra/                      Script SQL inicial (mayo de 2024) y cuaderno SQL
ProyectoTodoFrenosWeb/
├── ProyectoTodoFrenosWeb.sln
├── API/                         API REST, tarea programada y validación de API key
├── DAL/                         Modelos, contextos y migraciones de Entity Framework Core
└── ProyectoTodoFrenosWeb/       Aplicación MVC que consume la API
```

La web y la API usan la misma base de datos. Cada petición de la web a la API lleva un encabezado `ApiKey`.

## Requisitos

- SDK de .NET 8
- SQL Server
- Visual Studio 2022 con IIS Express (recomendado)
- `dotnet-ef` para aplicar las migraciones: `dotnet tool install --global dotnet-ef`

## Configuración

El repositorio no trae credenciales. En los dos `appsettings.json` hay marcadores que empiezan con `PONER_` y se deben reemplazar antes de ejecutar:

| Archivo | Clave | Marcador | Qué va ahí |
|---|---|---|---|
| `API/appsettings.json` | `ApiKey` | `PONER_API_KEY` | Una clave larga y aleatoria que usted genera |
| `ProyectoTodoFrenosWeb/appsettings.json` | `ApiSettings:ApiKey` | `PONER_API_KEY` | La misma clave de la API. Si no coinciden, la API rechaza las peticiones |
| `ProyectoTodoFrenosWeb/appsettings.json` | `SmtpSettings:Username` y `SmtpSettings:FromEmail` | `PONER_CORREO_GMAIL` | La cuenta de Gmail que envía los correos |
| `ProyectoTodoFrenosWeb/appsettings.json` | `SmtpSettings:Password` | `PONER_CONTRASENA_DE_APLICACION` | Una contraseña de aplicación de esa cuenta (Google la permite con la verificación en dos pasos activa) |

También hay que cambiar el nombre del servidor (`Server=VICTUS_CH`) por el de su instancia de SQL Server, en `ConexiBD` de los dos archivos y en `AuthDbContextConnection` del proyecto web. Las cadenas usan autenticación de Windows, así que no llevan usuario ni contraseña.

No suba sus valores reales al repositorio. Para desarrollo se pueden guardar con `dotnet user-secrets` y en un servidor con variables de entorno.

## Base de datos

Hay dos contextos: `TodoFrenosDbContext` (datos del taller) y `AuthDbContext` (usuarios y roles). Desde la carpeta `ProyectoTodoFrenosWeb`:

```
dotnet ef database update --project DAL --startup-project ProyectoTodoFrenosWeb --context AuthDbContext
dotnet ef database update --project DAL --startup-project ProyectoTodoFrenosWeb --context TodoFrenosDbContext
```

El script de `BaseTierra` es anterior a las migraciones y no incluye las tablas más recientes.

El proyecto no crea los roles automáticamente. El registro asigna el rol `User`, por lo que ese rol tiene que existir en la base antes de registrar cuentas.

## Ejecución

1. Abra `ProyectoTodoFrenosWeb/ProyectoTodoFrenosWeb.sln` en Visual Studio.
2. Configure `API` y `ProyectoTodoFrenosWeb` como proyectos de inicio con el perfil IIS Express.
3. Ejecute la solución. La API queda en `http://localhost:10843` y la web en `http://localhost:31467`.

La sección `UrlServicios` de la web apunta al puerto 10843. Si ejecuta la API con el perfil `http` (puerto 5107), cambie esas direcciones.

## Estado

- El código corresponde a la versión más reciente del proyecto (diciembre de 2024).
- No tiene pruebas automatizadas.
- Esta documentación se hizo revisando el código. La solución no se compiló ni se ejecutó al prepararla.
- El historial de commits no se incluye porque las versiones anteriores tenían credenciales.

## Equipo

Commits por persona en la versión publicada, según el historial original:

- CharlieACL: 69
- Alexander Torres Hernández (alexkun90): 21. Trabajó en la autenticación con Identity, los controladores y modelos, la API y las vistas de productos.
- AdrianCampos21: 20
