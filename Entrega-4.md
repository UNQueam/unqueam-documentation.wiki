# Casos de uso
![casos de uso drawio](https://media.discordapp.net/attachments/1016812465859866667/1178893529116839996/2_1.png?ex=6577cd28&is=65655828&hm=500307b80ddf257c914a66dff27bd4d26646239833f511fa15e5aa28afeb7a00&=&format=webp&width=669&height=676)
![casos de uso drawio](https://media.discordapp.net/attachments/1016812465859866667/1178893529343348736/1_1.png?ex=6577cd28&is=65655828&hm=45e985ffbb18b68fb2dd48c18f78581956795fc054eae42c7878073627891367&=&format=webp&width=674&height=676)
![casos de uso drawio](https://media.discordapp.net/attachments/1016812465859866667/1178893529607569538/3_1.png?ex=6577cd28&is=65655828&hm=606030925d4f3fbf0792e73d7fa2ff0fefeb6d2d11f6793bda4080b27723e306&=&format=webp&width=689&height=676)


![casos de uso drawio](https://cdn.discordapp.com/attachments/1016812465859866667/1178896257033437244/image.png?ex=6577cfb2&is=65655ab2&hm=87c4ed554fd5eed8d2dfd445f29f26c62ebdb73ecb31e193348f5b9c78c7e4de&)

# Nuevos

## Ver metricas de videojuegos (TODOS)

1. El usuario se encuentra en la página de detalles de un videojuego y desea ver las métricas del mismo.
2. El sistema va a buscar la información relacionada a las métricas del videojuego y le muestra al usuario un grafico de las mismas
3. El usuario puede elegir que métricas observar.
4. El sistema muestra la información perteneciente a la métrica seleccionada por el usuario.

## Gestion de perfil (TODOS)

### Edicion:
1. El sistema muestra en todo momento en el navbar el nombre del usuario
2. El usuario decide clickear en su nombre.
3. El sistema muestra, entre otras cosas, una foto, que puede ser editada por el usuario, y una seccion de "Mi perfil".

#### Edicion de imagen
4. El usuario hace click en la imagen.
5. El sistema despliega una lista de imagenes predefinidas para que el usuario elija.
5. El usuario elige una imagen y la clickea.
6. El sistema almacena la nueva imagen del usuario y la muestra en su perfil.

#### Edicion de biografia
4. El usuario hace click en "Mi perfil".
5. El sistema despliega el perfil del usuario.
5. El usuario clickea en el lapiz que se encuentra al lado de la biografia.
6. El sistema le carga al usuario un campo donde completar su biografia.
7. El usuario escribe su biografia y puede clickear aceptar, o cancelar.
8. Si el usuario acepta el sistema guarda la nueva informacion, y cancela no cambia la biografia.

#### Leer

1. En cualquier lugar donde pueda verse el nombre de un usuario, por ejemplo en los comentarios, el usuario puede clickear el nombre o la foto de un usuario para ver su perfil.
2. El sistema carga la informacion del usuario en cuestion y la muestra.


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
