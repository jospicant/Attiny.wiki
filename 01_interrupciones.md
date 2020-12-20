## Interrupciones Externas

El **Attiny85** tiene dos fuentes posibles de interrupción externa:

* **INT0:** interrupción que se produce en el **pin7 (PB2)**,puede producirse por flanco o por nivel.
* **PCINT0-PCINT5:** interrupción por cambio de estado **en los pines 1,2,3,5,6 y 7 (PB0 a PB5 )**

![PinOut](./fotos/pinOut.jpg)

El **Attiny85** maneja varios vectores de interrupción y en este caso nos interesan las interrupciones producidas por acción en un **pin externo**:

![Vector_Interrupción](./Fotos_interrup/Vectores_int_Ext.png)

El **programa** debe habilitar la posibilidad de que se produzcan interrupciones y cuando se produzca la interrupción se llamará a la rutina de interrupción afectada.

Si se habilitan las interrupciones externas, estas se producirán aunque sus pines estén configurados como salidas.

Las interrupciones **PCINT0-5** son **ASÍNCRONAS** por lo que no necesitan del reloj para producirse, esto nos permite despertar al micro desde otros modos de "sleep" distintos al **modo idle**.

Las Interrupciones de **INT0** se pueden producir de forma:

* **SÍNCRONA**; Por detección del **flanco de subida/bajada**,y para ello debe existir reloj (no podremos despertar al micro por flanco usando esta, si no tenemos un reloj funcionando).

* **ASÍNCRONA**; Por detección de **nivel bajo**, en este caso no necesitamos un reloj y sí podríamos despertar un micro usando esta interrupción si el modo en el que duerme tiene el reloj parado. Eso sí, deb e mantenerse a nivel bajo el suficiente tiempo, si no, podría despertar al micro pero no ejecutarse la rutina de interrupción. (ese considerando el caso de que se use la interrupción para despertar un micro).

Los registros implicados para configurar correctamente las interrupciones externas son:

* **SREG**: Registro de estado, configurando el bit **I** podremos habilitar o deshabilitar todas las interrupciones posibles, por lo cual, para que se pueda producir una interrupción, este bit **I** debe ponerse a **1**.  
Este bit **se pone a 0 por hardware** después de producirse una interrupción y se puede habilitar con la instrucción **RETI** para que se puedan producir otras interrupciones una vez atendida la interrupción producida (última instrucción de la rutina de interrupción).  
Con las funciones **sei() y cli()** (<avr/interrupts.h>) se puede configurar dicho bit de interrupción.

![SREG](./Fotos_interrup/SREG.png)


* **GIMSK**: con este registro habilitamos que interrupción externa usaremos **INT0 o PCINTx**

![GIMSK](./Fotos_interrup/GIMSK.png)

* **PCMSK**: Con dicho registro seleccionamos de forma individual que pin de **PCINT[5:0]** queremos configurar como interrupción por cambio de nivel.

![PCMSK](./Fotos_interrup/PCMSK.png)

* **MCUCR**: Configurando los **bits 1:0** Interrupt Sense Control **ISC0[1:0]** elegiremos el modo en el cual trabaja la interrupión INT0, por flanco, nivel bajo o cualquier cambio.

![MCUCR](./Fotos_interrup/MCUCR.png)

![ICS01-00](./Fotos_interrup/Conf_INT0.png)

* **GIFR**: Registro que nos mostrará los **FLAGS** generales de las interrupciones externas INT0-PCINTx.

En el bit **INTF0** nos mostrará si se ha producido una interrupción INT0. Si I=1 (SREG), INT0=1 (GIMSK) y se produce una interrupción en el pin INT0, la MCU saltará al vector de interrupción INT0 y el Flag se pondrá a 0 al finalizar la rutina de interrupción. Nota: Este flag siempre está a 0 si INTO se configura por nivel.

En el bit **PCIF** nos mostrará si se ha producido una interrupción por PCINTx. Si I=1 PCIE=1 y se produce interrupción PCINTx, la MCU saltará a la rutina de interrupción PCINT y cuando termine esta, el flag PCIF se pondrá a 0.

![GIFR](./Fotos_interrup/GIFR.png)
