# Trabajo práctico 12

## Descripción

Aplicación web desarrollada con Node.js, Express, EJS y MongoDB Atlas para gestionar reservas de salas de estudio.

En este trabajo práctico se incorporan dos funcionalidades al sistema desarrollado en el TP11:

- Modificar parcialmente el estado de una reserva desde un formulario web.
- Eliminar una reserva después de mostrar sus datos y solicitar confirmación.

El sistema conserva las funcionalidades anteriores, incluyendo la creación, consulta y edición completa de reservas.

## Tecnologías utilizadas

- Node.js
- Express
- EJS
- MongoDB Atlas
- Mongoose
- Morgan
- Prettier
- ESLint

## Instalación

Para instalar las dependencias del proyecto:

    npm ci

Crear un archivo `.env` a partir de `.env.example` y configurar las variables de entorno.

## Variables de entorno

El archivo `.env.example` contiene las variables necesarias para ejecutar el proyecto:

    PORT=3000
    NODE_ENV=development
    MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u12?retryWrites=true&w=majority

Configurar `MONGODB_URI` con la URI correspondiente a MongoDB Atlas y la base de datos `reservas_salas_u12`.

No subir el archivo `.env` al repositorio, ya que contiene información privada.

## Ejecución

Comprobar el formato y la calidad del código:

    npm run check

Comprobar la conexión con MongoDB:

    npm run db:comprobar

Iniciar la aplicación:

    npm start

La aplicación estará disponible en:

    http://localhost:3000

## Funcionalidades

La aplicación permite:

- Consultar el listado de reservas.
- Consultar el detalle de una reserva.
- Crear nuevas reservas.
- Consultar reservas mediante la API.
- Realizar consultas con filtros, ordenamiento y paginación.
- Modificar completamente una reserva desde la API mediante PUT.
- Modificar parcialmente una reserva desde la API mediante PATCH.
- Editar una reserva desde un formulario web.
- Cambiar solamente el estado de una reserva desde la web.
- Eliminar una reserva desde la web con confirmación previa.
- Eliminar reservas mediante DELETE en la API.
- Validar los datos ingresados antes de guardar los cambios.

## Cambio parcial de estado desde la web

Se incorpora un formulario que permite modificar únicamente el estado de una reserva existente.

Los estados permitidos son:

- `pendiente`
- `confirmada`

Los demás datos de la reserva no se modifican:

- Estudiante.
- Correo electrónico.
- Sala.
- Fecha.
- Turno.
- Cantidad de personas.
- Identificador de la reserva.

### Rutas de cambio de estado

**Mostrar el formulario:**

    GET /reservas/:id/estado

Busca la reserva correspondiente al identificador y muestra su estado actual.

**Guardar el cambio:**

    POST /reservas/:id/estado

Envía únicamente el campo `estado` con el valor `pendiente` o `confirmada`.

Cuando la modificación es correcta, la aplicación responde con una redirección HTTP 303 hacia `/reservas`.

### Validaciones del cambio de estado

Se controlan los siguientes casos:

- El estado no puede estar vacío.
- Solamente se permite `pendiente` o `confirmada`.
- No se permiten campos adicionales.
- No se permiten campos repetidos.
- El identificador debe tener un formato válido.
- La reserva debe existir.

Las entradas inválidas devuelven HTTP 400. Si la reserva no existe, se devuelve HTTP 404.

Ante un error de validación, se vuelve a mostrar el formulario con el identificador, los valores enviados y el mensaje correspondiente.

## Eliminación de reservas desde la web

Se incorpora una pantalla de confirmación antes de eliminar una reserva.

La pantalla muestra los siguientes datos:

- Estudiante.
- Sala.
- Fecha.
- Turno.
- Identificador de la reserva.

También advierte que la eliminación es permanente.

### Rutas de eliminación

**Mostrar la confirmación:**

    GET /reservas/:id/eliminar

Obtiene los datos de la reserva y muestra la pantalla de confirmación. Esta solicitud solamente consulta información y no elimina el documento.

**Confirmar la eliminación:**

    POST /reservas/:id/eliminar

Para confirmar, se envía únicamente el campo:

    confirmar=si

Si la operación se realiza correctamente, la aplicación responde con HTTP 303 y redirige al listado de reservas.

### Validaciones de la eliminación

Se controlan los siguientes casos:

- La confirmación no puede estar ausente.
- El valor debe ser `si`.
- No se permiten campos adicionales.
- No se permiten campos repetidos.
- El identificador debe tener un formato válido.
- La reserva debe existir al momento de eliminarla.

Las solicitudes inválidas devuelven HTTP 400.

Si el identificador es válido pero la reserva no existe, se devuelve HTTP 404.

La cancelación se realiza mediante un enlace que vuelve al listado sin modificar ni eliminar la reserva.

## API de reservas

La API conserva las operaciones desarrolladas en los trabajos prácticos anteriores.

### Listar reservas

    GET /api/reservas

Obtiene las reservas disponibles.

### Consultar una reserva

    GET /api/reservas/ID_DE_RESERVA

Consulta una reserva mediante su identificador.

### Crear una reserva

    POST /api/reservas

Permite registrar una nueva reserva mediante un cuerpo JSON.

### Reemplazar una reserva

    PUT /api/reservas/ID_DE_RESERVA

Permite reemplazar todos los datos de una reserva existente.

### Modificar parcialmente una reserva

    PATCH /api/reservas/ID_DE_RESERVA

Permite modificar parcialmente los campos admitidos por la API:

- `personas`
- `estado`

El campo `personas` debe ser un número entero entre 1 y 6.

El campo `estado` debe ser `pendiente` o `confirmada`.

Los campos que no se envían conservan sus valores anteriores.

### Eliminar una reserva

    DELETE /api/reservas/ID_DE_RESERVA

Permite eliminar una reserva mediante la API.

Cuando la eliminación es correcta, responde con HTTP 204 sin contenido.

## Diferencia entre las operaciones web y la API

El cambio parcial y la eliminación se realizan de manera diferente según el acceso utilizado.

Desde la web:

- Se utiliza POST para enviar los formularios.
- El cambio parcial modifica únicamente el estado.
- La eliminación requiere una confirmación previa.

Desde la API:

- Se utiliza PATCH para modificar parcialmente los campos permitidos.
- Se utiliza DELETE para eliminar una reserva.

Ambos recorridos utilizan los servicios existentes de la aplicación para realizar las operaciones sobre MongoDB.

## Estado de la aplicación

La aplicación dispone de un endpoint para consultar su estado:

    GET /estado

Devuelve información sobre el funcionamiento del servicio y la cantidad de reservas registradas.

## Base de datos

La aplicación utiliza MongoDB Atlas.

Base de datos:

`reservas_salas_u12`

Colección:

`reservas`

Las reservas se almacenan y consultan mediante Mongoose.

## Respuestas HTTP

Las operaciones utilizan los siguientes códigos de respuesta:

- 200: solicitud realizada correctamente.
- 201: reserva creada correctamente.
- 204: reserva eliminada correctamente mediante la API.
- 303: redirección después de guardar un cambio o confirmar una eliminación desde la web.
- 400: datos enviados inválidos o identificador con formato incorrecto.
- 404: reserva inexistente.
- 500: error interno del servidor.

## Evidencias

Se incluye la carpeta `evidencias/` con capturas de las pruebas realizadas.

Las evidencias permiten comprobar:

- El estado de una reserva antes y después del cambio parcial.
- La conservación de los otros seis campos y del identificador.
- Las respuestas HTTP 400 ante entradas inválidas.
- La cancelación sin modificar los datos.
- La pantalla de confirmación de eliminación.
- La respuesta HTTP 303 y la posterior respuesta 404 al consultar una reserva eliminada.
- La eliminación mediante DELETE con respuesta HTTP 204.
- La persistencia de los cambios después de reiniciar la aplicación.
- El funcionamiento de la edición completa del TP11.

- ## Cómo repetir las pruebas

Para repetir las pruebas del proyecto, primero se debe iniciar el servidor:

    npm start

El servidor se ejecuta en el puerto `3000`.

### Pruebas desde el navegador

Ingresar a `http://localhost:3000/reservas` para acceder al listado de reservas.

Desde la aplicación web se pueden realizar las siguientes operaciones:

1. Consultar el listado de reservas.
2. Crear una nueva reserva.
3. Consultar los datos de una reserva.
4. Modificar todos los datos de una reserva.
5. Cambiar parcialmente el estado de una reserva.
6. Consultar los datos de una reserva antes de eliminarla y confirmar su eliminación.

### Pruebas desde Postman

Con el servidor en funcionamiento, utilizar Postman para probar las rutas de la API:

- **GET:** consultar todas las reservas.
- **GET:** consultar una reserva por su identificador.
- **POST:** crear una nueva reserva.
- **PUT:** modificar todos los datos de una reserva.
- **PATCH:** modificar parcialmente los datos de una reserva.
- **DELETE:** eliminar una reserva.

Para las operaciones que necesitan datos, seleccionar la pestaña **Body**, elegir **raw** y el formato **JSON**. Enviar los datos correspondientes a cada operación.

Se deben verificar los códigos de respuesta HTTP y los datos devueltos por la API.

### Evidencias

Las capturas de pantalla de las pruebas realizadas se encuentran en la carpeta `evidencias` del proyecto.

## Estructura del proyecto

    tp-12-salas-crud-web-mongodb/
    ├── evidencias/
    ├── public/
    │   └── css/
    ├── scripts/
    ├── src/
    │   ├── config/
    │   ├── controladores/
    │   ├── middleware/
    │   ├── modelos/
    │   ├── rutas/
    │   ├── servicios/
    │   ├── app.js
    │   └── index.js
    ├── views/
    │   ├── layouts/
    │   └── reservas/
    ├── .env.example
    ├── .gitignore
    ├── eslint.config.js
    ├── package.json
    ├── package-lock.json
    └── README.md

## Entrega

El proyecto incluye el código fuente, los archivos de configuración, las dependencias, las evidencias de las pruebas realizadas y la documentación necesaria para su instalación, ejecución y uso.

Se conserva la conexión con MongoDB Atlas utilizando la base de datos correspondiente a la unidad 12.
