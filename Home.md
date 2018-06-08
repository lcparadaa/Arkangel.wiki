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

<p align="center">
  <img width="300" height="300" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94978485">
</p>

Adicional a esto, los programas usados para la captura de la foto fueron Fswebcam, Streamer y V4L2grab.

El trabajo con dicho dispositivo desde en el comienzo no fue el esperado, ya que en primer lugar se trataba de un driver bastante viejo (OV534), el cual nos presentaba de manera persistente que existía un error de protocolo asociado al puerto USB, problema que hasta la fecha no pudimos resolver en nuestros múltiples intentos.

<p align="center">
  <img width="300" height="200" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94979104">
</p>

Con el objetivo de ver si con un driver más genérico se pudiese tomar la foto sin tener el inconveniente encontrado con el dispositivo ya mencionado, se tomó la decisión de probar con otra cámara y en este caso fue la Genius Webcam 310.

<p align="center">
  <img width="300" height="300" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94980080">
</p>

En este caso, el driver que se usa para esta cámara es el UVC (USB Video Class), siendo uno de los controladores más comunes y si bien no ocurrió el inconveniente que encontramos con la PS3 Eye, se encontró de nuevo un problema con respecto al puerto USB (o a su controlador) ya que se arroja un reporte de que el almacenamiento está lleno y esto se debe según varias fuentes en internet, a la configuración del ancho de banda por el cual se trasmiten los datos en el USB.
<p align="center">
  <img width="300" height="400" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94981139">
</p>
Se buscó también trabajar con otra cámara la cual trabajaba con el UVC, un modelo genérico llamado Ecotec USB 2.0, con la cual no se tuvo ninguno de los dos errores anteriores pero surgió uno al momento de realizar su configuración por medio de la herramienta ffprobe, la cual fue instalada vía buildroot desde el paquete ffmpeg, se trató en si de que el formato de salida de la imagen (YUYU) no acepta la configuración y nunca termina el proceso, terminando así el tiempo de espera de la captura de frames. 
<p align="center">
  <img width="350" height="250" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94988973">
</p>
Luego de esta experiencia con las otras cámaras, decidimos probar una que trabajara con el formato de salida mpeg y dependiese directamente del controlador UVC, así que usamos la Logitech C170 con dicho fin, usando la configuración por medio de ffprobe y fswebcam, se pudo generar una foto con resolución de 160x120.
<p align="center">
  <img width="300" height="300" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94990532">
</p>

**¿Cómo tomar una foto?**

1. Se realiza la conexión física de la cámara en uno de los puertos USB de la placa.
2. Se configura la cámara en cuanto a formato de salida y resolución:
`ffprobe  -f v4l2 -i mjpeg -r 160x120 -d /dev/video0`
3. Se ordena la toma de la foto por medio del software de captura:
`fswebcam -d /dev/video0 -r 160x120 img.jpg`

<p align="center">
  <img width="160" height="120" src="https://www.overleaf.com/docs/16859799hhqcqyssmwfq/atts/94991453">
</p>




