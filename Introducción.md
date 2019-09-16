# FPGA?

Book 1:[FPGAs For Dummies eBook](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/misc/FPGAs_For_Dummies_eBook.pdf)

# Procesos de Diseño Digital

TODO

# Ejercicio 1 - Diseño de sumador 1 bit 

## Especificación
Diseñar un sumador de un bit A y un bit B completo. Es decir el sumador cuenta con carrier  y se comporta acorde a la siguiente tabla de verdad.

A  | B  | Cin | Out | Cout 
-- | -- | --  | --  |  --
0| 0 | 0 |0 | 0
0| 0 | 1 | 1| 0
0| 1 | 0 | 1| 0
0| 1 | 1 | 0| 1
1| 0 | 0 | 1| 0
1| 0 | 1 | 0| 1
1| 1 | 0 | 0| 1
1| 1 | 1 | 1| 1

## Bloque Funcional

Según la especificación del sumador completo de 1 bit. se deduce que el bloque o modulo funcional esta dado por la siguiente gráfica: 

![Sumador 1bit](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab01-sumador1b/doc/bloqSum1b.jpg)

## Lógica Combinacional 

Optimizando el circuito, según la Tabla de verdad , podemos observar que la lógica combinación del ejercicio propuesto esta dada por:

![Sumador 1bit](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab01-sumador1b/doc/sum1bPuertas.jpg)
 
## Implementación HDL verilog

Antes que nada  verifique que tenga el programa para sintetizar la descripción de hardware.

### Descripción Funcional 

Una vez abierto el  framework  de su preferencia, digitar o copiar el siguiente código, si lo prefiere puede descargar el código del repositorio en este [link](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/tree/master/lab/lab01-sumador1b)

```verilog

module sum1bcc_primitive (A, B, Ci,Cout,S);

  input  A;
  input  B;
  input  Ci;
  output Cout;
  output S;


  wire a_ab;
  wire x_ab;
  wire cout_t;

  and(a_ab,A,B);
  xor(x_ab,A,B);

  xor(S,x_ab,Ci);
  and(cout_t,x_ab,Ci);

  or (Cout,cout_t,a_ab);

endmodule
```
Observe que el HDL inicia con la descripción del módulo ``` sum1bcc_primitive.v``` : Se definen las  entradas  y salidas del bloque funcional , tal cual  como se estaba especificado en el bloque funcional

Luego se instancia las respectivas puertas lógicas (AND, OR, XOR), acorde a los resultados de la lógica de la tabla de verdad. Se resalta la definición de tres componentes ```a_ab, x_ab, cout_t ``` , de tipo ```wire ```, que no es  mas que 'cables' utilizados para conectar las salidas y entradas de unos módulos, en el actual ejemplo son conexiones de puertas. 


Sin embargo,  como su nombre lo indica se esta realizando una descripción funcional del módulo, y en este sentido, podemos tener varios  tipos de descripción. en el archivo ``` sum1bcc.v```, pueden observar la siguiente descripción:

```verilog
module sum1bcc (A, B, Ci,Cout,S);

  input  A;
  input  B;
  input  Ci;
  output Cout;
  output S;

  reg [1:0] st;

  assign S = st[0];
  assign Cout = st[1];

  always @ ( * ) begin
  	st  = 	A+B+Ci;
  end
  
endmodule
```

Se evidencia que esta nueva descripción cuenta con un  ```  Reg ```  de 2 bits ``` st ```. ``` Reg ``` , en este sentido, representan un elemento de almacenamiento de datos y conserva dicho valor hasta que se les asigna el siguiente valor.


### Simulación ISIM
General la simulación visual  y forzar la entradas A B y Ci a clock para  validar todas las posibles entradas.
Comprobar su funcionamiento.

# Ejercicio 2 - Diseño de sumador 4 bit 

A partir del bloque funcional del sumador de 1 bit se puede construir el sumador de 4 bits. para ello se debe instancia 4 bloques sumadores de 1 bit.

### Bloque Funcional

![Sumador 4bit](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/sum4bgeneral.jpg)

Teniendo en cuenta que el sumador en paralelo de 4 bits, se puede construir a partir de la  implementación de sumadores de 1 bit, el diagrama de bloques es:

![Sumador 4ibit](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/sum4b.jpg)


### Descripción Funcional 

Como ejercicio académico, se presenta la descripción funcional del sumador de 4 bit, a partir de 4 módulos sumadores de 1 bit. Para instanciar estos módulos sumadores de 1 bit se debe usar la siguiente sintaxis

```verilog
nameOfModule  nameOfInstance(.port1(signal1),..,.portn(signaln))
```

Donde ```nameOfModule``` es el  nombre del módulo a instanciar, para este ejemplo es ```sum1bcc```.  ```nameOfInstance```, el nombre local que se le da a los módulos. Y ```Port1 ... portn``` los puertos tanto de entrada como salida del módulo instanciado. De esta manera, la descripción funcional podrá ser mas una descripción estructural organizada  gracias a la biblioteca del componente creado anteriormente; ```sum1bcc```

Cree un nuevo proyecto, y construya un archivo llamado Sum4bcc.v, y adicione el siguiente HDL del sumador de 4 bits:

```verilog

module sum4bcc (xi, yi,co,zi);

  input [3 :0] xi;
  input [3 :0] yi;
  output co;
  output [3 :0] zi;

  wire c1,c2,c3;
  sum1bcc s0 (.A(xi[0]), .B(yi[0]), .Ci(0),  .Cout(c1) ,.S(zi[0]));
  sum1bcc s1 (.A(xi[1]), .B(yi[1]), .Ci(c1), .Cout(c2) ,.S(zi[1]));
  sum1bcc s2 (.A(xi[2]), .B(yi[2]), .Ci(c2), .Cout(c3) ,.S(zi[2]));
  sum1bcc s3 (.A(xi[3]), .B(yi[3]), .Ci(c3), .Cout(co) ,.S(zi[3]));


endmodule

```
Observe que hay 4 instancias de **sum1bcc**, y por lo tanto, se debe adicionar el archivo sum1bcc.v a la raiz del actual proyecto. 
En conclusión el proyecto de sumador de 4 bit, debe tener dos archivos de HDL: sum4bcc.v y sum1bcc.v. Donde sum4bcc.v es el top del proyecto.

### TestBench

Para la generación de estímulos de la señales de entrada y ver la respuesta de la señales de salida, se puede hacer uso  de un módulo  Verilog  que  genere dichas pruebas. 

![Testbench](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/testbench.jpg)

Para probar el módulo diseñar se debe construir el archivo testbench.v  en el cual se generan los estímulos en el tiempo  de las señales de entrada.

![test2](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/testbench2.jpg.png)


Para generar el archivo testbech.v , se recomienda seguir el procedimientos de este [link](https://www.xilinx.com/support/documentation/sw_manuals/xilinx10/isehelp/ise_c_simulation_test_bench.htm) y  copie en el archivo lo siguiente:

```` verilog
module testbench;

  // Inputs
  reg [3:0] xi;
  reg [3:0] yi;

  // Outputs
  wire co;
  wire [3:0] zi;

  // Instantiate the Unit Under Test (UUT)
  sum4b uut (
    .xi(xi), 
    .yi(yi), 
    .co(co), 
    .zi(zi)
  );

  initial begin
  // Initialize Inputs
    xi=0;
    for (yi = 0; yi < 16; yi = yi + 1) begin
      if (yi==0)
        xi=xi+1;
      #5 $display("el valor de %d + %d = %d", xi,yi,zi) ;
    end
  end      

endmodule

````
Una vez, copie el archivo genere la simulación  y revise los resultados  dados

### Implementar el diseño en la FPGA

Para la implementación física del diseño, sumador 4bit,  se debe realizar el mapeo de los puertos de entrada y salida del componente diseñado, en este caso sumador de 4 bit, con los pines físicos de la FPGA  que alojara el diseño electrónico.

![mapeo](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/sum4b%20mapeoFPGA.jpg)

Antes de implementar en la FPGA la sintetización , se debe  crear/editar el Archivo UCF o XDC, para ISE o VIVADO. Para mayor información se recomienda leer la guia de User Constraints File de Xilinx de este [link](https://www.xilinx.com/support/documentation/sw_manuals/xilinx14_7/cgd.pdf) 

#### crear el UCF User Constraints File 
The User Constraint File (UCF), es un archivo  generado por el usuario, y donde se declara explicitamente las restricciones de implementanción. El archivo UCF da la información  para conectar los puertos de entrada y salida de diseño, sum4b, con los pines físicos de la FPGA.

Para mayor información se recomienda descargar y leer el datasheet de la tarjeta que este usando en el proyecto. A continuación se presenta un pequeño listados de las tarjetas y los archivos UCF de las mismas.

* [QUACHO-BASIC-AT](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/wiki) 
* [Basys 2 ](https://reference.digilentinc.com/reference/programmable-logic/basys-2/reference-manual) descargar  [UCF master](https://reference.digilentinc.com/_media/reference/programmable-logic/basys-2/basys2_100_250general.zip)

Si se toma como ejemplo la tarjeta de desarrollo **Basys 2**, se observa en el esquemático la conexión de los interruptores y los leds  con los pines de la FPGA SPARTAN 3E.  Por lo tanto, al crear el archivo UCF, se debe tener en cuenta este mapa de conexiones:

![basys2](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab02-sumador4b/doc/basys2.png)

Hay varios métodos para crear el archivo UCF, por ahora, se realiza con el editor de texto.  Para ello en la carpeta del proyecto crear el archivo  `sum4b.ucf`. luego  copiar en dicho archivo la siguiente 

```
# Pin assignment for LEDs  of out sum
NET "co" LOC = "N5" ;  # Bank = 2, Signal name = LD4
NET "zi<3>" LOC = "P6" ; # Bank = 2, Signal name = LD3
NET "zi<2>" LOC = "P7" ; # Bank = 3, Signal name = LD2
NET "zi<1>" LOC = "M11" ; # Bank = 2, Signal name = LD1
NET "zi<0>" LOC = "M5" ;  # Bank = 2, Signal name = LD0

# Pin assignment for SWs
NET "xi<3>" LOC = "N3";  # Bank = 2, Signal name = SW7
NET "xi<2>" LOC = "E2";  # Bank = 3, Signal name = SW6
NET "xi<1>" LOC = "F3";  # Bank = 3, Signal name = SW5
NET "xi<0>" LOC = "G3";  # Bank = 3, Signal name = SW4

NET "yi<3>" LOC = "B4";  # Bank = 3, Signal name = SW3
NET "yi<2>" LOC = "K3";  # Bank = 3, Signal name = SW2
NET "yi<1>" LOC = "L3";  # Bank = 3, Signal name = SW1
NET "yi<0>" LOC = "P11";  # Bank = 2, Signal name = SW0

```
#### Generar el bitstream

Por último, se crear el archivo bitstream. Archivo que contiene la información de programación para un FPGA. Es decir contiene el flujo de bits  especifico  para cada FPGA y que se comporte acorde al diseñado.

* En ISE DS,  se debe hacer doble clic en **"Generate Programming File"** para generar el archivo de bits y descargarlo en su placa FPGA. 

#### Cargar  bitstream a FPGA

Según el el IDE que este usando debe seleccionar el software con el que va a cargar el bitstream a la FPGA

* iMPACT (Xilinx): En ISE DS, hacer doble clic en  **"Configure Target Device"** y sigas las instrucciones
* Digilent:  TODO
* OpenOCD:   TODO


# Ejercicio 3 - Diseño BCD-7seg

En este punto, ya se estar en la capacidad de describir e implementar Hardware sencillo, con la ayuda de herramientas computaciones.  y como se vio en los dos ejemplos anteriores, la suma se visualiza en leds,  algo que es difícil para  validad visualmente la respuesta. Por lo tanto, es aconsejable tener una visualización mas acorde a las necesidades, como por ejemplo  visualizar los resultados en el [ Display 7 Segmentos](https://en.wikipedia.org/wiki/Seven-segment_display) 

En este Ejercicio se propone que realicen el diseño, sintentización e implementación del Display de 7 sergmentos, el cual permita visualizar números  en representación hexadecimal (0x0 a 0xF).  En el siguiente gráfico, se observa cual es el funcionamiento deseado del display:


![gif display](https://upload.wikimedia.org/wikipedia/commons/2/2b/Seven_segment_display-animated.gif)

Imagen tomada de [User:Guam + Various](https://commons.wikimedia.org/wiki/File:Seven_segment_display-animated.gif)

A continuación se presentan los pasos recomendados para el ejercicio:

**Definir la caja funcional del BCD**: 

![bcd_black](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab03-BCD2SSeg/doc/BCD2SSeg.jpg)

Si observa la caja negra/ funcional  ademas  de la salidad de 7 segmentos contiene  una salida `An`. esta salida es para conectar eventualmente el ánodo del display y  poder hacer visualización dinámica, cuando se tiene mas de un display 









conectado.


**Definir la descripción Funcional**

Para ello recuerde  que puede hacer uso, bien sea, de las tablas de verdad o de la descripción algorítmica del BCD a  siete segmentos. Recuerde que cada Segmento es una salida  del diseño. Ejemplo, si desea  visualizar el número **1**, la salida seria  de `Sseg es 0110000`. observe la gráfica a continuación, para generar las salidas acorde al número de entrada.

![sseg](https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/7_segment_display_labeled.svg/1024px-7_segment_display_labeled.svg.png)


* Definir en  HDL el comportamiento del sistema ** :  Use Verilog para hacer la descripción funcional
**simulación de Sistema** :  Use el Testbench para este fin.
**Implementación en la FPGA** :   crea el archivo UCF o XCF  e implemente  en la FPGA el sistema diseñado.  En la siguiente gráfica  se da un ejemplo de la implementan del `BCD to SSEG` en la tarjeta Basys2 


![bcd_impl](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab03-BCD2SSeg/doc/BCD2SSeg_imple.jpg)


**Compruebe el funcionamiento**

> **NOTA:** La solución del ejercicio la encuentra en el siguiente [link](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/tree/master/lab/lab03-BCD2SSeg)


**Bonus**.  implementar  la visualización dinámica de 4 displays 



# Ejercicio 4 - Visualización Dinámica 4 Display- Segmentos


Si el diseño digital de algún sistema se requiere mas de un display de 7 segmentos, es necesario  generar una visualización tal que sea necesario el menor número de pines para conectar todos los display en con la FPGA.

Por ahora, se ha visualizado el números en un solo display de 7 segmentos. Pero en la mayoría de los casos, los 7 pines de los cátodos están inter-conectados entre cada display, como se observa en la figura:

![conex](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab04_display_7segx4/doc/conex.png)

Por lo tanto, se debe  realizar una multiplexación  entre los Anodos de cada Display, con el fin de visualizar en cada display un número diferente.  En otras palabras, en cada instante de tiempo, solo un display se encuentra activo. En este sentido, se debe garantizar que el destello en la visualización entre cada display no se perciba. Para ello, cada display debe activarse máximo cada 16 ms.

Visualmente esto se entiende mas con la siguiente simulación, donde se desea visualizar el  número en representación hexadecimal `0x4321`:


![diagrama](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab04_display_7segx4/doc/4sseg.jpg)


## Diagrama Caja negra 

Como siempre, antes de realizar la descripción del hardware se debe diseñar la caja funcional del modulo, con las entradas y salidas

![diagrama caja negra ](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab04_display_7segx4/doc/display_7segx4.jpg)

En este sentido, se adiciona al HDL de siete segmentos 4 señales de control para el LCD, llamadas An. cada bit de la señal `An` debe ser modificado en el tiempo, con el fin de activar solo un display.  

## Diagrama Estructural 

![estructural](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab04_display_7segx4/doc/display_7segx4_Diag_Estructural.jpg)

Se evidencia que se deben construir cuatro módulos  básicos, de los cuales uno de ellos esta descrito en el ejercicio anterior, [BCDtoSSeg.v](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab04_display_7segx4/src_ise_basys2/display_7segx4/BCDtoSSeg.v) . Los otros tres bloques son:

* Divisor de frecuencia: Su función es dividir la frecuencia de  `clk` de entrada, en el tiempo requerido para cada camvio de ánodo
* Selector de Ánodo: Sincronizado con la frecuencia  que genera el divisor, cambia en cada instante de tiempo el  ánodo, se puede ver como un registro de desplazamiento del bit 0 `1110 1101 1011 0111`
* Selector de Datos: dependiendo del ánodo activado, activa los datos correspondientes.

## HDL
En el siguiente [link](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/tree/master/lab/lab04_display_7segx4)  esta la descripción del hardware que se implementa para visualizar un número hexadecimal de 32 bits en 4 display de 7 segmentos.

1. construya el proyecto a partir del HDL dado
2. Simular el funcionamiento
3. Implementar el diseño en la FPGA
4. Modificar o Añadir los bloques necesarios para que la visualización sea en representación Decimal y no Hexadecimal.

