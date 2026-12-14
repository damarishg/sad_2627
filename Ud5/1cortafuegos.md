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


## B.2 Escribirlas


## B.3 Qué pasa si falta la regla de estado


## B.4 DROP frente a REJECT
| Acción |	curl: ¿cuánto tarda? ¿qué error?	| nmap: estado del puerto |
| drop	| 
| reject | 
| reject with tcp reset | 


## B.5 Contadores y registro



# Parte C · Fichero y persistencia



# Parte D · Caza de errores



# Preguntas de reflexión
## 1- ¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?

## 2- ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.



## 3- En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?



## 4- ¿Qué diferencia hay entre nmap mostrando filtered y closed? ¿Qué información le das a un atacante en cada caso?



## 5- Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?


## 6- ¿Por qué se comprueba un fichero con nft -c antes de cargarlo?





