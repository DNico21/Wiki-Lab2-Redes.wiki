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

Verificación Vlans:

# Switch 1:

![image](https://github.com/user-attachments/assets/df0d0e6c-7995-444f-ba5b-299a2bf058e7)


# Switch 2:

![image](https://github.com/user-attachments/assets/43da4d02-de15-4b5b-a995-559e5f36ea5a)

# Switch 3:

![image](https://github.com/user-attachments/assets/06c35625-33fd-49e1-ad6e-4ca428455ce9)


Verificación trunks:

# Switch 1:

![image](https://github.com/user-attachments/assets/de6df6d4-81cf-4b10-b35a-ebafc8336772)


# Switch 2:

![image](https://github.com/user-attachments/assets/7edfc267-701c-4239-9411-950abfbd1601)

# Switch 3: 

![image](https://github.com/user-attachments/assets/b93b7d2f-20d9-4886-add0-900e8e87ccd3)

# DHCP:

Configuración DHCP:

![image](https://github.com/user-attachments/assets/b2f5d7b1-89ae-44e2-bc25-2c8f80e559c8)

## Vlan 20

![image](https://github.com/user-attachments/assets/e3a08ea6-aefb-4f08-b289-7fef989aeba4)

# Dispositivo de la Vlan 20 con IP por DHCP

![image](https://github.com/user-attachments/assets/e53873f2-e451-4e7d-a69e-3f6caa1f894d)


## Vlan 40

![image](https://github.com/user-attachments/assets/22716960-0864-41cb-8547-ec762d32a626)

# Dispositivo de la Vlan 40 con IP por DHCP

![image](https://github.com/user-attachments/assets/66441b35-7e86-4c73-83ab-130f7f67724a)

## Vlan 55

![image](https://github.com/user-attachments/assets/b623dc1b-3015-4f8a-bcf8-c75d756385b8)

# Dispositivo de la Vlan 55 con IP por DHCP

![image](https://github.com/user-attachments/assets/267210ea-1954-428f-8eab-ad6aa60469a2)

## Vlan 99

![image](https://github.com/user-attachments/assets/295b416e-9e6c-4a1e-b447-871101f7afa5)

# Routers Internet

![image](https://github.com/user-attachments/assets/11bea3b7-e6f3-44a2-baeb-5adc870f6017)

Para poder realizar conexiones seriales, se le agregó el modulo WIC-2T

## Router SOHO

En nuestro caso, usamos la IP pública 200.190.2.2 para la conexión con ISP_BOG

![image](https://github.com/user-attachments/assets/0d3d7e60-7325-46c3-9ec2-67645d70b5a1)

## Router ISP_BOG tendrá por un lado la IP publica del router SOHO y del siguiente router ISP_NET que tendrá configurado la IP del espacio de internet.

![image](https://github.com/user-attachments/assets/4ac58d5a-c464-4dbd-a62f-61acb14fcafb)

Como podemos evidenciar está la conexión con el Router SOHO

![image](https://github.com/user-attachments/assets/fc6d93d9-7722-40e0-8726-afa0ab95e5f1)

Y del siguiente Router ISP TX

![image](https://github.com/user-attachments/assets/a2984d03-6bc1-4cfa-84f7-d9d38e4bf1b6)

## Router ISP TX

![image](https://github.com/user-attachments/assets/952c98c9-33e5-4085-8342-be7553f5bcaf)

## R_Servers

![image](https://github.com/user-attachments/assets/3e91f114-a04b-410c-81e3-2fff63e4c3d7)

## Configuración DNS SERVER

![image](https://github.com/user-attachments/assets/fc923c51-e0cc-4ee4-ac9a-bff8f409bd81)

## Configuración Web_Server

### Este server tiene la dirección IP

![image](https://github.com/user-attachments/assets/3d9be3e5-1d02-4a30-b30d-1cfd777327f6)

En este caso, desabilitamos HTTPS para la configuración en el puerto 80 como era solicitado en la topología

![image](https://github.com/user-attachments/assets/80b13b0e-7f1e-4487-a4a3-5351f99965ef)


###DNS server:

Le asignamos la Address 161.130.4.130 y el nombre sdd (Samuel - David - Deivid)

![image](https://github.com/user-attachments/assets/5606c9b4-0c32-46e2-9d28-1811cc97e0f5)

Y la IP

![image](https://github.com/user-attachments/assets/5475e711-6428-4f9e-9428-2c006225470e)


## Verificación Página web:

### Desde una PC:

![Imagen de WhatsApp 2024-09-29 a las 22 54 10_82eeba96](https://github.com/user-attachments/assets/57cb682d-b9d4-4fad-8cce-47a74ac268af)

### Desde la laptop (wireless)

![Imagen de WhatsApp 2024-09-29 a las 22 54 17_f9bbaa80](https://github.com/user-attachments/assets/35634b8b-1fa1-41fd-b9ac-3d2bf0064380)


La verificación de conexión de realiza más abajo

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

### Tablet:

![image](https://github.com/user-attachments/assets/929efcc3-7c9c-4121-8a34-3fd8abb939c4)

### Laptop:

![image](https://github.com/user-attachments/assets/0c6518ba-d807-4035-8943-72813860b6d3)

### Smartphone:

![image](https://github.com/user-attachments/assets/dcb53824-710e-42f2-9c2b-b453af1790f9)

### Printer 3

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

La razón por la que las PCs en diferentes VLANs pueden conectarse es gracias a la configuración del enrutamiento inter-VLAN en el router o en un switch de capa 3. Este tipo de enrutamiento permite que el tráfico de una VLAN se reenvíe a otra a través de subinterfaces en el router o directamente en un switch de capa 3, lo que rompe las barreras lógicas entre las VLANs y facilita la comunicación entre dispositivos que pertenecen a redes separadas. Además configuramos trunks en los switches permitiendo el paso de datos entre estos:

![image](https://github.com/user-attachments/assets/5b0692ed-4f3f-4459-9e49-d5b082ca730a)

Como podemos evidenciar, permite el paso de datos de cualquier VLAN

### Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.
Para verificar que el protocolo STP (Spanning Tree Protocol) esté configurado en un switch, se utiliza el siguiente comando en la línea de comandos del switch Cisco: show spanning-tree
El Switch asignado como puente raíz es el switch 1. Porque este tiene menor dirreccion MAC y menor prioridad, esto lo podemos rectificar en las capturas donde se muestran los estadps "Root FWD" en el puerto Fa0/2 indican que este puerto está conectado al puente raíz.

![image](https://github.com/user-attachments/assets/417d2278-b1c8-40ee-864b-e1c84ec64907)
![image](https://github.com/user-attachments/assets/13cc7a23-82c1-4fcd-b5b5-0d4b395d6492)
![image](https://github.com/user-attachments/assets/968eedf6-6db5-43e0-899f-c83dfca66590)
![image](https://github.com/user-attachments/assets/c1d0ba3f-1e8e-4363-b359-b3a900489785)


### Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R_SOHO. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
El comando TCP/IP es: telnet[dirreccion ip VLAN router/switch]

![image](https://github.com/user-attachments/assets/82a37388-f1f7-4b7b-816d-89bab724a654)
![image](https://github.com/user-attachments/assets/7ccb8fa8-5b09-4ce3-bb0d-3a2b4972030d)
![image](https://github.com/user-attachments/assets/a7c667a4-bcc7-49b1-8e65-49286c44a46f)


###  Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe las evidencias de configuración.

Se envian archivos txt adjuntados1. 

## Resultados y analisis:

###  Análisis y descripción del proceso de configuración de los servicios de red necesarios para el funcionamiento efectivo de la red empresarial:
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

### Flujo de datos al acceder a la página del servidor web desde los dispositivos en las diferentes VLANs utilizando DNS. También verifica la conectividad entre PCs y con el Gateway, justificando tu análisis con capturas del simulador y filtros de paquetes de Cisco Packet Tracer:

**Conectividad entre nodos terminales y servidor WEB:**

![image](https://github.com/user-attachments/assets/f197a51f-e993-4f68-9061-fa5abcc647e5)
![image](https://github.com/user-attachments/assets/4aa6e715-98e0-448e-ae4b-b132fd20d1ec)
![image](https://github.com/user-attachments/assets/d2815ffb-7e71-4c91-b5cf-e9892c8572f5)
![image](https://github.com/user-attachments/assets/221ab308-c54f-4d9e-9d1f-084695a287a2)

**Conectividad entre PCs:**

![image](https://github.com/user-attachments/assets/6de9cde6-d75c-4411-ab5a-81eb9b426cd2)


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

## Retos presentados:

Uno de los problemas que encontramos durante el laboratorio fue la falta de comunicación entre las VLANs para la asignación de direcciones IP por parte del servidor DHCP. En particular, el servidor DHCP estaba ubicado en la VLAN 55 junto con las impresoras, y estas podían obtener direcciones IP de manera dinámica sin problemas. Sin embargo, al realizar pruebas desde otras VLANs, los dispositivos no podían recibir una dirección IP, ya que las solicitudes DHCP no alcanzaban al servidor. Esta situación evidenció un desafío significativo al intentar extender los servicios DHCP a toda la red con múltiples VLANs.

Otro problema que presentamos fue con el router SOHO relacionado con la comunicación de paquetes entre los dispositivos y los servidores. A pesar de que los dispositivos estaban correctamente configurados en sus respectivas VLANs, los paquetes no se enviaban adecuadamente desde los dispositivos hacia los servidores ni viceversa. Este problema interrumpió la conectividad, impidiendo que los equipos accedieran a los servicios ofrecidos por los servidores, como WEB y DNS.

El último problema que enfrentamos fue con la VLAN 99, donde los dispositivos conectados al punto de acceso ligero (LAP) no lograban obtener una dirección IP automáticamente mediante DHCP. A pesar de que la configuración del servidor DHCP, los switches y demás componentes de red estaban correctos, el problema parecía estar relacionado específicamente con la configuración de la VLAN 99. No logramos identificar con precisión qué aspecto de la configuración causaba el fallo, lo que nos llevó a optar por asignar las direcciones IP de manera estática a los dispositivos inalámbricos. Este problema no pudo ser resuelto y, por tanto, la solución temporal fue establecer la configuración estática. 

## Conclusiones y recomendaciones

En este laboratorio de redes SOHO se desarrollaron habilidades prácticas fundamentales para la planificación y configuración de una red empresarial, enfocándonos en la construcción física y lógica de una topología completa. Uno de los aspectos más destacados fue la implementación del cableado estructurado y la configuración de la topología desde el lado físico, lo cual permitió simular un entorno realista de instalación de red. Esta experiencia resultó invaluable para entender cómo el diseño físico y la conectividad entre dispositivos afectan directamente el rendimiento y la funcionalidad de la red.

Durante la configuración de los servicios de red, nos enfrentamos a varios problemas que se convirtieron en oportunidades de aprendizaje. Uno de los principales desafíos fue la falta de comunicación entre las VLANs para la asignación de direcciones IP por parte del servidor DHCP, que se evidenció al no lograr que dispositivos de VLANs diferentes obtuvieran una dirección IP dinámica. Este reto nos permitió comprender mejor la importancia de contar con mecanismos como DHCP relay para la correcta comunicación entre segmentos de red.

Otro problema relevante fue la falta de comunicación de los paquetes entre el router SOHO y los servidores, lo cual impidió la conectividad adecuada entre dispositivos y servidores. La causa principal parecía estar en la configuración de enrutamiento inter-VLAN, lo que subrayó la necesidad de revisar a fondo el proceso de configuración de subinterfaces y enrutamiento para garantizar la comunicación fluida en toda la red.

Finalmente, enfrentamos un problema persistente con la VLAN 99, donde los dispositivos inalámbricos conectados al LAP no podían obtener direcciones IP de forma automática. A pesar de que todos los demás componentes, como el servidor DHCP y los switches, estaban bien configurados, el problema parecía originarse en la configuración de la VLAN, sin que lográramos identificar el fallo exacto. Esto nos llevó a optar por una configuración estática de IP como solución temporal, destacando la complejidad de administrar correctamente las VLANs y servicios de red en entornos inalámbricos.

En conclusión, este laboratorio nos permitió experimentar los retos reales de la configuración y administración de redes SOHO, desde la planificación física del cableado hasta la configuración de servicios complejos. Los desafíos enfrentados fortalecieron nuestro entendimiento de la importancia de una configuración detallada y precisa, especialmente en el manejo de VLANs, enrutamiento, y servicios como DHCP y DNS. Estos conocimientos serán esenciales para implementar redes más robustas y eficientes en escenarios reales.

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