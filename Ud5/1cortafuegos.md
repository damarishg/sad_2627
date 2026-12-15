# Parte A · Cortafuegos del propio equipo (cadena input)
## A.1 Tabla de reglas (antes de escribir comandos)

| # |	Origen	| Protocolo / puerto	| Acción |	Motivo |
|---|---------|---------------------|--------|-------|
| 1	| cualquiera (conexiones ya aceptadas)	| estado established,related	| accept	| Que vuelvan las respuestas |
| 2	| interfaz de gestión enp0s3 |	cualquiera	| accept	| Para no quedarnos sin acceso |
| 3	| ip saddr 203.0.113.50 | tcp dport 22 | accept | Para que el cliente pueda acceder de forma remota |
| 4	| cualquiera | icmp type echo-request | accept | Para poder hacer ping desde cualquier IP |
| 5 | cualquiera | upd dport 1194 | acceot | Para que puedan acceder a OpenVPN |

## A.2 Escribirlas
```
📌 sudo nft add rule inet practica input ct state established,related accept
📌 sudo nft add rule inet practica input iifname "enp0s3" accept
📌 sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
📌 sudo nft add rule inet practica input icmp type echo-request accept
📌 sudo nft add rule inet practica input udp dport 1194 accept 
```
La regla del SSH aparece en el handle 7 y no el 4 porque al escribirla me había equivocado y he tenido que borrarla y volver a crearla.

<img width="635" height="202" alt="image" src="https://github.com/user-attachments/assets/c40635b2-1856-49c7-9947-3f4a63b4f336" />

**¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?** 

## A.3 Comprobar desde cliente

| Prueba	| Resultado esperado	| Resultado obtenido |
|---------|---------------------|--------------------|
| ping | Permitido | Permitido, 2 paquetes enviado y 0 perdidos |
| ssh (22) | Permitido | Acceso permitido |
| puerto 80 | No permitido | No permitido (filtered) |

<img width="681" height="208" alt="image" src="https://github.com/user-attachments/assets/fb818a12-3371-4613-9576-f896ddd26789" />

**Qué significa filtered:** Significa que el escáner ha enviado paquetes al puerto pero no ha recibido ninguna respuesta (ni aceptado ni rechazo), no avisa por el policy drop.


# Parte B · Cortafuegos de paso (cadena forward)
## B.1 Listado de reglas

| # |	Origen	| Destino |  Protocolo / puerto	| Acción |
|---|---------|---------------------|--------|---------|
| 1 | cualquiera (conexiones ya aceptadas)	| cualquiera | estado established,related	| accept |
| 2 | ip saddr 203.0.113.50 (cliente) | ip daddr 10.0.20.20 (srv-hmi) | tcp dport 8080 | accept |
| 3 | ip saddr 203.0.113.50 | ip daddr 10.0.20.20 (srv-hmi)  | icmp type echo-request | accept |
| 4 | cualuiera | | | policy | drop |

## B.2 Escribirlas
```
1- 📌 sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'
2- 📌 sudo nft add rule inet practica forward ct state established,related accept
3- 📌 sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
4- 📌 sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
5- 📌 sudo nft add chain inet practica forward '{ policy drop ; }'
6- 📌 sudo nft -a list ruleset
```

**Desde el cliente:**

`📌 curl -m 5 http://10.0.20.20:8080/`

<img width="777" height="120" alt="image" src="https://github.com/user-attachments/assets/d86842f1-5656-4843-9bf0-2b161914a6c1" />

`📌 ping -c 2 10.0.20.20`

<img width="667" height="90" alt="image" src="https://github.com/user-attachments/assets/ab8bfc61-9780-4a58-b011-de5c173b9ee7" />

`📌 nmap -Pn -p 22,8080 10.0.20.20`

<img width="336" height="107" alt="image" src="https://github.com/user-attachments/assets/be14efc8-7580-49af-acc7-30407c383ebf" />


<img width="670" height="120" alt="image" src="https://github.com/user-attachments/assets/72b06935-2735-4c8c-b1b8-5d3d1a515971" />

## B.3 Qué pasa si falta la regla de estado
1- En srv-hmi, deja tcpdump escuchando:
`📌 sudo tcpdump -ni any tcp port 8080`

2- En dmz-vpn, borra solo la regla 1 (las respuestas). Para ello necesitas su handle:
`📌 sudo nft delete rule inet practica forward handle 9` (ct state)

<img width="605" height="61" alt="image" src="https://github.com/user-attachments/assets/4ec7a4a8-6eb1-4e0b-b32b-1a633d844d65" />

3- En cliente:: 📌 curl -m 5 http://10.0.20.20:8080/

<img width="605" height="67" alt="image" src="https://github.com/user-attachments/assets/f8efb049-3115-4832-b5db-a4293621f1b4" />

**¿Qué ve el cliente?** Ve un mensaje de tiempo de espera agotado.

**¿Qué ves en tcpdump?** Se ve que a srv-hmi le llega la petición del cliente y que el servidor intenta contestarle (Flags [S.] desde su puerto 8080 hacia la IP del cliente (203.0.113.50).

**¿Llega el SYN a srv-hmi?**  Sí, llega porque en dmz-vpn sigue activa la regla accept qie deja pasar el tráfico hacia el puerto 8080 de srv-hmi.

**¿Qué hace srv-hmi y por qué no llega la respuesta?** srvi-hmi acepta la conexión y envía la respuesta de vuelta hacia el cliente. Pero al borrar la regla de established,related (la regla de las respuestas) de dmz-vpn ya no hay ninguna regla que permita ese tráfico de vuelta y dmz-vpn lo bloquea por el policy drop.

<img width="1305" height="43" alt="image" src="https://github.com/user-attachments/assets/b539dd16-d7c3-4171-9a53-7427b6308c50" />

4- Vuelve a insertar la regla al principio de la cadena (nft insert rule ...) y comprueba que vuelve a funcionar.

`📌 sudo nft insert rule inet practica forward ct state established,related accept`

<img width="792" height="120" alt="image" src="https://github.com/user-attachments/assets/0638fc75-fe3a-41d1-a56a-af3d46055ac9" />

## B.4 DROP frente a REJECT
**DROP:** 📌 sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 22 drop

| Acción |	curl: ¿cuánto tarda? ¿qué error?	| nmap: estado del puerto |
|--------|------------------------------------|-------------------------|
| drop	| Tarda 5,029 s y aparece Connection timed out | Filtered |
| reject | Tarda 0,02 y aparece Failed to connect to 10.0.20.20 port 22 | Closed |
| reject with tcp reset | Tarda 0,02 y  aparece Failed to connect to 10.0.20.20 | Closed |

**¿Cuál de las tres elegirías hacia Internet?** Elegiría drop porque así si un atacante intenta conectarse al puerto no le aparece un error de fallo de conexión sino un tiempo de espera agotado y al escanear puertos  no le aparezca cerrado sino Filtered.

**¿Y hacia los usuarios de la LAN?** Elegiría reject porque son si los usuarios de la red intentan acceder a un puerto bloqueado es mejor que reciban el error de conexión al momento. Además, así es más fácil distinguir si un servicio se ha caído o si lo está bloqueando el cortafuegos.

## B.5 Contadores y registro
`📌 sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
`

<img width="890" height="173" alt="image" src="https://github.com/user-attachments/assets/7d353ade-325c-4ed7-abe3-d9adb2465c3f" />

<img width="1293" height="42" alt="image" src="https://github.com/user-attachments/assets/21693db4-2a69-4509-8464-53ff2d20d4ec" />


**IN (enp0s8):** Interfaz de red de dmz-vpn por la que entra el paquete (interaz de la misma red que el cliente).

**OUT (enp0s3):** Interfaz de salida por la que el kernel de dmz-vpn enruta el paquete hacia 10.0.20.20 (ruta por defecto hacia la red 10.0.20.0/24).

**SRC (203.0.113.50):** IP de origen del paquete (cliente).

**DST (10.0.20.20):** IP de destino.

**PROTO (TCP):** Protocolo de nivel de transporte usado.

**DPT (21):** Puerto de destino.

**Qué cuenta el counter:** Lleva una cuenta de los pauetes que cumplen el límite de 5/minutos, si envían 10 en un minuto solo cuenta las 5 primeros.

# Parte C · Fichero y persistencia
1- Genera un fichero con tus reglas finales en dmz-vpn, ~/practica4.nft, con esta estructura (completa lo que falta con tu tabla A + B):

<img width="722" height="340" alt="image" src="https://github.com/user-attachments/assets/efaa4cdf-81c3-47c4-a19d-8fb5b3d7dea6" />

2- Comprueba la sintaxis sin aplicar: sudo nft -c -f ~/practica4.nft

<img width="401" height="56" alt="image" src="https://github.com/user-attachments/assets/78b62c59-0ffb-496c-87c0-f3718790716a" />

3- Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.

Error:

<img width="760" height="96" alt="image" src="https://github.com/user-attachments/assets/935fdfa2-3ec2-4641-9278-35f3d938c8d9" />

Corregido:

<img width="423" height="58" alt="image" src="https://github.com/user-attachments/assets/3e818c7f-be30-483c-8781-26c4b3c1e1e4" />

4- Cárgalo: sudo nft -f ~/practica4.nft y repite una prueba de la parte A y otra de la B.

Prueba Parte A:

<img width="635" height="190" alt="image" src="https://github.com/user-attachments/assets/9ec4b962-0c26-467c-bcb9-671665ec38f5" />

Prueba Parte B:

<img width="692" height="192" alt="image" src="https://github.com/user-attachments/assets/286ac1f4-7e7e-4d62-aac0-b4257caca468" />

5- Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

Cargar el fichero entero aplica a todas las reglas en un solo paso, evitando estados intermedios inseguros o cortes (como perder el acceso SSH antes de permitirlo). Además, permite validar previamente la sintaxis con nft -c -f sin afectar al tráfico. limpia reglas antiguas mediante flush ruleset y facilita su mantenimiento y persistencia tras reiniciar el sistema.

# Parte D · Caza de errores
1-Carga el fichero y anota los síntomas desde cliente: ping, ssh/nmap al 22 y web al 8080.

Ping a DMS-VPN:

<img width="705" height="187" alt="image" src="https://github.com/user-attachments/assets/2233591d-fd3a-4e71-915d-e3994fbc8942" />

NMAP al puerto 22:

<img width="765" height="158" alt="image" src="https://github.com/user-attachments/assets/1c4164c7-b499-42f2-b0bb-39ee70c4d3a6" />

CURL puerto 8080:

<img width="896" height="60" alt="image" src="https://github.com/user-attachments/assets/9a169850-2336-4bd8-a1cb-a558a6753d39" />


2- Usa sudo nft list ruleset (con los contadores) y tcpdump en srv-hmi para localizar cada error. Hay más de uno, y alguno solo se ve después de arreglar el anterior.

**Error 1:** El contador está a 0 porque cliente entra por la tarjeta externa enp0s8 ($EXT), pero la regla solo deja pasar SSH por la interna enp0s3 ($LAN). Al no coincidir, el cortafuegos descarta la conexión.

**Error 2:** Regla drop colocada antes del accept (chain forward). Al poner primero la regla drop en la red y después poner el accept en una ip concreta de la red se le deniega el acceso porque las reglas van en cascada, al cumplirse una (la primera con drop) ya no sigue.

**Error 3:** A la cadena forward le falta la regla de estado established,related. Sin esta regla no tienes acceso al equipo por la regla policy drop ya que bloquea los paquetes de respuesta de vuelta hacia el cliente.

<img width="792" height="182" alt="image" src="https://github.com/user-attachments/assets/6c59e1ae-56f7-45ec-91dd-7d8619d8f793" />

3- Corrige uno por uno, probando tras cada cambio.

**Error 1 corregido:** He cambiado $LAN por $EXT porque es la interfaz externa que conecta a la red 203.0.113.0/24

<img width="551" height="135" alt="image" src="https://github.com/user-attachments/assets/09bca9a1-717c-41bf-a361-de491fe7b57d" />

Prueba:

<img width="682" height="172" alt="image" src="https://github.com/user-attachments/assets/a8c03415-ed02-4483-9b38-1a1454143ffb" />

**Error 2 corregido:** He cambiado el orden de las reglas para que permita conectarse al puerto tcp 8080 desde el cliente y deniegue al resto de la red 203.0.113.0/24

<img width="617" height="105" alt="image" src="https://github.com/user-attachments/assets/6c146268-dcf2-4fb2-b540-96ceea7bbda0" />

Prueba:

Cliente: En el cliente sigue dando error porque aún no está añadida la regla de estado.

<img width="913" height="68" alt="image" src="https://github.com/user-attachments/assets/aa89d084-bf18-4e5c-aa7a-a5bbd87f96cd" />

Servidor srv-hmi: Con tcpdump  se comprueba que  la petición (Flags [S]) desde el cliente (203.0.113.50) ya llega al puerto 8008 del server, demostrando que el Error 2 ya está resuelto, pero la respuesta de vuelta queda bloqueada en dmz-vpn al faltar la regla de estado.

<img width="640" height="38" alt="image" src="https://github.com/user-attachments/assets/8d1b21f3-19b0-4cc5-9d87-d1ae98e09e1f" />

**Error 3:** He añadido la regla de estado para que el cliente pueda acceder al puerto 8080 del servidor sr-hmi.

<img width="650" height="137" alt="image" src="https://github.com/user-attachments/assets/f6c0b01a-03d5-4be9-a842-9a1973e0d58d" />

Prueba:

<img width="551" height="166" alt="image" src="https://github.com/user-attachments/assets/cb23a18a-df42-4754-ae14-f516dd8c62f7" />

**Restauración:**
```
1- 📌 $ sudo nft flush ruleset
2- 📌 $ sudo nft -f ~/ruleset-p2.nft
```

# Preguntas de reflexión
## 1- ¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?
Porque dmz-vpn es el que actúa como cortafuegos y esas reglas no van para la propia máquina (input) si no para otra, por eso las teglas de srv-hmi van en forward.

## 2- ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.
Significa que la primera regla que se cumple es la que se aplica. Por ejemplo en  la parte D primero estaba la regla de drop para la red 203.0.113.0/24 y justo después la regla accept para la IP 203.0.113.50, al estar primero el drop y ser una IP de la regla denegada no pasa a la siguiente y se rechaza.

## 3- En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?
He usado la herramienta tcpdump en srv-hmi para ver el fallo. Es importante saber dónde mirar porque en el cliente solo ves que da timeout y no sabes que está pasando realmente, mientras que al mirarlo en el server ves que la petición llega y responde. Así, en un entorno real sabes dónde actuar y ves que el fallo no es del servidor, sino de dmz-vpn que no permite la vuelta del paquete.

## 4- ¿Qué diferencia hay entre nmap mostrando filtered y closed? ¿Qué información le das a un atacante en cada caso?
Filtered no te dice si el puerto está cerrado, si el servidor está caído o cualquier otro tipo de información acerca del servidor, mientras que Closed te dice que el puerto está cerrado, ya sea para todos o para X IP o red.

Con filtered no le das ninguna pista al atacante. Con Closed, en cambio, le confirmas que el servidor está encendido y accesible, sabe que hay un equipo respondiendo y termina el escaneo mucho más rápido para centrar sus ataques en otros puertos que sí estén abiertos.

## 5- Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?
Tendría que añadir una regla accept en la cadena forward de dmz-vpn permitiendo el tráfico hacia 10.0.20.20 en el nuevo puerto y protocolo. Si lo olvidom como forward tiene policy drop, el cortafuegos bloqueará las peticiones en silencio y a los clientes les dará timeout.

## 6- ¿Por qué se comprueba un fichero con nft -c antes de cargarlo?
Porque nft -c revisa la sintaxis del fichero sin aplicarlo en el sistema. Así puede detectar y corregir cualquier fallo en la configuración antes de cargarla evitando que el cortafuegos quede a medias o te corte la conexión si el archivo falla a mitad.
