## Descripción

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


## Requisitos previos:

1. Ya se relizó el primer tutorial localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo)

2. Ya se realizó el segundo tutorial localizado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/wiki/Creaci%C3%B3n-de-aplicaci%C3%B3n-en-C,-y-ejecuci%C3%B3n-en-sistema-m%C3%ADnimo)

2. La persona se encuentra conectada al servidor de la Escuela de Ingeniería Electrónica.

3. Se realizó *en el servidor* la creación del IP Core y la creación del bitstream del proyecto que toma como base este tutorial situado [aquí](https://github.com/cadriansalazarg/InterfacesZynq/tree/master/Sumador_AXI_Lite). Ya que se necesita incorporar el archivo bitstream al proyecto en PetaLinux para su ejecución desde el sistema operativo.

3. Ya se setearon las variables de ambiente de PetaLinux.

4. Se encuentra dentro de la carpeta /home/usuario/PetaLinux_Folder/Petalinux_ZedBoard



A nivel de funcionamiento, tenemos dos ciclos _for_, donde el primero sumará A y B (primero) y las cargará en Q (segundo). Los datos serán transferidos por _AXILite_.

1. Crear un nuevo proyecto sin archivos en el Vivado HLS. Es decir, sin seleccionar ningún archivo para _Top Function_, _Testbench_.

2. Crearemos un archivo llamado _adder.c_ (código en C, dando clic en "New File") con el siguiente contenido:

````
#include "adder.h"

void adder(float A[SIZE],float B[SIZE],float Q[SIZE])
{
// Si prefiere colocar un nombre "alias" al bus, puede colocar "bundle=NombreDelBus"
// Se utiliza register para capturar los datos del arreglo y almacenarlos en el IP Core
// La interface es AxiLite
#pragma HLS INTERFACE s_axilite port=return
#pragma HLS INTERFACE s_axilite register port=A
#pragma HLS INTERFACE s_axilite register port=B
#pragma HLS INTERFACE s_axilite register port=Q
	// Buffers
	float A_A[SIZE];
	float B_A[SIZE];
	float Q_A[SIZE];
	int i;
	// Load buffers
	for(i = 0; i < SIZE; i++)
	{
	//#pragma HLS PIPELINE
		A_A[i] = A[i];
		B_A[i] = B[i];
	}
	
	// Operations
	for(i = 0; i < SIZE; i++)
	{
	//#pragma HLS PIPELINE
		Q_A[i] = A_A[i] + B_A[i];
	}
	
	// Loading result
	for(i = 0; i < SIZE; i++)
	{
	//#pragma HLS PIPELINE
		Q[i] = Q_A[i];
	}
}
````

3. Crearemos el archivo header para el código en C. Este archivo se llamará _adder.h_ y tendrá el siguiente contenido:

````

#define SIZE 10

void adder(float A[SIZE],float B[SIZE],float Q[SIZE]);
````

4. Para concluir los códigos, se crea el _testbench_, con el nombre _adder_tb.c_, con el siguiente contenido:

````
#include <iostream>
#include "adder.h"
#include <iomanip>
#include <math.h>
using namespace std;

int main(void)
{
	// Variables
	float A[SIZE];
	float B[SIZE];
	float Q_hw[SIZE];
	float Q_sw[SIZE];
	int error = 0;

	// Generate seed
	for(int i = 0; i < SIZE; i++)
	{
		A[i] = 1.0*i;
		B[i] = 2.0*i;
		Q_sw[i] = A[i]+B[i];
	}
	// Send data
	adder(A, B, Q_hw);
	// Reveal data
	cout << "Data available:" << endl;
	for(int i = 0; i < SIZE; i++)
	{
		// Check delta
		float delta = Q_sw[i] - Q_hw[i];
		// Print values
		cout << "Software: " << Q_sw[i] << " Hardware: " << Q_hw[i] << " Delta: " << delta << endl;
		// Check delta
		if(fabs(delta) > 0.01) error++;
	}

	return error;
}

````
5. Después de copiados y generados los archivos anteriores, se deben incluir en el proyecto de Vivado HLS. Esto se logra dando clic derecho sobre "Sources" en el "Explorer", tal como aparece en la siguiente figura:

![](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/FileExplorer_TUT1LL.png)

Figura 1 - Importación de archivos en Vivado HLS

6. Agregar la función principal en el proyecto y asociar el TestBench, dando clic en el menú de ventana en _Project_, _Project Settings_, como en la siguiente figura:

![](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/FILESHLS.png)

Figura 2 - Vincular archivos al Vivado HLS

7. Se sintetiza el proyecto y se exporta a RTL para generar el IP Core, disponible en el menú principal en _Solution_.


## Creando el IP Core con script

Esta parte del turorial ilustra como debe crearse un bloque IP Core personalizado, utilizando un script tcl. Se asume que dentro de una carpeta, usted ya agregó los archivos adder.c, adder.h y adder_tb.c. Ahora, cree un nueva archivo y nombrelo como run_hls.tcl. Agregue el siguiente contenido al archivo:

````tcl
############################################################
## This file is generated automatically by Vivado HLS.
## Please DO NOT edit it.
## Copyright (C) 1986-2016 Xilinx, Inc. All Rights Reserved.
############################################################
open_project -reset FirstTest
set_top adder
add_files adder.c 
add_files -tb adder_tb.c 



open_solution -reset "solution1"
set_part {xc7z020clg484-1} -tool vivado
create_clock -period 10 -name default
#source "./computenetwork/solution1/directives.tcl"


csim_design
csynth_design
cosim_design
export_design -format ip_catalog

exit
````

Finalmente, ejecute el comando que se muestra a continuación desde la terminal:


````bash
/opt/Xilinx/Vivado_HLS/2016.4/bin/vivado_hls  -f run_hls.tcl
````

Y listo, se creará en este caso un directorio llamado FirstTest, que dentro de su directorio de archivos va contener el bloque ip que se debe agregar al vivado.

Nota: Vivado HLS debe utilizarse con scripts de manera obligatoria.


## Realizando la implementación del hardware con Vivado

Con el IP Core listo, hay que realizar las conexiones en la Zedboard e implementar el hardware para proceder a subirlo al proyecto de PetaLinux. 

1. Crear un nuevo proyecto en Vivado. El nombre del proyecto para nuestro caso es: _project_1_ y estará ubicado en la ruta _~$Vivado/_

2. Se importa el IP Core generado por el Vivado HLS al Vivado. Para ello, en el sidebar izquierdo, se da clic en _Project Settings_, luego se selecciona _IP_ y se entra en la pestaña _Repository Manager_. Ya dentro del manager, se da clic en el botón "+" y se localiza el IP Core en la siguiente ruta:

`NombreDelProyectoHLS/NombreDeSolucion/impl/ip`

Un ejemplo de ruta, para nuestro caso particular es:

`adder/solution1/impl/ip`

"Solution1" es el nombre de la solución de HLS, que es por defecto.

Después de añadir la ruta, se abrirá una ventana, donde corroboramos que el IP Core que creamos se encuentra dentro y luego, aceptamos.

3. Creamos un diagrama de bloques, donde colocaremos un _ZYNQ7 Processing System_ y corremos el _Run Block Automation_. Con esto, preconfiguramos la ZYNQ. Adicionalmente, añadimos el IP Core que creamos, que tendrá el nombre de _func_. Nos aparecerá la opción de _Run Design Automation_, la cual ejecutaremos.

4. Configuramos el ZYNQ, dando doble clic sobre el bloque. En la ventana que se abre (Re-customize IP), vamos a _Interrupts_ y habilitamos _Fabric Interrupts_. Luego, en PL-PS, habilitamos la IRQ_F2FP. Esta configuración debe resultar de la siguiente manera:

![](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/CustomizingZynq_TUT1LL.png)

Figura 3 - Agregar interrupciones al ZYNQ

5. Conectamos la interrupción del IP Core _func_ al _ZYNQ_ en el diagrama de bloques, que debe resultar de la siguiente forma:

![](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Block_TUT1LL.png)

Figura 4 - Diagrama de bloques del ejemplo en Vivado

6. Navegar a la pestaña "sources", presionar click derecho sobre el diseño, y seleccionar la opción "Generate Output Products" y presionar "Ok".

7. Seleccionando con clic derecho sobre el diseño, utilizar la opción "Create HDL Wrapper".

8. Ahora, bajo la pestaña "Program and Debug" seleccionar la opción "Generate Bitstream", en la siguiente ventana emergente, seleccionar la mayor cantidad posible en "Number of jobs" y seleccionar "Ok".

9. Al finalizar la creación del bitstream, navegar a la pestaña "File" y seleccionar la opción "Export -> Export Hardware", seleccionar la ventana "Include bitstream" y presionar "Ok".

**NOTA**: Seleccione un número alto de jobs, para mejorar la implementación del hardware en Vivado y la optimización del mismo.

## Creando el proyecto de PetaLinux e integrando la implementación del Hardware

### Creando el proyecto:

En buena teoría, con el hardware exportado podríamos correrlo en _Baremetal_ en la ZedBoard usando el Xilinx SDK, sin embargo, es hora de entrar a las grandes ligas y usarlo en PetaLinux. Para comenzar, nos ubicamos en nuestro directorio de trabajo, que en nuestro caso será:

````
~$PetaLinux/
````
1. Creamos un nuevo proyecto de PetaLinux, en este caso, se llamará _adder_ y usaremos la plantilla Zynq, compatible con la ZedBoard:

````
petalinux-create -t project -s /opt/Petalinux/bsp/avnet-digilent-zedboard-v2016.4-final1.bsp -n Petalinux1
````

### Configurando el dispositivo:

2. Para iniciar con el proceso de incorporación del hardware producido en el apartado anterior, debemos vincularlo mediante el siguiente comando:

````
petalinux-config --get-hw-description=/RutaAlProyecto/NombreDelProyecto/NombreDelProyecto.sdk/
````
En nuestro caso particular, de acuerdo con el apartado anterior, la ruta es:

````
petalinux-config --get-hw-description=../Vivado/project_1/adder.sdk/
````
Esto abrirá una ventana para configurar los argumentos de booteo. En esto debemos:

2.1. Seleccionar Kernel Bootarg

2.2. Deshabilitar (pulsando "N") la opción de _Generate Boot Args Automatically_

2.3. Seleccionar _User Set Kernel Bootargs_.

2.4. En el espacio que se abrirá, escribir:

````
console=ttyPS0,115200 earlyprintk uio_pdrv_genirq.of_id=generic-uio
````
Lo resultante deberá quedar como la siguiente imagen:

![](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/Bootargs_TUT1LL.png)

Figura 5 - Configuración de Bootargs

Después de eso, seleccionar _Save_ y luego salir usando _Exit_.

3. Se compila el árbol de dispositivos (device tree). Esto ayudará a que el Petalinux defina el dispositivo que usaremos (uio0), usando:

````
petalinux-config -c device-tree
````
Este comando crea nuevos archivos de configuración, que necesitamos tener en consideración para los siguientes pasos. Estos archivos son creados en la ruta relativa al root del proyecto:

````
components/plnx_workspace/device-tree-generation/
````
De los archivos internos, nos interesa el _pl.dtsi_.

4. Copiamos el contenido del archivo del _pl.dtsi_ con su editor de preferencia y, luego, lo copiamos al final del archivo _project-spec/meta-user/recipes-dt/device-tree/files/system-top.dts_. Además, realizamos los siguientes cambios:

4.1. En lugar de la primera llave que antecede al _amba_, colocamos un "&" antes de este: _&amba_.

4.2. Quitar _adder_0: _ de la línea posterior a _ranges_.

4.3. Reemplazar _compatible = "lnxs,adder_1.0"_ (en nuestro caso; _func_) por _compatible = "generic-uio"_.

Con todos estos cambios, el código dentro de _system-top.dts_ debe quedar similar al siguiente:

````
/dts-v1/;
/include/ "system-conf.dtsi"
/ {
};
&amba_pl {
        #address-cells = <1>;
        #size-cells = <1>;
        compatible = "simple-bus";
        ranges ;
        adder@43c00000 {
                compatible = "generic-uio";
                interrupt-parent = <&intc>;
                interrupts = <0 29 4>;
                reg = <0x43c00000 0x10000>;
                xlnx,s-axi-bus-addr-width = <0x8>;
                xlnx,s-axi-bus-data-width = <0x20>;
        };
};

````
5. Una forma para comprobar que la edición fue correcta y para recompilar el árbol de dispositivos, instalando nuestro IP Core como un "generic uio", es con el comando:

````
petalinux-build -c device-tree
````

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
project-spec/meta-user/recipes-apps/test-adder/test-adder/test-adder.c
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

````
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

````

Este es el código de la app, que permite interactuar con el hardware implementado, insertando datos y leyéndolos, con posibilidad de desplegarlos en pantalla. Para ello, el archivo final debe quedar similar o igual al siguiente:

````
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
````

10. Comprobar si la app está habilitada:

````
petalinux-config -c rootfs
````

11. Compilar la aplicación, siguiendo los siguientes pasos:

11.1. Editar el archivo Makefile de la aplicación, disponible en _project-spec/meta-user/recipes-apps/test-adder/test-adder/Makefile_ y colocar el siguiente contenido:

````
APP = test-adder

# Add any other object files to this list below
APP_OBJS = test-adder.o

all: build

build: $(APP)

$(APP): $(APP_OBJS)
	$(CC) $(LDFLAGS) -o $@ $(APP_OBJS) $(LDLIBS)

clean:
````

11.2. Ejecutar:

````
petalinux-build -x package
````

### Finalización y prueba del proyecto

12. Compilar el proyecto con:

````
petalinux-package --boot --format BIN --fsbl images/linux/zynq_fsbl.elf --fpga images/linux/design_1_wrapper.bit --u-boot --force
````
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