Los logs de los equipos informáticos (en especial, de los servidores) y de los dispositivos de red facilitan el registro de posibles incidentes y funcionamientos anómalos, la existencia de fallos en la configuración de una aplicación, la posible desconexión de algún dispositivo del sistema, los cambios realizados en la configuración de los equipos, la utilización de recursos sensibles por parte de los usuarios del sistema, etcétera. Además, proporcionan estadísticas que permiten evaluar el rendimiento del sistema informático.

En lo que se refiere a los logs del sistema operativo, se podrían configurar para registrar los procesos en ejecución dentro del sistema, los inicios y cierres de sesión por parte de los usuarios, las llamadas al sistema, las aplicaciones ejecutadas por los usuarios, los accesos a ficheros y a otros recursos (impresoras…), los posibles problemas de seguridad (intentos de acceso no autorizado a los recursos o fallos de las aplicaciones), etcétera.

Así, por ejemplo, en los sistemas UNIX se podría utilizar la herramienta “System log”, mientras que en los sistemas Windows se puede recurrir al registro de eventos (event log). También será necesario configurar los logs de los dispositivos de red (routers, cortafuegos…),de los servidores y de las aplicaciones instaladas en algunos equipos.

Para garantizar la adecuada protección de los logs, será necesario almacenarlos de forma segura en un entorno distinto al del sistema protegido, para evitar que los intrusos los puedan modificar o eliminar: grabación de los registros en discos WORM (Write Once Read More), generación de una copia en papel, etcétera.

En algunos casos se puede recurrir a una gestión centralizada de los logs, mediante un servidor de logs que se encargue de guardar copias de todos los registros enviados por los dispositivos de red y los servidores. Para ello, se podrían utilizar aplicaciones como Syslog para centralizar los registros. De este modo, se refuerza la seguridad frente a intrusos que pretendan eliminar su rastro manipulando los logs de los equipos.

Además, un servidor centralizado de logs permite conservar los registros durante un mayor período de tiempo, lo que puede facilitar el análisis detallado de estos registros, incluyendo el estudio de la relación entre eventos incluidos en los logs de distintos equipos y dispositivos (elementos de red, herramientas de seguridad…).

Para poder comparar los distintos logs conviene mantener todos los relojes de los equipos y dispositivos perfectamente sincronizados. Para ello, se podría utilizar el protocolo NTP (Network Time Protocol, www.ntp.org).

En los servidores Web se emplea el formato CLF (Common Log Format) o el ELF (Extended Log Format), registrando los siguientes datos de cada petición realizada por un cliente remoto:

Tabla 2.1. Registro de las conexiones a un servidor Web
 Dirección IP o nombre de dominio de la máquina remota (cliente) que se
conecta al servidor Web.
 Identificación remota del cliente.
 Nombre de autenticación del usuario.
 Fecha y hora de la conexión.
 Petición formulada por el cliente (por ejemplo: “GET/index.html HTTP/1.0”).
 Estado HTTP devuelto por el servidor al cliente.
 Número de bytes enviados al cliente.
 Agente de usuario (tipo de navegador utilizado): campo ELF.
 URL de procedencia (referrer log): campo ELF