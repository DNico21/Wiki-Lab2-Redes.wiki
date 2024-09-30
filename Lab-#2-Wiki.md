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

### ¿Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?

La mayoría de los dispositivos de usuario final (PCs, impresoras) deben obtener sus direcciones IP dinámicamente desde el Servidor DHCP. Esto es más fácil de gestionar, ya que no se requiere configurar manualmente cada dispositivo. Todos los dispositivos conectados a las VLAN 20, 40 y 55 deben obtener sus direcciones IP de manera dinámica mediante el servidor DHCP. Método: DHCP en el servidor (ya configurado en la VLAN 55).

Algunos dispositivos críticos, como los routers, switches, el propio servidor DHCP y el gateway, necesitan tener una IP estática para asegurar la correcta configuración y gestión de la red.

Se usa NAT para traducir las direcciones privadas de la red interna a una dirección pública que pueda salir a Internet. 

Usamos NAT Dinámico:

Objetivo: Usar un pool de direcciones públicas que se asignan dinámicamente cuando los dispositivos internos necesitan acceder a Internet.
¿Dónde?: Se configura en el Router SOHO. Si tienes un rango limitado de direcciones IP públicas, puedes hacer que el router las asigne de manera dinámica a las conexiones internas.

### Verifique que se haya asignado correctamente las direcciones IP a cada uno de las interfaces de red de nodos terminales e intermedios. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

Para esta pregunta, usamos el comando ipconfig /all ya usado previamente

Tablet:
![image](https://github.com/user-attachments/assets/929efcc3-7c9c-4121-8a34-3fd8abb939c4)
Laptop:
![image](https://github.com/user-attachments/assets/0c6518ba-d807-4035-8943-72813860b6d3)
Smartphone:
![image](https://github.com/user-attachments/assets/dcb53824-710e-42f2-9c2b-b453af1790f9)
Printer 3
![image](https://github.com/user-attachments/assets/9b51d88c-e065-4d57-8916-ed8f79c941a0)
PC 1
![image](https://github.com/user-attachments/assets/0d26b62c-d48d-477e-ad5c-d44838417760)
PC 2
![image](https://github.com/user-attachments/assets/55c0fe1b-25b4-4b95-92dd-c31b8b04c781)
PC 3
![image](https://github.com/user-attachments/assets/76be35c5-cd16-464f-a9e9-211edcabfcbe)
PC 4
![image](https://github.com/user-attachments/assets/e47aa31e-e5ea-42ce-9901-4e326f995ae3)
Printer 2
![image](https://github.com/user-attachments/assets/6281f1be-a66a-4b01-8cbd-30ff1266fe1a)
SW1:
![image](https://github.com/user-attachments/assets/5653345c-782a-4917-bfd0-ca52f2536936)
![image](https://github.com/user-attachments/assets/eaeeafaa-698f-437b-bd94-c6c7d364c226)
![image](https://github.com/user-attachments/assets/9cce27db-2886-400a-995d-dacf29f623fd)


### Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.

Para revisat las Vlans, ingresamos al Switch y ponemos el comando show vlan brief

SW2:
![image](https://github.com/user-attachments/assets/a203a446-2b73-4e2a-b798-8b3bebce8384)

SW3:
![image](https://github.com/user-attachments/assets/da371ec0-a1ad-4d14-947a-efc1ad2e5028)

SW1:
![image](https://github.com/user-attachments/assets/c2c6ee73-920f-4920-a1b0-93e6a67971af)



### Verifique que haya conectividad entre las PCs y dispositivos móviles pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada

PC 1

![image](https://github.com/user-attachments/assets/ac1b747f-150d-49b7-9776-266dd6891456)

![image](https://github.com/user-attachments/assets/eafd1724-f590-4925-aa71-2e471d9a34c0)

![image](https://github.com/user-attachments/assets/5ae0978d-23cf-4e77-b7d1-7eefab948259)

PC 2

![image](https://github.com/user-attachments/assets/aaf3a59d-9e8b-433f-91b1-7272bcf5b855)

![image](https://github.com/user-attachments/assets/63fe0cb6-7abb-4224-b35e-8c51dfc09d53)

![image](https://github.com/user-attachments/assets/23a067ed-68ea-4d3e-a914-b89fd2ec3963)

PC 3

![image](https://github.com/user-attachments/assets/93268e4c-e4ab-4518-90df-2e9b15d777fd)

![image](https://github.com/user-attachments/assets/b618a3b3-1461-4a9c-8b4c-330ea445a598)

![image](https://github.com/user-attachments/assets/4594f430-1d4b-4d5f-a32c-64f18233bb7e)


PC4

![image](https://github.com/user-attachments/assets/2c2be587-fff1-4481-9c95-e3b200677334)


![image](https://github.com/user-attachments/assets/4bbde8fa-cfbc-465b-90c5-6099e94a699c)


![image](https://github.com/user-attachments/assets/e16f942e-ef7e-47a5-be92-3d2b71dab9d1)

Tablet PC

![image](https://github.com/user-attachments/assets/3e26e384-0eb6-4f1a-901d-4d65783c8ca6)

![image](https://github.com/user-attachments/assets/190b5f8f-d5d9-4bd7-90f7-7f86306ca64c)

![image](https://github.com/user-attachments/assets/8af2b701-fb86-4e2a-b8f3-19dadccfd952)

Laptop 1

![image](https://github.com/user-attachments/assets/c390851e-97e8-422a-9c13-304c85b0a82a)

![image](https://github.com/user-attachments/assets/5bb7104a-39e1-4e18-acbc-25fd714725bc)

![image](https://github.com/user-attachments/assets/e4110c7f-c65e-49ed-bfae-a1106f950a0b)

Smartphone

![image](https://github.com/user-attachments/assets/d2c4c97f-5973-4d41-9d0d-dc42801617b5)

![image](https://github.com/user-attachments/assets/e5095cb2-e1c8-4009-8075-62c8b73da49f)

![image](https://github.com/user-attachments/assets/7962e703-f049-45d1-ab12-04028ddf9a52)



### Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.



### Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R_SOHO. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.



###  Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe las evidencias de configuración.
Evidencias de la configuración adjuntadas en los archivos .txt.



## Resultados y analisis:
### Configuración de los Switches

1. **Asignación de VLANs a los puertos de acceso y trunks**:  
   Para cada switch, se configuraron los puertos de acceso para asignarlos a una VLAN específica o configurarlos como trunks cuando conectaban a otros dispositivos.

   - Configuración de un puerto en modo acceso:
     ```bash
     Switch#(config) interface [FastEthernet0/X]
     Switch#(config-if) switchport access vlan [número de VLAN]
     ```

   - Configuración de un puerto en modo trunk:
     ```bash
     Switch#(config) interface [FastEthernet0/X]
     Switch#(config-if) switchport mode trunk
     Switch#(config-if) switchport trunk allowed vlan [lista de VLANs permitidas]
     ```

2. **Configuración del Protocolo Spanning Tree**:  
   Se habilitó el **Rapid Spanning Tree Protocol (RSTP)** para la prevención de loops y optimización de la red.

   ```bash
   Switch#(config) spanning-tree mode rapid-pvst
   ```
3.**Asignación de direcciones IP a las interfaces VLAN:**
   Se configuraron direcciones IP en las interfaces VLAN para permitir la administración remota y la intercomunicación entre VLANs a nivel de capa 3.
   ```bash
   Switch#(config) interface vlan [número de VLAN]
   Switch#(config-if) ip address [dirección IP] [máscara de subred]
   ```
4.**Acceso remoto mediante Telnet:**
   Se configuró el acceso remoto a los switches a través de Telnet, lo que permitió la administración remota de los dispositivos. Se asignaron 
   contraseñas y se habilitó el protocolo de Telnet.
   ```bash
   Switch#(config) line vty 0 4
   Switch#(config-line) password [contraseña]
   Switch#(config-line) login
   Switch#(config-line) transport input telnet
   ```

### Configuración General de los Routers

1. **Asignación de direcciones IP a las interfaces**:  
   Se asignaron direcciones IP a las interfaces físicas y subinterfaces de los routers, dependiendo de su función en la topología. Las subinterfaces se configuraron para el manejo de VLANs utilizando **encapsulación dot1Q**.

   - **Configuración de una interfaz física**:
     ```bash
     Router#(config) interface [FastEthernet0/X]
     Router#(config-if) ip address [dirección IP] [máscara de subred]
     ```

   - **Configuración de subinterfaces para VLANs**:
     Las subinterfaces se configuraron utilizando **encapsulación dot1Q** para soportar múltiples VLANs en la misma interfaz física.

     ```bash
     Router#(config) interface [FastEthernet0/X.Y]
     Router#(config-if) encapsulation dot1Q [número de VLAN]
     Router#(config-if) ip address [dirección IP] [máscara de subred]
     ```

2. **Configuración de OSPF**:  
   En los routers de la topología, con excepción del router **R_SOHO**, se implementó el protocolo de enrutamiento OSPF para manejar el enrutamiento dinámico. Se configuraron las áreas y las redes correspondientes.

   ```bash
   Router#(config) router ospf [ID de proceso]
   Router#(config-router) network [red IP] [wildcard mask] area [número de área]

### 3. Configuración de NAT en el Router R_SOHO

En el router **R_SOHO**, se configuró **NAT** (Network Address Translation) para traducir las direcciones IP privadas a direcciones públicas, permitiendo que los dispositivos internos accedan a Internet.

- **Asignación de NAT a las interfaces**:
  - **Interfaz interna (LAN)**:
    ```bash
    Router#(config) interface [FastEthernet0/X]
    Router#(config-if) ip nat inside
    ```

  - **Interfaz externa (WAN)**:
    ```bash
    Router#(config) interface [Serial0/X]
    Router#(config-if) ip nat outside
    ```

- **Definición de una lista de acceso para NAT**:
  Para definir qué direcciones IP internas serán traducidas:
  ```bash
  Router#(config) access-list [número de lista] permit [dirección IP interna] [wildcard mask]

### 4. Configuración de las Interfaces WAN

Las interfaces seriales se utilizaron para las conexiones WAN entre los routers. A continuación se muestra cómo se configuraron las direcciones IP y los parámetros de reloj en los enlaces seriales, dependiendo de la topología.

- **Configuración de una interfaz serial**:
  ```bash
  Router#(config) interface Serial0/3/0
  Router#(config-if) ip address [dirección IP] [máscara de subred]
  ```

5. **Acceso remoto mediante Telnet:**
   Se habilitó el acceso remoto a los routers a través de Telnet, permitiendo la administración remota.
   ```bash
   Router#(config) line vty 0 4
   Router#(config-line) password [contraseña]
   Router#(config-line) login
   ```

### documente todo el proceso de desarrollo del esquema de direccionamiento IPv4 propuesto por su equipo y diligencie las tablas de subneteo y direccionamiento de la red.

### ¿Cuántas sub net necesito? EN este caso, fueron necesarias 4 sub redes en la red SOHO: 
     - Vlan 20 (Guest) : PC 1-3 , Smartphone (3 dispositivos)
     - Vlan 40 (Internal) : PC 2-4 , Tablet (3 dispositivos)
     - Vlan 55 (Staff) : Server DHCP , Printers , Laptop (4 dispositivos)
     - Vlan 99 (Native)

![image](https://github.com/user-attachments/assets/1094fbb9-f613-4e86-8625-dab21faa096c)

Para saber las características de cada dispositivo, usamos el comand ipconfig /all como podemos ver en la siguiente imagen:

![image](https://github.com/user-attachments/assets/c9d4a3f4-6386-49f0-9c22-ec3a4dbd6522)

En las siguiente tabla se resume la información de cada dispositivo:

![image](https://github.com/user-attachments/assets/f9373230-61b7-4cf3-8536-c503cc1b6bbb)

* **Configuración del Router y Rutas Estáticas:** El router Cisco Serie 2811 fue configurado para permitir el enrutamiento inter-VLAN, creando subinterfaces para cada VLAN y configurando rutas estáticas donde fue necesario. Adicionalmente, se configuró OSPF como protocolo de enrutamiento para manejar la conectividad WAN de manera eficiente.

* **Configuración del WLC y AP:** El Wireless LAN Controller (WLC) fue configurado para manejar la red inalámbrica, mientras que el Lightweight Access Point (AP) se configuró para proporcionar conectividad Wi-Fi. Se aplicaron políticas de seguridad WPA2 para la red inalámbrica.

* **Servicios de Red:** Se configuraron los servidores DNS, DHCP y Web. El servidor DHCP fue configurado para asignar direcciones IP de manera dinámica a los dispositivos de la red, mientras que el servidor DNS gestionó la resolución de nombres de dominio. El servidor Web se utilizó para alojar una página personalizada a la que debían acceder todos los usuarios de la red.

###  Análisis y descripción del proceso de configuración de los servicios de red necesarios para el funcionamiento efectivo de la red empresarial.



### Flujo de datos al acceder a la página del servidor web desde los dispositivos en las diferentes VLANs utilizando DNS. También verifica la conectividad entre PCs y con el Gateway, justificando tu análisis con capturas del simulador y filtros de paquetes de Cisco Packet Tracer.



## Retos presentados:

Uno de los problemas que encontramos durante el laboratorio fue la falta de comunicación entre las VLANs para la asignación de direcciones IP por parte del servidor DHCP. En particular, el servidor DHCP estaba ubicado en la VLAN 55 junto con las impresoras, y estas podían obtener direcciones IP de manera dinámica sin problemas. Sin embargo, al realizar pruebas desde otras VLANs, los dispositivos no podían recibir una dirección IP, ya que las solicitudes DHCP no alcanzaban al servidor. Esta situación evidenció un desafío significativo al intentar extender los servicios DHCP a toda la red con múltiples VLANs.

Otro problema que presentamos fue con el router SOHO relacionado con la comunicación de paquetes entre los dispositivos y los servidores. A pesar de que los dispositivos estaban correctamente configurados en sus respectivas VLANs, los paquetes no se enviaban adecuadamente desde los dispositivos hacia los servidores ni viceversa. Este problema interrumpió la conectividad, impidiendo que los equipos accedieran a los servicios ofrecidos por los servidores, como WEB y DNS.

El último problema que enfrentamos fue con la VLAN 99, donde los dispositivos conectados al punto de acceso ligero (LAP) no lograban obtener una dirección IP automáticamente mediante DHCP. A pesar de que la configuración del servidor DHCP, los switches y demás componentes de red estaban correctos, el problema parecía estar relacionado específicamente con la configuración de la VLAN 99. No logramos identificar con precisión qué aspecto de la configuración causaba el fallo, lo que nos llevó a optar por asignar las direcciones IP de manera estática a los dispositivos inalámbricos. Este problema no pudo ser resuelto y, por tanto, la solución temporal fue establecer la configuración estática. 

## Conclusiones y recomendaciones:

En este laboratorio de redes SOHO se desarrollaron habilidades prácticas fundamentales para la planificación y configuración de una red empresarial, enfocándonos en la construcción física y lógica de una topología completa. Uno de los aspectos más destacados fue la implementación del cableado estructurado y la configuración de la topología desde el lado físico, lo cual permitió simular un entorno realista de instalación de red. Esta experiencia resultó invaluable para entender cómo el diseño físico y la conectividad entre dispositivos afectan directamente el rendimiento y la funcionalidad de la red.

Durante la configuración de los servicios de red, nos enfrentamos a varios problemas que se convirtieron en oportunidades de aprendizaje. Uno de los principales desafíos fue la falta de comunicación entre las VLANs para la asignación de direcciones IP por parte del servidor DHCP, que se evidenció al no lograr que dispositivos de VLANs diferentes obtuvieran una dirección IP dinámica. Este reto nos permitió comprender mejor la importancia de contar con mecanismos como DHCP relay para la correcta comunicación entre segmentos de red.

Otro problema relevante fue la falta de comunicación de los paquetes entre el router SOHO y los servidores, lo cual impidió la conectividad adecuada entre dispositivos y servidores. La causa principal parecía estar en la configuración de enrutamiento inter-VLAN, lo que subrayó la necesidad de revisar a fondo el proceso de configuración de subinterfaces y enrutamiento para garantizar la comunicación fluida en toda la red.

Finalmente, enfrentamos un problema persistente con la VLAN 99, donde los dispositivos inalámbricos conectados al LAP no podían obtener direcciones IP de forma automática. A pesar de que todos los demás componentes, como el servidor DHCP y los switches, estaban bien configurados, el problema parecía originarse en la configuración de la VLAN, sin que lográramos identificar el fallo exacto. Esto nos llevó a optar por una configuración estática de IP como solución temporal, destacando la complejidad de administrar correctamente las VLANs y servicios de red en entornos inalámbricos.

En conclusión, este laboratorio nos permitió experimentar los retos reales de la configuración y administración de redes SOHO, desde la planificación física del cableado hasta la configuración de servicios complejos. Los desafíos enfrentados fortalecieron nuestro entendimiento de la importancia de una configuración detallada y precisa, especialmente en el manejo de VLANs, enrutamiento, y servicios como DHCP y DNS. Estos conocimientos serán esenciales para implementar redes más robustas y eficientes en escenarios reales.

## Referencias

* [1] J. Berenguer, “¿Cómo proteger los datos de las copias de seguridad? Guía para hacerlas correctamente,” RedesZone, https://www.redeszone.net/noticias/seguridad/guia-proteger-datos-copias-seguridad/ (accessed Sep. 29, 2024). 
* [2] ManageEngine, “Configurar servidor DHCP | Configuración servidor DHCP en dispositivos Cisco - ManageEngine Network Configuration Manager,” Manageengine.com, 2024. https://www.manageengine.com/latam/network-configuration-manager/configurar-servidor-dhcp-dispositivos-cisco.html
* [3] Altatec Seguridad. Como Configurar Servidor Web en Packet Tracer 2020. (5 de octubre de 2019). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=xkLK7MWUIgQ
* [4] El profe García. Configuracion DHCP Con Packet Tracer. (28 de enero de 2013). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=l8FAx4T7AaA
* [5] Network for you. DHCP DNS and Web Server Configuration in Cisco Packet Tracer | DHCP Server Configuration | DHCP Lab. (16 de abril de 2023). Accedido el 19 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=ZTNwwevT7S8
* [6]Telecapp, “Protocolos de Enrutamiento RIP, OSPF, IS-IS, BGP, EIGRP - Telecapp,” telecapp.com. https://telecapp.com/protocolos-enrutamiento
‌