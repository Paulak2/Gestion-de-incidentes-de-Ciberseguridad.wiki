En la arquitectura de un IDS podemos distinguir los siguientes elementos funcionales básicos:

􀀂 Una fuente de información que proporciona eventos del sistema o red informática.
􀀂 Una base de datos de patrones de comportamiento considerados como normales,
así como de los perfiles de distintos tipos de ataque.
􀀂 Un motor de análisis encargado de detectar evidencias de intentos de instrucción.
􀀂 Un módulo de respuesta capaz de llevar a cabo determinadas actuaciones a partir
de las indicaciones del motor de análisis.

![image](https://user-images.githubusercontent.com/103190346/233008453-7c4e50fd-f989-4776-acbb-e9b0e6f86b85.png)


Por otra parte, un IDS puede utilizar dos modelos de detección:

􀀂 Detección de un mal uso (misuse): tipos ilegales de tráfico, secuencias utilizadas para realizar ataques contra los equipos (exploits), escaneo de puertos, etcétera.
􀀂 Detección de un uso anómalo: análisis estadístico del tráfico en la red, monitorización de procesos y del comportamiento de los usuarios, con el fin de
poder detectar aquellos comportamientos que se puedan considerar anómalos según los patrones de uso registrados hasta el momento: franjas horarias,
utilización de puertos y servicios…

Se trataría, por lo tanto, de detectar cambios de comportamiento no justificados en lo que se refiere a ficheros accedidos, aplicaciones utilizadas en el trabajo, cantidad de tráfico cursado en la red, conexiones de usuarios en horarios poco habituales, etcétera.