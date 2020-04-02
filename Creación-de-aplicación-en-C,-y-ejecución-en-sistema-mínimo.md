# Pasos para crear una aplicación en C, y ejecutarla en el sistema previamente creado

Este tutorial supone  los siguientes aspectos:

1. Ya se relizó el primer tutorial localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo)

2. La persona se encuentra conectada al servidor de la Escuela de Ingeniería Electrónica.

3. Ya se setearon las variables de ambiente de PetaLinux.

4. Se encuentra dentro de la carpeta /home/usuario/PetaLinux_Folder/Petalinux_ZedBoard

***Nota:*** En caso de no haber realizado alguno de los siguientes pasos, observe nuevamente el tutorial [anterior](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo).

A continuación, se muestran los pasos a seguir para crear una aplicación y enlazarla al sistema operativo mínimo creado. Se partirá del proyecto desarrollado en el tutorial [anterior](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo) y se modificará, para crear una aplicación en C la cuál se empotrará en el sistema operativo, se compilará de forma cruzada y finalmente se ejecutará en la nueva imagen del sistema operativo:

1. Ubicado en la carpeta del proyecto anterior, se utiliza el siguiente comando, que permite crear una aplicación para el sistema: 
```bash
petalinux-create -t apps -n helloworld --enable
```
2. Después de finalizar el proceso de creación de la aplicación, utilizar el siguiente comando para ingresar al menú de configuración: 
```bash
petalinux-config -c rootfs
```
Al terminar el proceso, se despliega el siguiente menú de configuración:  

![Rootfs](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/menu_rootfs.png)  

Imagen 1: Menú de configuración

3. Al ingresar a la interfaz del menú, se debe seleccionar la opción **apps** y después en la sección **helloworld** resultando en la siguiente pantalla:

![active_app](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/active_app.png)

Imagen 2: Menú de activación de la aplicación

4. Se debe confirmar que el asterisco (*) de habilitación esté asociado a la aplicación *helloworld* que hemos creado, y navegar hasta el botón de **Save** y confirmar las rutas específicadas por el programa para guardar las configuraciones. Al finalizar el guardado, se debe navegar a la opción **Exit**.

5. Después de activar la aplicación, se debe acceder a la siguiente ruta: ```Petalinux_ZedBoard/project-spec/meta-user/recipes-apps/helloworld/files/``` y editar el archivo llamado "*helloworld.c*", utilizando el editor de texto de su preferencia. Se adjunta el código para utilizar el editor *gedit*, en la mayoría de distribuciones Linux.

```bash
gedit helloworld.c
```
6. Reemplace el código predeterminado en el archivo abierto, por el siguiente código:

```C
#include <stdio.h>
#include <math.h>
int main(int argc,char **argv)
{
	float index=3;
	float base=10;
	float answ=sqrt(pow(base,index));
	printf("answer: %f\n",answ);
        printf("Hello World!\n");

	return 0;
}
```
7. Después de guardar la modificación anterior, en la misma ruta, abra el archivo Makefile, con el código:

```bash
gedit Makefile
```
Y reemplace el texto en el archivo, con el siguiente:

```bash
APP = helloworld

# add any other object files to this list below
APP_OBJS = helloworld.o

all: build

build: $(APP)

clean:
	-rm -f $(APP) *.elf *.gdb *.o

$(APP): $(APP_OBJS)
	$(CC) $(LDFLAGS) -o $@ $(APP_OBJS) $(LDLIBS) -lm
```

**A partir del siguiente paso, se realiza la construcción de la imagen, como en el tutorial de la creación del sistema mínimo**

8. Dirijase nuevamente a la ruta base del proyecto con el comando:
```bash
cd /Documents/PetaLinux_Folder/Petalinux_ZedBoard
``` 

9. Para iniciar la construcción primero se ejecuta el siguiente comando, el cual construirá la aplicación y la instará en el filesystem del sistema objetivo, en este caso la ZedBoard.
```bash
petalinux-build -c helloworld
```

10. Posteriormente ejecute el siguiente comando, se reconstruirá la imagen booteable del sistema y actualizará la imagen del sistema objetivo.
```bash
petalinux-build -c rootfs
```

***Nota:*** El paso 9 y 10 pueden reemplazarse ambos, mediante la ejecución del siguiente comando, el cual realiza automáticamente ambos pasos. Aplicando éste, no es necesario ejecutar los comandos del paso 9 y 10.
```bash
petalinux-build 
```

11. Ejecutar el siguiente comando:
```bash
petalinux-package --boot --format BIN --fsbl images/linux/zynq\_fsbl.elf --fpga images/linux/system.bit --u-boot --force
```
12. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

13. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:
```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```
14. Ahora vamos a mover el archivo comprimido con los archivo del sistema operativo  dentro de este, hacia la PC local para posteriormente copiar estos en la SD Card. Para copiar el archivo comprimido en su equipo, en caso de que su PC se encuentre conectada a la red local de la Escuela de Ingeniería Electrónica, utilice el siguiente comando: 
```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```
**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/ifconfig.png)

Imagen 1: Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

En caso de que no se encuentre en la red local de la Escuela de Ingeniería Electrónica, la solución más fácil es abrir el explorador web, por ejemplo firefox mediante el comando ```firefox &``` y mediante ya sea, el correo, Dropbox, OneDrive o cualquier otro medio de almacenamiento en la nube, guardar allí el archivo files.tar y posteriormente ingresar al mismo medio en la PC local y descargarlo.

15. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:
```bash
tar -xvf files.tar
```

16. Para realizar la copia de los archivos dentro de la tarjeta SD, primero debemos darle el formato correcto a la tarjeta SD, para ello conecte la tarjeta SD a la PC y abrá gparted mediante el comando:
```bash
sudo gparted
```

17. Con gparted abierto, deberá crear dos particiones dentro de la memoria SD, una partición la cuál vamos a etiquetar como partición ***BOOT*** que deberá tener un tamaño de al menos 1 GB y será de tipo fat32  y a la otra partición la vamos a etiquetar como ***ROOTFS*** a la cual se le asignará el espacio respante y tendrá un formato de ext4. Se recomienda utilizar una SD card de 8GB de tamaño. Para este tutorial dado que la imagen es sumamente pequeña, como se verá en la siguiente imagen, se utilizó una SD card de 4GB. En esta se muestra una captura de pantalla de gparted con ambas particiones creadas en su formato y tamaño adecuado.
![Imagen de gparted donde se muestra como confirar ambas particiones](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/gparted.png)

18. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***. Puede hacerlo realizando un simple copiar y pegar hacia la particiónde ***BOOT***.

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

19. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

20.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

21. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/Puerto.png)

Imagen 2: Puerto serial asignado a *ZedBoard*

22. Utilizar el comando ```sudo minicom -s```.

23.Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. Así mismo asegurese de configurar el puerto serial de la misma forma como se muestra en la página 237 del siguiente [tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug871-vivado-high-level-synthesis-tutorial.pdf). A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom]( https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/menu_minicom.png)

Imagen 3: Menú inicial de minicom

24. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

25. Una vez el puerto este listo, reinicie la ZedBoard y al finalizar podrá observar el siguiente mensaje que indica el sistema operativo inició correctamente:
![First Boot Petalinux on ZedBoard]( https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/First_Boot_PetaLinux.png)

26. A continuación, se le solicitará un usuario y una contraseña, introduzca como usuario y contraseña lo siguiente.
  **Usuario**: root
  **Contraseña**: root

Al realizar el procedimiento anterior, se despliega el *prompt* asignado al sistema operativo que hemos creado, dando por finalizada la creación de una imagen de tamaño mínimo.

27. Ejecutar el siguiente comando: ```helloworld```. Si el procedimiento fue correcto, se desplegará un mensaje con el resultado de la operación ejecutada por el programa, el cual es: 31,622776, como se muestra en la figura.
![First Boot Petalinux on ZedBoard]( https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/PrimerAppPetalinux.png)

