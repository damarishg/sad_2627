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


# Parte 2 · La pasarela dmz-vpn
## 2.1 Instalar OpenVPN y activar el reenvío



## 2.2 Colocar los ficheros


## 2.3 Clave de protección del canal de control


## 2.4 Configuración del servidor


## 2.5 Arrancar y comprobar


# Parte 3 · Cortafuegos mínimo en la pasarela

# Parte 4 · El cliente
## 4.1 Colocar los ficheros


## 4.2 Configuración del cliente


## 4.3 Conectar



# Parte 5 · Comprobar que funciona


# Parte 6 · Pruebas de ataque y defensa
## 6.1 La ruta no es un control de acceso


## 6.2 Qué ve un atacante en el cable



## 6.3 Revocar un certificado



# Parte 7 · Preguntas de reflexión
## Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?


## ¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?


## ¿Qué ocurre si la CRL caduca y nadie la renueva?


## La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?


## Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.


## Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?




 

