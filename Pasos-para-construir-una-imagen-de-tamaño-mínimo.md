# Pasos para construir una imagen de tamaño mínimo

En este tutorial se explica paso a paso el proceso para crear un sistema operativo de tamaño mínimo que corra sobre una tarjeta ZedBoard. Con el tutorial, se pretende obtener un conocimiento general del uso de la herramienta Petalinux, para crear una imagen de sistema operativo, con la mínima cantidad posible de aplicaciones base.

1. Entrar al servidor por medio de la terminal, usando el siguiente comando
```bash
ssh -X usuario@172.21.16.16
```
2. Entrar en la carpeta *Documents*. Todo usuario tiene una carpeta *Documents*, que es pública, mediante el comando ```cd Documents```.

3. Utilizando el comando ```ls``` , podrá observar dos carpetas que contienen los proyectos:  

     a)PetaLinux_Folder  

     b)Vivado_Folder  

Los proyectos de PetaLinux, van en la carpeta PetaLinux_Folder. 

Los proyectos de Vivado, van en la carpeta Vivado_Folder. 

Dentro de cada carpeta solo puede haber un proyecto creado por usuario.

4. A continuación, se indicará al programa *PetaLinux*, la ruta del archivo que contiene los datos específicos de la tarjeta, es decir, el archivo .bsp (*Board Support Package*), utilizando el siguiente código:  
```bash
petalinux-create -t project -s /opt/Petalinux/bsp/avnet-digilent-zedboard-v2016.4-final1.bsp -n Petalinux1
```
5. Ejecutar en terminal ```cd Petalinux1``` para navegar a la carpeta, y ejecutar: 
```bash
petalinux-build
``` 
Generalmente, el construir la imagen con el comando anterior toma un tiempo considerable.

6. Ejecutar el siguiente comando:
```bash
petalinux-package --boot --format BIN --fsbl images/linux/zynq_fsbl.elf --fpga images/linux/download.bit --u-boot --force
```
7. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

8. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:
```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```
9. Para copiar el archivo comprimido en su equipo, utilice el siguiente comando: 
```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```
**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/ifconfig.png)

Imagen 1: Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

10. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:
```bash
tar -xvf files.tar
```
11. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

12. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

13.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

14. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Puerto.png)

Imagen 2: Puerto serial asignado a *ZedBoard*

15. Utilizar el comando ```sudo minicom -s```.

16.Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom]( https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_minicom.png)

Imagen 3: Menú inicial de minicom

17. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

18. A continuación, se presenta un mensaje, y al presionar **Enter** aparece un usuario llamado *Zynq*. Bajo el usuario, se ejecuta el comando ```boot```, y se utilizan las siguientes credenciales de inicio de sesión: 
  **Usuario**: root
  **Contraseña**: root

Al realizar el procedimiento anterior, se despliega el *prompt* asignado al sistema operativo que hemos creado, dando por finalizada la creación de una imagen de tamaño mínimo.