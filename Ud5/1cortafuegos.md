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
📌 sudo nft add rule inet practica input ip saddr 203.0.113.50 accept
📌 sudo nft add rule inet practica input icmp type echo-request accept
📌 sudo nft add rule inet practica input udp dport 1194 accept 
```

## A.3 Comprobar desde cliente

| Prueba	| Resultado esperado	| Resultado obtenido |
|---------|---------------------|--------------------|
| ping | 
| ssh (22) | 
| puerto 80 | 


Pega la salida de nmap y explica con tus palabras qué significa filtered.
