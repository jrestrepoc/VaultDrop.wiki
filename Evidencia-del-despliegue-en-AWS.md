VaultDrop se desplegó en EC2 de AWS Academy con Docker Compose. Nginx recibe el tráfico público en el puerto 80 y lo dirige a Django o al catálogo Flask. PostgreSQL, Redis y el worker Celery forman parte del mismo despliegue.

- [Aplicación en AWS](http://3.217.19.101/)
- [Catálogo público en JSON](http://3.217.19.101/api/v2/catalogo/)
- [Rama main](https://github.com/jrestrepoc/VaultDrop/tree/main)
- [Instrucciones de despliegue](Docker-y-despliegue-en-AWS)

## Portada

![Portada de VaultDrop en la IP elástica](https://raw.githubusercontent.com/jrestrepoc/VaultDrop/main/docs/evidencia/01-portada.jpg)

## Apertura de demostración

La API devuelve un ítem, su rareza y la URL de su imagen. Después de capturar esta prueba, el [PR 52](https://github.com/jrestrepoc/VaultDrop/pull/52) corrigió la generación de claves para abrir cajas por HTTP. En EC2 se verificó una apertura con HTTP 201 y un solo débito virtual al repetir la misma solicitud.

![Respuesta HTTP 200 de la apertura de demostración](https://raw.githubusercontent.com/jrestrepoc/VaultDrop/main/docs/evidencia/02-apertura.jpg)

## Catálogo público

La ruta `GET /api/v2/catalogo/` devuelve las cajas, sus ítems y sus probabilidades sin autenticación.

![Catálogo público de VaultDrop en JSON](https://raw.githubusercontent.com/jrestrepoc/VaultDrop/main/docs/evidencia/03-catalogo.jpg)

## Reto de pinyin

La integración se comprobó en ambos sentidos. El equipo HanZi Mentor confirmó que puede mostrar las cajas desde el catálogo público de VaultDrop. En la EC2 de VaultDrop, el reto cargó un carácter de HanZi Mentor con cuatro opciones y mostró «¡Correcto! wǔ» al elegir la lectura de 五.

La captura siguiente documenta el aviso de respaldo que se muestra si el servicio aliado deja de responder.

![Reto de pinyin con el aviso de respaldo](https://raw.githubusercontent.com/jrestrepoc/VaultDrop/main/docs/evidencia/04-reto-pinyin.jpg)
