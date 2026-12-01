# Parte 1 · Montar la CA con Easy-RSA y emitir los certificados
## 1.1 Instalar Easy-RSA y preparar la PKI de la CA

Paso 1: Actualizar la MV 

Paso 2: Instalar Easr-RSA

<img width="393" height="40" alt="image" src="https://github.com/user-attachments/assets/4b241ab9-b346-4127-96fc-27296ac5acc6" />

<img width="375" height="35" alt="image" src="https://github.com/user-attachments/assets/05d61755-d7eb-44bb-a76b-bebe35f858b8" />

Comprobación versión:

<img width="413" height="72" alt="image" src="https://github.com/user-attachments/assets/1302c630-d9be-4975-9700-811f74c9e574" />

Inicialización de la PKI:

<img width="510" height="125" alt="image" src="https://github.com/user-attachments/assets/5a562199-5385-441a-b0e2-b093bc9601e1" />

## 1.2 Crear la CA

1234 CA

<img width="426" height="90" alt="image" src="https://github.com/user-attachments/assets/d9636a4e-efb5-4298-a444-63aa99ddb365" />

Common name:

<img width="757" height="56" alt="image" src="https://github.com/user-attachments/assets/3a4e7701-d443-40a5-9557-af5041417f6a" />

Comprobación de la PKI:

<img width="955" height="148" alt="image" src="https://github.com/user-attachments/assets/03b50bf4-855c-47fb-aca0-73e48b2325bc" />

<img width="576" height="288" alt="image" src="https://github.com/user-attachments/assets/a63b6427-50d3-406a-b50a-a2fa3ce27521" />

## 1.3 Certificado de la pasarela (servidor)
### Paso A · En dmz-vpn: generar la clave y la petición. 

Paso 1: Actualizar e instalar Easy-RSA / OpenVPN / nftables

<img width="543" height="47" alt="image" src="https://github.com/user-attachments/assets/5a0a7d3a-4a5f-43ec-9f70-cba5a4666ade" />

Paso 2: Crear la carpeta de Easy-RSA y la PKI (ihual que en el srv-ca)

Paso 3: Generar la clave privada de la pasarela vpn y la petición de la firma del ceritifcado (CSR) sin contraseña (nopass)

<img width="502" height="37" alt="image" src="https://github.com/user-attachments/assets/f8ddf686-15c0-4b99-9b5f-80b4850f7e68" />

<img width="698" height="42" alt="image" src="https://github.com/user-attachments/assets/a2f55b1f-755d-43e0-8583-f545b987cc1f" />

### Paso B · Llevar la petición a srv-ca.
Paso 1: Copiar la petición desde dmz-vpn hasta srv-ca:

<img width="640" height="41" alt="image" src="https://github.com/user-attachments/assets/e380d546-cc93-410e-96be-2087b0ae8451" />

Paso 2: Comprobar que la petición está en srv-ca:

<img width="441" height="38" alt="image" src="https://github.com/user-attachments/assets/d3c0bcd9-da41-4cae-811b-50d956748f0e" />

### Paso C · En srv-ca: importar y firmar.
Paso 1: Importar la solicitud:

<img width="780" height="182" alt="image" src="https://github.com/user-attachments/assets/21f5f722-9a01-47df-bcac-002a30e95d61" />

Paso 2: Firmar certificado:

<img width="982" height="48" alt="image" src="https://github.com/user-attachments/assets/da5c86f0-960c-4db9-903a-37d133645e2b" />

<img width="418" height="90" alt="image" src="https://github.com/user-attachments/assets/73700c0b-e5b3-495f-966a-045fa6727843" />

Comprobación:
<img width="961" height="95" alt="image" src="https://github.com/user-attachments/assets/cd9be1b5-e4b8-4d72-bd63-b10804104d16" />

## 1.4 Certificado del cliente (el técnico)
### Paso A · En el cliente: generar clave y petición.

Hacer lo mismo que en el DMZ-VPN

## Paso B · Llevar la petición a srv-ca. Igual que en 1.3.

Para poder importar el certificado desde el Cliente a SRV-CA hay que usar a DMZ-VPN como intermediario.

Desde el cliente:

<img width="871" height="72" alt="image" src="https://github.com/user-attachments/assets/7c1053d7-5cc5-4921-a0d5-a89c2032780a" />

Desde SRV-CA:

<img width="635" height="58" alt="image" src="https://github.com/user-attachments/assets/8c071bb8-2b1e-47b1-94e9-bf1a31a961e7" />


### Paso C · En srv-ca: importar y firmar como client.
Importar la petición:

<img width="722" height="40" alt="image" src="https://github.com/user-attachments/assets/49169d78-708a-4572-8465-97a6f03cc56c" />

Firmar la petición:

<img width="666" height="85" alt="image" src="https://github.com/user-attachments/assets/de889d07-8d56-41be-999b-cfff0030d607" />

## 1.5 Lista de revocación (CRL) inicial

<img width="911" height="88" alt="image" src="https://github.com/user-attachments/assets/b728ceff-430c-4a5d-95ef-c41cb504dfc9" />


## 1.6 Qué se copia a cada máquina
Comprobación del estado de DMZ-VPN:

<img width="971" height="80" alt="image" src="https://github.com/user-attachments/assets/74d04577-b401-4aa9-8e47-8ff87a4e0c25" />

Envío certificados firmados desde SRV-CA a DMZ-VPN:

<img width="955" height="125" alt="image" src="https://github.com/user-attachments/assets/7daa8705-01c1-4798-9dd8-9b9bf743d4be" />

Crear issued y mover los archivos de /tmp/:

```
📌 cd ~/easy-rsa/pki && mkdir -p issued && cp /tmp/ca.crt . && mv /tmp/crl.pem . && mv /tmp/vpn-gw.crt issued/
```

Aplicar permisos:

<img width="805" height="132" alt="image" src="https://github.com/user-attachments/assets/fe4281ec-59dd-49c7-9baf-e51c6f5c4bd1" />

<img width="513" height="181" alt="image" src="https://github.com/user-attachments/assets/2d684baa-058d-4e87-8c4a-dbab1c3be268" />

Descargar certificados en el cliente:

<img width="821" height="156" alt="image" src="https://github.com/user-attachments/assets/9d9eaaa3-f670-4259-8a07-289ecedb905d" />

Hacer lo mismo que en DMZ-VPN:

<img width="795" height="315" alt="image" src="https://github.com/user-attachments/assets/d2f9c4f7-3d51-412e-8d45-d8df17e70484" />


# Parte 2 · La pasarela dmz-vpn
## 2.1 Instalar OpenVPN y activar el reenvío

<img width="886" height="147" alt="image" src="https://github.com/user-attachments/assets/d7f016bd-9596-4b4a-8235-1c7e2deb087c" />

<img width="473" height="62" alt="image" src="https://github.com/user-attachments/assets/c8a9ea2a-2e7d-49e6-83b8-438de928650f" />


## 2.2 Colocar los ficheros
Copiar:

<img width="805" height="83" alt="image" src="https://github.com/user-attachments/assets/233e6484-fd51-4fda-8593-a4c3adbb7521" />

Permisos:

<img width="631" height="55" alt="image" src="https://github.com/user-attachments/assets/f8958fa7-f743-4e5a-ac10-97b3e82e146d" />

## 2.3 Clave de protección del canal de control

<img width="588" height="85" alt="image" src="https://github.com/user-attachments/assets/8358e167-53c3-434d-a66c-23faefeca435" />

## 2.4 Configuración del servidor

<img width="391" height="421" alt="image" src="https://github.com/user-attachments/assets/92c531f1-c179-4db4-847d-07d820ae122c" />

## 2.5 Arrancar y comprobar

<img width="967" height="47" alt="image" src="https://github.com/user-attachments/assets/12565d6c-65bc-4a51-a128-190ae87bbe9f" />

Estado:

<img width="863" height="103" alt="image" src="https://github.com/user-attachments/assets/b31b0464-57d4-4ee1-a87f-e69e9ef178c5" />

Puerto de escucha:

<img width="963" height="50" alt="image" src="https://github.com/user-attachments/assets/ee0bbfac-a1de-45b3-b4e3-1d5d8bbc0c6c" />

# Parte 3 · Cortafuegos mínimo en la pasarela

<img width="837" height="322" alt="image" src="https://github.com/user-attachments/assets/f9f72bd3-8dd2-43ee-bff2-da44cbd9043c" />

# Parte 4 · El cliente
## 4.1 Colocar los ficheros

<img width="807" height="76" alt="image" src="https://github.com/user-attachments/assets/833e4faf-ca79-40e3-a59d-7d58eda6d105" />

Enviar clave simétrica al cliente:

<img width="842" height="45" alt="image" src="https://github.com/user-attachments/assets/e66c4174-25bd-4392-a2a2-b52744e0d5f5" />

Proteger las calves y comprobar los ficheros en el cliente:

<img width="815" height="161" alt="image" src="https://github.com/user-attachments/assets/87ed0282-b916-473f-8654-563a5c4817fc" />

## 4.2 Configuración del cliente

<img width="710" height="52" alt="image" src="https://github.com/user-attachments/assets/c11bc5cd-c6cf-4e56-88db-1c1308e3b429" />

## 4.3 Conectar

<img width="742" height="97" alt="image" src="https://github.com/user-attachments/assets/c5bb73d6-82b2-4e74-b91f-7cdab3013878" />

# Parte 5 · Comprobar que funciona

<img width="795" height="290" alt="image" src="https://github.com/user-attachments/assets/08804e98-a69e-423a-9e33-c533d3822ea3" />

<img width="655" height="205" alt="image" src="https://github.com/user-attachments/assets/c6ea824f-6448-45c3-b7ab-9ca372230702" />

Desde el Cliente no hacia ping a SRV-HMI he tenido que añadir la ip de DMZ-VPN como gateway por defecto en SRV-HMI:

<img width="543" height="90" alt="image" src="https://github.com/user-attachments/assets/6e4a62d0-8cea-41bd-be14-c1d229a78b20" />

Conexión ssh:

<img width="807" height="107" alt="image" src="https://github.com/user-attachments/assets/82a9524f-5f1e-4a3e-97d2-a8c8bea7caa2" />

<img width="313" height="115" alt="image" src="https://github.com/user-attachments/assets/83623f75-46e4-477e-85e4-9eed607812ed" />

# Parte 6 · Pruebas de ataque y defensa
## 6.1 La ruta no es un control de acceso

<img width="807" height="212" alt="image" src="https://github.com/user-attachments/assets/b9365d04-b403-498c-a628-840c16a855a7" />

<img width="691" height="207" alt="image" src="https://github.com/user-attachments/assets/54fca2f0-c4d5-4057-b20c-0bc5b2847ade" />

<img width="711" height="220" alt="image" src="https://github.com/user-attachments/assets/6db504a8-ec12-4bc3-8b7b-df2befb66d0c" />

<img width="793" height="52" alt="image" src="https://github.com/user-attachments/assets/11c5a429-7d97-44fc-bdf0-973bf8226ccb" />

<img width="817" height="167" alt="image" src="https://github.com/user-attachments/assets/948f9475-3b4c-4cfa-9eb0-c3179293cf24" />

**Explicación:** El cliente llega al HMI (10.0.20.20) porque la cadena forward de nftables en la pasarela DMZ-VPN autoriza explícitamente el tráfico ICMP y SSH desde la interfaz tun0 hacia esa dirección IP, mientras que bloquea el acceso a SRV-cA (10.0.20.30) al aplicar una política por defecto drop sonre cualquier destino no permitido (además de que SRV-CA permanece apagada por seguirdad).

## 6.2 Qué ve un atacante en el cable
**1- tcmpdump:**

<img width="697" height="446" alt="image" src="https://github.com/user-attachments/assets/709b0367-6c59-44e6-b7de-f883fa2c89fd" />

<img width="556" height="80" alt="image" src="https://github.com/user-attachments/assets/7363d5c0-2c91-4e48-a922-2f97e6d1cc24" />

**2- tcmpdump:**

<img width="970" height="262" alt="image" src="https://github.com/user-attachments/assets/cbe68c22-ff7c-4bea-b6dc-d1483d783bb3" />

**Explicación:** En al interfaz externa, el tráfico viaja cifrado por OpenVPN (solo se observan paquetes UDP al puerto 1194 entre IPs externas), lo que garantiza la confidencialidad al ocultar los datos y la IP privada del HMI (10.0.20.30). Por el contrario en tun0 la pasarela DMZ-VPN ya ha descifrado los paquete para enrutarlos, dejando visibles las direcciones internas reales (10.8.0.2 -> 10.0.20.20) y las cabeceras SSH (puerto 22).

## 6.3 Revocar un certificado
**Verify:**

<img width="963" height="110" alt="image" src="https://github.com/user-attachments/assets/db6bd59a-1589-4883-a47a-384d92031ae8" />

**pki/index.txt:**

<img width="831" height="68" alt="image" src="https://github.com/user-attachments/assets/26617172-876e-43e3-8bad-397370c1a4cc" />

**Envio crl.pem a DMZ-VPN:**

SRV-CA:

<img width="727" height="72" alt="image" src="https://github.com/user-attachments/assets/a8686781-a6e8-4aa4-9c4d-9a051465b512" />

DMZ-VPN:

<img width="1067" height="65" alt="image" src="https://github.com/user-attachments/assets/ab1851b7-f8dc-4d27-9448-95023c3aca93" />

Conexión VPN:

<img width="766" height="72" alt="image" src="https://github.com/user-attachments/assets/af6d8e54-40e4-4f92-afea-21ebaea5bc45" />

<img width="970" height="116" alt="image" src="https://github.com/user-attachments/assets/e66665ab-af78-4843-9bae-c765deb7da44" />

# Parte 7 · Preguntas de reflexión
## 1-Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?
Solo con esa clave no puede hacer  nada ni leer tráfico antiguo, porque en cada conexión se crean claves temporales nuevas. Para poder entrar le faltaría conseguir también el certificado del técnico, de la CA y la clave simétrica (ta.key) y el archivo de configuración, además de la contraseña si la calve estuviera protegida.

## 2-¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?
En este caso es la llave maestra de toda la red, mantenerla aislada evita que la roben. Si un atacante la consiguiera, podría fabricar certificados falsos para entrar como usuario o hacerse pasar por DMZ-VPN.

## 3- ¿Qué ocurre si la CRL caduca y nadie la renueva?
Si caduca y nadie la renueva, OpenVPN bloquea por seguridad todas las conexiones nuevas y desconecta a los usuarios que ya estaban dentro cuando toca renovar la sesión, ya que no puede comprobar si algún certificado ha sido anulado.

## 4- La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?
No era un problema porque enviar esa ruta solo le indica al cliente por dónde mandar los datos, pero el contrafuegos hace de filtro y solo deja pasar lo que tiene permiso. Se habría convertido en un fallo grave si el cortafuegos deja pasar lo que tiene permiso. Se habría convertido en un fallo grave si el cortafuegos dejara pasar todo el tráfico de la VPN hacia cualquier equipo de la red interna sin limitar direcciones ni puertos.

## 5- Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.
Conseguiría las claves de la pasarela (Server.key y ta.key), pudiendo espiar el tráfico de la VPN y moverse por la DMZ. Sin embargo, le frena no tener la llave maestra (ca.key) y el cortafuegos que mantiene aislada la MZ e impide saltar a la red interna salvo por los flujos y puertos permitidos.

## 6- Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?
Podría montar una VPN falsa para hacerse pasar por el servidor y espiar a otros compañeros. PAra evitarlo, la opción remote-certs-tls client en la pasarela l e impide entrar como cliente, y en los equipos de los usuarios verifi-x509-name (junto con ta.key) freba el engaño al exigir que el servidor se llame exactamente vpn.torrent.local



 

