# RemoteSoc
- slug: remotesoc
- plataformas: Windows 10 o posterior y Windows 11, 64 bits; Android 7.0 o posterior; y cualquier navegador, desde la web de tu servidor
- lema: Ve y maneja tus equipos desde Windows, desde Android o desde el navegador, con tu propio servidor.
- github: https://github.com/donki/RemoteSoc
- tiendas:
  - Google Play: todavía no publicada.
  - Microsoft Store: todavía no publicada.
- descarga_alternativa: https://github.com/donki/RemoteSoc/releases (última: v2026.12.29.16; servidor y programas para Windows, y APK para Android)

## Descripción

RemoteSoc sirve para ver la pantalla de otro equipo y usar su teclado y su ratón, estés donde estés. El servidor lo pones tú, en un Windows que esté siempre encendido: no hay cuentas ni servidores de terceros por medio.

Tiene cuatro piezas: el **servidor**; el **gestor** de Windows, que controla; el **remoto** de Windows, que se deja controlar; y la aplicación de **Android**, que controla desde el móvil o la tableta. Si no quieres instalar nada, la **web de tu servidor** enseña los equipos conectados y los maneja desde el navegador.

Es software libre, sin anuncios y sin rastreadores.

## Funciones principales

- Pantalla fluida: solo viajan las zonas que cambian, y la calidad se adapta a la línea.
- Teclado, ratón, portapapeles, varias pantallas y Ctrl+Alt+Supr.
- Envío de archivos en los dos sentidos desde Windows y Android.
- Web de gestión en tu servidor: lista de equipos, grupos, contraseñas y control desde el navegador.
- Una contraseña distinta para cada equipo, que se pide la primera vez y se recuerda.
- Funciona también sin que nadie haya iniciado sesión, si instalas el remoto como servicio de Windows.
- Túneles para llegar a otros equipos de la red remota sin montar una VPN.
- Varias direcciones para el mismo servidor, la de casa y la de Internet: usa la que conteste.
- Configuración guardada, si quieres, en tu Google Drive u OneDrive, cifrada con tu frase.
- Se actualiza solo desde tu servidor o desde GitHub, y solo instala versiones con nuestra firma.
- En español y en inglés, con tema claro y oscuro.

## Guía de uso (soporte)

### Instalar el servidor

1. Descarga el `.zip` para Windows de la [página de versiones](https://github.com/donki/RemoteSoc/releases) y descomprímelo en el equipo que hará de servidor.
2. En la carpeta `server`, ejecuta `install-service.ps1` como administrador. Crea los servicios, abre el cortafuegos y genera las claves.
3. Apunta lo que escribe al final: la dirección, la huella del certificado, la clave de acceso y la contraseña de `admin`. Esta última no se vuelve a enseñar.
4. Para entrar desde Internet, redirige en tu router los dos puertos que indica hacia ese equipo.

### Instalar en los equipos

- **En el equipo que quieres controlar**: abre `RemoteSocRemoto.exe`, de la carpeta `client-remoto`.
- **En el equipo desde el que controlas**: abre `RemoteSocGestor.exe`, de la carpeta `client-gestor`.
- **En Android**: instala el `.apk` de la misma página. Android te pedirá permiso para instalar aplicaciones de ese origen.

La primera vez se abre la guía paso a paso. En Ajustes hay que poner la dirección del servidor, la clave de acceso y la huella. El gestor y Android piden después tu usuario, tu contraseña y un código, solo la primera vez: el dispositivo se recuerda.

### La web del servidor

Abre `https://<dirección de tu servidor>:<puerto>/` y entra con el usuario `admin` y su contraseña. El navegador avisa de que no conoce el certificado, porque lo crea tu propio servidor: comprueba que la huella es la que apuntaste.

Desde la versión 2026.12.30.2 hace falta además un código de un solo uso. La primera vez, la web enseña un QR: escanéalo con tu aplicación de códigos y escribe el que te dé. Hazlo nada más instalar el servidor.

Cada equipo de la lista tiene tres botones:

- **Controlar** (pantalla): abre el escritorio de ese equipo en el navegador.
- **Ver la contraseña de conexión** (llave).
- **Mover a un grupo** (carpeta).

Arriba a la derecha:

- **Actualizar la lista**.
- **Usuarios y mi contraseña**: quien administra añade personas, les da una contraseña nueva, las desactiva o las borra. Cada una puede cambiar la suya. Valen también en el gestor y en Android.
- **Exportar contraseñas y datos del servidor**: crea un archivo cifrado para un solo dispositivo, con su código, o para varios, con una frase.
- **Dispositivos de confianza**, en Usuarios y mi contraseña: los programas donde ya se ha entrado. Si pierdes un móvil, quítale ahí la confianza.
- **Acerca de RemoteSoc**: novedades y guía, contacto, idioma y textos legales.
- **Salir**.

Durante una sesión, la barra de arriba tiene la pantalla que se ve, la calidad de la imagen, Ctrl+Alt+Supr, la tecla Windows, el teclado, la pantalla completa y terminar la sesión. En un móvil, un toque es un clic, mantener pulsado es el botón derecho y dos dedos desplazan.

### El gestor de Windows

- La lista enseña los equipos por grupos. Doble clic para controlar; botón derecho para más opciones.
- Botones de abajo: controlar, Escritorio remoto, túneles, mover de grupo y contraseñas de los equipos.
- Arriba: Ajustes, Configuración en la nube y Acerca de.
- «Pedir confirmación cuando alguien controle este equipo» pregunta antes de dejar entrar.
- Al cerrar la ventana, el programa sigue junto al reloj. Su menú tiene además Iniciar con Windows, Novedades, Guía y Salir.

### El remoto de Windows

Se queda junto al reloj, y su ventana dice quién está controlando el equipo. En su menú, «Funcionar también sin sesión iniciada» lo instala como servicio de Windows, y pide permiso de administrador. Se quita desde Configuración › Aplicaciones.

### Android

- Toca un equipo para controlarlo y tira de la lista hacia abajo para actualizarla.
- En la sesión, arrastra para mover el cursor y toca para hacer clic. Con dos dedos se amplía y se desplaza.
- El teclado sale solo al tocar una casilla de texto, y también con su botón.
- Arriba: actualizar, contraseñas de los equipos, Ajustes y Acerca de.

### Ajustes

- **Servidor**: una o varias direcciones separadas por «;». Se usa la primera que conteste.
- **Clave de acceso** y **huella SHA-256 del certificado**: las que escribe el instalador del servidor.
- **Contraseña para controlar este equipo**, **nombre** y **grupo**: solo en Windows.
- **Permitir túneles**: deja que quien controle este equipo llegue a otros de su red. Apagado de fábrica.
- **Idioma**: español o inglés. En Android está en Acerca de, y en Ajustes está la guía.

## Preguntas frecuentes

**He perdido la contraseña de admin.**
En el servidor, como administrador, ejecuta `RemoteSocServer.exe --new-web-password`. Escribe una nueva y cierra las sesiones abiertas con la anterior.

**He perdido el móvil con los códigos.**
Crea otra contraseña de admin, como en la pregunta anterior. Al entrar con ella, la web enseña un QR nuevo.

**No quiero que la web se vea desde Internet.**
Pon `"LocalOnly": true` en el apartado `Web` de `remotesoc-server-config.json`. Con `"Enabled": false` se apaga del todo.

**Un equipo no sale en la lista.**
Comprueba en sus Ajustes la dirección, la clave de acceso y la huella. Arriba en su ventana pone si está conectado.

**Conecta, pero no se ve la imagen.**
O no lo han aceptado en ese equipo, o no hay nadie con la sesión iniciada. Para lo segundo, instala el remoto como servicio.

**¿Se puede controlar un móvil Android?**
Todavía no. Por ahora Android solo controla otros equipos.

**Windows avisa de que el programa es de un editor desconocido.**
Los ejecutables aún no llevan firma de editor; está solicitada. Descárgalos solo de la página de versiones de GitHub.

## Privacidad

Los autores no reciben ningún dato. Todo pasa entre tus dispositivos y tu servidor, cifrado. Tu servidor conoce el nombre, la dirección y la contraseña de conexión de cada equipo conectado; la contraseña la tiene solo en memoria. Si controlas un equipo desde la web, la imagen pasa descifrada por tu servidor; entre dos programas va cifrada de extremo a extremo. Los programas preguntan a GitHub si hay una versión nueva. Guardar la configuración en Google Drive u OneDrive es opcional y va cifrada con tu frase. Sin anuncios, sin rastreadores y sin analítica.
