# Casos de uso
![casos de uso drawio](https://github.com/UNQueam/unqueam-documentation/assets/71046657/31bc3615-b495-46e2-b6d1-5f833bc42d0d)


# Nuevos

## Gestión de Videojuegos Favoritos (Todos)

1. El usuario inicia sesión en el sistema.

#### Añadir Juego a Favoritos 

1. El usuario ingresa a la página de detalles de un videojuego
2. El sistema renderiza los detalles y ofrece un boton para 'Agregar videojuego a favoritos'
3. El usuario presiona el boton
4. El sistema vincula el videojuego como favorito al usuario

#### Remover Juego de Favoritos

1. El usuario ingresa a la página de detalles de un videojuego
2. El sistema renderiza los detalles y ofrece un boton para 'Eliminar videojuego de favoritos'
3. El usuario presiona el boton
4. El sistema desvincula el videojuego de los favoritos del usuario

## Listar Juegos Favoritos (Todos)

1. El usuario inicia sesión en el sistema.
2. El usuario accede a la sección 'Juegos favoritos'
3. El sistema renderiza los juegos que el usuario tiene agregados como favoritos


## Acceder a un videojuego por su alias (Todos)

1. El usuario ingresa en la url el alias de un juego
2. El sistema recibe la solicitud y busca el juego vinculado a ese alias
    - En caso de que el juego exista:
     - El sistema redirecciona al usuario a la pagina de detalles del juego
    - En caso de que el juego no exista:
     - El sistema redirecciona al usuario a la pagina de 'No encontrado'

## ABM Banners (Admin)

1. El usuario administrador inicia sesión en el sistema y se dirige a la sección 'Banners'
2. El sistema presenta los banners publicados

#### Crear

1. El administrador presiona el boton 'Publicar'
2. El sistema presenta una vista de formulario que permite ingresar datos como el titulo, alias de enlace, contenido e imagen.
3. El administrador carga el formulario con la informacion correspondiente y lo envia
4. El sistema recibe la solicitud y almacena el banner creado

#### Eliminar

1. El sistema muestra un boton de 'Eliminar' sobre cada banner
2. El administrador presiona el boton del banner que desea eliminar
3. El sistema presenta un pop-up de confirmación o rechazo para la eliminación
    - En caso de que el usuario cancele la accion:
     - No se produce ningun efecto
    - En caso de que el usuario acepte:
     - El sistema elimina el banner que se encontraba publicado

#### Modificar

1. El sistema muestra un boton de 'Editar' sobre cada banner
2. El administrador presiona el boton del banner que desea realizar la edición
3. El sistema presenta la vista de formulario pero con los datos del banner a editar
4. El administrador realiza los cambios que desea y envia el formulario
5. El sistema registra la edición del banner

## Ocultar y exponer banners publicados (Admin)

1. El usuario administrador inicia sesión en el sistema y se dirige a la sección 'Banners'
2. El sistema presenta los banners publicados y expone una forma de ocultar o mostrar cada banner

#### Ocultar

1. El administrador decide ocultar un banner
2. El sistema recibe la solicitud y oculta el banner haciendo que no sea visible para los usuarios

#### Exponer

1. El administrador decide exponer un banner 
2. El sistema recibe la solicitud y expone el banner haciendo que sea visible para los usuarios

## Visualizar banner publicado (Todos)

1. Al ingresar al home de la plataforma, el sistema muestra una seccion con los distintos banners expuestos
2. El usuario presiona sobre el banner que desea visualizar
3. El sistema recibe la solicitud y lo redirecciona hacia la pagina del banner, mostrandole el contenido e imagén del mismo


***


# Sin cambios

## Listar publicaciones propias (Desarrollador)

1. El usuario autenticado como desarrollador selecciona la opción 'Mis juegos' luego de presionar sobre su nombre de usuario.
2. El sistema filtra los videojuegos desarrollados por el mismo y se los muestra junto con métricas como comentarios y valoraciones.

## Gestión de Videojuegos (Desarrollador)

1. El usuario desarrollador inicia sesión en el sistema.
2. En la interfaz principal, el usuario selecciona la opción "Mis juegos".
3. El sistema muestra una lista de los videojuegos creados por el usuario desarrollador.

#### Crear

1. El usuario selecciona la opción "Publicar".
2. El sistema presenta un formulario para que el usuario ingrese información sobre el nuevo videojuego, como nombre, descripción, género, fecha de lanzamiento, imágenes, y otros detalles relevantes.
3. El usuario completa el formulario y envía la información.
4. El sistema valida la información ingresada por el usuario, y en caso de ser incorrecta le indica que es lo que tiene que cambiar. En caso de ser correcta, registra el nuevo videojuego en la base de datos y lo asocia al usuario desarrollador.

#### Actualizar

1. Para editar un videojuego existente, el usuario selecciona la opción de "Editar" junto al videojuego deseado.
2. El sistema permite al usuario modificar la información del videojuego, como su nombre, descripción, género, fecha de lanzamiento, imágenes, y otros detalles.
3. El usuario guarda los cambios realizados.
4. El sistema valida la información ingresada por el usuario, y en caso de ser incorrecta le indica que es lo que tiene que cambiar. En caso de ser correcta, actualiza el videojuego en la base de datos.

## Ocultar y exponer juegos publicados (Desarrollador)

1. El usuario desarrollador inicia sesión en el sistema.
2. En la interfaz principal, el usuario accede a la vista "Mis juegos".
3. El sistema presenta una lista de los videojuegos publicados por el usuario desarrollador.

#### Ocultar

1. El usuario selecciona la opción "Ocultar" en la tarjeta del juego que desea ocultar.
2. El sistema confirma la acción con un mensaje de confirmación, el juego se oculta y deja de ser visible para otros usuarios en la plataforma.

#### Exponer

1. Para exponer un juego previamente oculto, el usuario selecciona la opción "Exponer" en la tarjeta del juego que desea volver a hacer visible.
2. El sistema confirma la acción con un mensaje de confirmación el juego se expone nuevamente y vuelve a estar visible para otros usuarios en la plataforma. 

## ABM de Comentarios y Valoraciones (TODOS)

1. El usuario se encuentra en la página de detalles de un videojuego y desea agregar un comentario y valoración.
2. El usuario hace click en "Comentar".
3. El sistema despliega un formulario que permite al usuario ingresar un comentario y seleccionar una valoración en una escala del 1 al 5.
4. El usuario completa el formulario con su comentario y valoración y lo envía.
5. El sistema valida la información ingresada por el usuario, si es correcta el sistema registra el comentario y la valoración en la base de datos y los asocia al videojuego y al usuario. Si no es correcta le indica al usuario que es lo que debe cambiar.

#### Leer

1. En la página de detalles del videojuego, el sistema muestra los comentarios y valoraciones existentes de otros usuarios.
2. El usuario puede ver los comentarios y valoraciones de otros usuarios, incluyendo el suyo propio.

#### Actualizar

1. Si el usuario desea editar su comentario y valoración, puede hacerlo haciendo clic en una opción de "Editar" junto a su propio comentario en la página de detalles del videojuego.
2. El sistema permite al usuario modificar su comentario y/o valoración mediante un formulario parecido al de la creacion.
3. El usuario ingresa los nuevos datos.
4. El sistema valida la información ingresada por el usuario, si es correcta modifica el comentario satisfactoriamente, en caso contrario le indica al usuario que es lo que debe modificar.

#### Borrar

1. Si el usuario decide eliminar su comentario y valoración, puede hacerlo haciendo clic en una opción de "Eliminar" junto a su propio comentario en la página de detalles del videojuego.
2. El sistema solicita confirmación por parte del usuario.
3. Si el usuario confirma, el sistema elimina el comentario y la valoración de la base de datos, caso contrario no sucede nada.

## Eliminar comentarios de usuarios (Administrador)

1. El administrador selecciona un comentario específico que desea eliminar.
2. El sistema muestra un modal de confirmación.
3. El modal de confirmación muestra un mensaje de confirmación solicitando al administrador que confirme la eliminación del comentario.
4. El administrador tiene dos opciones.

#### Cancelar Eliminación

1. Si el administrador decide no eliminar el comentario, puede seleccionar la opción de "Cancelar" en el modal de confirmación.
2. El sistema cierra el modal de confirmación y el comentario no se elimina.

#### Confirmar Eliminación

1. Si el administrador confirma la eliminación, el sistema procede a eliminar el comentario de la base de datos y de la lista de comentarios del videojuego.

## Buscar y jugar videojuegos (Todos)

1. El usuario filtra por nombre el videojuego que quiere jugar.
2. El sistema busca los juegos que se corresponden con el texto ingresado y _que no estén archivados_, y los retorna.
3. El usuario selecciona el juego que quiere.
4. El sistema busca el juego y le presenta su página de detalles, incrementando la cantidad de visitas del juego en 1.
5. El usuario puede ver los detalles del videojuego y comenzar a jugar.
6. El sistema permite al usuario visualizarlo.

## Solicitar Convertirse en Desarrollador (Usuario)

1. Una vez autenticado, el usuario toca donde administra su perfil.
2. El sistema le muestra diversas opciones, entre ellas la opción para solicitar convertirse en desarrollador.
3. El usuario selecciona la opción para convertirse en desarrollador.
4. El sistema presenta un campo para ingresar el motivo para realizar la solicitud.
5. El usuario completa el campo y envía la solicitud.
6. El sistema recibe la solicitud y verifica si el usuario ya tiene una solicitud en curso.
7. Si el usuario ya tiene una solicitud en curso, el sistema presenta al usuario un mensaje describiendo lo sucedido.
8. Si el usuario no tiene una solicitud en curso, el sistema registra una nueva solicitud para convertirse en desarrollador y presenta al usuario un mensaje de que su acción fue exitosa. _A su vez, notifica a los administradores a través de correo mencionándoles sobre la nueva solicitud. _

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
