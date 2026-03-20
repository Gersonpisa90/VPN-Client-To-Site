# VPN-Client-To-Site
------

## TOPOLOGIA

<img width="1075" height="407" alt="image" src="https://github.com/user-attachments/assets/e0cb5d27-9396-42f0-b95a-f7a3c940ecf9" />

### Tabla de Direccionamiento de Red

| Dispositivo / Servicio | Interfaz | Dirección IP / Red | Máscara | Gateway (GW) | Descripción |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows** | NIC1 | `192.168.2.20` | `/24` | `192.168.2.10` | Host en Red Local 1 |
| **R1 (Router)** | e0/0 | `192.168.2.10` | `/24` | N/A | Puerta de enlace Red Windows |
| **R1 (Router)** | e0/1 | `192.168.1.10` | `/24` | N/A | Interconexión con FortiGate |
| **FortiGate** | Port3 | `192.168.1.20` | `/24` | `192.168.1.10` | Interfaz LAN (Hacia R1) |
| **FortiGate** | Port4 | `DHCP` | - | NAT Cloud | Salida WAN / Internet |
| **FortiGate** | Port1 | `10.1.1.1`* | `/24` | N/A | Puerta de enlace Red MKT |
| **remote_vpn** | **Pool VPN** | `10.15.29.0/24` | `/24` | N/A | **Asignación Clientes VPN** |
| **Linux-MKT1** | ens4 | `10.1.1.10`* | `/24` | `10.1.1.1` | Servidor MKT 1 |
| **Linux-MKT** | ens4 | `10.1.1.20`* | `/24` | `10.1.1.1` | Servidor MKT 2 |

> **Nota:** El segmento `10.15.29.0/24` corresponde al pool de direcciones reservadas para los usuarios que se conectan de forma remota vía VPN Client-to-Site al FortiGate.

# Configuracion del laboratorio
-----

## Configuracion de el Direccionamieto
-----

### Configuracion LAN-EMPRESA

Primero para hacer esta topologia tenia que tener direccionamiento en la red LAN-EMPRESA y entre el fotigate y la pc remota, primero vamos a hacer la configuracion de la LAN-EMPRESA.

Para hacer esto necesitamos configurar la interfaz del Foritgate Port1 que correstonde a la interfaz conectada a la LAN-EMPRESA
<img width="649" height="342" alt="image" src="https://github.com/user-attachments/assets/94a734e0-71a5-4712-8baa-4da6af789ff1" />

depues de escribir manualmente la direccion y vamos a activar el DHCP para hacer este lab mas facil:

<img width="680" height="445" alt="image" src="https://github.com/user-attachments/assets/9d7ba689-b574-45c5-bd66-87a4db49884d" />

### Configuracion Windows-Router-Fortigate
-------

<img width="653" height="195" alt="image" src="https://github.com/user-attachments/assets/2de14202-42ae-4e66-82cd-41f333ab8b5c" />

Para poder realizar este lab necesitamos tener conectividad entre estos dispositivos,para hacer esto nos vamos a de Rutas estaticas. Vamos a configurar el router:

<img width="692" height="326" alt="image" src="https://github.com/user-attachments/assets/904907d0-c851-479f-98c5-e1c7be733376" />

Ahora en el fotigate y probamos conectividad:

<img width="646" height="459" alt="image" src="https://github.com/user-attachments/assets/59776ff1-b845-4d6d-a1d4-762d40193ad1" />

Le hacemos ping al router

<img width="627" height="392" alt="image" src="https://github.com/user-attachments/assets/865832b1-2983-41bd-bfd5-545e64357344" />

Ahora ya tenemos que configurar la parte de la ip del windows para que tenga conectividad con el router: 

<img width="759" height="640" alt="image" src="https://github.com/user-attachments/assets/382c5258-cc6a-454e-9504-2d7d07bf1fb2" />

Le hacemos ping al router:

<img width="460" height="343" alt="image" src="https://github.com/user-attachments/assets/c3b535e5-fba2-45ee-a78b-d69d4f520ec8" />

Ahora para tener conectividad entre la maquina windows al forigate vamos a configurar 2 rutas estaticas en los dispositivos


**Fortigate:**

<img width="749" height="443" alt="image" src="https://github.com/user-attachments/assets/7c8bc6af-58a7-4ad5-bd63-33cab24b1b0f" />


**Windows:**


route -p add 192.168.1.0 mask 255.255.255.0 192.168.2.10


<img width="687" height="381" alt="image" src="https://github.com/user-attachments/assets/48a4d27b-0872-4568-a5cb-14a3710bf298" />


ahora le hacemos ping entre masquinas:

**Windows-to-Fortigate**


<img width="463" height="241" alt="image" src="https://github.com/user-attachments/assets/35a4f24e-a2c1-4fc2-a30d-f41187a81e1b" />


**Fortigate-to-Windows**


<img width="635" height="355" alt="image" src="https://github.com/user-attachments/assets/5555be1c-8a69-49f0-ad36-cd7d402488db" />


Como ya tenemos conectividad podemos seguir con la configuracion de la VPN


## Configuracion del Fortigate
-----

Primero creamos un usuario(vpnadmin) local en el FortiGate y despues creamos un Grupo(vpngroup) para agregar el usuario vpnadmin.

<img width="518" height="297" alt="image" src="https://github.com/user-attachments/assets/009ba4d8-a3a8-4a40-8762-b9354a1c99f7" />


<img width="543" height="265" alt="image" src="https://github.com/user-attachments/assets/9cb9312d-5c98-40e4-b4f8-b697693c158a" />


Despues creamos un Objeto de Dirección con la direcion de nuestra red local y otra con nuestra red de la VPN

**OBJETO - LOCAL_NETWOR**


<img width="560" height="281" alt="image" src="https://github.com/user-attachments/assets/ddf426a4-3c7d-47ea-9add-c8465774a96c" />





**OBJETO - Remote-VPN**


<img width="575" height="310" alt="image" src="https://github.com/user-attachments/assets/1cf7667f-8923-459e-ba11-868e382b0093" />


## CONFIGURACION DE LA VPN CLIENT TO SIDE EN EL FORTIGATE
------

<img width="661" height="497" alt="image" src="https://github.com/user-attachments/assets/75780ffc-5c37-4edb-9cef-c283152b2bd1" />

**Remote Gateway (Dialup User):** Indica que los usuarios se conectarán desde cualquier lugar con IPs dinámicas (no fijas). Es el modo estándar para que empleados o administradores se conecten desde sus casas.

**Interface (port3):** Es la "puerta" por donde entrarán los usuarios. En tu caso, es la interfaz que da hacia internet (o hacia el Router R1 que tiene salida a internet).

**Client Address Range:** Es el rango de direcciones IP (10.15.29.10 a la .250) que el FortiGate le "prestará" a los usuarios remotos mientras estén conectados a la VPN.

**DNS Server:** Es el servidor que resolverá los nombres (como google.com o servidores internos) para los usuarios VPN. Aquí has puesto la IP de uno de tus servidores internos (10.1.1.200).

**Accessible Networks (local_network):** Define a qué partes de tu red interna tienen permiso de entrar los usuarios VPN. El objeto local_network debe contener las IPs de tus servidores o PCs.

<img width="636" height="271" alt="image" src="https://github.com/user-attachments/assets/c23e3203-de21-4a0d-8983-572cc1200f7e" />

**Method (Pre-shared Key):** Es el método de validación. Indica que tanto el FortiGate como el cliente VPN usarán una contraseña secreta compartida para reconocerse. Es el método más común y sencillo.

**Pre-shared Key:** Aquí es donde escribes esa contraseña secreta. Es vital que el usuario la ponga exactamente igual en su cliente VPN (FortiClient), si no, la conexión será rechazada.

**Version (1):** Estás usando IKE versión 1. Aunque existe la versión 2 (más moderna y rápida), la versión 1 es la más compatible con dispositivos antiguos y configuraciones estándar de "Dialup User".

**Mode (Aggressive):** En IKEv1, el modo Aggressive es más rápido que el modo Main porque requiere menos intercambios de paquetes para establecer la conexión. Se usa casi siempre en conexiones Dialup/Client-to-Site porque permite identificar al usuario antes de que se complete el túnel.

**Accept Types (Any peer ID):** Indica que el FortiGate aceptará a cualquier cliente que tenga la Pre-shared Key correcta, sin importar su nombre de identificación (ID). Es lo más flexible para usuarios remotos que no tienen un ID fijo.



<img width="633" height="208" alt="image" src="https://github.com/user-attachments/assets/7e5bc6f4-f12b-4ea4-aeff-a4836eb285ae" />


**Encryption (DES):** Es el algoritmo que "revuelve" los datos para que nadie los lea. Ojo aquí: DES es un algoritmo muy antiguo y ya no se considera seguro. Para un entorno real, lo ideal es usar AES-256.

**Authentication (SHA1):** Sirve para verificar que los datos no hayan sido alterados en el camino (integridad). Al igual que DES, SHA1 es básico; para mayor seguridad se recomienda SHA256.

**Diffie-Hellman Group (14):** Es el método para intercambiar las llaves de cifrado de forma segura sobre una red pública. El Grupo 14 (2048 bits) es el estándar actual mínimo recomendado, así que esto lo tienes muy bien configurado.

**Key Lifetime (86400):** Indica cada cuánto tiempo (en segundos) se debe regenerar la llave de seguridad. 86400 equivale a 24 horas. Es el tiempo estándar para que el túnel no sea "eterno" y se refresque la seguridad automáticamente.

**Local ID:** Es un identificador opcional. Se usa si el FortiGate necesita presentarse con un nombre específico ante el cliente, pero en configuraciones de "Dialup User" normales se suele dejar vacío.



<img width="660" height="172" alt="image" src="https://github.com/user-attachments/assets/2c1eac5b-4792-48c9-b0cc-c8ca87c3fbe9" />

**Type (Auto Server):** Configura al FortiGate para que actúe como el servidor que solicita las credenciales. Al estar en "Auto", el firewall decidirá si usa su propia base de datos local o un servidor externo (como un Active Directory) según lo que elijas abajo.

**User Group (vpngroup):** Aquí es donde vinculas el túnel VPN con los usuarios reales. En este caso, has seleccionado el grupo vpngroup.


## Creacion de las politicas de firewall
-----

<img width="564" height="470" alt="image" src="https://github.com/user-attachments/assets/6e7f895e-32f6-47bf-b411-e2da7097e22e" />

Esta es la Política de Firewall del FortiGate. Es el paso final y más importante: aquí es donde realmente "abres la llave" para que el tráfico pase. Sin esta regla, aunque el túnel VPN conecte, los usuarios no podrían ver nada dentro de la red.


<img width="577" height="546" alt="image" src="https://github.com/user-attachments/assets/f59aa8a4-d5ed-408d-8ea5-9cf35a60bff2" />

Esta es la política de retorno (o política inversa). Es el complemento necesario de la regla anterior para que la comunicación sea bidireccional.

## Configuracion del Cliente Windows
-----
Para hacer esta parte hay que hacer algo muy importante y es que tenemos que usar una version del Forticlient antigua por que la ultima version va a tratar de negociar la conexión VPN con los ultimos algoritmos criptograficos. Y esto es un problema debido a nuestra configuracion de la VPN que usamos los algoritmos DES y SHA1 para establecer la comunicion VPN.

La solucion que encontre esta aquí:

https://downloads.sec.plusnet.de/FortiClient/FortiClientVPN%207.0.9/Windows/

<img width="1130" height="222" alt="image" src="https://github.com/user-attachments/assets/55013a24-6f36-4c32-b56c-a7c1cf5b7a2c" />

Cuando lo tengamos instalada vamos a configurar nuestra VPN. La verdad es muy sensillo solo tenemos que copiar la confifuracion que tenemos en el FortiGate

<img width="562" height="423" alt="image" src="https://github.com/user-attachments/assets/56a6719c-ef2d-4839-89b5-5c1150fc404d" />

En Remote Gateway vamos a configurar la ip del FortiGate(192.168.1.20) y en Authentication method la password que pusimos en el FortiGate en mi caso: password123

<img width="594" height="419" alt="image" src="https://github.com/user-attachments/assets/438c4459-460d-4967-adc5-6e9077ad6fec" />


<img width="600" height="264" alt="image" src="https://github.com/user-attachments/assets/254d3b6d-1c79-4f09-8339-a5ceee054b8c" />


y ya eso seria TODO ahora nos conectamos

<img width="610" height="480" alt="image" src="https://github.com/user-attachments/assets/6f4053f3-1950-4bab-aff6-59d83a6cdd16" />

<img width="1035" height="778" alt="image" src="https://github.com/user-attachments/assets/97e6b337-79f8-4263-9ed4-aee9ca68bc26" />

ESTAMOS INNNN


# REQUISITOS PARA FINALIZAR EL LAB

**Configurar comunicación entre LANs mediante enlaces VPN Client-To-Site**
Ahora le vamos a hacer ping a la maquina linux de la LAN-EMPRESARIAL


<img width="469" height="266" alt="image" src="https://github.com/user-attachments/assets/9e6a25f0-b9e7-4c64-85ba-aca12ace8f36" />


Para que no haya duda vamos a ir a la pc que la acabamos a hacer ping y se lo vamos a devolver:


<img width="852" height="473" alt="image" src="https://github.com/user-attachments/assets/1ad91286-8e95-42aa-b268-ab77ae8d785f" />




Ahora les voy a enseñar el ipconfig de la windows


<img width="641" height="481" alt="image" src="https://github.com/user-attachments/assets/ffffb103-d5d4-487a-a894-374783798e2e" />



**Probar conectividad entre redes LAN mediante trace-route**

<img width="416" height="142" alt="image" src="https://github.com/user-attachments/assets/ad1251f9-fdb5-4c0b-999b-e32cc259a5b6" />



# VIDEO
------

https://www.youtube.com/watch?v=qdU17G2VZMI


