# FutbolWebApp

Aplicación web desarrollada con DataFlex 2025 para la consulta y gestión de información futbolística. Utiliza MySQL como sistema gestor de bases de datos y el Web Framework de DataFlex para la interfaz, la lógica de negocio y el acceso a los datos.

## Funcionalidades

- Inicio de sesión y gestión de sesiones.
- Dashboard de información futbolística.
- Consulta y gestión de ligas, equipos, entrenadores, jugadores y posiciones.
- Gestión de las relaciones entre jugadores y posiciones.
- Búsqueda y filtrado de registros.
- Carga de documentos PDF mediante selección de archivos o arrastrar y soltar, con validación del formato y límite de tamaño de 10 MB por archivo.
- Almacenamiento de documentos en las carpetas `blanco` y `negro`.
- Validación de datos mediante Data Dictionaries.
- Personalización de la interfaz mediante CSS y adaptación a diferentes tamaños de pantalla.

## Requisitos previos

- Windows con DataFlex Studio 2025 y DataFlex Web Application Server.
- Internet Information Services (IIS) configurado para ejecutar aplicaciones web de DataFlex.
- MySQL 8.4 (versión del servidor utilizada en el desarrollo: 8.4.13).
- Controlador MySQL ODBC compatible con la arquitectura del entorno DataFlex.
- Git y, opcionalmente, MySQL Workbench.

La instalación de revisión se ha validado utilizando MySQL ODBC 26.10 Unicode Driver de 64 bits.

## Estructura del proyecto

| Ruta                  | Descripción                                                               |
| --------------------- | ------------------------------------------------------------------------- |
| `FutbolWebApp.sws`    | Workspace de DataFlex.                                                    |
| `AppSrc/`             | Código fuente de la aplicación, vistas y objetos web.                     |
| `AppHtml/`            | Recursos web y hojas de estilos.                                          |
| `DDSrc/`              | Data Dictionaries y definiciones de campos.                               |
| `Data/`               | Definiciones de tablas, configuración y datos locales de DataFlex.        |
| `Programs/`           | Configuración del workspace y archivos de ejecución generados localmente. |
| `database/futbol.sql` | Script de creación y carga inicial de la base de datos.                   |

## Instalación y configuración

### 1. Obtener el proyecto

Clonar el repositorio y acceder a su directorio. Abrir `FutbolWebApp.sws` con DataFlex Studio 2025.

### 2. Preparar MySQL

Ejecutar `database/futbol.sql` mediante MySQL Workbench o un cliente MySQL compatible, utilizando una instancia de desarrollo.

> **Advertencia:** el script crea la base de datos `futbol` si no existe y elimina y recrea sus seis tablas mediante `DROP TABLE IF EXISTS`. No debe ejecutarse sobre una base de datos con información que se necesite conservar sin realizar antes una copia de seguridad.

El script incluye la estructura, las claves foráneas, los índices y los datos iniciales de las tablas `entrenador`, `equipo`, `jugador`, `jugadorposicion`, `liga` y `posicion`.

La intercalación `utf8mb4_0900_ai_ci` utilizada en la exportación requiere un servidor compatible. Se recomienda MySQL 8.4 para reproducir el entorno de desarrollo.

Crear o utilizar una cuenta de MySQL específica para la aplicación, con los permisos necesarios de consulta, inserción, actualización y eliminación sobre su base de datos. Evitar el uso de la cuenta `root` durante la ejecución habitual.

Para realizar pruebas independientes, utilizar una copia del script con un nombre de base de datos diferente y configurar la conexión correspondiente.

### 3. Configurar las claves locales

La aplicación utiliza dos archivos locales de cifrado en `AppSrc/`:

- `LoginEncryptionKey.inc`: clave de cifrado de las credenciales de las conexiones gestionadas.
- `WebAppEncryptionKey.inc`: clave de cifrado de la aplicación web.

DataFlex Studio genera la clave de las conexiones gestionadas asociada al workspace. Comprobar que existe `LoginEncryptionKey.inc` y conservar la configuración generada por DataFlex.

Crear `WebAppEncryptionKey.inc` si no existe, utilizando la siguiente sintaxis:

```dataflex
Set psEncryptPassword to "SUSTITUIR_POR_UNA_CLAVE_LOCAL_SEGURA"
```

Sustituir el marcador por una clave aleatoria de alta entropía. Se recomienda utilizar una representación hexadecimal de 64 caracteres obtenida mediante un generador criptográficamente seguro.

No utilizar el marcador como clave real ni reutilizar claves de otras instalaciones.

Ambos archivos deben mantenerse fuera del control de versiones. La clave de las conexiones gestionadas debe coincidir con la utilizada para cifrar sus credenciales de ejecución. Si se modifica, será necesario volver a configurar dichas credenciales.

### 4. Configurar la conexión a MySQL

En DataFlex Studio, acceder a **Database > SQL Connection Manager** y añadir una conexión gestionada con los siguientes parámetros:

| Parámetro            | Valor                                                     |
| -------------------- | --------------------------------------------------------- |
| Connection ID        | `FutbolDB`                                                |
| Tipo de conexión     | ODBC                                                      |
| Controlador          | MySQL ODBC Unicode Driver                                 |
| Servidor             | Servidor MySQL del entorno local                          |
| Puerto               | Puerto configurado en MySQL                               |
| Base de datos        | `futbol` o la base de datos independiente correspondiente |
| Usuario y contraseña | Credenciales propias del entorno                          |

Ejemplo de cadena de conexión ODBC sin DSN:

```text
DRIVER={MySQL ODBC 26.10 Unicode Driver};SERVER=127.0.0.1;PORT=3306;DATABASE=futbol;
```

Adaptar el nombre del controlador, el servidor, el puerto y la base de datos al entorno de instalación. El puerto predeterminado de MySQL es `3306`, aunque la instalación de revisión se ha validado utilizando el puerto `3307`.

Comprobar la conexión mediante **Test** y guardar la configuración. Los archivos `.int` ya hacen referencia a `FutbolDB` y no necesitan modificarse para cambiar el servidor o las credenciales.

El archivo local `Data/DFConnId.ini` no se incluye en el repositorio.

#### Configurar las credenciales de ejecución

Para almacenar las credenciales que utilizará la aplicación web:

1. Crear un proyecto auxiliar mediante **File > New > Project > Managed Connection Login Project**, dentro del mismo workspace.
2. Compilar y ejecutar dicho proyecto.
3. Introducir las credenciales de MySQL correspondientes a `FutbolDB`.
4. Guardar las credenciales y comprobar que DataFlex confirma la operación.
5. Cerrar el proyecto auxiliar y volver a seleccionar `WebApp.src` como proyecto activo.

El archivo `Data/DFConnId.ini` debe contener las credenciales de ejecución correspondientes, incluyendo el usuario (`UID`) y la contraseña cifrada de la aplicación (`PWD`).

DataFlex puede almacenar adicionalmente una contraseña cifrada independiente (`DFPWD`) para sus herramientas de desarrollo. Su ausencia no impide la ejecución de la aplicación cuando las credenciales de ejecución están correctamente configuradas.

No introducir contraseñas en texto plano en el código fuente ni distribuir el archivo de conexiones.

### 5. Preparar las tablas locales del Web Framework

Las tablas físicas `WebAppUser` y `WebAppSession` no se distribuyen en el repositorio por seguridad. Sus definiciones de campos y las entradas correspondientes del proyecto se conservan.

Para una instalación nueva:

1. Crear un workspace temporal independiente con DataFlex Studio 2025 y generar un **Desktop Web Project** estándar.
2. Localizar los archivos físicos `WebAppUser.*` y `WebAppSession.*` en su carpeta `Data`.
3. Con las aplicaciones detenidas, comprobar que sus definiciones son compatibles con las del proyecto. Copiar al directorio `Data/` de FutbolWebApp únicamente los archivos físicos de ambas tablas que falten.
4. No sustituir el `Filelist.cfg` ni las demás tablas del proyecto.
5. Comprobar que no existen sesiones heredadas de otras instalaciones.
6. Configurar un usuario local autorizado mediante Database Explorer o el procedimiento de administración establecido para la aplicación.

Cambiar o eliminar cualquier cuenta predeterminada antes de utilizar la aplicación fuera de un entorno aislado.

Conservar las tablas de validación `CodeMast` y `CodeType`, que contienen la configuración de nacionalidades.

La tabla `WebAppServerProps` se distribuye en un estado inicial limpio, sin registros de ejecución procedentes de otras instalaciones.

### 6. Preparar el almacenamiento de documentos

La aplicación crea automáticamente los directorios necesarios durante su inicialización:

```text
Data/
└── Uploads/
    ├── blanco/
    └── negro/
```

El objeto `oWebResourceManager` obtiene el directorio principal de subida, crea los subdirectorios que no existan y registra ambos como destinos autorizados.

La identidad de ejecución de DataFlex Web Application Server debe disponer de los permisos necesarios para crear directorios y escribir archivos en dichas ubicaciones.

No es necesario crear manualmente esta estructura cuando los permisos están correctamente configurados.

Los documentos almacenados no deben incorporarse al repositorio ni exponerse directamente mediante IIS.

### 7. Registrar, compilar y ejecutar la aplicación

1. Abrir el workspace con DataFlex Studio.
2. Seleccionar `WebApp.src` como proyecto activo.
3. Acceder a **Project > Project Properties > Web Application > Register WebApp**.
4. Configurar el nombre de la aplicación web, el sitio IIS y el nombre del directorio virtual.
5. Comprobar en Web Application Administrator que el registro apunta al ejecutable del workspace correspondiente.
6. Verificar que la aplicación está habilitada y que las conexiones y tablas están disponibles.
7. Compilar y ejecutar con `F5`.

Para una instalación con el directorio virtual `FutbolWebApp`, la URL local será:

```text
http://localhost/FutbolWebApp/Index.html
```

Si ya existe otra instalación, utilizar un nombre de aplicación y un directorio virtual diferentes para evitar sobrescribir su registro.

### 8. Verificar la instalación

Una vez iniciada la aplicación, comprobar:

- Inicio y cierre de sesión.
- Acceso al Dashboard.
- Consulta de las entidades futbolísticas.
- Disponibilidad de los códigos de nacionalidad.
- Creación automática de los directorios de subida.
- Carga de documentos PDF.
- Conexión con la base de datos configurada.

La portabilidad del proyecto se ha comprobado mediante una instalación independiente obtenida a partir de los archivos preparados para el repositorio, reconstruyendo las tablas locales, configurando nuevas claves y credenciales, restaurando MySQL en una base de datos separada y registrando una nueva aplicación en IIS.

También se ha comprobado el aislamiento entre la base de datos original y la utilizada durante la revisión.

## Seguridad y control de versiones

No se deben incorporar al repositorio credenciales reales, claves de cifrado, datos de usuarios, sesiones ni documentos subidos.

Los archivos de configuración local y los datos de ejecución excluidos mediante `.gitignore` deben mantenerse fuera del control de versiones.

Antes de compartir una nueva versión:

- Comprobar que las claves y credenciales locales permanecen excluidas.
- Verificar que `WebAppServerProps` no contiene registros de ejecución.
- Revisar que el script SQL contiene únicamente información autorizada para su distribución.
- Comprobar que no se incorporan archivos temporales ni documentos subidos.
- Evitar la publicación de ejecutables o configuraciones locales que puedan contener información sensible.

La exclusión de archivos mediante `.gitignore` no elimina la información que pudiera haberse incorporado previamente al historial de Git. Cualquier exposición histórica de información sensible debe comunicarse al responsable del repositorio para su evaluación y tratamiento.

## Documentación de referencia

- [DataFlex: SQL Connection Manager](https://docs.dataflex.dev/Tools/ConnectionsDg/)
- [DataFlex: Using Managed Connections](https://docs.dataflex.dev/DevelopmentGuide/Using_Managed_Connections/)
- [DataFlex: Defining a Connection](https://docs.dataflex.dev/DevelopmentGuide/Defining_a_Connection/)
- [DataFlex: cLoginEncryption](https://docs.dataflex.dev/VdfClassRef/WebAndWindows/cLoginEncryption/)
- [DataFlex: cWebSessionManagerStandard](https://docs.dataflex.dev/VdfClassRef/Web/cWebSessionManagerStandard/)
- [DataFlex: UploadFolder](https://docs.dataflex.dev/VdfClassRef/Web/cWebApp-Function-UploadFolder/)
- [DataFlex: RegisterUploadFolder](https://docs.dataflex.dev/VdfClassRef/Web/cWebResourceManager-Procedure-RegisterUploadFolder/)
- [DataFlex: Project Properties - Web Application](https://docs.dataflex.dev/Tools/ProjectPropertiesWebApplication/)
- [DataFlex: Register Web Application](https://docs.dataflex.dev/Tools/RegisterWebApp/)
