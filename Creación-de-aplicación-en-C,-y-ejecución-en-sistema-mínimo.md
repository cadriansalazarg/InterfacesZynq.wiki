# Pasos para crear una aplicación en C, y ejecutarla en el sistema previamente creado

A continuación, se muestran los pasos a seguir para crear una aplicación y enlazarla al sistema operativo mínimo creado. Los pasos a seguir son:

**(Si ya se encuentra en una conexión activa con el servidor, omitir pasos desde el 1 al 3)**

1. Entrar al servidor por medio de la terminal, usando el siguiente comando
```bash
ssh -X usuario@172.21.16.16
```
2. Entrar en la carpeta *Documents*. Todo usuario tiene una carpeta *Documents*, que es pública, mediante el comando ```cd Documents```.

3. Utilizando el comando ```ls``` , podrá observar dos carpetas que contienen los proyectos:  

     a)PetaLinux_Folder  

     b)Vivado_Folder  

  Los proyectos de PetaLinux, van en la carpeta PetaLinux_Folder. Los proyectos de Vivado, van en la carpeta Vivado_Folder. Dentro de cada carpeta solo puede haber un proyecto creado por usuario.

4. Al seguir el tutorial de la creación de un proyecto en PetaLinux, se alcanzó el límite de proyectos por usuario, por lo que se tomará provecho del proyecto creado anteriormente. Se debe navegar a la carpeta del proyecto creado, con el comando ```cd /Documents/PetaLinux_Folder/Petalinux1/```. Muy importante, el directorio Petalinux1 es un proyecto de PetaLinux, sino esta creado, deberá crear uno ```petalinux-create -t project -s <path-to-bsp>```

5. Ubicado en la carpeta del proyecto anterior, se utiliza el siguiente comando, que permite crear una aplicación para el sistema: 
```bash
petalinux-create -t apps -n helloworld --enable
```
6. Después de finalizar el proceso de creación de la aplicación, utilizar el siguiente comando para ingresar al menú de configuración: 
```bash
petalinux-config -c rootfs
```
Al terminar el proceso, se despliega el siguiente menú de configuración:  

![Rootfs](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_rootfs.png)  

Imagen 1: Menú de configuración

7. Al ingresar a la interfaz del menú, se debe seleccionar la opción **apps** y después en la sección **helloworld** resultando en la siguiente pantalla:

![active_app](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/active_app.png)

Imagen 2: Menú de activación de la aplicación

8. Se debe confirmar que el asterisco (*) de habilitación esté asociado a la aplicación *helloworld* que hemos creado, y navegar hasta el botón de **Save** y confirmar las rutas específicadas por el programa para guardar las configuraciones. Al finalizar el guardado, se debe navegar a la opción **Exit**.

9. Después de activar la aplicación, se debe acceder a la siguiente ruta: ```Petalinux1/project-spec/meta-user/recipes-apps/helloworld/helloworld/``` y editar el archivo llamado "*helloworld.c*", utilizando el editor de texto de su preferencia. Se adjunta el código para utilizar el editor *gedit*, en la mayoría de distribuciones Linux.

```bash
gedit helloworld.c
```
10. Reemplace el código predeterminado en el archivo abierto, por el siguiente código:

```C
#include <stdio.h>
#include <math.h>
int main(int argc,char **argv)
{
	float index=3;
	float base=10;
	float answ=sqrt(pow(base,index));
	printf("answer: %f\n",answ);

	return 0;
}
```
11. Después de guardar la modificación anterior, en la misma ruta, abra el archivo Makefile, con el código:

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

12. Ejecutar en terminal ```cd /Documents/PetaLinux_Folder/Petalinux1``` para navegar a la carpeta, y ejecutar dentro de la carpeta ```petalinux-build```. Generalmente, el construir la imagen con el comando anterior toma un tiempo considerable.

13. Ejecutar el siguiente comando:
```bash
petalinux-package --boot --format BIN --fsbl images/linux/zynq\_fsbl.elf --fpga images/linux/download.bit --u-boot --force
```
14. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

15. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:
```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```
16. Para copiar el archivo comprimido en su equipo, utilice el siguiente comando: 
```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```
**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/ifconfig.png)

Imagen 3: Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

17. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio\_destino```, y descomprimir los archivos con el comando:
```bash
tar -xvf files.tar
```
18. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD contenedora de los archivos del sistema operativo. Los archivos deberán copiarse en la partición de BOOT. 

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe realizar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

19. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

20.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

21. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Puerto.png)

Imagen 4: Puerto serial asignado a la *ZedBoard*

22. Utilizar el comando ```sudo minicom -s```.

23.Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto\_de\_tarjeta```. A continuación, se muestra una imagen del menú inicial de *minicom*. Debera adicionalmente cambiar sin control de flujo de hardware y software, es decir cambiarlo a No.

![minicom]( https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_minicom.png)

Imagen 5: Menú inicial de minicom

24. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

25. A continuación, se presenta un mensaje, y al presionar **Enter** aparece un usuario llamado *Zynq*. Bajo el usuario, se ejecuta el comando ```boot```, y se utilizan las siguientes credenciales de inicio de sesión: 
  **Usuario**: root
  **Contraseña**: root

Al realizar el procedimiento anterior, se despliega el *prompt* asignado al sistema operativo que hemos creado, dando por finalizada la creación de una imagen de tamaño mínimo.

26. Ejecutar el siguiente comando: ```helloworld```. Si el procedimiento fue correcto, se desplegará un mensaje con el resultado de la operación ejecutada por el programa, el cual es: 31,622776.







