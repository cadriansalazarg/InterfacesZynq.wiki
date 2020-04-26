# Descripción

Este tutorial describe como utilizar el AXI DMA manejado desde PetaLinux. Para ello se utiliza el driver del DMA elaborado [aquí](https://github.com/ikwzm/udmabuf). 

Este tutorial se compone de dos partes principales: primero se muestra todos los pasos para integrar dicho driver dentro de PetaLinux y después se crea una aplicación en C, la cual utiliza este driver, para comunicarse con el AXI DMA. 

En cuanto al hardware, se utilizó como plantilla el proyecto de Vivado que se muestra en el [enlace](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA). De esta forma, utilizando el AXI DMA y un FIFO, se construyó un LoopBack como el que se muestra en la figura.

![Loopback utilizando una IP de XIlinx de FIFO donde se realizand transferencias desde y hacia el Zynq mediante el uso del DMA](https://raw.githubusercontent.com/cadriansalazarg/InterfacesZynq/master/Loop_Back_FIFO_DMA/Picture/LoopBack_AXI4_Stream_Data_FIFO.png)

Figura 1 - Diagrama de bloques del sistema implementado aquí.

En cuanto a la aplicación  elaborada en C, se contruyó una aplicación en la cual se realiza el envio de 256 elementos, luego se espera a que los datos sean recibidos nuevamente, y finalmente se reciben devuelta estos 256 elementos. Posterior a esto, se realiza la validación, mediante una comparación entre el dato recibido y el dato enviado y con esto finaliza una transferencia. El usuario puede repetir esto, la cantidad de veces que lo desee mediante el macro NUMBER_OF_TRANSFERS. Existen dos versiones, una que trabaja con sondeo y otra que trabaja con interrupciones, lo único que varía entre ambas es el código en C de la aplicación, pero la constucción de los dos proyectos es la misma que se describe aquí. Ambas versiones de código se muestran [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA/PetaLinux/app). 

## Requisitos previos:

1. Ya se realizó el primer tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo)

2. Ya se realizó el segundo tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Creaci%C3%B3n-de-aplicaci%C3%B3n-en-C,-y-ejecuci%C3%B3n-en-sistema-m%C3%ADnimo)

2. La persona se encuentra conectada al servidor de la Escuela de Ingeniería Electrónica.

3. Se realizó *en el servidor* la creación del proyecto en Vivado y se generó su respectivo bitstream. Además se exportó el hardware incluyendo el bitstream. Los pasos a seguir de forma detallada se muestran  [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA)

4. Ya se setearon las variables de ambiente de PetaLinux.

5. Se encuentra dentro de la carpeta /home/usuario/PetaLinux_Folder


# Creando el proyecto de Petalinux:


En buena teoría, con el hardware exportado podríamos correrlo en _Baremetal_ en la ZedBoard usando el Xilinx SDK, tal y como se realiza en la guía presente dentro de la siguiente [carpeta](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA). Sin embargo, es hora de entrar a las grandes ligas y usarlo en PetaLinux. 

1. Creamos un nuevo proyecto de PetaLinux, en este caso, se llamará Petalinux_ZedBoard y usaremos la plantilla bsp Zynq, compatible con la ZedBoard:

```bash
petalinux-create -t project -s /home/csalazar/PetaLinux_bsp/avnet-digilent-zedboard-v2018.3-final.bsp -n Petalinux_ZedBoard
```

2. Ingrese a la carpeta del nuevo proyecto creado.

```bash
cd Petalinux_ZedBoard
```


# Configurando el dispositivo:


1. Para iniciar con el proceso de incorporación del hardware producido en el apartado anterior, debemos vincularlo mediante el siguiente comando:

``` bash
petalinux-config --get-hw-description=/RutaAlProyecto/NombreDelProyecto/NombreDelProyecto.sdk/
```

Esto abrirá una ventana para configurar los argumentos de booteo. Tal y como se oberva en la figura:

![Ventana de conguración de los argumentos de booteo en PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/Imagen_Configurar_Hardware_ZedBoard_AXILite.png)
Figura 2 - Ventana inicial de la configuración de Bootargs.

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

Figura 3 - Configuración de Bootargs deseada.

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


# Configurando el driver del DMA:


1. En la raíz del proyecto vamos a crear un driver para eso utilizamos el siguiente comando:

```bash
petalinux-create -t modules -n udmabuf --enable
```

Este comando creará una plantilla de módulo en el cual agregaremos el driver del dma.

2. Ingrese al directorio donde se encuentra el template del módulo creado, mediante el comando

```bash
cd project-spec/meta-user/recipes-modules/udmabuf/files 
```

3. Abra el archivo udmabuf.c con su editor de texto preferido y reemplace su contenido con el contenido del archivo udmabuf.c que se encuentra dentro del repositorio del autor localizado [aquí](https://github.com/ikwzm/udmabuf). Un respaldo del archivo udmabud.c utilizado en este tutorial se encuentra dentro de la carpeta del driver localizada [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA/PetaLinux/dma_driver). ***Nota:*** 
Asegurese de sólo copiar el archivo fuente del repositorio, pero no copie el Makefile, ya que el Makefile que este contiene, no está adaptado a PetaLinux y generará que no compile el kernel.

4. Regrese al directorio raíz del proyecto, antes de compilar el módulo del driver, asegurese de que este incluido mediante el comando:

```bash
petalinux-config -c rootfs
```

Esto abrirá la ventana que se muestra en la siguiente imagen. 

![Ventana para configurar el kernel de PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/petalinux-config-rootfs12.png)

Figura 4 - Ventana para modificar el root file system de Petalinux 2018.3.
 
En esta, seleccione la opción ***modules*** y asegúrese de que el módulo este agregado.

![Módulo udmabuf incorporado en la configiración del rootfs en PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/petalinux-config-rootfs13.png)

Figura 5 - Ventana con el módulo del driver udmabuf agregado.

*Tip:* Si lo desea puede igualmente modificar la configuración del kernel mediante el comando

```bash
petalinux-config -c kernel
```

Esto abrirá la ventana que se muestra en la siguiente imagen. 

![Ventana para configurar el kernel de PetaLinux 2018.3](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/petalinux-config-kernel12.png)
Figura 5 - Ventana para modificar el kernel de Petalinux.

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


# Creando y configurando la app:


1. Se procede a crear la app, con el nombre _test-loopback_:

```bash
petalinux-create -t apps -n test-loopback --enable
```

El argumento --enable permite que se habilite de una vez en el rootfs.

2. Dirijase al directorio del proyecto  donde se creó la aplicación con el comando:

```bash
cd poject-spec/meta-user/recipes-apps/test-loopback/files/
````

3. Abra el archivo nombrado como _test-loopback.c_ y reemplace su contenido por alguna de las dos variantes de código que se encuentran disponibles en el [enlace](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Loop_Back_FIFO_DMA/PetaLinux/app). Una versión trabaja con interrupciones y la otra versión trabaja con sondeo. Por lo tanto, dependiendo de la necesidad del usuario, ambas están disponibles. Se muestra aquí el código que utiliza sondeo.

```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <sys/time.h>

/*  MEMORY_SIZE macro is located in  system-user.dtsi file
 * reg = <0x18000000 0x00800000>;  the second value, is the MEMORY SIZE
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
*/

/* DMA_SIZE Macro is defined at system-user.dtsi file 
 * reg = <0x40400000 0x10000>;  the second value, is the MEMORY SIZE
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
 */ 
 
#define MEMORY_SIZE 0x00800000
#define DMA_SIZE 0x10000
#define START_VALUE  0x1FEE0000
#define NUMBER_OF_ELEMENTS	256
#define NUMBER_OF_TRANSFERS	100

typedef unsigned int uint;

// Direct Register Mode Register Address Map
// Tomado del documento https://www.xilinx.com/support/documentation/ip_documentation/axi_dma/v7_1/pg021_axi_dma.pdf
// Tabla 2-6 página 12

typedef struct {
	uint MM2S_DMACR;   // Description:		MM2S DMA Control register  						// Address Space Offset:	00h
	uint MM2S_DMASR;   // Description:		MM2S DMA Status register   						// Address Space Offset:	04h
	uint Reserved_0;   // Description:		N/A						   						// Address Space Offset:	08h	
	uint Reserved_1;   // Description:		N/A						   						// Address Space Offset:	0Ch
	uint Reserved_2;   // Description:		N/A						   						// Address Space Offset:	10h
	uint Reserved_3;   // Description:		N/A						   						// Address Space Offset:	14h
	uint MM2S_SA;      // Description:		MM2S Source Address. Lower 32 bits of address	// Address Space Offset:	18h
	uint MM2S_SA_MSB;  // Description:		MM2S Source Address. Upper 32 bits of address.	// Address Space Offset:	1Ch
	uint Empty_0;      // Description:		N/A						   						// Address Space Offset:	20h
	uint Empty_1;      // Description:		N/A						   						// Address Space Offset:	24h
	uint MM2S_LENGTH;  // Description:		MM2S Transfer Length (Bytes)					// Address Space Offset:	28h
	uint Empty_2;      // Description:		N/A												// Address Space Offset:	2Ch
	uint S2MM_DMACR;   // Description:		S2MM DMA Control register						// Address Space Offset:	30h
	uint S2MM_DMASR;   // Description:		S2MM DMA Status register						// Address Space Offset:	34h
	uint Reserved_4;   // Description:		N/A												// Address Space Offset:	38h
	uint Reserved_5;   // Description:		N/A												// Address Space Offset:	3Ch	
	uint Reserved_6;   // Description:		N/A												// Address Space Offset:	40h	
	uint Reserved_7;   // Description:		N/A												// Address Space Offset:	44h 
	uint S2MM_DA;  	   // Description:		S2MM Destination Address. Lower 32 bit address.	// Address Space Offset:	48h 
	uint S2MM_DA_MSB;  // Description:		S2MM Destination Address. Upper 32 bit address. // Address Space Offset:	4Ch 
	uint Empty_3;      // Description:		N/A						   						// Address Space Offset:	50h
	uint Empty_4;      // Description:		N/A						   						// Address Space Offset:	54h
	uint S2MM_LENGTH;  // Description:		S2MM Buffer Length (Bytes) 						// Address Space Offset:	58h
} __attribute__((packed)) DMA_REG_MAP_t;

const uint len_bytes = sizeof(uint)*NUMBER_OF_ELEMENTS;

void AccelIP_run_exec(uint *ptr_RM, volatile DMA_REG_MAP_t *ptr_dma);
inline void AXIDMA_reset(volatile DMA_REG_MAP_t *ptr_dma);
inline void AXIDMA_mm2s_start(volatile DMA_REG_MAP_t *ptr_dma, uint length_bytes, uint phyaddr);
inline void AXIDMA_s2mm_start(volatile DMA_REG_MAP_t *ptr_dma, uint length_bytes, uint phyaddr);
void AXIDMA_wait_s2mm_polling(volatile DMA_REG_MAP_t *ptr_dma);
void AXIDMA_wait_mm2s_polling(volatile DMA_REG_MAP_t *ptr_dma);

int main(int argc, char **argv)
{
	int fd_RM; //file descriptor, reserve memory 
	int fd_dma; // file descriptor , dma UIO
	
	uint *ptr_RM;// puntero a la base de la memoria reservada
	volatile DMA_REG_MAP_t *ptr_dma; // puntero a la base del dispositivo DMA
	
	char uiod_dma[]="/dev/uio0";	//UIO DMA device file
	char uiod_RM[]="/dev/udmabuf0";	//UIO reserve memory
		
    printf("Starting...!\n");
    
    fd_dma = open(uiod_dma, O_RDWR);
    
	if (fd_dma < 1) {
		perror(argv[0]);
		printf("Invalid UIO device file:%s.\n", uiod_dma);
		return -1;
	}
		
    fd_RM = open(uiod_RM,O_RDWR | O_SYNC);
    
    if (fd_RM < 1) {
		perror(argv[0]);
		printf("Invalid reserve memory:%s.\n", uiod_RM);
		return -1;
	}
	
	/* mmap the UIO DMA device */
	ptr_dma = mmap(NULL, DMA_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd_dma, 0);
    
    /* mmap the RESERVE MEMORY device */
	ptr_RM = mmap(NULL, MEMORY_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd_RM, 0);
		
    AXIDMA_reset(ptr_dma);
     
    AccelIP_run_exec(ptr_RM, ptr_dma);
             
    munmap((uint *)ptr_RM,MEMORY_SIZE);
	munmap((uint *)ptr_dma,DMA_SIZE);
	
    return 0;
}

void AccelIP_run_exec(uint *ptr_RM, volatile DMA_REG_MAP_t *ptr_dma){
	uint *TxBufferPtr;
	uint *RxBufferPtr;
	uint  i, j;
	
	struct timeval stop, start; // Variable for measuring time
	unsigned long int calibration;
	unsigned long int delta;
	
	TxBufferPtr = (uint *)ptr_RM;
	RxBufferPtr = (uint *)(ptr_RM + 0x0400);
	
	gettimeofday(&start, NULL);
	
	for (j=0; j < NUMBER_OF_TRANSFERS; j++){
		
		for (i=0;i<NUMBER_OF_ELEMENTS;i++){ //Initialization transmitted values
			TxBufferPtr[i] = START_VALUE + j;
		}
	
		AXIDMA_mm2s_start(ptr_dma, len_bytes, 0x18000000); // Physical Address is taken from the first value of the reg, of the reserved-memory instance, taken from system-user.dtsi file
		
		AXIDMA_wait_mm2s_polling(ptr_dma);
		
		AXIDMA_s2mm_start(ptr_dma, len_bytes, 0x18001000); // The physical address for received data, must be in different part of the memorory for 
		
		AXIDMA_wait_s2mm_polling(ptr_dma);
		
		for (i=0;i<NUMBER_OF_ELEMENTS;i++){ 
			if (TxBufferPtr[i] != RxBufferPtr[i]){
				printf("Error!!!. Iteration: %d.  Element: %d. Transmitted Data: 0x%08X. Received Data: 0x%08X. \n",j, i, TxBufferPtr[i], RxBufferPtr[i]);
				return 1;
			}
		}
	}
	
	gettimeofday(&stop, NULL);	
	delta = (stop.tv_sec - start.tv_sec) * 1000000 + stop.tv_usec - start.tv_usec;
	
	gettimeofday(&start, NULL);
	gettimeofday(&stop, NULL);
	calibration = (stop.tv_sec - start.tv_sec) * 1000000 + stop.tv_usec - start.tv_usec;
	
	printf("Transaction done successfully by using polling.\n");
	printf("Transaction took %lu us.\n", delta-calibration);
}

inline void AXIDMA_reset(volatile DMA_REG_MAP_t *ptr_dma){
	ptr_dma->MM2S_DMACR = 0x100;
	ptr_dma->MM2S_DMACR = 0x000;
	ptr_dma->S2MM_DMACR = 0x100;
	ptr_dma->S2MM_DMACR = 0x000;
}

inline void AXIDMA_mm2s_start(volatile DMA_REG_MAP_t *ptr_dma, uint length_bytes, uint phyaddr){
	ptr_dma->MM2S_SA = phyaddr;
	ptr_dma->MM2S_DMACR = (uint)((0x1<<12)|1);
	ptr_dma->MM2S_LENGTH = length_bytes;
}

inline void AXIDMA_s2mm_start(volatile DMA_REG_MAP_t *ptr_dma, uint length_bytes, uint phyaddr){
	ptr_dma->S2MM_DA = phyaddr;
	ptr_dma->S2MM_DMACR = (uint)((0x1<<12)|1);
	ptr_dma->S2MM_LENGTH = length_bytes;
}

void AXIDMA_wait_s2mm_polling(volatile DMA_REG_MAP_t *ptr_dma){
	uint Finish = 0; 
	while(Finish != 1) {
		Finish = (ptr_dma->S2MM_DMASR) >>1;
		Finish &= 1;
	}
}

void AXIDMA_wait_mm2s_polling(volatile DMA_REG_MAP_t *ptr_dma){
	uint Finish = 0; 
	while(Finish != 1) {
		Finish = (ptr_dma->MM2S_DMASR) >>1;
		Finish &= 1;
	}
}
	
```

4. Dado que el Makefile no contiene la instrucción clean, si se necesita correr nuevamente el proyecto, la construcción fallará, por lo que se debe abrir el Makefile con su editor de texto preferido y agregar al final la siguiente línea:  

```bash
clean: 
```

Esto definirá una regla para el clean, y en caso de que se necesite correr nuevamente la aplicación, esta no fallará.

5. Comprobar si la app está habilitada:

```bash
petalinux-config -c rootfs
````

Una vez que se abra el menu en la terminal, deberá seleccionar la opción ***apps*** y verificar que la app se encuentra seleccionada. El resultado debe verse similar a la siguiente imagen:
![Ventana emergente que comprueba que la app efectivamente fue cargada](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/verificar_app_cargada.png)

Figura 7 - Dirección IP local

6. Finalmente se debe compilar la aplicación y construir el proyecto mediante el siguiente comando.

```bash
petalinux-build -x package
```

7. Compilar el proyecto con:

```bash
petalinux-package --boot --format BIN --fsbl images/linux/zynq_fsbl.elf --fpga images/linux/system.bit --u-boot --force
```

**Nota**: Dependiendo del nombre del diseño, el nombre del archivo _design_1_wrapper.bit_ puede cambiar. Para ello, asegúrese revisando con _ls_ el nombre del archivo en _images/linux/_


# Finalización y prueba del proyecto


1. Utilizar el siguiente comando para navegar a la carpeta ```cd images/linux```.

2. Comprimir los archivos de la imagen del sistema operativo con el siguiente comando:

```bash
tar -cvf files.tar image.ub BOOT.BIN system.dtb System.map.linux u-boot.bin u-boot.elf vmlinux zImage rootfs.cpio 
```

3. Para copiar el archivo comprimido en su equipo, utilice el siguiente comando: 

```bash
scp files.tar usuario_de_su_equipo@ip_de_su_equipo:/directorio_destino/files.tar 
```

**Nota:** Si desconoce su ip, puede utilizar el comando ```ifconfig```, y su IP estará ubicada en el sector resaltado en la siguiente imagen: 

![Ifconfig](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/ifconfig.png)

Figura 8 - Dirección IP local.

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

6. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:

```bash
tar -xvf files.tar
```

7. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.

8. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.

9.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

10. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Puerto.png)

Figura 9 - Puerto serial asignado a *ZedBoard*

11. Utilizar el comando ```sudo minicom -s```.

12. Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom]( https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_minicom.png)

Figura 10 - Menú inicial de minicom

13. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

14. A continuación, se presenta un mensaje, y al presionar **Enter** aparece un usuario llamado *Zynq*. Bajo el usuario, se ejecuta el comando ```boot```, y se utilizan las siguientes credenciales de inicio de sesión: 

  **Usuario**: root
  **Contraseña**: root

15. Ejecutamos el módulo para el _uio_ y enlistamos los módulos levantados:

````
modprobe uio_pdrv_genirq
lsmod
````

16. Verificamos que el módulo haya sido ejecutado con:

````
ls /sys/class/uio
ls /sys/class/udmabuf
````
El resultado debe ser ```uio0``` y ```udmabuf0``` respectivamente.

27. Correr la aplicación:

```bash
test-loopback
```

El resultado debe ser como el siguiente:

![Resultado de la ejecución del DMA usando polling](https://github.com/cadriansalazarg/InterfacesZynq/blob/master/wikiimages/DMA_polling_result.png)

Figura 11 - Captura de pantalla con el resultado obtenido en la terminal usando polling.

28. Una vez probada la aplicación, se puede usar el comando ```rmmod uio_pdrv_genirq``` para eliminar el módulo _uio0_. Para comprobar que el módulo ya no está, simplemente se puede correr la aplicación nuevamente desplegando esta un mensaje de error o correr ```ls /sys/class/uio```.