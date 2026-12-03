# Parte 1 · El servidor srv-radius
## 1.1 Direccionamiento

<img width="615" height="215" alt="image" src="https://github.com/user-attachments/assets/d57339be-a4c8-4b04-bf28-409b2629b3a6" />


## 1.2 Instalar FreeRADIUS y conocer sus ficheros

<img width="447" height="63" alt="image" src="https://github.com/user-attachments/assets/7690483c-b658-4ee8-b747-ba5d545b8a59" />

<img width="848" height="355" alt="image" src="https://github.com/user-attachments/assets/00f590d2-b7d4-46b7-9470-db80c1559db4" />


## 1.3 Declarar dmz-vpn como cliente RADIUS

<img width="322" height="140" alt="image" src="https://github.com/user-attachments/assets/24139484-13ee-48cf-91ba-7485999fb106" />

Secret = testing123 cambiado por la 2ª clave.

Comprobación de sintaxis:

<img width="336" height="38" alt="image" src="https://github.com/user-attachments/assets/d2731c96-b6d5-4883-b7bc-2cdb75584ab9" />


<img width="326" height="55" alt="image" src="https://github.com/user-attachments/assets/1b2b7726-f23e-4253-a423-8f1af024f61e" />

## 1.4 Dar de alta usuarios

<img width="447" height="42" alt="image" src="https://github.com/user-attachments/assets/e6a3fac4-e04f-4aef-9b51-d1395cce984a" />

<img width="430" height="57" alt="image" src="https://github.com/user-attachments/assets/bf43b94d-4c0d-478d-9cf2-bbbdc5e6a989" />


## 1.5 Probar el servidor antes de conectar nada
**Terminal 2:**

<img width="330" height="45" alt="image" src="https://github.com/user-attachments/assets/2d6aafb1-b26a-4b57-9bf1-c8f3f6f0cca4" />

**Prueba 1: Contraseña correcta**

<img width="572" height="32" alt="image" src="https://github.com/user-attachments/assets/10dc7d28-2e3d-4696-8e0b-6b5a0feb1c07" />

<img width="666" height="77" alt="image" src="https://github.com/user-attachments/assets/2eca8627-0549-497d-a829-dd4336333724" />

**Prueba 2: Contraseña incorrecta**

<img width="690" height="105" alt="image" src="https://github.com/user-attachments/assets/d4ae37a3-fd3c-4c3c-9a32-317ce76644f9" />

**Prueba 3: Secreto incorrecto**

<img width="577" height="48" alt="image" src="https://github.com/user-attachments/assets/ae957f13-1496-4f91-a9f7-ef84d8712f35" />

<img width="376" height="50" alt="image" src="https://github.com/user-attachments/assets/0c7b7899-a2f4-4aaf-aba8-e41f41f9ec4a" />

# Parte 2 · Conectar la pasarela con RADIUS
## 2.1 Instalar el plugin

<img width="676" height="65" alt="image" src="https://github.com/user-attachments/assets/799fa20c-57e6-4b44-b950-4c12920be78d" />

## 2.2 Configurar el plugin

<img width="492" height="256" alt="image" src="https://github.com/user-attachments/assets/c8b4a036-482a-48f6-a235-c4a794784653" />


<img width="628" height="68" alt="image" src="https://github.com/user-attachments/assets/eacb845d-b269-438d-82b1-7a5b404610fc" />

## 2.3 Cambios en server.conf

<img width="665" height="117" alt="image" src="https://github.com/user-attachments/assets/d17ce3e2-9e50-4692-a8e5-8ccaefa29653" />

Reinicio y comprobación de OpenVPN:

<img width="645" height="52" alt="image" src="https://github.com/user-attachments/assets/4bb23252-11f3-4aad-8ece-094f83008a1b" />

<img width="705" height="50" alt="image" src="https://github.com/user-attachments/assets/2583e17b-fc2a-4517-8dd4-6a418b9e6d8b" />

## 2.4 Cambio en el cliente

<img width="461" height="188" alt="image" src="https://github.com/user-attachments/assets/75d86659-f673-43f4-864a-b9b3861e20d1" />

# Parte 3 · Conectar y comprobar
## 3.1 Conexión correcta
**Cliente:**

<img width="898" height="145" alt="image" src="https://github.com/user-attachments/assets/fc2f4745-58b6-44be-ac80-daf8df895d2b" />

Ahora me pide un usuario y contraseña para poder acceder:
<img width="472" height="117" alt="image" src="https://github.com/user-attachments/assets/c0e649ba-ec11-4673-b3b1-3d2e363260b2" />

## 3.2 Casos que deben fallar

| Prueba | Qué cambias | Lo que ves en el cliente |	Lo que ves en el servidor |
|--------|-------------|--------------------------|---------------------------|
| Contraseña mala |	Usuario correcto, contraseña incorrecta	| AUTH: Recived control message: AUTH_FAILED | Passwords don't march / [pap] = reject |
| Usuario inexistente	| Un usuario que no está en authorize	| AUTH: Recived control message: AUTH_FAILED | Contraseña no econtrada para el usuario / Auth_Type no econtrado (no existe en autorize y delvuelve Access-Reject) |
| Sin contraseña | Quita auth-user-pass de cliente.conf (y devuélvelo después) | TLS Key negotiation failed y TLS Handshake failed | Al no conectarse no aparece nada |
| RADIUS caído | sudo systemctl stop freeradius en srv-radius, y conecta con todo correcto | AUTH: Recived control message: AUTH_FAILED | No aparece nada porque el servicio freeradius está inactivo |

Radius caído:

<img width="712" height="77" alt="image" src="https://github.com/user-attachments/assets/13843082-d8ce-4477-b9e9-79284f8cfc50" />


## 3.3 Una sorpresa: ¿quién es quién?
La conexión se establece con normalidad, pero en el log de DMZ-VPN la sesión queda asociada al nombre del certificado del tecnico03 y no al usuario RADIUS autenticado (tecnico02):

<img width="1337" height="242" alt="image" src="https://github.com/user-attachments/assets/e7cb018a-fd65-4da9-b5a2-211be3ee9127" />

**¿Es un fallo de la configuración o es el comportamiento esperado?**

Es el comportamiento esperado por defecto. OpenVPN valida dos identidades independientes (Cretificado TLS y credenciales Radius), peor no exige que coincidan y toma por defecto el Common Name del certificado como identificador de la sesión.

**¿Qué problema de seguridad crea?**

Crea pérdida de trazabilidad y suplantación de identidad en los registros. Si un usuario usa el certificado de otro con sus credenciales RADIUS, toda su actividad dentro de la VPN quedará bajo el nombre del propietario del certificado dificultado las auditorías de seguridad.

# Parte 4 · Accounting: el registro de quién entró y cuándo
* **Usuario:** tecnico02
* **Hora:** 7:18:05 - 7:18:57
* **IP Túnel:** 10.8.0.2

<img width="580" height="592" alt="image" src="https://github.com/user-attachments/assets/d59756d6-63c9-42b2-a597-8ebda5da649d" />

**Su utilidad en un análisis forense:** En un análisis forense sirve para recopilar pruebas y reconstruir la línea temporal de un incidente, porque deja guardado en el servidor qué usuario usó la IP x.x.x.x y en qué horario exacto estuvo conectado.

# Parte 5 · La última prueba: certificado revocado

**Paso 1:** Revocar el certificado tecnico03 y general la nueva lista CRL (SRV-CA)

<img width="477" height="48" alt="image" src="https://github.com/user-attachments/assets/507268aa-bf27-43f4-99fa-3f3157586872" />

<img width="412" height="50" alt="image" src="https://github.com/user-attachments/assets/287fabfd-679f-42e3-8278-5199ef0b125d" />

**Paso 2:** Pasar el nuevo crl.pem a DMZ-VPN

<img width="601" height="65" alt="image" src="https://github.com/user-attachments/assets/0ffe27f2-8cf0-4048-94ff-4ace347b460a" />

**Paso 3:** Mover el.pem a la carpeta definitiva

<img width="562" height="57" alt="image" src="https://github.com/user-attachments/assets/7c1eae1c-d644-4448-8dcc-cdddc8218321" />

**Paso 4:** Ajustar los permisoso y reiniciar OpenVPN

<img width="522" height="72" alt="image" src="https://github.com/user-attachments/assets/4557f5a5-01c4-44b1-84d8-e35de812c520" />

**Paso 5:** Intentar conectarme a la VPN con el cliente

<img width="711" height="56" alt="image" src="https://github.com/user-attachments/assets/3adbdcaa-2cab-4174-a90b-b223fcdb3e7c" />

**CLIENTE**

<img width="652" height="80" alt="image" src="https://github.com/user-attachments/assets/485200c2-d5cf-4dbf-ba38-3674102ca0f0" />

**DMZ-VPN**

<img width="967" height="117" alt="image" src="https://github.com/user-attachments/assets/8d4228f0-ee79-47fd-b2c3-eb724ad89ff7" />

**SRV-RADIUS**

<img width="972" height="230" alt="image" src="https://github.com/user-attachments/assets/aa38d1d3-0782-47fe-ab15-7c55b318cb81" />

**Explicación:** SRV-RADIUS no llegó a recibir ninguna petición. Esto ocurre porque OpenVPN comprueba la identidad en dos pasos: 1º verifica que el certificado digital sea válido y solo después envía el usuario y la contraseña a RADIUS. Como DMZ-VPN detecta en el primer paso que el certificado tecnico03 está revocado en crl.pem, corta lac onexión durante el saludo TLS y nunca llega a consultar a SRV-RADIUS.
