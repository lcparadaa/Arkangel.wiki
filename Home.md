### Welcome to:


![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/5/25497832/1.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T060957Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=0d012d710d87dc69f124fdf2e411a5e311846ae7034bd55d2f6b114ab120e44c)

Sistema de monitoreo y entretenimiento infantil

Arkangel es un sistema de monitoreo que permite un registro fotográfico de su bebé en tiempo a real dado su sistema de comunicación mediante Wi-Fi. Al tiempo que le transmite una atm+osfera de tranquilidad dado su temáttica de campo y animales. 

### Sistema de monitoreo para bebés:
***

Prototipo físico:

![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/14/25498503/1.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T062532Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=5302abc1610f53179146099a5bf28a0fd32ea37dc4d6efa54690cd5bfbf3be9f)



### Componentes básicos del proyecto:
***
Partes con las que cuenta el Robot:
* Tarjeta STAMP i.MX283: Procesador i.MX283, SAM3S, Spartan-6
* Módulo Wi-Fi para comunicación y envío de archivos
* Módulo cámara: C170

![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/15/25512492/1.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T123719Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=dbb661d66408aa241109cde71dc8a325c11ceeaec6c334ee7b62530bf1502afa)

### Cámara:

***

El principal periférico del sistema Arkangel, es la cámara y su software asociado, ya que se busca por medio de la caracterización de ciertos movimientos, determinar el estado del infante en su cuna. Para esto se tomó la decisión de utilizar de manera inicial la cámara Play Station 3 Eye, que cuenta con un sensor óptico OV7720 y a su vez. 

![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/6/25508852/1.jpg?X-Amz-Expires=14400&X-Amz-Date=20180608T131348Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=8b8257de81151786e21cca52907427193ac17a7a423238f160b268c73fc944f5)


Adicional a esto, los programas usados para la captura de la foto fueron Fswebcam, Streamer y V4L2grab.

El trabajo con dicho dispositivo desde en el comienzo no fue el esperado, ya que en primer lugar se trataba de un driver bastante viejo (OV534), el cual nos presentaba de manera persistente que existía un error de protocolo asociado al puerto USB, problema que hasta la fecha no pudimos resolver en nuestros múltiples intentos.

![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/7/25509066/1.png?X-Amz-Expires=14400&X-Amz-Date=20180608T132504Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=87b559bba32187149f3300296aa2a8f59746e28f1099da5cfabfe6cf1d31258e)
 

Con el objetivo de ver si con un driver más genérico se pudiese tomar la foto sin tener el inconveniente encontrado con el dispositivo ya mencionado, se tomó la decisión de probar con otra cámara y en este caso fue la Genius Webcam 310.

![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/8/25509288/1.jpg?X-Amz-Expires=14400&X-Amz-Date=20180608T132634Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=b35c6f665ea7b8b328b1e5c28115eb018424d45f79c00e4d9166fbd6adc4ad7b)


En este caso, el driver que se usa para esta cámara es el UVC (USB Video Class), siendo uno de los controladores más comunes y si bien no ocurrió el inconveniente que encontramos con la PS3 Eye, se encontró de nuevo un problema con respecto al puerto USB (o a su controlador) ya que se arroja un reporte de que el almacenamiento está lleno y esto se debe según varias fuentes en internet, a la configuración del ancho de banda por el cual se trasmiten los datos en el USB.
!(img width="300" height="400" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94981139")
  

Se buscó también trabajar con otra cámara la cual trabajaba con el UVC, un modelo genérico llamado Ecotec USB 2.0, con la cual no se tuvo ninguno de los dos errores anteriores pero surgió uno al momento de realizar su configuración por medio de la herramienta ffprobe, la cual fue instalada vía buildroot desde el paquete ffmpeg, se trató en si de que el formato de salida de la imagen (YUYU) no acepta la configuración y nunca termina el proceso, terminando así el tiempo de espera de la captura de frames. 

  ![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/10/25511832/1.png?X-Amz-Expires=14400&X-Amz-Date=20180608T133239Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=4f35602216391e5ec97f9577cedb9a4f76f631de65512f9ae76621cbb33a8daa)

Luego de esta experiencia con las otras cámaras, decidimos probar una que trabajara con el formato de salida mpeg y dependiese directamente del controlador UVC, así que usamos la Logitech C170 con dicho fin, usando la configuración por medio de ffprobe y fswebcam, se pudo generar una foto con resolución de 160x120.

![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/11/25512460/1.jpg?X-Amz-Expires=14400&X-Amz-Date=20180608T133343Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=d947d5a42d4951d0730bff77a20d712c71ba54466d40db61b8eb58d810f6da73)
  

**¿Cómo tomar una foto?**

1. Se realiza la conexión física de la cámara en uno de los puertos USB de la placa.
2. Se configura la cámara en cuanto a formato de salida y resolución:
`ffprobe  -f v4l2 -i mjpeg -r 160x120 -d /dev/video0`
3. Se ordena la toma de la foto por medio del software de captura:
`fswebcam -d /dev/video0 -r 160x120 img.jpg`

![](https://writelatex.s3.amazonaws.com/dckwrkvmdwcd/uploads/12/25512738/1.jpeg?X-Amz-Expires=14400&X-Amz-Date=20180608T133407Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=e314087cdb0a20cad52fbf74bb3b4cb81051e0522a04e780ff6f3f8a75abf772)

Comunicación Wi-Fi

***

### * Comunicación Servidor-cliente: 


Para comunicar la tarjeta con el computador, se hace un sistema servidor-cliente, en el cual es necesario que ambos dispositivos estén conectados a la misma red. 

Principio de funcionamiento:

![](http://3.bp.blogspot.com/-f10YeQOkz6I/VLWijSw4ryI/AAAAAAAAFJA/EvlMyrzqoUg/s1600/client-server.png)[]

Aunque en el diagrama anterior se ve un proceso bilateral, en este caso, el envío de la imagen solo se hará del servidor al cliente. 

Diagrama de bloques: 

![](http://3.bp.blogspot.com/-VOuAom07Ebs/VLXsH8E4wkI/AAAAAAAAFJQ/Jo8mwK_R6tM/s1600/socket.gif)[]

### * Web Server:

La intención era obtener información con la aplicación, haciendo uso de un servidor web. 

Interfaz gráfica de la aplicación:

Home:

![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/16/25513170/2.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T125249Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=47f6906e04191b672f464c1f838dcf1d784e0a8075b4b2056f752d2a23a1b4f0)

Botón de captura:

![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/16/25513170/3.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T125346Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=62af1101980ddec0d3da69a7dcfdce90cb8956846d5343a298afda943585705c)

Visualización de imagen:

![](https://writelatex.s3.amazonaws.com/qmvcvrbbmtnn/uploads/16/25513170/1.PNG?X-Amz-Expires=14400&X-Amz-Date=20180608T125415Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180608/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=e56bb66e1fc12bb142f93078c6f61c62c3c0d2b23d0d5a45c6c000d60bc6f19e)


***

### Explicación de código

En el código de "_servidor2.py_" se muestra la implementación de sockets para establecer un servidor en el puerto **8081**.
Posteriormente se observa un bucle infinito en donde se ejecutan las acciones requeridas por el usuario, dependiendo del valor de la variable _orden_, el cual puede tomar el valor de **1** o **2**. Dicho valor se asigna por medio de un socket _cliente_.

En caso de que el usuario de la orden de valor **1**, se recibe una cadena de caracteres con las fecha y la hora actuales del lugar donde se encuentre el usuario y se asigna a la variable _ahora_.

Posteriormente, por medio de ordenes del sistema, se copia y se cambia el nombre de la fotografía tomada por la cámara por la fecha y la hora recibidas.

Luego de ésto, se realiza el proceso de enviar al _cliente_ la fotografía con el nuevo nombre, por medio del socket en lineas de 512 bits.

luego de haber enviado el archivo personalizado, implementando de nuevo ordenes del sistema se elimina dicha fotografía del almacenamiento de la tarjeta, se espera dos segundos y se cierra la comunicación con el cliente.

En caso de que el valor de la orden ingresada sea **2**, se interpreta que el usuario no desea tomar más fotografías y simplemente se cierra la comunicación con el cliente.

 
![](https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94997364)


Para el socket elaborado  para el cliente se establece en el siguiente código. Allí se establece una conexión en el puerto habilitado por el _servidor_, **8081**, y la IP donde se encuentra ejecutando el servidor, que en este caso es la tarjeta, **192.168.43.90**.

Posteriormente se inicia un bucle infinito en donde se le pide al usuario ingresar el valor de la orden, respecto a lo que desee hacer. Luego de obtener el valor de la orden, éste se envía al servidor por medio del socket y luego se castea a un tipo de variable entera, para ser comparada únicamente.

En caso de que la orden sea de valor **1**, el programa asigna el valor de la fecha y la hora actual a una variable llamada _ahora_, cuyo formato es, _día_, _mes_, _año_, _hora_, _minuto_ y _segundo_.

Posteriormente se realiza el proceso de escritura del archivo recibido del servidor, en este caso la tarjeta, de donde se reciben tramas de 512 bits. Al realizar la escritura completa se cierra el flujo _fp_.

Posteriormente se crea una variable tipo _Image_ para que la fotografía tomada sea visualizada inmediatamente después de la transferencia.

En caso de que la orden sea de valor **2**, se interpreta que el usuario no desea tomar más fotografías y cierra la comunicación con el servidor.

![](https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94997113)