## Descripción

Este tutorial describe como utilizar el AXI DMA manejado desde PetaLinux. Para ello se utiliza el driver del DMA elaborado [aquí](https://github.com/ikwzm/udmabuf). Así, primero se muestra todos los pasos para integrar dicho driver dentro de PetaLinux y después se crea una aplicación en C, la cual utiliza este driver, para comunicarse con el AXI DMA. 

En cuanto al hardware, se utilizó como plantilla el proyecto de Vivado que se muestra en el [enlace](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA). De esta forma, utilizando el AXI DMA y un FIFO, se construyó un LoopBack como el que se muestra en la figura.

![Loopback utilizando una IP de XIlinx de FIFO donde se realizand transferencias desde y hacia el Zynq mediante el uso del DMA](https://raw.githubusercontent.com/cadriansalazarg/InterfacesZynq/master/Loop_Back_FIFO_DMA/Picture/LoopBack_AXI4_Stream_Data_FIFO.png)

En cuanto a la aplicación en elaborada en C, se contruyó una aplicación en la cual se realiza el envio de 512 elementos de 32 bits, particionados en dos transferencias. Primero se envían 256 elementos de 32 bits, luego se reciben estos 256 elementos y se realiza una nueva transferencia de otros 256 elementos de 32 bits casa uno, y se reciben estos nuevamente. Finalmente para validar el funcionamiento, se imprimen en la consola estos 512 elementos, tanto, los enviados como los recibidos. Además, se realiza una medición del tiempo de toda la transacción total, y así conocer, el tiempo de duración de la transferencia.

## Requisitos previos:

1. Ya se relizó el primer tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo)

2. Ya se realizó el segundo tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Creaci%C3%B3n-de-aplicaci%C3%B3n-en-C,-y-ejecuci%C3%B3n-en-sistema-m%C3%ADnimo)

2. La persona se encuentra conectada al servidor de la Escuela de Ingeniería Electrónica.

3. Se realizó *en el servidor* la creación del proyecto en Vivado y se generó su respectivo bitstream. Además se esportó el hardware incluyendo el bitstream. Los pasos a seguir de forma detallada se muestran  [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA)

4. Ya se setearon las variables de ambiente de PetaLinux.

5. Se encuentra dentro de la carpeta /home/usuario/PetaLinux_Folder

## Creando el proyecto de PetaLinux e integrando la implementación del Hardware

### Creando el proyecto:

En buena teoría, con el hardware exportado podríamos correrlo en _Baremetal_ en la ZedBoard usando el Xilinx SDK, tal y como se realiza en la guía presente dentro de la siguiente [carpeta](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA). Sin embargo, es hora de entrar a las grandes ligas y usarlo en PetaLinux. 

1. Creamos un nuevo proyecto de PetaLinux, en este caso, se llamará Petalinux_ZedBoard y usaremos la plantilla bsp Zynq, compatible con la ZedBoard:

````bash
petalinux-create -t project -s /home/csalazar/PetaLinux_bsp/avnet-digilent-zedboard-v2018.3-final.bsp -n Petalinux_ZedBoard
````

2. Ingrese a la carpeta del nuevo proyecto creado.
```
cd Petalinux_ZedBoard
```

### Configurando el dispositivo:

1. Para iniciar con el proceso de incorporación del hardware producido en el apartado anterior, debemos vincularlo mediante el siguiente comando:

``` bash
petalinux-config --get-hw-description=/RutaAlProyecto/NombreDelProyecto/NombreDelProyecto.sdk/
```

Esto abrirá una ventana para configurar los argumentos de booteo. Tal y como se oberva en la figura:

![Ventana de conguración de los argumentos de booteo en PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/Imagen_Configurar_Hardware_ZedBoard_AXILite.png)
Figura 5 - Ventana inicial de la configuración de Bootargs.

Una vez allí adentro vamos a realizar los siguientes pasos:

   a. Seleccione la opción ***DTG Settings***.

   b.  Una vez allí adentro, seleccioné la opción ***Kernel Bootargs***.

   c. Deshabilitar (pulsando "N") la opción de _Generate Boot Args Automatically_

   d. Seleccionar _User Set Kernel Bootargs_.

   e. En el espacio que se abrirá, escribir:

````
console=ttyPS0,115200 earlyprintk uio_pdrv_genirq.of_id=generic-uio
````
Lo resultante deberá quedar como la siguiente imagen:

![Ventana de configuración deseada](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/Bootargs_TUT1LL.png)

Figura 5 - Configuración de Bootargs deseada.

Después de eso, seleccionar _Save_ y luego salir usando _Exit_.

2. Se compila el árbol de dispositivos (device tree). Esto ayudará a que el Petalinux defina el dispositivo que usaremos (uio0), usando:

````
petalinux-config -c device-tree
````
Este comando crea nuevos archivos de configuración, que necesitamos tener en consideración para los siguientes pasos. Estos archivos son creados en la ruta relativa al root del proyecto:

````
components/plnx_workspace/device-tree/device-tree/
````
De los archivos internos, nos interesa el archivo nombrado como ***pl.dtsi***.

3. Copiamos el contenido del archivo del ***pl.dtsi*** con su editor de preferencia y, luego, lo copiamos ***al final del archivo*** _project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi_. Además, realizamos los siguientes cambios:

3.1. Eliminar la línea que se observa de la siguiente forma ```/ {``.

3.2. Sustituir la declaración ```amba_pl: amba_pl``` por     ```&amba_pl```.

3.3. Borrar la declaración ```axi_dma_0: ``` de la línea posterior a ```ranges ;```.

3.4. Reemplazar la línea  ```interrupts = <0 29 4 0 30 4>;``` por ```interrupts = <0 30 4>;```, ya que solo usaremos la interrupción del device hacia la memoria. 

3.5. Reemplazar ```compatible = "xlnx,axi-dma-7.1", "xlnx,axi-dma-1.00.a";```  por ```compatible = "generic-uio";```.


3.6. Borrar el último paréntesis que contenía le archivo ```};```.

3.7. Borrar el texto comentado.

3.8. Reparar el identado del código ya que cambió con la eliminación del primer paréntesis.

3.9. Agregamos el driver del dma y reservamos la memoria que utilizaremos para las transferencias de memoria del DMA. Modifique la línea que se ve de la siguiente forma:
```
/include/ "system-conf.dtsi"
/ {
};
```
por la siguiente línea:
```
/include/ "system-conf.dtsi"
/ {
	reserved-memory {
		#address-cells = <1>;
		#size-cells = <1>;
		ranges;
		image_buf0: image_buf0@0 {
			compatible = "shared-dma-pool";
			reusable;
			reg = <0x18000000 0x00800000>; 
			label = "image_buf0";
		};
	};
	udmabuf0@0x00 {
		compatible = "ikwzm,udmabuf-0.10.a";
		device-name = "udmabuf0";
		size = <0x00800000>;
		memory-region = <&image_buf0>;
	};
};
```
Con respecto a la memoria reservada que estamos colocando aquí, de nuevo, esta será con el objetivo de que el S.O nos reserve este espacio, para que nosotros lo podamos usar libremente para colocar tanto los datos que vamos a transferir vía DMA, como para recibirlos y de esta forma nos aseguramos que el O.S no accederá a esta región de memoria. El argumento ```reg = <0x18000000 0x00800000>;``` especifica, la dirección base que vamos a reservar y el tamaño. Asímismo, para el driver del DMA, es de importancia el tamaño de este, el cual se especifica en su argumento size.
  
Con todos estos cambios, el código dentro del archivo _system-user.dtsi_ debe quedar similar al siguiente:
```bash
/include/ "system-conf.dtsi"
/ {
	reserved-memory {
		#address-cells = <1>;
		#size-cells = <1>;
		ranges;
		image_buf0: image_buf0@0 {
			compatible = "shared-dma-pool";
			reusable;
			reg = <0x18000000 0x00800000>; 
			label = "image_buf0";
		};
	};
	udmabuf0@0x00 {
		compatible = "ikwzm,udmabuf-0.10.a";
		device-name = "udmabuf0";
		size = <0x00800000>;
		memory-region = <&image_buf0>;
	};
};


&amba_pl {
	#address-cells = <1>;
	#size-cells = <1>;
	compatible = "simple-bus";
	ranges ;
	dma@40400000 {
		#dma-cells = <1>;
		clock-names = "s_axi_lite_aclk", "m_axi_mm2s_aclk", "m_axi_s2mm_aclk";
		clocks = <&clkc 15>, <&clkc 15>, <&clkc 15>;
		compatible = "generic-uio";
		interrupt-names = "mm2s_introut", "s2mm_introut";
		interrupt-parent = <&intc>;
		interrupts = <0 30 4>;
		reg = <0x40400000 0x10000>;
		xlnx,addrwidth = <0x20>;
		xlnx,sg-length-width = <0xe>;
		dma-channel@40400000 {
			compatible = "xlnx,axi-dma-mm2s-channel";
			dma-channels = <0x1>;
			interrupts = <0 29 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
		dma-channel@40400030 {
			compatible = "xlnx,axi-dma-s2mm-channel";
			dma-channels = <0x1>;
			interrupts = <0 30 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
	};
};
```

### Configurando el driver del DMA:

1. En la raíz del proyecto vamos a crear un driver para eso utilizamos el siguiente comando:
```bash
petalinux-create -t modules -n udmabuf --enable
```
Este comando creará una plantilla de módulo en el cual agregaremos el driver del dma.

2. Ingrese al directorio donde se encuentra el template del módulo creado, mediante el comando
```bash
cd project-spec/meta-user/recipes-modules/udmabuf/files 
```
3. Abra el archivo udmabuf.c con su editor de texto preferido y reemplace su contenido con el contenido del archivo udmabuf.c que se encuentra dentro del repositorio del autor localizado [aquí](https://github.com/ikwzm/udmabuf). Un respaldo del archivo udmabud.c utilizado en este tutorial se encuentra dentro de la carpeta del driver localizada [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA/PetaLinux). ***Nota:*** Asegurese de sólo copiar el archivo fuente del repositorio, pero no copie el Makefile, ya que el Makefile que este contiene, no está adaptado a PetaLinux y generará que no compile el kernel.

4. Regrese al directorio raíz del proyecto, antes de compilar el módulo del driver, asegurese de que este incluido mediante el comando:
```bash
petalinux-config -c rootfs
```
Esto abrirá la ventana que se muestra en la siguiente imagen. 

![Ventana para configurar el kernel de PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/petalinux-config-kernel12.png)
Figura 7 - Ventana para modificar el kernel de Petalinux.
 
En esta seleccione la opción ***modules*** y asegúrese de que el módulo este agregado.
![Módulo udmabuf incorporado en la configiración del rootfs en PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/petalinux-config-rootfs13.png)
Figura 8 - Ventana con el módulo del driver udmabuf agregado.

*Tip:* Si lo desea puede igualmente modificar la configuración del kernel mediante el comando
```bash
petalinux-config -c kernel
```
5. Construya el kernel nuevamente y ejecutelo mediante el comando:
```bash
petalinux-build -c kernel
```

6. Compile el módulo del driver mediante el comando:
```bash
petalinux-build -c udmabuf
```

7. Luego es necesario recompilar el root file system con los nuevos cambios mediante el comando:
```bash
petalinux-build -c rootfs
```

8. Finalmente recompile  el árbol de dispositivos, con el comando:
```bash
petalinux-build -c device-tree
```

Si el mensaje al final de la ejecución es _successfully built device-tree_, la edición fue correcta.

### Creando y configurando la app:

6. Se procede a crear la app, con el nombre _test-adder_:

````
petalinux-create -t apps -n test-adder --enable
````
El argumento --enable permite que se habilite de una vez en el rootfs

7. Se requiere copiar las direcciones para el driver el IP Core que hicimos en Vivado. Para ello, nos dirigimos a la ruta dentro del proyecto de PetaLinux (ya que lo importamos), al archivo:

````
project-spec/hw-description/drivers/adder_v1_0/src/xadder_hw.h
````
7.1. Copiamos su contenido. Se puede emitir lo que está comentado, ya que solo se requieren los _define_, que contienen las direcciones a las que son mapeados los puertos del IP Core. Asimismo, contiene información sobre su ancho, la dirección base y bus de control.

7.2. Pegamos el contenido de 7.1 al inicio, en el archivo de la ruta:

````
project-spec/meta-user/recipes-apps/test-adder/files/test-adder.c
````

8. En el archivo _test-adder.c_, antes de int main(), podemos borrar el _include_ de _stdio_ y pegar:

````
#define XADDER_MAP_SIZE 0X10000
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <time.h>
````
Se incorporan las librerías sys/mman para el manejo del I/O del Zynq, el _time_ para medir timing de la ejecución y la definición de la variable de mapeo, que es requerida.

9. Sustituimos toda la función _int main()_ por las siguientes funciones:

```C
#define ARRAY_SIZE 10			//tamaño de los arreglos.

//ADDERión que utiliza el HW
int adder(void *ptr,float A[ARRAY_SIZE],float B[ARRAY_SIZE],float Y[ARRAY_SIZE]){
	
	int i;	

	// Fill arrays
	for(i = 0; i < ARRAY_SIZE; i++){
		*((unsigned *)(ptr + XADDER_AXILITES_ADDR_A_BASE+i*sizeof(float))) = *(unsigned *)(A+i);
		*((unsigned *)(ptr + XADDER_AXILITES_ADDR_B_BASE+i*sizeof(float))) = *(unsigned *)(B+i);		
	}

	// AP START To 1
	*((unsigned *)(ptr + XADDER_AXILITES_ADDR_AP_CTRL)) = 0x01;

	// Polling looking for process ready
	while(
	(*((unsigned *)(ptr + XADDER_AXILITES_ADDR_AP_CTRL)) >>1)&0x01 == 0
	){}

	// Read resulta
	for(i = 0; i < ARRAY_SIZE; i++){
		*(unsigned *)(Y+i) = *((unsigned *)(ptr + XADDER_AXILITES_ADDR_Q_BASE+i*sizeof(float)));
	}
	return 0;
}

int main(int argc, char **argv)       //ADDERión principal
{
	int fd;
	char uiod[]="/dev/uio0";	//UIO device file
	void *ptr;

	float A[ARRAY_SIZE];
	float B[ARRAY_SIZE];
	float Q_hw[ARRAY_SIZE];
	float Q_sw[ARRAY_SIZE];
	int i;
     
	clock_t start, end;		//inicializa variables para medir tiempo de ejecución
	double cpu_time_used;

	/* Open the UIO device file */
	fd = open(uiod, O_RDWR);
	if (fd < 1) {
		perror(argv[0]);
		printf("Invalid UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* mmap the UIO device */
	ptr = mmap(NULL, XADDER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
	
	// Generate seed
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		A[i] = 1.0*i;
		B[i] = 2.0*i;
		Q_sw[i] = A[i]+B[i];
	}

	// Start timer
	start = clock();

	// Execute
	adder(ptr,A,B,Q_hw);

	// Stop timer
	end = clock();
	cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;

	// Reveal data
	printf("Data available: \n");
	printf("Execution time: %lf", cpu_time_used);

	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		// Print values
		printf("Software: %f, Hardware: %f \n", Q_sw[i], Q_hw[i]);
	}

	munmap(ptr, XADDER_MAP_SIZE);


	return 0;
}

```

Este es el código de la app, que permite interactuar con el hardware implementado, insertando datos y leyéndolos, con posibilidad de desplegarlos en pantalla. Para ello, el archivo final debe quedar similar o igual al siguiente:

```C
#define XADDER_AXILITES_ADDR_AP_CTRL 0x00
#define XADDER_AXILITES_ADDR_GIE     0x04
#define XADDER_AXILITES_ADDR_IER     0x08
#define XADDER_AXILITES_ADDR_ISR     0x0c
#define XADDER_AXILITES_ADDR_A_BASE  0x40
#define XADDER_AXILITES_ADDR_A_HIGH  0x7f
#define XADDER_AXILITES_WIDTH_A      32
#define XADDER_AXILITES_DEPTH_A      10
#define XADDER_AXILITES_ADDR_B_BASE  0x80
#define XADDER_AXILITES_ADDR_B_HIGH  0xbf
#define XADDER_AXILITES_WIDTH_B      32
#define XADDER_AXILITES_DEPTH_B      10
#define XADDER_AXILITES_ADDR_Q_BASE  0xc0
#define XADDER_AXILITES_ADDR_Q_HIGH  0xff
#define XADDER_AXILITES_WIDTH_Q      32
#define XADDER_AXILITES_DEPTH_Q      10
#define XADDER_MAP_SIZE 0X10000

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <time.h>


#define ARRAY_SIZE 10			//tamaño de los arreglos.

//ADDERión que utiliza el HW
int adder(void *ptr,float A[ARRAY_SIZE],float B[ARRAY_SIZE],float Y[ARRAY_SIZE]){
	
	int i;	

	// Fill arrays
	for(i = 0; i < ARRAY_SIZE; i++){
		*((unsigned *)(ptr + XADDER_AXILITES_ADDR_A_BASE+i*sizeof(float))) = *(unsigned *)(A+i);
		*((unsigned *)(ptr + XADDER_AXILITES_ADDR_B_BASE+i*sizeof(float))) = *(unsigned *)(B+i);		
	}

	// AP START To 1
	*((unsigned *)(ptr + XADDER_AXILITES_ADDR_AP_CTRL)) = 0x01;

	// Polling looking for process ready
	while(
	(*((unsigned *)(ptr + XADDER_AXILITES_ADDR_AP_CTRL)) >>1)&0x01 == 0
	){}

	// Read resulta
	for(i = 0; i < ARRAY_SIZE; i++){
		*(unsigned *)(Y+i) = *((unsigned *)(ptr + XADDER_AXILITES_ADDR_Q_BASE+i*sizeof(float)));
	}
	return 0;
}

int main(int argc, char **argv)       //ADDERión principal
{
	int fd;
	char uiod[]="/dev/uio0";	//UIO device file
	void *ptr;

	float A[ARRAY_SIZE];
	float B[ARRAY_SIZE];
	float Q_hw[ARRAY_SIZE];
	float Q_sw[ARRAY_SIZE];
	int i;
     
	clock_t start, end;		//inicializa variables para medir tiempo de ejecución
	double cpu_time_used;

	/* Open the UIO device file */
	fd = open(uiod, O_RDWR);
	if (fd < 1) {
		perror(argv[0]);
		printf("Invalid UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* mmap the UIO device */
	ptr = mmap(NULL, XADDER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
	
	// Generate seed
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		A[i] = 1.0*i;
		B[i] = 2.0*i;
		Q_sw[i] = A[i]+B[i];
	}

	// Start timer
	start = clock();

	// Execute
	adder(ptr,A,B,Q_hw);

	// Stop timer
	end = clock();
	cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;

	// Reveal data
	printf("Data available: \n");
	printf("Execution time: %lf", cpu_time_used);

	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		// Print values
		printf("Software: %f, Hardware: %f \n", Q_sw[i], Q_hw[i]);
	}

	munmap(ptr, XADDER_MAP_SIZE);


	return 0;
}
```

10. Comprobar si la app está habilitada:

```bash
petalinux-config -c rootfs
````

Una vez que se abra el menu en la terminal, deberá seleccionar la opción ***apps*** y verificar que la app se encuentra seleccionada. El resultado debe verse similar a la siguiente imagen:
![Ventana emergente que comprueba que la app efectivamente fue cargada](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/verificar_app_cargada.png)

11. Compilar la aplicación, siguiendo los siguientes pasos:

11.1. Editar el archivo Makefile de la aplicación, disponible en _project-spec/meta-user/recipes-apps/test-adder/files/Makefile_ y colocar el siguiente contenido:

```bash
APP = test-adder

# Add any other object files to this list below
APP_OBJS = test-adder.o

all: build

build: $(APP)

$(APP): $(APP_OBJS)
	$(CC) $(LDFLAGS) -o $@ $(APP_OBJS) $(LDLIBS)

clean:
```

11.2. Ejecutar:

```bash
petalinux-build -x package
```

### Finalización y prueba del proyecto

12. Compilar el proyecto con:

```bash
petalinux-package --boot --format BIN --fsbl images/linux/zynq_fsbl.elf --fpga images/linux/system.bit --u-boot --force
```
**Nota**: Dependiendo del nombre del diseño, el nombre del archivo _design_1_wrapper.bit_ puede cambiar. Para ello, asegúrese revisando con _ls_ el nombre del archivo en _images/linux/_

13. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

14. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:
```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```
15. Para copiar el archivo comprimido en su equipo, utilice el siguiente comando: 
```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```
**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/ifconfig.png)

Figura 6: Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

16. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:
```bash
tar -xvf files.tar
```
17. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

18. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

19.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

20. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Puerto.png)

Figura 7: Puerto serial asignado a *ZedBoard*

21. Utilizar el comando ```sudo minicom -s```.

22. Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom]( https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_minicom.png)

Figura 8: Menú inicial de minicom

23. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

24. A continuación, se presenta un mensaje, y al presionar **Enter** aparece un usuario llamado *Zynq*. Bajo el usuario, se ejecuta el comando ```boot```, y se utilizan las siguientes credenciales de inicio de sesión: 

  **Usuario**: root
  **Contraseña**: root

25. Ejecutamos el módulo para el _uio_ y enlistamos los módulos levantados:

````
modprobe uio_pdrv_genirq
lsmod
````

26. Verificamos que el módulo haya sido ejecutado con:

````
ls /sys/class/uio
````
El resultado debe ser ```uio0```

27. Correr la aplicación:

````bash
test-adder
````
El resultado debe ser como el siguiente:
-------->>>>>>> IMAGEN
![]()

Figura 9 - Resultado de la ejecución en PetaLinux

28. Una vez probada la aplicación, se puede usar el comando ```rmmod uio_pdrv_genirq``` para eliminar el módulo _uio0_. Para comprobar que el módulo ya no está, simplemente se puede correr la aplicación nuevamente desplegando esta un mensaje de error o correr ```ls /sys/class/uio```.