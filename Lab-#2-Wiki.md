## Integrantes grupo 2
* Deivid Nicolas Urrea Lara
* David Esteban Diaz Vargas
* Samuel Acero Garcia
## Introducción

En este laboratorio se aborda la configuración de una red Small Office Home Office (SOHO) utilizando tecnologías LAN, WLAN, y la interconexión WAN con servicios IPv4. El objetivo principal es afianzar los conceptos fundamentales de redes como VLAN, subneteo, DHCP, DNS, NAT y protocolos de enrutamiento como OSPF y EIGRP.

El laboratorio será desarrollado en Cisco Packet Tracer, emulando una red con dispositivos físicos como switches y routers Cisco. La red incluirá varios servicios de red para su funcionamiento completo, como el acceso a internet, la asignación dinámica de direcciones IP mediante DHCP, y la traducción de direcciones con NAT.

Además, se realizó el cableado estructurado de la red desde el apartado fisico, conectando todos los equipos también desde el lado físico. Esto tiene como propósito simular una experiencia lo más cercana posible a la realidad, como si estuviéramos en una sala de redes realizando las conexiones en un ambiente de computación. De esta forma, se refuerzan los conceptos de cableado y se adquiere una comprensión más práctica de la infraestructura necesaria para el correcto funcionamiento de la red.

## Objetivos específicos:

* Afianzar conceptos clave de redes como VLAN, LAN, WLAN e IPv4.
* Construir y configurar una red SOHO utilizando herramientas de simulación.
* Realizar el cableado estructurado y conectar todos los equipos desde el lado físico.
* Configurar servicios de red, incluyendo DHCP, DNS, NAT, y protocolos de enrutamiento.
* Verificar la conectividad y el funcionamiento adecuado de todos los componentes de la red.
* Documentar los resultados y el análisis del laboratorio, así como los desafíos enfrentados y las soluciones implementadas.

## Elementos de la Red 
### PC (PC-PT):

 * **Función:** Computador al router inalámbrico para tener conexión a internet y a su vez al servidor.

 * **Conexión:** El computador esta conectado por medio de cable ethernet al enrutador inalámbrico para tener acceso a internet.

 * **Configuración:** La asignación de las ips al computador se hicieron por DHCP.

### Laptop (Laptop-PT):
* **Función:** Dispositivo portátil que se conecta al enrutador inalámbrico para acceder a internet y al servidor.

* **Conexión:** La laptop está conectada al enrutador inalámbrico mediante Wi-Fi para acceder a internet.

* **Configuración:** La asignación de las IPs a la laptop se realizó por DHCP.

### Enrutador Inalámbrico (WRT300N):

* **Función:** Administra la red doméstica, proporcionando conexiones tanto cableadas como inalámbricas.

* **Configuración:** DHCP habilitado para distribuir direcciones IP automáticamente y el DNS.

* **Protocolo utilizado:** TCP/IP.

### Módem por Cable (Cable-Modem-PT):

* **Función:** Proporciona el enlace entre la red doméstica y el proveedor de servicios de Internet (ISP).

* **Conexión:** Conectado al enrutador y a la nube de Internet.

### Cloud-PT (Nube de Internet):

* **Función:** Representa la conexión a Internet y facilita la comunicación entre la red doméstica y el servidor web externo a otro lado del mundo, representando así una red estilo WAN.

### Servidor (Server-PT):

* **Función:** Simula un servidor web que aloja DisneyPlus.

* **Configuración:** Se le asigno las ip de forma estatica y se configuro el servicio DNS para hostear la pagina de Disney plus.

## Tipos de Redes

### Red de Área Local (LAN):

* **Descripción:** El diseño de la red SOHO que hicimos para la casa de la familia Perez es una red LAN que se conecta por medio de internet al servidor creando una red WAN.

* **Protocolo:** TCP/IP, DHCP para la asignación de IP.

* **LAN y WLAN:** La red LAN en nuestra red es un simple diseño SOHO que tiene un router inalámbrico, un computador conectado por cable ethernet y un portátil conectado inalámbricamente, este es un diseño simple que asemeja muchas redes LAN domesticas en cualquier casa. La red WAN como tal ya incluye el servidor y como este por medio de internet puede llegar a dar los servicios de la pagina de Disney plus a cualquier casa, creando así esta red cliente-servidor.(¿Qué Es una Red de Área Extendida (WAN)? - Explicación Sobre las Redes de Área Extendida - AWS, s. f.)

* **WAN:** Una red de área amplia (WAN) es la tecnología que conecta entre sí a las oficinas, los centros de datos, las aplicaciones en la nube y el almacenamiento en la nube. Se denomina red de área amplia porque se extiende más allá de un solo edificio o un gran recinto para incluir múltiples ubicaciones repartidas a lo largo de una zona geográfica concreta, o incluso del mundo.  A diferencia de una red LAN (Local Area Network), que se limita a un área geográfica pequeña, como una oficina o un hogar, las redes WAN están diseñadas para conectar múltiples redes LAN y otros tipos de redes, permitiendo la comunicación y el intercambio de datos a larga distancia.

* **Redes SOHO (Small Office/Home Office):**
Una red SOHO (Small Office/Home Office) es una red diseñada para entornos de trabajo pequeños, como oficinas pequeñas o para uso en el hogar. Estas redes están orientadas a ofrecer conectividad y servicios básicos a un número limitado de dispositivos y usuarios, combinando simplicidad con funcionalidad. En este caso, esta pequeña red será la casa del señor Pérez y los dispositivos dentro de esta


* **Descripción:** La conexión entre el módem y la nube de Internet representa la WAN, que conecta la red doméstica con el ISP y, a su vez, con el servidor web.

## Topología de Red

### Topología Estrella:

* **Descripción:** Una red en estrella es una red de computadoras donde las estaciones están conectadas directamente a un punto central y todas las comunicaciones se hacen necesariamente a través de ese punto (conmutador, repetidor o concentrador).

**Ventajas:** 
- La topología estrella es relativamente sencilla de instalar y configurar, ya que cada dispositivo solo necesita un cable que lo conecte al dispositivo central.
- Dado que todo el tráfico de la red pasa a través del dispositivo central, es más fácil monitorear el rendimiento de la red y gestionar el tráfico. Esto permite identificar rápidamente problemas y optimizar la red según sea necesario.
- Es fácil añadir nuevos dispositivos a la red sin interrumpir el funcionamiento de los demás nodos. Solo se necesita conectar el nuevo dispositivo al dispositivo central.
- En redes donde se utiliza un switch como dispositivo central, el rendimiento de la red puede ser muy eficiente, ya que el switch puede manejar el tráfico de manera inteligente, enviando datos solo al nodo de destino.

## Arquitecturas y Servicios

### Arquitectura Cliente-Servidor:

* **Descripción:** La red sigue una arquitectura cliente-servidor, donde los dispositivos cliente (PCs y teléfonos) se conectan al servidor DisneyPlus para acceder al contenido. Se conecta un end-device a un wireless router, se conecta de forma inalámbrica o por cable. Luego, este wireless router se conecta a un cable modem que permite la conexión a la nube o en este caso el internet. Finalmente, esta nube se conecta al servidor que da los servicios de la página.

### Servicio DNS:

* **Descripción:** El servidor DNS traduce el dominio disneyplus.com a una dirección IP, lo que permite que los dispositivos accedan al contenido del sitio web. Esto se hace en el servidor, se colocó el nombre www.disneyplus.com con una dirección 209.165.200.225 apuntando hacia la Ip del servidor.

### Servicio DHCP:

* **Descripción:** El enrutador inalámbrico distribuye direcciones IP a los dispositivos de manera automática. En este caso, el servicio DHCP se realizó en el Wireless Router, gracias a esto, las computadoras reciben una IPv4 address autómatica, junto a una Subnet Mask y un DNS server.

## Protocolos y Modelos

### Protocolo TCP/IP:

* **Descripción:** El protocolo TCP/IP se utiliza para garantizar la transmisión fiable de datos entre los dispositivos de la red y el servidor DisneyPlus.

### Modelo OSI:

* **Descripción:** El modelo OSI ayuda a estructurar y entender el proceso de comunicación de datos en la red. Se destacan las capas de red, transporte y aplicación en esta configuración.

## Pruebas y Validación

* **Pruebas Realizadas:** Para rectificar que nuestros equipos de la red de la casa Pérez pueda conectarse con el servidor web de disney plus usamos la función "Desktop" y "web browsing" de cisco para ingresar al url de la pagina. Las pruebas realizadas fueron ping 209.165.200.225 (ping hasta el servidor) y ping 192.168.1.1 (ping hasta el wireless router). Finalmente, ingresamos al web browser lo que nos llevó a la página que se tiene en el servidor dando una conexón exitosa entre el cliente y el servidor.


* **Resultados de las Pruebas:** Después de hacer las pruebas en ambos equipos obtuvimos resultados exitosos, se pudo lograr la conexión con la pagina de Disney plus tanto en el pc como en la laptop.



## Desafíos Encontrados

Los principales problemas que tuvimos fue mas que todo la configuración de ips estáticas en el servidor y cómo estas afectaban las de los equipos. Además de problemas de conexión con el servidor con problemas como "Host Name Unresolved"

## Colaboración y Trabajo en Equipo

* **Roles y Responsabilidades:** Descripción de los roles de cada miembro del equipo.

* **Actas de Reuniones:** Resumen de las reuniones del equipo, incluyendo decisiones clave.

## Conclusiones

El desarrollo de esta red doméstica para la familia Pérez, utilizando Cisco Packet Tracer, nos permitió aplicar de manera práctica los conceptos de redes que hemos aprendido en clase. Desde la configuración de los dispositivos y la implementación de una arquitectura cliente-servidor, hasta la configuración de servicios críticos como DHCP y DNS, cada paso del proyecto fue esencial para garantizar la conectividad y el correcto acceso al servicio de DisneyPlus.

Uno de los aspectos más destacados fue la capacidad de integrar múltiples elementos de red de manera cohesiva, asegurando una comunicación fluida entre los dispositivos finales y el servidor. A través de pruebas exhaustivas y validación de la red, logramos confirmar que la solución implementada no solo cumplía con los requisitos del desafío, sino que también era estable y eficiente.

Los desafíos encontrados, especialmente relacionados con la configuración de IPs estáticas y la resolución de nombres de host, nos brindaron una valiosa oportunidad para profundizar en la resolución de problemas de red y afinar nuestras habilidades técnicas.

En conclusión, este proyecto no solo cumplió con los objetivos establecidos, sino que también reforzó nuestra comprensión de las redes de área local (LAN) y de área amplia (WAN), así como la importancia de una planificación y configuración adecuada para garantizar un rendimiento óptimo de la red. La experiencia adquirida será invaluable para futuros proyectos en el campo de las redes informáticas.

## Referencias

* J. F. Kurose y K. W. Ross. “Redes de computadores un enfoque descendente kurose, ross.” calameo.com. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://www.calameo.com/read/00080128935b20cf0317f
* “Topologia estrella”. Clasificacion De Las Redes. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://clasificaciondelasredesblog.wordpress.com/2017/05/09/topologia-estrella/
* “¿Qué es una red de área extendida (WAN)? - Explicación sobre las redes de área extendida - AWS”. Amazon Web Services, Inc. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://aws.amazon.com/es/what-is/wan/
* E. Tetz, Cisco Networking All-in-One for Dummies. Wiley Sons, Inc., John, 2011.
* Altatec Seguridad. Como Configurar Servidor Web en Packet Tracer 2020. (5 de octubre de 2019). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=xkLK7MWUIgQ
* El profe García. Configuracion DHCP Con Packet Tracer. (28 de enero de 2013). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=l8FAx4T7AaA
* Un poco de todo. Configuración de nube, 3 routers , servidores dhcp, dns y web en cisco packet tracer. (16 de junio de 2016). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=eewwKqL6sd0
* Elim. Server, DSL Modem, Cloud Configuration on Cisco Packet Tracer Made Easy. (28 de julio de 2019). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=JumX9bXUXak
* Network for you. DHCP DNS and Web Server Configuration in Cisco Packet Tracer | DHCP Server Configuration | DHCP Lab. (16 de abril de 2023). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=ZTNwwevT7S8
* “Host name unresolved”. Home - Cisco Community. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://community.cisco.com/t5/server-networking/host-name-unresolved/td-p/3792433