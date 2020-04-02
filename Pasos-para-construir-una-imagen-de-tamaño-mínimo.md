# Pasos para construir una imagen de tamaño mínimo

En este tutorial se explica paso a paso el proceso para crear un sistema operativo de tamaño mínimo que corra sobre una tarjeta ZedBoard. Con el tutorial, se pretende obtener un conocimiento general del uso de la herramienta Petalinux, para crear una imagen de sistema operativo, con la mínima cantidad posible de aplicaciones base. 

Este tutorial supone que todo la creación de la imagen de PetaLinux se realizará siempre en el servidor, miéntras que una vez la imagen esté lista, los archivos generados se pasan a la PC local para ser copiados en la SD y posteriormente iniciar la ZedBoard con esta imagen corriendo sobre ella.

## Requerimientos previos

1. Verificar que PetaLinux esté instalado en el servidor y en caso de no estarlo, descárguelo e instálelo. En el tutorial que se muestra [aquí](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug1144-petalinux-tools-reference-guide.pdf) en la página 13 se muestra como instalar PetaLinux 2018.3, la cual es la versión utilizada en este tutorial.

2. Configure las variables de ambiente de PetaLinux en el servidor, para ello dirijase a la página 16 del tutorial que se muestra [aquí](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug1144-petalinux-tools-reference-guide.pdf). 

3. Para crear las particiones en la SD de forma adecuada se recomienda instalar gparted sobre esta mediante el siguiente comando ```sudo apt-get install gparted```.


## Creación de la imagen de tamaño mínimo


1. Entrar al servidor por medio de la terminal, usando el siguiente comando:
```bash
ssh -X usuario@172.21.16.16
```

2. Cree una carpeta en caso de que no exista llamada PetaLinux_Folder en la raíz de su usuario tal con el siguiente comando:
```bash
mkdir /home/usuario/PetaLinux_Folder
```
Los proyectos de PetaLinux para propositos de orden siempre estarán contenidos dentro de la carpeta PetaLinux_Folder. Además, para cada usuario, solo está permitido crear un único proyecto de PetaLinux debido al espacio en disco que este consume. Desde luego esto solo aplica para proyectos creados dentro del servidor.

3. Ingrese al folder que acaba de crear mediante el comando ```cd  PetaLinux_Folder```.

4. A continuación, se creará un proyecto en blanco de PetaLinux llamado Petalinux_ZedBoard y se indicará al programa *PetaLinux*, la ruta del archivo que contiene los datos específicos de la tarjeta (en este caso la ZedBoard), es decir, el archivo .bsp (*Board Support Package*), utilizando el siguiente código:  
```bash
petalinux-create -t project -s /opt/Petalinux/bsp/avnet-digilent-zedboard-v2018.3-final.bsp -n Petalinux_ZedBoard
```

5. Ejecutar en terminal ```cd Petalinux_ZedBoard``` para navegar a la carpeta, y ejecutar: 
```bash
petalinux-build
``` 
Generalmente, el construir la imagen con el comando anterior toma un tiempo considerable.

6. Ejecutar el siguiente comando:
```bash 
petalinux-package --boot --format BIN --fsbl images/linux/zynq_fsbl.elf --fpga images/linux/system.bit --u-boot --force
```

7. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

8. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:
```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```

9. Ahora vamos a mover el archivo comprimido con los archivo del sistema operativo  dentro de este, hacia la PC local para posteriormente copiar estos en la SD Card. Para copiar el archivo comprimido en su equipo, en caso de que su PC se encuentre conectada a la red local de la Escuela de Ingeniería Electrónica, utilice el siguiente comando: 
```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```
**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/ifconfig.png)

Imagen 1: Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

En caso de que no se encuentre en la red local de la Escuela de Ingeniería Electrónica, la solución más fácil es abrir el explorador web, por ejemplo firefox mediante el comando ```firefox &``` y mediante ya sea, el correo, Dropbox, OneDrive o cualquier otro medio de almacenamiento en la nube, guardar allí el archivo files.tar y posteriormente ingresar al mismo medio en la PC local y descargarlo.

10. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:
```bash
tar -xvf files.tar
```

11. Para realizar la copia de los archivos dentro de la tarjeta SD, primero debemos darle el formato correcto a la tarjeta SD, para ello conecte la tarjeta SD a la PC y abrá gparted mediante el comando:
```bash
sudo gparted
```

12. Con gparted abierto, deberá crear dos particiones dentro de la memoria SD, una partición la cuál vamos a etiquetar como partición ***BOOT*** que deberá tener un tamaño de al menos 1 GB y será de tipo fat32  y a la otra partición la vamos a etiquetar como ***ROOTFS*** a la cual se le asignará el espacio respante y tendrá un formato de ext4. Se recomienda utilizar una SD card de 8GB de tamaño. Para este tutorial dado que la imagen es sumamente pequeña, como se verá en la siguiente imagen, se utilizó una SD card de 4GB. En esta se muestra una captura de pantalla de gparted con ambas particiones creadas en su formato y tamaño adecuado.
![Imagen de gparted donde se muestra como confirar ambas particiones](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/gparted.png)

13. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***. Puede hacerlo realizando un simple copiar y pegar hacia la particiónde ***BOOT***.

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

14. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

15.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

16. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/Puerto.png)

Imagen 2: Puerto serial asignado a *ZedBoard*

17. Utilizar el comando ```sudo minicom -s```.

18.Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. Así mismo asegurese de configurar el puerto serial de la misma forma como se muestra en la página 237 del siguiente [tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug871-vivado-high-level-synthesis-tutorial.pdf). A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom]( https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/menu_minicom.png)

Imagen 3: Menú inicial de minicom

19. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

20. Una vez el puerto este listo, reinicie la ZedBoard y al finalizar podrá observar el siguiente mensaje que indica el sistema operativo inició correctamente:
![First Boot Petalinux on ZedBoard]( https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/First_Boot_PetaLinux.png)

21. A continuación, se le solicitará un usuario y una contraseña, introduzca como usuario y contraseña lo siguiente.
  **Usuario**: root
  **Contraseña**: root

Al realizar el procedimiento anterior, se despliega el *prompt* asignado al sistema operativo que hemos creado, dando por finalizada la creación de una imagen de tamaño mínimo.