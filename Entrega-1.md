# Casos de uso
![casos de uso drawio (2)](https://github.com/UNQueam/unqueam-documentation/assets/71046657/ab1c5ec5-e614-424c-b45c-c4e8b5492bf6)

# Sin cambios

## Buscar y jugar videojuegos (Todos)

1. El usuario filtra por nombre el videojuego que quiere jugar.
2. El sistema busca los juegos que se corresponden con el texto ingresado y los retorna.
3. El usuario selecciona el juego que quiere.
4. El sistema busca el juego y le presenta su página de detalles, incrementando la cantidad de visitas del juego en 1.
5. El usuario puede ver los detalles del videojuego y comenzar a jugar.
6. El sistema permite al usuario visualizarlo.

# Nuevos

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

### Iniciar sesión

1. La persona completa un formulario donde ingresa el usuario y la contraseña.
2. El sistema valida la información proporcionada por la persona.
3. Si la información es válida, la persona ve la vista de inicio de la aplicación.
4. Si la información no es válida, se muestra un mensaje de error y se le pide a la persona que valide si los datos ingresados son correctos.

### Salir de la cuenta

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


