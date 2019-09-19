# Introducción

Para el diseño de maquinas de Estado algorítmico, se establece el siguiente proceso
 
1.  Elaborar un diagrama de flujo que describa la funcionalidad deseada.
2.  Identificar los componentes del DataPath. 
3.  Identificar las señales necesarias para controlar el Datapath y la interconexión. 
4.  Especificar la unidad de control (FSM) utilizando diagramas de estado. 
5.  Simulación y pruebas.


# Lab 5: Multiplicador

## Descripción general del sistema: (tomado del documento de clase)

El algoritmo de multiplicación que se implementa se basa en productos parciales (PP). Se realiza la multiplicación iniciando con el bit menos significativo del multiplicador, el resultado de la multiplicación se suma al primer producto parcial y se obtiene  el segundo producto parcial; si el bit del multiplicador es `0` no se afecta el contenido de PP, por lo que no se realiza la suma. A continuación se realiza la multiplicación del siguiente bit (a la izquierda del LSB) y el resultado se suma al producto parcial pero corrido un bit a la izquierda. Este proceso continua hasta completar todos los bits del multiplicador y el último producto parcial es el resultado final. 

La descripción de la operación esta en las presentaciones de clase 

## Descripción de la caja Funcional  (in/out)

La caja funcional o caja negra   tiene como entradas multiplicando y el multiplicador **(A y B)**, señales de **m** bits cada una. la salida es el resultado de la multiplicación **PP** (Bus de 2m Bits). Ademas, la señal de reloj (**CLOCK**), entrada. Las señales **INIT** y **DONE**, entrada y salida, se utilizan para iniciar el proceso de multiplicación e indicar que el resultado esta a disponible respectivamente


![multi caja funcional](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab05_multiplicador_ASM/doc/multi2.png)

## Descripción funcional:

Según la descripción se procede a elaborar un diagrama de flujo que describa la funcionalidad deseada.

![multi diagrama](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab05_multiplicador_ASM/doc/multi3.png)


## Datapath:

A partir de este diagrama, se identifican 6 componentes  que conforman el datapath, y las señales de control y estados

![datapath_verolog](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab05_multiplicador_ASM/doc/multi4-verilog.png)


## Unidad de Control:

Se especificar la unidad de control (FSM) utilizando diagramas de estado, generados a partir del diagrama de flujo

![multi_UC](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab05_multiplicador_ASM/doc/multi5-verilog.png)

## HDL

Una vez realizada la especificación y los diagramas se procede a realizar la descripción del  hardware  con ayuda de CAD. para ello se describe el hardware en verilog y se encuentra en este [link](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/tree/master/lab/lab05_multiplicador_ASM)


```verilog

module multiplicador( input [2:0] MR,  input [2:0] MD, input init, input clk, output reg [5:0] pp, output reg done);

reg sh;
reg rst;
reg add;
reg [5:0] A;
reg [2:0] B;
wire z;

reg [2:0] status =0;

// bloque comparador 
assign z=(B==0)?1:0;

//bloques de registros de desplazamiento para A y B
always @(posedge clk) begin
 if (rst) begin
    A = {3'b000,MD};
    B = MR;
 end else begin 
    if (sh) begin
        A= A << 1;
	B = B >> 1;
    end
  end
end 

//bloque de add pp
always @(posedge clk) begin
  if (rst) begin
    pp =0;
 end else begin 
    if (add) begin
        pp =pp+A;
    end
 end
end

// FSM 
parameter START =0,  CHECK =1, ADD =2, SHIFT =3, END1 =4;
always @(posedge clk) begin
case (status)
START: begin
	sh=0; add=0;
	if (init) begin
		status=CHECK;
		done =0; rst=1;
	end
	end
CHECK: begin 
	done=0; rst=0; sh=0;
	add=0; 
	if (B[0]==1)
		status=ADD;
	else
		status=SHIFT;
	end
ADD: begin
	done=0;	rst=0;	
	sh=0;		add=1;
	status=SHIFT;
	end
SHIFT: begin
	done=0;	rst=0;
	sh=1;		add=0;
	if (z==1)
		status=END1;
	else
		status=CHECK;
	end
END1: begin
	done =1;	rst =0;
	sh =0;	add =0;
	status =START;
end
 default:
	status =START;
endcase 
end 

endmodule
```
## Simulación de Funcionamiento 
Luego de realizar la descripción de multiplicador en verilog y antes de realizar la implementación, se realiza el test del sistema para lo cual se diseña el archivos de testbench y se genera la simulación

### Generar el testbench 

```verilog
module testbench; 
// Inputs
reg [2:0] MR;
reg [2:0] MD;
reg init;
reg clk;

// Outputs
wire [5:0] pp;
wire done;

multiplicador uut (.MR(MR), .MD(MD), .init(init), .clk(clk), .pp(pp), .done(done));

always #1 clk = ~clk;

initial begin
 #10 init = 0;
 clk = 0;
 MD=0;
 for (MR = 0; MR < 8; MR = MR + 1) begin
	if(MR==0)begin
            MD=MD+1;
	end
	#2; init = 1;
	#2; init = 0;
	#25 $display("el valor de %d * %d = %d", MD,MR,pp) ;
 end
end
endmodule

```
### Simulación

![simulacion](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab05_multiplicador_ASM/doc/tb_multi.jpg)

## Adicional 

1. Implementar el diseño en la FPGA
2. Modificar o Añadir los bloques necesarios para realizar la multiplicación de 16 bit  y que  la visualización  en 4 display de 7 segmentos.

# Ejercicio Divisor

Diseñar la arquitectura (Unidad de Control  y Datapath) de un Divisor de 16 bits sin signo.

El sistema, además debe tener la señal de inicialización de la división `INIT`, la señal de  terminar la operación `Done`. para ello:

1. Definir la caja negra.
2. Definir el Flujo de datos. 
3. Definir la Arquitectura de datapath.
4. Definir la FSM de la Unidad de Control.

# Lab 6: Unidad de suma, resta, multiplicación, división y visualización BCD

La unidad aritmética, es tal que cuenta con componentes para realizar operaciones aritméticas. cada operación aritmética es ejecutada acuerdo al código de la operación. 

Como ejercicio académico, se propone construye una unidad con 4 operaciones aritméticas: suma, resta, multiplicación y división.  de igual manera, el resultados se visualiza en los display de siete segmentos. El flujo de datos y la selección de la operación se realiza acorde a la señal opcode, y segun la siguiente tabla:


opcode | operación  enteros positivos
00| suma
01| resta 
10|  multiplicación
11| división 

Por lo tanto, la unidad debe contar con:

1. Los dos puertos de entrada A y B. cada uno de  3 bits.
2. La señal `opcode` de dos bits, para configurar la operación que se realiza con los datos de `portA` y `portB`.
3. La a visualización de unidad debe tener las salidas de los 4 ánodos, `An`  y las 7 señales de los cátodos, `sseg`.
4. Para las FSM  y las visualización dinámica, se debe incluir la señal de `clk` de entrada.
5. la señal de reset del sistema

## Diagrama de caja negra

Según las especificaciones anteriormente descrita, la caja funcional de la unidad aritmética propuesta es:

![caja negra](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab06_Unidad_aritmetica/doc/cajanegra.png)


## Diagrama estructural

![estructural](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/blob/master/lab/lab06_Unidad_aritmetica/doc/diagraEstructural.png)

El diagrama estructural, se soporta en los componentes desarrollados en los anteriores laboratorios. De esta manera,  tanto el sumador, el multiplicador  y el Display, son tomados de los lab2, lab5 y lab4  respectivamente. Adicional a la estructura de cada operación se encuentra el decodificador  y el multiplexador.

# Implementación

1. Definir el diagrama estructurar interno de cada bloque funcionar 
2. Descargar la estructura propuesta de la  Unidad Aritmética [lab06 unidad Aritmética](https://github.com/Fabeltranm/SPARTAN6-ATMEGA-MAX5864/tree/master/lab/lab06_Unidad_aritmetica). Este proyecto cuenta con el archivo `alu.v` y, tiene la carpeta `src` que cuenta con las 5 carpetas de cada componente.
3. Implementar `alu.v` en la FPGA, y  comprobar el funcionamiento  de la suma la multiplicación y la visualización
4. Incluir el  HDL para le divisor  realizado en el ejercicio anterior, en la carpeta `src/divisor`  y, adicione los archivos e instanciar el bloque divisor.
5. Diseñar el bloque restador, adicionar dicho bloque a la respectiva carpeta e instanciar el modulo en `alu.v`.
6. Realizar el testbench del bloque alu.
7. implementar el sistema completo en la FPGA.
  

 

