# Descripción

Este tutorial es una continuación del proyecto descrito en la carpeta Sumador_AXI_Lite contenido dentro de este repositorio en el siguiente [enlace](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Sumador_AXI_Lite). En esa carpeta se ilustraba la creación de un IP Core personalizado donde la interfaz de comunicación entre el IP y el Zynq se realizaba utilizando AXI Lite, además, se incorporaba un módulo llamado AXI Timer para realizar la medición del tiempo en las transacciones. En ese proyecto, se manejaba todo el sistema desde Vivado SDK por lo que, en esta wiki, se parte del mismo proyecto, el cual se recomienda fuertemente haberlo realizado con anterioridad, pero ahora el software se controlará desde una aplicación que corre sobre PetaLinux.


Con relación al IP Core personalizado elaborado solo a manera de repaso, ya que toda la información disponible se encuentra [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Sumador_AXI_Lite), este consiste de una sumador de dos arreglos de entrada y finalmente todo se retorna igualmente por otro arreglo. Adicionalmente  se hace el loopback de un elemento de tipo entero. A continuación se muestra un pseudocódigo de algoritmo implementado.

Un pseudocódigo de la función del HLS se muestra aquí:
```C
void adder(float A[SIZE],float B[SIZE],float Q[SIZE],int DataInput,int *DataOutput){
	for(int i = 0; i < SIZE; i++)
		Q[i] = A[i] + B[i];
	*DataOutput = DataInput;
}
```


Finalmente, se muestra una figura que ilustra desde una perspectiva de alto nivel el diagrama modular del sistema.

![Sumador personalizado generado en HLS donde todas las interfaces son generadas con AXI4-Lite, de esta forma se realiza la comunicación con el Zynq](https://raw.githubusercontent.com/cadriansalazarg/InterfacesZynq/master/Sumador_AXI_Lite/imagen/Sumador_AXI_4Lite.png)
Figura 1 - Diagrama de bloques del sistema implementado.


## Requisitos previos:

1. Ya se relizó el primer tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo)

2. Ya se realizó el segundo tutorial de Petalinux de esta Wiki localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Creaci%C3%B3n-de-aplicaci%C3%B3n-en-C,-y-ejecuci%C3%B3n-en-sistema-m%C3%ADnimo)

2. La persona se encuentra conectada al servidor de la Escuela de Ingeniería Electrónica.

3. Se realizó *en el servidor* la creación del IP Core y la creación del bitstream del proyecto que toma como base este tutorial situado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Sumador_AXI_Lite). Ya que se necesita incorporar el archivo bitstream al proyecto en PetaLinux para su ejecución desde el sistema operativo.

3. Ya se setearon las variables de ambiente de PetaLinux.

4. Se encuentra dentro de la carpeta /home/usuario/PetaLinux_Folder


# Creando el proyecto de Petalinux


En buena teoría, con el hardware exportado podríamos correrlo en _Baremetal_ en la ZedBoard usando el Xilinx SDK, tal y como se realiza en la guía presente dentro de la siguiente [carpeta](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Sumador_AXI_Lite). sin embargo, es hora de entrar a las grandes ligas y usarlo en PetaLinux. 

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

```bash
petalinux-config -c device-tree
```

Este comando crea nuevos archivos de configuración, que necesitamos tener en consideración para los siguientes pasos. Estos archivos son creados en la ruta relativa al root del proyecto:

````
components/plnx_workspace/device-tree/device-tree/
````

De los archivos internos, nos interesa el archivo nombrado como ***pl.dtsi***.

3. Copiamos el contenido del archivo del ***pl.dtsi*** con su editor de preferencia y, luego, lo copiamos ***al final del archivo*** _project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dts_. Además, realizamos los siguientes cambios:

3.1. Eliminar la línea que se observa de la siguiente forma ```/ {``.

3.2. Sustituir la declaración ```amba_pl: amba_pl {``` por     ```&amba_pl```.

3.3. Borrar la declaración ```adder_0: ``` de la línea posterior a ```ranges ;```.

3.4. Borrar la declaración ```axi_timer_0: ```.

3.5. Reemplazar ```compatible = "xlnx,adder-1.0";```  por ```compatible = "generic-uio";```.

3.6. Reemplazar ```compatible = "xlnx,axi-timer-2.0", "xlnx,xps-timer-1.00.a";```  por ```compatible = "generic-uio";```.

3.7. Borrar el último paréntesis que contenía le archivo ```};```.

3.8. Borrar el texto comentado.

3.9. Reparar el identado del código ya que cambió con la eliminación del primer paréntesis.

Con todos estos cambios, el código dentro de _system-top.dts_ debe quedar similar al siguiente:

El archivo final debe verse de la siguiente forma:

```bash
/include/ "system-conf.dtsi"
/ {
};
&amba_pl {
	#address-cells = <1>;
	#size-cells = <1>;
	compatible = "simple-bus";
	ranges ;
	adder@43c00000 {
		clock-names = "ap_clk";
		clocks = <&clkc 15>;
		compatible = "generic-uio";
		interrupt-names = "interrupt";
		interrupt-parent = <&intc>;
		interrupts = <0 29 4>;
		reg = <0x43c00000 0x10000>;
		xlnx,s-axi-axilites-addr-width = <0x9>;
		xlnx,s-axi-axilites-data-width = <0x20>;
	};
	timer@42800000 {
		clock-frequency = <100000000>;
		clock-names = "s_axi_aclk";
		clocks = <&clkc 15>;
		compatible = "generic-uio";
		interrupt-names = "interrupt";
		interrupt-parent = <&intc>;
		interrupts = <0 30 4>;
		reg = <0x42800000 0x10000>;
		xlnx,count-width = <0x20>;
		xlnx,gen0-assert = <0x1>;
		xlnx,gen1-assert = <0x1>;
		xlnx,one-timer-only = <0x0>;
		xlnx,trig0-assert = <0x1>;
		xlnx,trig1-assert = <0x1>;
	};
};
```

4. Una forma para comprobar que la edición fue correcta y para recompilar el árbol de dispositivos, instalando nuestro IP Core como un "generic uio", es con el comando:

```bash
petalinux-build -c device-tree
```

Si el mensaje al final de la ejecución es _successfully built device-tree_, la edición fue correcta.


# Creando y configurando la app:


1. Se procede a crear la app, con el nombre _test-adder_:

```bash
petalinux-create -t apps -n test-adder --enable
```

El argumento --enable permite que se habilite de una vez en el rootfs

2. Se requiere copiar las direcciones para el driver el IP Core que hicimos en Vivado. Para ello, nos dirigimos a la ruta dentro del proyecto de PetaLinux (ya que lo importamos), al archivo:

````
project-spec/hw-description/drivers/adder_v1_0/src/xadder_hw.h
````

2.1. Copiamos su contenido. Se puede emitir lo que está comentado, ya que solo se requieren los _define_, que contienen las direcciones a las que son mapeados los puertos del IP Core. Asimismo, contiene información sobre su ancho, la dirección base y bus de control.

2.2. Pegamos el contenido de 7.1 al inicio, en el archivo de la ruta:

````
project-spec/meta-user/recipes-apps/test-adder/files/test-adder.c
````

3. En el archivo _test-adder.c_, antes de int main(), podemos borrar el _include_ de _stdio_ y pegar:

```C
#define XADDER_MAP_SIZE 0X10000
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <time.h>
```

Se incorporan las librerías sys/mman para el manejo del I/O del Zynq, el _time_ para medir timing de la ejecución y la definición de la variable de mapeo, que es requerida.

4. Sustituimos toda la función _int main()_ por las siguientes funciones:

```C
#define AXI_TIMER_MAP_SIZE 0x10000  // Taken from system-user.dtsi file, reg = <0x42800000 0x10000>; the second value is the size

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <time.h>

typedef unsigned int uint;

typedef struct { // Taken from https://www.xilinx.com/support/documentation/ip_documentation/axi_timer/v2_0/pg079-axi-timer.pdf
	uint TCSR0;	       // Description:		Timer 0 Control and Status Register             // Address Space Offset:	00h
	uint TLR0;	       // Description:		Timer 0 Load Register                           // Address Space Offset:	04h
	uint TCR0;	       // Description:		Timer 0 Counter Register                        // Address Space Offset:	08h
	uint RSVD0;	       // Description:		Reserved                                        // Address Space Offset:	0Ch
	uint TCSR1;	       // Description:		Timer 1 Control and Status Register             // Address Space Offset:	10h
	uint TLR1;	       // Description:		Timer 1 Load Register                           // Address Space Offset:	14h
	uint TCR1;	       // Description:		Timer 1 Counter Register                        // Address Space Offset:	18h
	uint RSVD1;	       // Description:		Reserved                                        // Address Space Offset:	1Ch
} __attribute__((packed)) TIMER_REG_MAP_t;


#define ARRAY_SIZE 10			//tamaño de los arreglos.

//ADDER
int adder(void *ptr_customized_IP,float A[ARRAY_SIZE],float B[ARRAY_SIZE],float Y[ARRAY_SIZE]){
	
	int i;	

	// Fill arrays
	for(i = 0; i < ARRAY_SIZE; i++){
		*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_A_BASE+i*sizeof(float))) = *(unsigned *)(A+i);
		*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_B_BASE+i*sizeof(float))) = *(unsigned *)(B+i);		
	}

	// AP START To 1
	*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_AP_CTRL)) = 0x01;

	// Polling looking for process ready
	while(
	(*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_AP_CTRL)) >>1)&0x01 == 0
	){}

	// Read resulta
	for(i = 0; i < ARRAY_SIZE; i++){
		*(unsigned *)(Y+i) = *((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_Q_BASE+i*sizeof(float)));
	}
	return 0;
}

int main(int argc, char **argv)       //main
{
	int fd; // file descriptor for AXI Lite device
	int fd_timer;  // file descriptor for timer device
	char uiod[]="/dev/uio0";	//UIO device file
	char uiod_timer[]="/dev/uio1";	//UIO device file
	void *ptr_customized_IP;   // puntero a la base del IP personalizado creado en HLS
	volatile TIMER_REG_MAP_t *ptr_timer; // puntero a la base del dispositivo AXi Timer

	float A[ARRAY_SIZE];
	float B[ARRAY_SIZE];
	float Q_hw[ARRAY_SIZE];
	float Q_sw[ARRAY_SIZE];
	int i;
	
	uint Timer_Value; 
     
	clock_t start, end;		//inicializa variables para medir tiempo de ejecución
	double cpu_time_used;

	/* Open the UIO device file */
	fd = open(uiod, O_RDWR);
	if (fd < 1) {
		perror(argv[0]);
		printf("Invalid Adder UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* Open the UIO device file */
	fd_timer = open(uiod_timer, O_RDWR);
	if (fd_timer < 1) {
		perror(argv[0]);
		printf("Invalid Timer UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* mmap the Adder UIO device */
	ptr_customized_IP = mmap(NULL, XADDER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
	
	/* mmap the XTimer UIO device */
	ptr_timer = mmap(NULL, AXI_TIMER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd_timer, 0);
	
	ptr_timer->TLR0 = 0x00000000;  // Load register equal to zero
	ptr_timer->TCSR0 = 0x00000020; // Load timer with value in TLR0
	Timer_Value = ptr_timer->TCR0; // Read counter register value
	
	// Generate seed
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		A[i] = 1.0*i;
		B[i] = 2.0*i;
		Q_sw[i] = A[i]+B[i];
	}

	// Start timer
	start = clock();
	
	ptr_timer->TCSR0 = 0x00000080; // Enable timer (counter starts running)
	
	// Execute
	adder(ptr_customized_IP,A,B,Q_hw);
	
	ptr_timer->TCSR0 = 0x00000000; // Disable timer (counter halts)
	Timer_Value = ptr_timer->TCR0; // Read counter register value
	
	// Stop timer
	end = clock();
	cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;

	// Reveal data
	printf("Data available \n");
	printf("Execution time: %lf.\n", cpu_time_used);
	printf("Counter value: %u.\n", Timer_Value);
	
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		// Print values
		printf("Software: %f, Hardware: %f \n", Q_sw[i], Q_hw[i]);
	}
	
	munmap(ptr_timer, AXI_TIMER_MAP_SIZE);
	munmap(ptr_customized_IP, XADDER_MAP_SIZE);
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

#define AXI_TIMER_MAP_SIZE 0x10000  // Taken from system-user.dtsi file, reg = <0x42800000 0x10000>; the second value is the size

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <time.h>

typedef unsigned int uint;

typedef struct { // Taken from https://www.xilinx.com/support/documentation/ip_documentation/axi_timer/v2_0/pg079-axi-timer.pdf
	uint TCSR0;	       // Description:		Timer 0 Control and Status Register             // Address Space Offset:	00h
	uint TLR0;	       // Description:		Timer 0 Load Register                           // Address Space Offset:	04h
	uint TCR0;	       // Description:		Timer 0 Counter Register                        // Address Space Offset:	08h
	uint RSVD0;	       // Description:		Reserved                                        // Address Space Offset:	0Ch
	uint TCSR1;	       // Description:		Timer 1 Control and Status Register             // Address Space Offset:	10h
	uint TLR1;	       // Description:		Timer 1 Load Register                           // Address Space Offset:	14h
	uint TCR1;	       // Description:		Timer 1 Counter Register                        // Address Space Offset:	18h
	uint RSVD1;	       // Description:		Reserved                                        // Address Space Offset:	1Ch
} __attribute__((packed)) TIMER_REG_MAP_t;


#define ARRAY_SIZE 10			//tamaño de los arreglos.

//ADDER
int adder(void *ptr_customized_IP,float A[ARRAY_SIZE],float B[ARRAY_SIZE],float Y[ARRAY_SIZE]){
	
	int i;	

	// Fill arrays
	for(i = 0; i < ARRAY_SIZE; i++){
		*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_A_BASE+i*sizeof(float))) = *(unsigned *)(A+i);
		*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_B_BASE+i*sizeof(float))) = *(unsigned *)(B+i);		
	}

	// AP START To 1
	*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_AP_CTRL)) = 0x01;

	// Polling looking for process ready
	while(
	(*((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_AP_CTRL)) >>1)&0x01 == 0
	){}

	// Read resulta
	for(i = 0; i < ARRAY_SIZE; i++){
		*(unsigned *)(Y+i) = *((unsigned *)(ptr_customized_IP + XADDER_AXILITES_ADDR_Q_BASE+i*sizeof(float)));
	}
	return 0;
}

int main(int argc, char **argv)       //main
{
	int fd; // file descriptor for AXI Lite device
	int fd_timer;  // file descriptor for timer device
	char uiod[]="/dev/uio0";	//UIO device file
	char uiod_timer[]="/dev/uio1";	//UIO device file
	void *ptr_customized_IP;   // puntero a la base del IP personalizado creado en HLS
	volatile TIMER_REG_MAP_t *ptr_timer; // puntero a la base del dispositivo AXi Timer

	float A[ARRAY_SIZE];
	float B[ARRAY_SIZE];
	float Q_hw[ARRAY_SIZE];
	float Q_sw[ARRAY_SIZE];
	int i;
	
	uint Timer_Value; 
     
	clock_t start, end;		//inicializa variables para medir tiempo de ejecución
	double cpu_time_used;

	/* Open the UIO device file */
	fd = open(uiod, O_RDWR);
	if (fd < 1) {
		perror(argv[0]);
		printf("Invalid Adder UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* Open the UIO device file */
	fd_timer = open(uiod_timer, O_RDWR);
	if (fd_timer < 1) {
		perror(argv[0]);
		printf("Invalid Timer UIO device file:%s.\n", uiod);
		return -1;
	}
	
	/* mmap the Adder UIO device */
	ptr_customized_IP = mmap(NULL, XADDER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
	
	/* mmap the XTimer UIO device */
	ptr_timer = mmap(NULL, AXI_TIMER_MAP_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd_timer, 0);
	
	ptr_timer->TLR0 = 0x00000000;  // Load register equal to zero
	ptr_timer->TCSR0 = 0x00000020; // Load timer with value in TLR0
	Timer_Value = ptr_timer->TCR0; // Read counter register value
	
	// Generate seed
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		A[i] = 1.0*i;
		B[i] = 2.0*i;
		Q_sw[i] = A[i]+B[i];
	}

	// Start timer
	start = clock();
	
	ptr_timer->TCSR0 = 0x00000080; // Enable timer (counter starts running)
	
	// Execute
	adder(ptr_customized_IP,A,B,Q_hw);
	
	ptr_timer->TCSR0 = 0x00000000; // Disable timer (counter halts)
	Timer_Value = ptr_timer->TCR0; // Read counter register value
	
	// Stop timer
	end = clock();
	cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;

	// Reveal data
	printf("Data available \n");
	printf("Execution time: %lf.\n", cpu_time_used);
	printf("Counter value: %u.\n", Timer_Value);
	
	for(int i = 0; i < ARRAY_SIZE; i++)
	{
		// Print values
		printf("Software: %f, Hardware: %f \n", Q_sw[i], Q_hw[i]);
	}
	
	munmap(ptr_timer, AXI_TIMER_MAP_SIZE);
	munmap(ptr_customized_IP, XADDER_MAP_SIZE);
}
```

5. Comprobar si la app está habilitada:

```bash
petalinux-config -c rootfs
```

Una vez que se abra el menu en la terminal, deberá seleccionar la opción ***apps*** y verificar que la app se encuentra seleccionada. El resultado debe verse similar a la siguiente imagen:

![Ventana emergente que comprueba que la app efectivamente fue cargada](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/verificar_app_cargada.png)

Figura 4 - Ventana emergente que muestra como se carga la aplicación.

6. Compilar la aplicación, siguiendo los siguientes pasos:

6.1. Editar el archivo Makefile de la aplicación, disponible en _project-spec/meta-user/recipes-apps/test-adder/files/Makefile_ y colocar el siguiente contenido:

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

6.2. Ejecutar:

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

Figura 5 - Dirección IP local

En caso de que el servidor envíe un error, rechazando su conexión, una posible solución es la instalación del paquete **ssh**, con el comando ```sudo apt-get install ssh```. Al realizarse la transferencia del archivo, se solicita la contraseña de su computadora, o en su defecto, la del usuario que está recibiendo la transferencia. A partir del siguiente paso, los comandos utilizados se ejecutan **en su computadora**, por lo que se debe abrir una nueva ventana de la terminal.

4. Debe navegar a la carpeta donde se realizó la transferencia del archivo en su computador, con el comando ```cd /directorio_destino```, y descomprimir los archivos con el comando:

```bash
tar -xvf files.tar
```

5. Realice la copia de los archivos generados después de descomprimir, a excepción del archivo **files.tar**, a la tarjeta SD, contenedora de los archivos del sistema operativo. La copia de los archivos se debe realizar en la partición ***BOOT***

**Nota:** Al realizar una conexión o desconexión de la tarjeta SD en la placa *ZedBoard*, se debe ejecutar con la **tarjeta *Zedboard* apagada**, para evitar daños o datos corruptos.


6. Instalar el paquete minicom, con el comando ```sudo apt-get install minicom```.


7.Conectar la tarjeta SD después de la transferencia a la *ZedBoard*, encender la tarjeta, y conectarla en el puerto USB de su computador, utilizando el puerto **UART** de la tarjeta.

8. Revisar los resultados de las recientes conexiones a su computadora, utilizando el comando ```dmesg```, y verificar el puerto serial asignado a la tarjeta, obteniendo resultados similares a la siguiente imagen:

![Puerto](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Puerto.png)

Figura 6: Puerto serial asignado a *ZedBoard*

9. Utilizar el comando ```sudo minicom -s```.

10. Ingresar en el menú del *minicom*, a la pestaña **Serial port setup**, y modificar el puerto, utilizando la letra *A* en el menú. Se debe modificar el puerto de conexión, utilizando la ruta ```/dev/puerto_de_tarjeta```. A continuación, se muestra una imagen del menú inicial de *minicom*

![minicom](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/menu_minicom.png)

Figura 7: Menú inicial de minicom

11. Presionar **Enter** para volver al menú principal, y seleccionar la opción en el menú **Exit**. 

12. A continuación, se presenta un mensaje, y al presionar **Enter** aparece un usuario llamado *Zynq*. Bajo el usuario, se ejecuta el comando ```boot```, y se utilizan las siguientes credenciales de inicio de sesión: 

  **Usuario**: root
  **Contraseña**: root

13. Ejecutamos el módulo para el _uio_ y enlistamos los módulos levantados:

```bash
modprobe uio_pdrv_genirq
lsmod
```

14. Verificamos que el módulo haya sido ejecutado con:

```bash
ls /sys/class/uio
```

El resultado debe ser ```uio0``` y ```uio1```. Además para conocer cual de estos responde al IP customizado y cual pertenece al AXI Timer, se debe ingresar a alguno de los dos directorios con el comando  ```cd /sys/class/uio/uio0```, y dentro de este directorio se abre el archivo ***name*** con el comando cat ```cat name```.

15. Correr la aplicación:

```bash
test-adder
```

El resultado debe ser como el siguiente:

![Salida obtenida después de ejecutar el programa](https://github.com/cadriansalazarg/InterfacesZynq/raw/master/wikiimages/AXI_Lite_Output_Screenshot.png)

Figura 8 - Resultado de la ejecución en PetaLinux

16. Una vez probada la aplicación, se puede usar el comando ```rmmod uio_pdrv_genirq``` para eliminar el módulo _uio0_. Para comprobar que el módulo ya no está, simplemente se puede correr la aplicación nuevamente desplegando esta un mensaje de error o correr ```ls /sys/class/uio```.