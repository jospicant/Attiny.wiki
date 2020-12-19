

## Variables

* La **Arquitectura del AVR** tiene **32 registros de trabajo** que dotan de eficiencia al código C ya que estos registros trabajan directamente sobre una **ALU** donde se puede operar con dos de ellos y devolver el resultado al registro en **un único ciclo de reloj**.

* Se debe intentar evitar el uso de **variables globales** ya que estas se posicionan en la memoria **SRAM** (memoria escasa) y para acceder a ellas, primero se cargan a un **registro de trabajo**, se realizan manipulaciones y se vuelven a guardar en la SRAM  ocasionando así más código y por lo tanto más lentitud.

* Las **variables locales** normalmente se asignan a un **registro de trabajo** las manipulaciones se hacen sobre el propio registro y una vez se sale de la función a la que pertenece dicha variable queda libre.

* Cuando en una función se quiere que una variable mantenga el valor al terminar la función, se tienen que definir como **variables estáticas**, dichas variables **se cargan en un registro de trabajo** al inicio de la función (primera llamada) y al final se guardan en la **SRAM**, son más eficientes que las variables globales si dentro de la función se accede variables veces a la variable ya que hasta el final de la función no se almacena en la SRAM, la variable global cada vez que se accede a ella está en la SRAM y se debe cargar en un registro de trabajo general.

* La memoria de I/O del AVR es fácilmente accesible en C. Todos los registros en la memoria I/O son declarados normalmente en un fichero de cabecera **"ioxxxx.h"** donde **xxxx** es el **part number del AVR** (Ejemplo_ #include <iotnx5.h> <iotn85.h> ....).


* Se pueden definir macros para la manipulación y testeo de bits en los registros de I/O, este es un ejemplo pero seguramente Arduino ya los tiene definidos:

```javaScript
#define SETBIT(ADDRESS,BIT)    (ADDRESS | =  (1<<BIT))

#define CLEARBIT(ADDRESS,BIT)  (ADDRESS & = ~(1<<BIT))

#define CHECKBIT(ADDRESS,BIT) (ADDRESS & (1 << BIT))

Ejemplos:

SETBIT(GIMSK,INT0);
CLEARBIT(GIMSK,PCIE);

if (CHECKBIT(ADCSRA,ADEN)){

  CLEARBIT(ADCSRA,ADEDN);
}

```
* Arduino nos ofrece las siguientes funciones para manipulación/testeo de bits:

```javaScript
bitSet(value, bit);
bitClear(value, bit);
bit_is_clear(sfr, bit);
bit_is_set(sfr, bit);
```  

* Si hay varias **variables globales** es más eficiente recolectarlas todas en un estructura **struct** ya que esto facilita al compilador realizar direccionamiento indirecto, el compilador podrá cargar y almacenar usando desplazamientos.

## Clock.

* Por defecto el Attiny viene con la configuración de fuses del **CKSEL** = 0010  **SUT** = 10 y **CKDIV8** = 0 (programado ), por lo que el reloj de 8MHz sufre un preescalado de 8, resultando un reloj de 1 MHz. si CKDIV8 no se programa, CKSEL =0000 (Factor de división 1 => 8Mhz ).

* Podemos ver los valores de los FUSES usando por ejemplo el programador TL866 ( SW MiniPro v6.85 ):

![Fuses por defecto](./fotos/Fuses_1MHz.png)   

* **Nota:**  check marcado es un "0" ( "0" = programado )

![CKSEL](./fotos/Fuses_CKSEL.png)

* **Nota:** la función **delay(ms)** coincide con el cálculo de milisegundos cuando el reloj está a 1MHz configurado.

## Interrupciones

* Después de finalizar una rutina de interrupción, las interrupciones se vuelven a habilitar automáticamente, esto se debe tener en cuenta por si quieres controlar cuando habilitar o no las interrupciones (esto es importante).

* En la rutina de interrupción no se debe poner casi código, una opción en poner solo "cli()" al principio para que no se produzcan más interrupciones mientras se ejecuta dicha interrupción y alguna variable tipo booleana a nivel de flag ( tipo volatile ) para poder controlar el paso por el vector de interrupción al volver de la interrupción y en función de ello actuar.

## Ahorro de consumo

* si no vamos a usar el ADC, este se debe deshabilitar antes de entrar en cualquier modo de bajo consumo (sleep)
* El registro **PRR** nos permite reducir el consumo parando el reloj de distintos periféricos **(ADC,USI,temp0,temp1)**.
