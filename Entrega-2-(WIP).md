# Casos de uso
![casos de uso drawio (3)](https://github.com/UNQueam/unqueam-documentation/assets/71046657/acd1c70f-3318-461f-a2f3-7ff72d0082cb)

# Nuevos

## Listar publicaciones propias (Desarrollador)

1. El desarrollador de juegos inicia sesión en el sistema.
2. En la interfaz principal, el desarrollador hace clic en el botón "Mis juegos".
3. El sistema muestra una lista de todos los juegos creados por el desarrollador, junto con información relevante, como métricas y estadísticas.
4. El desarrollador puede seleccionar un juego específico para ver más detalles y realizar acciones de administración.

## CRUD Videojuegos (Desarrollador)

1. El usuario desarrollador inicia sesión en el sistema.
2. En la interfaz principal, el usuario selecciona la opción "Mis videojuegos" o una opción similar para acceder a la gestión de sus videojuegos.
3. El sistema muestra una lista de los videojuegos creados por el usuario desarrollador.

#### Crear

1. El usuario selecciona la opción "Crear nuevo videojuego".
2. El sistema presenta un formulario para que el usuario ingrese información sobre el nuevo videojuego, como nombre, descripción, género, fecha de 3. lanzamiento, imágenes, y otros detalles relevantes.
4. El usuario completa el formulario y envía la información.
5. El sistema registra el nuevo videojuego en la base de datos y lo asocia al usuario desarrollador.

#### Leer

1. El usuario puede seleccionar un videojuego existente de la lista para ver sus detalles, métricas y estadísticas.

#### Actualizar

1. Para editar un videojuego existente, el usuario selecciona la opción de "Editar" junto al videojuego deseado.
2. El sistema permite al usuario modificar la información del videojuego, como su nombre, descripción, género, fecha de lanzamiento, imágenes, y otros detalles.
3. El usuario guarda los cambios realizados.

#### Borrar

1. Para eliminar un videojuego existente, el usuario selecciona la opción de "Eliminar" junto al videojuego deseado.
2. El sistema solicita confirmación por parte del usuario.
3. Si el usuario confirma, el sistema elimina el videojuego de la base de datos y lo retira de la lista de videojuegos del usuario desarrollador.

## Ocultar y exponer juegos publicados (Desarrollador)

1. El usuario desarrollador inicia sesión en el sistema.
2. En la interfaz principal, el usuario accede a la vista "Mis juegos" o una opción similar que muestra la lista de los juegos que ha creado y publicado en la plataforma.
3. El sistema presenta una lista de los videojuegos publicados por el usuario desarrollador, cada uno en forma de tarjeta.
4. Para ocultar o exponer un juego, el usuario desarrollador selecciona una de las tarjetas de videojuego en la lista.

#### Ocultar

1. El usuario selecciona la opción "Ocultar" en la tarjeta del juego que desea ocultar.
2. El sistema confirma la acción con un mensaje de confirmación.
3. Si el usuario confirma, el juego se oculta y deja de ser visible para otros usuarios en la plataforma.

#### Exponer

1. Para exponer un juego previamente oculto, el usuario selecciona la opción "Exponer" en la tarjeta del juego que desea volver a hacer visible.
2. El sistema confirma la acción con un mensaje de confirmación.
3. Si el usuario confirma, el juego se expone nuevamente y vuelve a estar visible para otros usuarios en la plataforma.

## CRUD de Comentarios y Valoraciones (TODOS)

1. El usuario se encuentra en la página de detalles de un videojuego y desea agregar un comentario y valoración.
2. El usuario hace clic en el botón "Comentar" o una opción similar.
3. El sistema despliega un formulario que permite al usuario ingresar un comentario y seleccionar una valoración en una escala del 1 al 5.
4. El usuario completa el formulario con su comentario y valoración y lo envía.
5. El sistema registra el comentario y la valoración en la base de datos y los asocia al videojuego y al usuario.

#### Leer

1. En la página de detalles del videojuego, el sistema muestra los comentarios y valoraciones existentes de otros usuarios.
2. El usuario puede ver los comentarios y valoraciones de otros usuarios, incluyendo el suyo propio.

#### Actualizar

1. Si el usuario desea editar su comentario y valoración, puede hacerlo haciendo clic en una opción de "Editar" junto a su propio comentario en la página de detalles del videojuego.
2. El sistema permite al usuario modificar su comentario y/o valoración.
3. El usuario guarda los cambios realizados.

#### Borrar

1. Si el usuario decide eliminar su comentario y valoración, puede hacerlo haciendo clic en una opción de "Eliminar" junto a su propio comentario en la página de detalles del videojuego.
2. El sistema solicita confirmación por parte del usuario.
3. Si el usuario confirma, el sistema elimina el comentario y la valoración de la base de datos.

## Eliminar comentarios de usuarios (Administrador)

1. El administrador selecciona un comentario específico que desea eliminar.
2. El sistema muestra una opción para eliminar el comentario y, al seleccionarla, se abre un modal de confirmación.
3. El modal de confirmación muestra un mensaje de confirmación solicitando al administrador que confirme la eliminación del comentario.
4. El administrador confirma la eliminación del comentario.

#### Cancelar Eliminación

1. Si el administrador decide no eliminar el comentario, puede seleccionar la opción de "Cancelar" en el modal de confirmación.
2. El sistema cierra el modal de confirmación y el comentario no se elimina.

#### Confirmar Eliminación

1. Si el administrador confirma la eliminación, el sistema procede a eliminar el comentario de la base de datos y de la lista de comentarios del videojuego.

***


# Sin cambios

## Buscar y jugar videojuegos (Todos)

1. El usuario filtra por nombre el videojuego que quiere jugar.
2. El sistema busca los juegos que se corresponden con el texto ingresado y los retorna.
3. El usuario selecciona el juego que quiere.
4. El sistema busca el juego y le presenta su página de detalles, incrementando la cantidad de visitas del juego en 1.
5. El usuario puede ver los detalles del videojuego y comenzar a jugar.
6. El sistema permite al usuario visualizarlo.

## Ver solicitudes de usuarios para convertirse en desarrolladores (Administrador)

1. El administrador se autentica y llega a la página de inicio.
2. El sistema muestra una sección solo vista por administradores, además de lo mostrado habitualmente.
3. El administrador selecciona dicha sección y entre otras opciones, decide entrar al apartado de solicitudes.
4. El sistema carga todas las solicitudes realizadas por usuarios e indica cuáles fueron rechazadas, aceptadas y cuáles están esperando ser aceptadas/rechazadas.

## Gestionar solicitudes de usuario para convertirse en desarrolladores (Administrador)

1. Una vez autenticado, el usuario administrador navega a una sección designada para la gestión de solicitudes de desarrolladores.
2. El sistema presenta al administrador todas las solicitudes y sus respectivos estados.
3. El usuario administrador selecciona una solicitud específica de la lista y puede tomar una de dos decisiones:
    - Si el administrador decide aprobar la solicitud:
        - El sistema actualiza el estado de la solicitud como "Aprobada".
        - El usuario que envió la solicitud se convierte en un desarrollador en la plataforma.
    - Si el administrador decide rechazar la solicitud:
        - El sistema presenta un campo para que el usuario administrador pueda indicar la razón de rechazo.
        - El administrador completa el campo y envía la solicitud de rechazo.
        - El sistema actualiza el estado de la solicitud como "Rechazada".

## Registrarse (Usuario)

1. La persona completa un formulario con la información solicitada.
2. El sistema valida la información proporcionada por la persona.
   - Si la información es válida:
     - El sistema crea una cuenta para la persona.
     - La persona ve la vista de inicio de la aplicación.
   - Si la información no es válida, se muestra un mensaje de error y se le pide a la persona que corrija los campos incorrectos.

## Gestion de credenciales (Todos)

#### Iniciar sesión

1. La persona completa un formulario donde ingresa el usuario y la contraseña.
2. El sistema valida la información proporcionada por la persona.
3. Si la información es válida, la persona ve la vista de inicio de la aplicación.
4. Si la información no es válida, se muestra un mensaje de error y se le pide a la persona que valide si los datos ingresados son correctos.

#### Salir de la cuenta

1. La persona toca donde administra su perfil y selecciona salir de su cuenta.
2. El sistema quita las credenciales de la persona, le informa que pudo salir exitosamente y permite volver a iniciar sesión.

## Solicitar Convertirse en Desarrollador (Usuario)

1. Una vez autenticado, el usuario toca donde administra su perfil.
2. El sistema le muestra diversas opciones, entre ellas la opción para solicitar convertirse en desarrollador.
3. El usuario selecciona la opción para convertirse en desarrollador.
4. El sistema presenta un campo para ingresar el motivo para realizar la solicitud.
5. El usuario completa el campo y envía la solicitud.
6. El sistema recibe la solicitud y verifica si el usuario ya tiene una solicitud en curso.
7. Si el usuario ya tiene una solicitud en curso, el sistema presenta al usuario un mensaje describiendo lo sucedido.
8. Si el usuario no tiene una solicitud en curso, el sistema registra una nueva solicitud para convertirse en desarrollador y presenta al usuario un mensaje de que su acción fue exitosa.


