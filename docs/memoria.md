# Memoria del proyecto Pole Dance

## Índice

1. [Descripción y objetivos de la API](#1-descripción-y-objetivos-de-la-api)
2. [Por qué MongoDB](#2-por-qué-mongodb)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Arquitectura](#4-arquitectura)
5. [Seguridad](#5-seguridad)
6. [Endpoints](#6-endpoints)
7. [Testing](#7-testing)
8. [Documentación y herramientas de prueba](#8-documentación-y-herramientas-de-prueba)
9. [Entorno con Docker](#9-entorno-con-docker)
10. [Retos y soluciones](#10-retos-y-soluciones)
11. [Mejoras futuras](#11-mejoras-futuras)
12. [Anexo: evidencias técnicas](#12-anexo-evidencias-técnicas)

## 1. Descripción y objetivos de la API

### 1.1. Qué problema resuelve

Al practicar pole dance, hace falta consultar las figuras y distinguir
cuáles se están aprendiendo y cuáles ya se han conseguido. Si la
información del catálogo y las anotaciones personales están dispersas,
resulta más difícil mantener un seguimiento organizado.

Pole Dance reúne un catálogo común de figuras y un registro personal
del progreso de cada usuaria. El catálogo permite consultar el nombre,
el nivel, la descripción y los pasos de las figuras, con imágenes cuando
están disponibles. Cada usuaria puede registrar una figura con el estado
`practicando` y cambiarlo a `lograda` cuando la consigue.

Por ejemplo, dos usuarias pueden consultar la misma figura y tener
estados diferentes: una puede estar practicándola y la otra haberla
logrado. Ambas utilizan los mismos datos del catálogo y conservan su
seguimiento por separado.

### 1.2. Objetivos y alcance

El objetivo es proporcionar una API de backend que permita:

- Consultar un catálogo común de figuras de pole dance.
- Registrar cuentas e iniciar sesión.
- Registrar y consultar el progreso personal de cada usuaria.
- Actualizar el estado de una figura dentro de ese seguimiento.
- Gestionar el catálogo mediante cuentas con rol de administradora.
- Eliminar una cuenta junto con sus progresos asociados.

La aplicación organiza los datos en tres entidades: usuarias, figuras
y progresos. Actualmente se utiliza mediante peticiones desde Swagger
o Postman. Una interfaz visual para las usuarias se plantea como mejora
futura.

### 1.3. Usuarias y roles

| Perfil | Uso de la aplicación |
| --- | --- |
| Persona sin sesión | Consultar y filtrar las figuras, registrarse e iniciar sesión. |
| Usuaria con rol `user` | Registrar y consultar sus progresos, cambiar su estado y eliminar su propia cuenta. |
| Administradora con rol `admin` | Además, crear, editar y eliminar figuras, actualizar cualquier progreso y eliminar otras cuentas. |

El listado de progresos es personal también para las administradoras.
El permiso para actualizar progresos ajenos no convierte ese listado
en una consulta de todas las usuarias.

## 2. Por qué MongoDB

El proyecto utiliza MongoDB con Mongoose y organiza los datos en tres
colecciones: usuarias, figuras y progresos.

Los pasos de una figura están embebidos dentro de su documento, porque
forman parte de esa figura y se consultan junto a ella.

Los progresos se guardan en una colección separada. Cada progreso
referencia a una usuaria y a una figura. Así, varias usuarias pueden tener un progreso diferente para la misma figura sin duplicar los datos del catálogo.

Mongoose define los modelos y algunas validaciones, como los campos
obligatorios y los niveles permitidos para las figuras.

MongoDB encaja en este proyecto porque permite guardar los pasos de una
figura dentro del mismo documento y consultarlos junto con sus datos.

Con una base de datos SQL, podría organizar la información en tablas
para usuarias, figuras, pasos y progresos. Los pasos se relacionarían
con su figura y los progresos con la usuaria y la figura mediante claves
foráneas. Para reunir la información se podrían utilizar consultas JOIN.

### Decisiones de almacenamiento

| Dato | Decisión | Motivo |
| --- | --- | --- |
| Pasos de una figura | Subdocumentos dentro de `Figura` | Forman parte de las instrucciones de esa figura y se leen junto con ella. |
| Usuaria de un progreso | Referencia mediante `ObjectId` | La cuenta existe de forma independiente y puede tener muchos progresos. |
| Figura de un progreso | Referencia mediante `ObjectId` | El catálogo se comparte; editar una figura no requiere modificar una copia en cada progreso. |
| Estado del progreso | Campo del documento `Progreso` | Describe la relación de una usuaria con una figura, no una propiedad del catálogo. |

Las referencias de Mongoose no equivalen a claves foráneas de SQL:
declarar `ref` no garantiza que el documento relacionado exista.
Por eso el controlador comprueba la existencia de la figura antes de
registrar un progreso. El servicio de borrado de figuras comprueba
si hay progresos asociados y rechaza el borrado cuando los encuentra.

Al consultar los progresos se utiliza `.populate("figura")`. Mongoose
recupera los datos de las figuras referenciadas y los incorpora a la
respuesta. En la base de datos, el progreso sigue guardando su referencia;
`populate()` no crea una copia permanente del catálogo.

## 3. Modelo de datos

Los modelos se definen en `src/models/`. Cada documento tiene un
identificador `_id` de tipo `ObjectId`, que Mongoose genera
por defecto al crear el documento.

| Modelo | Archivo | Campos principales |
| --- | --- | --- |
| Usuaria | `usuaria.model.js` | `nombre`, `email`, `password`, `rol` |
| Figura | `figura.model.js` | `nombre`, `nivel`, `descripcion`, `imagenUrl`, `pasos` |
| Progreso | `progreso.model.js` | `usuaria`, `figura`, `estado` |

En el modelo de usuaria, el nombre, el email y la contraseña son
obligatorios. El email se guarda en minúsculas y tiene un índice único
para evitar cuentas duplicadas. El campo `password` contiene el hash
de la contraseña y queda excluido de las consultas por defecto mediante
`select: false`. El rol admite `user` o `admin`, con `user` como valor
predeterminado.

En el modelo de figura, el nombre y el nivel son obligatorios.
Los niveles permitidos son `principiante`, `intermedio`, `avanzado`
y `élite`. Cada figura debe tener al menos un paso. Los pasos incluyen
un texto obligatorio y pueden tener una imagen.

En el modelo de progreso, `usuaria` y `figura` son referencias
obligatorias de tipo `ObjectId`. El estado admite `practicando` o
`lograda`, con `practicando` como valor predeterminado.

Un índice único compuesto por `usuaria` y `figura` impide guardar dos
progresos para la misma combinación. Una usuaria puede registrar
varias figuras y una figura puede aparecer en los progresos de
distintas usuarias.

### 3.1. Relaciones entre las entidades

```mermaid
erDiagram
    USUARIA ||--o{ PROGRESO : registra
    FIGURA ||--o{ PROGRESO : aparece_en
    USUARIA {
        ObjectId _id
        String nombre
        String email
        String password
        String rol
    }
    FIGURA {
        ObjectId _id
        String nombre
        String nivel
        String descripcion
        String imagenUrl
        Array pasos
    }
    PROGRESO {
        ObjectId _id
        ObjectId usuaria
        ObjectId figura
        String estado
    }
```

El diagrama representa las relaciones previstas por la aplicación.
Los pasos están dentro de `Figura`; no constituyen una cuarta colección.

### 3.2. Campos y validaciones de Usuaria

Archivo: [usuaria.model.js](../src/models/usuaria.model.js).

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `nombre` | String | Obligatorio; `trim` elimina espacios al principio y al final. |
| `email` | String | Obligatorio, `trim`, conversión a minúsculas e índice único. |
| `password` | String | Obligatorio y oculto en las consultas por defecto con `select: false`. El servicio guarda un hash. |
| `rol` | String | Solo `user` o `admin`; valor inicial `user`. |

`unique: true` declara un índice único en MongoDB; no es una validación
que se compruebe con `validate()` en memoria. Los intentos de guardar un
email duplicado se gestionan a partir del error de la base de datos.
Actualmente el esquema no comprueba el formato del email mediante una
expresión regular ni establece una longitud mínima de contraseña.

### 3.3. Campos y validaciones de Figura

Archivo: [figura.model.js](../src/models/figura.model.js).

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `nombre` | String | Obligatorio. |
| `nivel` | String | Obligatorio: `principiante`, `intermedio`, `avanzado` o `élite`. |
| `descripcion` | String | Opcional. |
| `imagenUrl` | String | Opcional. |
| `pasos` | Array de subdocumentos | Debe contener al menos un paso. |
| `pasos[].texto` | String | Obligatorio, con `trim`. |
| `pasos[].imagenUrl` | String | Opcional. |

Un validador propio comprueba que `pasos.length > 0`. Cada subdocumento
de paso recibe además su propio `_id` de Mongoose.

### 3.4. Campos y validaciones de Progreso

Archivo: [progreso.model.js](../src/models/progreso.model.js).

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `usuaria` | ObjectId | Obligatorio, referencia a `Usuaria`. |
| `figura` | ObjectId | Obligatorio, referencia a `Figura`. |
| `estado` | String | `practicando` o `lograda`; valor inicial `practicando`. |

El índice compuesto se declara así:

```js
progresoSchema.index({ usuaria: 1, figura: 1 }, { unique: true });
```

La restricción afecta a la pareja de identificadores. Permite que dos
usuarias registren la misma figura y evita que una misma usuaria la
registre dos veces. Para cambiar el seguimiento se actualiza el progreso
existente.

## 4. Arquitectura

La API está desarrollada con Node.js y Express. El código se organiza
en carpetas según la función de cada archivo:

- `config`: prepara la conexión con MongoDB y configura Swagger.
- `docs`: contiene la documentación de las rutas en archivos YAML.
- `routes`: define los métodos y las direcciones de la API.
- `controllers`: recibe las peticiones, comprueba los datos y permisos
  que correspondan, llama a los servicios y prepara las respuestas.
- `services`: contiene funciones para realizar operaciones de la
  aplicación y trabajar con los modelos.
- `models`: define las estructuras y validaciones de los datos con
  Mongoose.
- `middlewares`: comprueba la autenticación y los permisos de
  administradora, y gestiona los errores.

La aplicación se configura en `src/app.js`, arranca desde `src/index.js`
y se conecta a la base de datos mediante `src/config/db.js`.
La API y MongoDB se ejecutan mediante Docker Compose.
MongoDB Compass permite consultar los datos de forma visual.

### Ejemplo: registrar un progreso

Para registrar que una usuaria está practicando una figura, se envía
una petición `POST /progresos` desde Swagger o Postman. La petición
incluye el token en la cabecera `Authorization: Bearer <token>` y
el campo `figuraId` en el cuerpo.

La petición sigue este recorrido:

1. En `src/routes/progreso.routes.js`, la ruta POST ejecuta primero
   el middleware `verificarToken`.
2. En `src/middlewares/auth.middleware.js`, se verifica el token y
   se comprueba que la cuenta siga existiendo. El identificador y
   el rol de la usuaria se guardan en `req.usuario`.
3. La función `registrarProgreso`, en
   `src/controllers/progreso.controller.js`, recoge `figuraId` del
   cuerpo y el identificador de la usuaria de `req.usuario`.
   Comprueba que el identificador de la figura tenga un formato
   válido y que la figura exista.
4. El controlador llama a `iniciarProgreso`, en
   `src/services/progreso.service.js`. Esta función utiliza el
   modelo `Progreso` para crear el documento en MongoDB con las
   referencias a la usuaria y la figura y el estado `practicando`.
5. El controlador devuelve una respuesta `201` con el progreso creado.

La usuaria se obtiene de la autenticación; no se elige enviando
su identificador en el cuerpo de la petición.

Si el identificador de la figura no tiene un formato válido, se
responde con `400`. Si tiene un formato válido pero la figura no
existe, se responde con `404`.

### Gestión de errores

El middleware [errorHandler.js](../src/middlewares/errorHandler.js)
se registra al final de `src/app.js`. Recibe los errores que los
controladores envían mediante `next(error)` y construye una respuesta
JSON con un campo `error`.

| Error recibido | Código | Mensaje de respuesta |
| --- | --- | --- |
| `ValidationError` de Mongoose | `400` | `Datos no válidos` |
| Error con `statusCode` 400, 401, 404 o 409 | El indicado | El mensaje definido por la aplicación. |
| Duplicado de email, código MongoDB `11000` | `409` | `El email ya está registrado` |
| Duplicado de la pareja usuaria/figura, código `11000` | `409` | `Ya tienes un progreso para esta figura` |
| Otro error no contemplado | `500` | `Error interno del servidor` |

Por ejemplo, repetir un progreso produce esta respuesta:

```json
{
  "error": "Ya tienes un progreso para esta figura"
}
```

Parte del manejo está centralizado, pero los middlewares de autenticación
y algunas comprobaciones del controlador de usuarias responden
directamente. El manejador tampoco distingue todavía todos los errores
posibles, como un JSON mal formado. Ampliar y unificar ese tratamiento
queda como mejora futura.

## 5. Seguridad

La API dispone de registro e inicio de sesión, definidos en
`src/routes/auth.routes.js`.

### Contraseñas y registro

La función `registrarUsuaria`, en `src/services/auth.service.js`,
comprueba que la contraseña sea un texto no vacío y genera su hash
mediante `bcrypt.hash(datos.password, 10)` antes de guardarla.

El servicio establece explícitamente el rol `user`. Por tanto,
enviar un rol `admin` en la petición de registro no permite crear
una cuenta administradora.

La respuesta del registro incluye el identificador, el nombre,
el email y el rol, sin devolver la contraseña ni su hash.

### Inicio de sesión y token

La función `iniciarSesion`, en el mismo servicio, busca la cuenta
por email. Utiliza `.select("+password")` para recuperar el hash,
que el modelo excluye de las consultas por defecto.

Después utiliza `bcrypt.compare()` para comprobar la contraseña.
Si las credenciales son incorrectas, devuelve un error `401`.

El controlador `login`, en `src/controllers/auth.controller.js`,
genera un token JWT mediante `jwt.sign()`. Incluye el identificador
y el rol de la usuaria, utiliza la variable `JWT_SECRET` para firmarlo
y establece una caducidad de 24 horas.

### Autenticación y permisos

Las peticiones a rutas protegidas envían el token en la cabecera
`Authorization` con el formato `Bearer <token>`.

El middleware `verificarToken`, en
`src/middlewares/auth.middleware.js`, verifica la firma y la
caducidad mediante `jwt.verify()`. Además, consulta la cuenta en
MongoDB para comprobar que siga existiendo y obtener su rol actual.
Guarda su identificador y su rol en `req.usuario`.

Si falta el token, es inválido, ha caducado o la cuenta ya no existe,
la API responde con `401`.

El middleware `verificarAdmin` comprueba que el rol sea `admin`.
Si no lo es, responde con `403`. En `src/routes/figura.routes.js`,
las rutas para crear, editar y eliminar figuras ejecutan primero
`verificarToken` y después `verificarAdmin`.

Cada usuaria puede consultar sus propios progresos y modificar su
estado. Una administradora puede actualizar progresos de cualquier
usuaria. Además, una usuaria puede eliminar su propia cuenta y una
administradora puede eliminar cualquier cuenta.

### Comprobación de la propiedad de los recursos

Para actualizar un progreso, el servicio construye un filtro con el
identificador del progreso. Si el rol es `user`, añade también el
identificador de la usuaria autenticada:

```js
const filtro = { _id: progresoId };
if (rol !== "admin") {
    filtro.usuaria = usuariaId;
}
```

Así, la consulta de actualización de una usuaria no encuentra un
progreso ajeno. Tanto en ese caso como cuando el progreso no existe,
el controlador devuelve `404` con `Progreso no encontrado`.
En el borrado de cuentas, en cambio, intentar eliminar una cuenta ajena
sin ser administradora devuelve `403`.

El JWT está firmado, pero su contenido no está cifrado. No contiene la
contraseña. Aunque incluye el rol, el middleware obtiene el rol actual
de MongoDB en cada petición protegida; también rechaza el acceso si la
cuenta se ha eliminado.

### Borrado de cuentas y consistencia

El servicio de usuarias comprueba que la cuenta exista, elimina sus
progresos con `deleteMany()` y después elimina la cuenta con
`findByIdAndDelete()`. Son dos operaciones independientes. Si la segunda
falla, la cuenta podría permanecer después de haberse borrado sus
progresos. Una transacción permitiría confirmar ambas operaciones juntas
o deshacerlas si ocurre un error; actualmente no está implementada.

## 6. Endpoints

| Método y ruta | Quién puede usarla | Respuesta correcta |
| --- | --- | --- |
| `POST /auth/registro` | Público | `201` y datos de la cuenta creada, sin contraseña |
| `POST /auth/login` | Público | `200`, datos de la usuaria y token |
| `GET /figuras` | Público | `200` y lista de figuras |
| `POST /figuras` | Administradora | `201` y figura creada |
| `PATCH /figuras/:figuraId` | Administradora | `200` y figura actualizada |
| `DELETE /figuras/:figuraId` | Administradora | `200` y figura eliminada |
| `GET /progresos` | Usuaria autenticada | `200` y sus progresos |
| `POST /progresos` | Usuaria autenticada | `201` y progreso creado |
| `PATCH /progresos/:progresoId` | Propietaria o administradora | `200` y progreso actualizado |
| `DELETE /usuarias/:usuariaId` | Propietaria o administradora | `200` y mensaje de confirmación |

Cuando una petición no puede completarse, la API devuelve un código y
un mensaje de error. Por ejemplo, puede responder con `400` si los datos
no son válidos, `401` si falta un token válido, `403` si la usuaria no
tiene permiso o `404` si no se encuentra el recurso.

Si se intenta eliminar una figura con progresos asociados, la API
responde con `409` y no elimina la figura. También devuelve `409` si
se intenta registrar un email que ya existe o duplicar el progreso de
una usuaria para la misma figura.

### 6.1. Registro e inicio de sesión

En el entorno local la dirección base es `http://localhost:3001`.
Las rutas de esta tabla no llevan el prefijo `/api`. Los cuerpos de las
peticiones se envían como JSON con `Content-Type: application/json`.

Los ejemplos siguientes son ilustrativos del formato implementado.
Los identificadores deben sustituirse por los que devuelve la API y se
omiten campos internos como `__v` en las respuestas de documentos.

Petición `POST /auth/registro`:

```json
{
  "nombre": "Ana",
  "email": "ana@example.com",
  "password": "ClaveDeEjemplo123!"
}
```

Respuesta `201`:

```json
{
  "id": "507f1f77bcf86cd799439011",
  "nombre": "Ana",
  "email": "ana@example.com",
  "rol": "user"
}
```

Para `POST /auth/login` se envían el email y la contraseña. La respuesta
`200` incluye dos campos: `usuaria`, con los datos de la cuenta sin el
hash, y `token`, con el JWT que se utilizará en las rutas protegidas.
Un email inexistente o una contraseña incorrecta producen el mismo
mensaje: `Credenciales incorrectas`, con código `401`.

### 6.2. Consulta del catálogo

`GET /figuras` devuelve un array de figuras. Se puede filtrar por nivel:

```http
GET /figuras?nivel=principiante
```

El controlador valida que el nivel pertenezca a los cuatro valores
permitidos. Un valor como `experto` devuelve `400` con el mensaje
`El nivel indicado no es válido`. Si el filtro es válido y no hay
coincidencias, la respuesta es `200` con un array vacío.

### 6.3. Registro, consulta y actualización del progreso

Petición `POST /progresos`, con la cabecera
`Authorization: Bearer <token>`:

```json
{
  "figuraId": "507f1f77bcf86cd799439012"
}
```

Si la figura existe y no se ha registrado previamente, la respuesta
`201` tiene esta estructura:

```json
{
  "_id": "507f1f77bcf86cd799439013",
  "usuaria": "507f1f77bcf86cd799439011",
  "figura": "507f1f77bcf86cd799439012",
  "estado": "practicando"
}
```

`GET /progresos` devuelve un array con los progresos de la usuaria
autenticada. En esa respuesta, `figura` contiene el documento de la
figura gracias a `populate()`, en lugar de aparecer únicamente su ID.

Para marcar el progreso anterior como logrado, se envía
`PATCH /progresos/507f1f77bcf86cd799439013` con este cuerpo:

```json
{
  "estado": "lograda"
}
```

La respuesta `200` devuelve el progreso actualizado. El identificador
de la URL es el del progreso, no el de la figura. También se puede volver
al estado `practicando`; cualquier otro estado se rechaza con `400`.

### 6.4. Resumen de códigos de respuesta

| Código | Uso en esta API |
| --- | --- |
| `200` | Consultas, inicio de sesión, actualizaciones y borrados completados. |
| `201` | Creación de una cuenta, figura o progreso. |
| `400` | Datos no válidos, estados o niveles no permitidos e identificadores rechazados por el controlador. |
| `401` | Falta de autenticación válida o credenciales incorrectas. |
| `403` | Falta de rol administrador o intento de borrar una cuenta ajena sin permiso. |
| `404` | Recurso no encontrado; también progreso ajeno excluido por el filtro de propiedad. |
| `409` | Email o progreso duplicado, o intento de borrar una figura con progresos asociados. |
| `500` | Error no contemplado por los casos anteriores. |

## 7. Testing

El proyecto utiliza Jest para las pruebas unitarias. Se ejecutan con
`npm test` y no necesitan una conexión a MongoDB; cuando es necesario,
se utilizan modelos y funciones simuladas.

En la última ejecución se superaron 29 pruebas, organizadas en 8 grupos.

### 7.1. Distribución de las pruebas

| Archivo en `tests/` | Pruebas | Qué se comprueba |
| --- | ---: | --- |
| `auth.middleware.test.js` | 3 | Ausencia de token, rechazo de un rol no administrador y rechazo de una cuenta eliminada. |
| `auth.service.test.js` | 6 | Registro con hash y rol `user`, contraseña obligatoria, login válido y rechazo de credenciales incorrectas o incompletas. |
| `errorHandler.test.js` | 4 | Error de validación, error personalizado 400, email duplicado y credenciales incorrectas. |
| `figura.service.test.js` | 2 | Consulta del catálogo y creación de una figura mediante un modelo simulado. |
| `figura.test.js` | 9 | Nombre obligatorio, niveles válidos e inválidos, pasos obligatorios, texto del paso y campos opcionales. |
| `progreso.service.test.js` | 2 | Filtros de actualización diferentes para usuaria y administradora. |
| `usuaria.service.test.js` | 1 | Solicitud de borrado de los progresos y de la cuenta. |
| `usuaria.test.js` | 2 | Email obligatorio y rol `user` por defecto. |
| **Total** | **29** | **8 archivos de pruebas.** |

### 7.2. Pruebas automáticas y manuales

Entre los casos comprobados están las validaciones de los modelos, el
registro y el inicio de sesión, el middleware de autorización, la
gestión de errores y algunas operaciones de los servicios.

Por ejemplo, se comprueba que una usuaria sin rol de administradora no
pueda acceder a una función reservada a administradoras y que se rechace
el token de una cuenta que ya no existe. También se comprueba que el
servicio solicite eliminar los progresos al eliminar una cuenta.

Para algunas validaciones del modelo de figura se siguió el ciclo TDD:
primero se escribió una prueba que fallaba, después se añadió la regla
y se volvió a ejecutar la prueba. Un ejemplo es el rechazo de un nivel
de figura no permitido.

Además, se hicieron pruebas manuales con Postman para comprobar las
peticiones y respuestas de la API, y se utilizó MongoDB Compass para
observar los datos guardados.

También se probó Swagger manualmente: se comprobó el inicio de sesión y
la consulta de progresos mediante un token.

### Ejemplo de prueba con un modelo simulado

En `tests/progreso.service.test.js` se comprueba cómo la función
`actualizarEstado` limita la actualización según el rol.

La prueba crea un objeto que sustituye al modelo de Mongoose.
Su método `findOneAndUpdate` se simula con
`jest.fn().mockResolvedValue(null)`. Esto permite registrar cómo
se llama al método sin ejecutar una consulta real a MongoDB.

Después se llama a `actualizarEstado` con el rol `user` y se comprueba,
mediante `toHaveBeenCalledWith`, que el filtro contiene tanto el
identificador del progreso como el de la usuaria. Así se verifica
que el servicio solicita actualizar únicamente un progreso propio.

Otra prueba utiliza el rol `admin` y comprueba que el filtro contiene
solo el identificador del progreso, permitiendo buscar progresos de
cualquier usuaria.

Estas pruebas verifican cómo se construye la consulta según los
permisos. La escritura real en MongoDB no se comprueba en estos tests.

### 7.3. Alcance y límites

Las pruebas de modelos ejecutan validaciones de Mongoose en memoria.
Las de servicios utilizan objetos simulados para comprobar llamadas y
resultados. En autenticación también se utilizan operaciones reales de
bcrypt y, en la prueba de cuenta eliminada, un token firmado para la
prueba. No hace falta arrancar el servidor HTTP ni MongoDB.

Estos tests no comprueban el recorrido completo de una petición HTTP,
la persistencia real ni la aplicación de los índices únicos en MongoDB.
Tampoco el total de pruebas significa que todos los casos de error estén
cubiertos. Añadir pruebas de integración permitiría automatizar esas
comprobaciones que hoy se revisan manualmente.

## 8. Documentación y herramientas de prueba

### Documentación con Swagger

La documentación interactiva está disponible en
`http://localhost:3001/docs` cuando la aplicación está en marcha.

El archivo `src/config/swagger.js` configura la especificación
OpenAPI 3.0.0: el título, la versión, el servidor y la autenticación
mediante token JWT. La librería `swagger-jsdoc` reúne esta configuración
con los archivos YAML de `src/docs/`:

- `auth.yml`: registro e inicio de sesión.
- `figuras.yml`: operaciones del catálogo.
- `progresos.yml`: seguimiento personal.
- `usuarias.yml`: eliminación de cuentas.

Estos archivos describen los métodos, las rutas, los datos que
recibe cada petición y las respuestas previstas.

En `src/app.js`, la librería `swagger-ui-express` muestra esta
documentación en `/docs`. Desde la interfaz se pueden enviar
peticiones reales a la API y consultar sus respuestas.

Para probar una ruta protegida, se inicia sesión mediante
`POST /auth/login`, se copia el token recibido y se introduce en
el botón Authorize. Swagger lo envía en la cabecera de las
peticiones protegidas.

La configuración de seguridad de Swagger documenta cómo enviar
el token. La comprobación de la autenticación y de los permisos
se realiza en los middlewares de la API.

### Postman y MongoDB Compass

Postman se utiliza para enviar peticiones y revisar las respuestas de la
API. MongoDB Compass permite consultar visualmente los documentos
guardados. Las comprobaciones realizadas se describen en el apartado
de Testing.

## 9. Entorno con Docker

### Arranque y conexión a MongoDB

El archivo `docker-compose.yml` define dos servicios: `app`, que
ejecuta la API, y `mongo`, que utiliza la imagen `mongo:8`.

La imagen de la API se construye mediante el `Dockerfile`, basado
en `node:24-slim`. Instala las dependencias y ejecuta `npm run dev`.
La API se publica en el puerto `3001`.

El servicio `app` recibe las variables del archivo `.env`.
Docker Compose establece `MONGO_HOST` como `mongo`, el nombre del
servicio de base de datos, para que la API pueda localizarlo
dentro de la red de los contenedores.

La función `connectDB`, en `src/config/db.js`, construye la URL
de conexión utilizando las variables `MONGO_HOST`, `MONGO_PORT`,
`MONGO_USER`, `MONGO_PASSWORD`, `MONGO_DB` y `MONGO_AUTH_SOURCE`.
Después establece la conexión mediante `mongoose.connect()`.

En `src/index.js`, la aplicación espera a que termine la conexión
antes de arrancar el servidor. Si la conexión falla, muestra el
error y termina el proceso.

MongoDB guarda sus datos en el volumen `mongo_data`, de forma que
se conservan al detener o recrear los contenedores, siempre que
no se elimine ese volumen.

## 10. Retos y soluciones

- La conexión inicial con MongoDB devolvió un error de autenticación.
  Se revisó y reinicializó el entorno de desarrollo y se comprobó
  después que Mongoose podía conectarse correctamente.

- Al probar el progreso en Postman, envié el campo `figura` cuando la
  API esperaba `figuraId`. Revisé el nombre esperado y corregí la petición.

- Al probar una ruta protegida, introduje un identificador en lugar del
  token. Después distinguí que el token identifica a la usuaria que hace
  la petición, mientras que el ID señala el recurso con el que quiere
  trabajar.

## 11. Mejoras futuras

- Añadir una interfaz visual para consultar el catálogo y gestionar
  el progreso personal.
- Estudiar cómo añadir vídeos que muestren la realización de las figuras.
- Estudiar la desactivación y recuperación de cuentas como alternativa
  a la eliminación definitiva.
- Utilizar transacciones para que el borrado de una cuenta y sus
  progresos se realice de forma conjunta.
- Mejorar la documentación interactiva de la API con Swagger.
- Añadir pruebas de integración para el flujo completo de registro,
  login y gestión de progresos con una base de datos de prueba.
- Ampliar el manejo de errores y unificar las respuestas que actualmente
  se construyen en distintos puntos de la aplicación.
- Reforzar la validación del formato del email y de la contraseña.

## 12. Anexo: evidencias técnicas

Este anexo resume el estado técnico de Pole Dance y permite localizar
los archivos que respaldan lo descrito en la memoria. Distingue las
funcionalidades principales de las mejoras recomendadas y las
ampliaciones opcionales.

### 12.1. Funcionalidades y documentación principales

| Aspecto | Situación en Pole Dance |
| --- | --- |
| Modelos con validaciones | Implementado: campos obligatorios, enumeraciones y validador de pasos. |
| Tres entidades, colecciones y relaciones | Implementado: tres colecciones, pasos embebidos y referencias con `populate()`. |
| Registro y login con bcrypt y JWT | Implementado. |
| Middleware de login y de administradora | Implementado con `verificarToken` y `verificarAdmin`. |
| Edición y borrado limitados a propietaria o administradora | Implementado para los recursos personales; el catálogo común lo gestionan las administradoras. |
| Rutas, controladores y modelos separados | Implementado; también hay servicios. |
| Códigos de estado y manejador de errores | Implementado para los casos descritos en el apartado 6. Queda por corregir el tratamiento del JSON mal formado, que actualmente termina en `500` en lugar de `400`. |
| Al menos cuatro tests, incluyendo autorización y una función propia | 29 tests superados en 8 archivos, incluyendo `verificarAdmin` y servicios propios. |
| README, `.env.example` y memoria | Presentes en el repositorio; la memoria se encuentra en `docs/memoria.md`. |

### 12.2. Recomendados y extras

| Elemento | Categoría | Situación |
| --- | --- | --- |
| Capa de repositorios | Recomendado | No existe como capa separada. Los servicios agrupan buena parte de las consultas, pero también hay consultas en controladores y en autenticación. |
| Filtro por query params | Recomendado | Implementado con `GET /figuras?nivel=...`. |
| JSDoc en controladores y middlewares | Recomendado | Pendiente. Los comentarios actuales no constituyen documentación JSDoc de las funciones. |
| Colección de Postman | Recomendado | Incluida en `postman/`. |
| MongoDB con Docker Compose | Recomendado | Configurado en `docker-compose.yml`. |
| CORS | Recomendado | Pendiente de configurar para un frontend servido desde otro origen. |
| Swagger | Extra | Implementado en `/docs`. |
| Tests de autenticación y del manejador de errores | Extra | Incluidos; el apartado 7 especifica los casos cubiertos. |
| TypeScript | Extra | No utilizado: el proyecto está escrito en JavaScript. |
| Validación central de variables de entorno | Extra | No implementada. |
| Seed automático de datos iniciales | Extra | No implementado; el archivo del catálogo no equivale a un seed automático. |
| Mongo Express | Extra | No incluido; se utiliza Compass para consultar los datos. |
| Token por cookie y logout | Extra | No implementados; el token se envía mediante la cabecera `Authorization`. |

### 12.3. Archivos de referencia

| Aspecto | Evidencia en este proyecto |
| --- | --- |
| Instalación y ejecución | [README](../README.md), [package.json](../package.json) y [.env.example](../.env.example). |
| Modelo con tres entidades y tres colecciones | [Modelos](../src/models/) de usuaria, figura y progreso; apartado 3. |
| Subdocumentos embebidos | Array `pasos` del modelo de figura. |
| Referencias y `populate()` | Referencias de progreso a usuaria y figura; consulta en [progreso.service.js](../src/services/progreso.service.js). |
| Registro con bcrypt y login con JWT | [Servicio de autenticación](../src/services/auth.service.js) y [controlador](../src/controllers/auth.controller.js). |
| Autenticación y rol administrador | [auth.middleware.js](../src/middlewares/auth.middleware.js) y rutas de figuras. |
| Propiedad de recursos | Filtro de actualización de progresos y comprobación del borrado de cuentas. |
| Separación de responsabilidades | Carpetas `routes`, `controllers`, `services`, `models` y `middlewares`. |
| Respuestas y errores | Apartados 4 y 6; [errorHandler.js](../src/middlewares/errorHandler.js). |
| Pruebas unitarias sin conexión a MongoDB | [tests](../tests/); distribución y límites en el apartado 7. |
| Filtrado por parámetros de consulta | `GET /figuras?nivel=principiante`. |
| Documentación OpenAPI | [Archivos YAML](../src/docs/) y Swagger UI en `/docs`. |
| Colección de Postman | [Pole Dance.postman_collection.json](../postman/Pole%20Dance.postman_collection.json). |
| Entorno con contenedores | [docker-compose.yml](../docker-compose.yml) y [Dockerfile](../Dockerfile). |
