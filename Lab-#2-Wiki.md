## Integrantes grupo 2
* Deivid Nicolas Urrea Lara
* David Esteban Diaz Vargas
* Samuel Acero Garcia
## Síntesis de la metodología:
La metodología seguida para el desarrollo del laboratorio de redes SOHO fue estructurada en diferentes etapas, abarcando desde la planificación y diseño de la topología de red, hasta la configuración, simulación, y verificación de los servicios de red requeridos. A continuación se describe detalladamente cada etapa:

### 1.1 Diseño de la Topología de Red:

* **Planificación del Cableado Estructurado:** Para simular una experiencia de instalación física, se planificó cómo se conectarían todos los dispositivos, tomando en cuenta tanto el cableado estructurado como la disposición de cada equipo en la sala de redes. Se buscó representar la disposición física de PCs, servidores, impresoras, y dispositivos móviles, tal como si estuviéramos conectándolos en un entorno de laboratorio real.

* **Definición de las VLANs y Segmentación de Red:** Se diseñaron VLANs específicas para segmentar los diferentes dispositivos de la red: VLANs para impresoras, servidores, usuarios de la oficina, y dispositivos móviles. Esto con el fin de garantizar la segmentación del tráfico y mejorar la seguridad y eficiencia de la red.

* **Esquema de Direccionamiento IPv4:** Se elaboró un esquema de direccionamiento IPv4 basado en los requerimientos del laboratorio, teniendo en cuenta las necesidades de cada VLAN (tamaño, rangos de IPs, etc.). Para este esquema, se utilizaron técnicas de subneteo, asegurando un uso eficiente de las direcciones IP disponibles.

### 1.2 Implementación en Cisco Packet Tracer:

* **Montaje Físico y Lógico de la Red:** Se llevó a cabo la implementación de la topología de red tanto desde el lado físico como lógico en Cisco Packet Tracer. Todos los dispositivos, incluyendo PCs, impresoras, laptop, smartphone, servidores, switches, y routers, fueron interconectados para emular una sala de redes con cableado físico.

* **Cableado de los Dispositivos:** Utilizando cableado directo y cruzado según los estándares requeridos, se conectaron los diferentes dispositivos, incluyendo el router Cisco 2811, switches Cisco 2960, Access Points, y el WLC. El montaje incluyó la conexión del WLC con el AP para habilitar la red inalámbrica.

### 1.3 Configuración de los Dispositivos de Red:

* **Configuración de VLANs y Switches:** Se configuraron las VLANs en los switches Cisco Serie 2960 para segmentar la red según los grupos de dispositivos. Los puertos se asignaron a las VLANs pertinentes, y se utilizaron comandos como switchport mode access y switchport access vlan X para la configuración.

### ¿Cuántas sub net necesito? EN este caso, fueron necesarias 4 sub redes en la red SOHO: 
     - Vlan 20 (Guest) : PC 1-3 , Smartphone (3 dispositivos)
     - Vlan 40 (Internal) : PC 2-4 , Tablet (3 dispositivos)
     - Vlan 55 (Staff) : Server DHCP , Printers , Laptop (4 dispositivos)
     - Vlan 99 (Native)

![image](https://github.com/user-attachments/assets/1094fbb9-f613-4e86-8625-dab21faa096c)

* **Configuración del Router y Rutas Estáticas:** El router Cisco Serie 2811 fue configurado para permitir el enrutamiento inter-VLAN, creando subinterfaces para cada VLAN y configurando rutas estáticas donde fue necesario. Adicionalmente, se configuró OSPF como protocolo de enrutamiento para manejar la conectividad WAN de manera eficiente.

* **Configuración del WLC y AP:** El Wireless LAN Controller (WLC) fue configurado para manejar la red inalámbrica, mientras que el Lightweight Access Point (AP) se configuró para proporcionar conectividad Wi-Fi. Se aplicaron políticas de seguridad WPA2 para la red inalámbrica.

* **Servicios de Red:** Se configuraron los servidores DNS, DHCP y Web. El servidor DHCP fue configurado para asignar direcciones IP de manera dinámica a los dispositivos de la red, mientras que el servidor DNS gestionó la resolución de nombres de dominio. El servidor Web se utilizó para alojar una página personalizada a la que debían acceder todos los usuarios de la red.

### 1.4 Pruebas y Verificación del Funcionamiento:

* **Pruebas de Conectividad entre VLANs:** Se llevaron a cabo pruebas para asegurar que los dispositivos dentro de la misma VLAN tuvieran conectividad entre sí. Adicionalmente, se verificó que los dispositivos pudieran comunicarse a través del router para acceder a otras VLANs. Estas pruebas se realizaron mediante comandos ping y verificaciones de las tablas de ARP.

* **Validación de Servicios de Red:** Para los servicios de red configurados, se realizaron diferentes pruebas:
  - **Servidor DHCP:** Se verificó que los dispositivos de la red obtuvieran direcciones IP correctas de manera dinámica según los rangos especificados para cada VLAN.
  - **Servidor DNS y Web:** Se probó el acceso a la página web personalizada mediante el nombre de dominio gestionado por el servidor DNS. Todos los dispositivos, tanto cableados como inalámbricos, pudieron acceder a la página, verificando que la resolución de nombres funcionaba correctamente.
* **Simulación del Tráfico de Datos:** Utilizando las herramientas de simulación de Cisco Packet Tracer, se analizaron los paquetes que circulaban por la red para confirmar que el tráfico se manejaba adecuadamente. Esto incluyó el uso de filtros de paquetes para observar las solicitudes DNS, las respuestas DHCP, y las conexiones HTTP.

### 1.5 Documentación del Proceso:

* **Exportación de Configuraciones:** Se exportaron las configuraciones de los routers y switches utilizando show running-config para mantener un registro de todas las configuraciones realizadas.

* **Capturas de Pantalla y Análisis de Resultados:** Se tomaron capturas de pantalla durante las pruebas y configuraciones clave, las cuales fueron documentadas y analizadas en la sección de Resultados. Estas capturas ayudaron a ilustrar la verificación del funcionamiento de cada parte de la red y a documentar los problemas que surgieron y las soluciones aplicadas.


## Resultados de configuración y verificación de funcionamiento:

## Respuestas a las preguntas formuladas:

### ¿Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica
y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?
Se uso de forma dinámica para los end devices y estáticas para los servidores.

### ¿Qué comando TCP/IP debe utilizar?

### Verifique que se haya asignado correctamente las direcciones IP a cada uno de las interfaces de red de nodos terminales e intermedios. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

### Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.

### Verifique que haya conectividad entre las PCs y dispositivos móviles pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada

### Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.


### Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R_SOHO. ¿Qué
comando TCP/IP debe utilizar? Capture la verificación realizada.

###  Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe la
evidencias de configuración.




## Resultados y analisis:

## Retos presentados:

Uno de los problemas que encontramos durante el laboratorio fue la falta de comunicación entre las VLANs para la asignación de direcciones IP por parte del servidor DHCP. En particular, el servidor DHCP estaba ubicado en la VLAN 55 junto con las impresoras, y estas podían obtener direcciones IP de manera dinámica sin problemas. Sin embargo, al realizar pruebas desde otras VLANs, los dispositivos no podían recibir una dirección IP, ya que las solicitudes DHCP no alcanzaban al servidor. Esta situación evidenció un desafío significativo al intentar extender los servicios DHCP a toda la red con múltiples VLANs.

## Conclusiones y recomendaciones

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