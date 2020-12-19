## Librería_power.h

En el Attiny85 disponemos de un registro llamado ***PRR*** que nos permite reducir el consumo del micro habilitando/deshabilitando distintos periféricos del mismo.


![PRR](./fotos_power/PRR.jpg)  

![Diagrama](./fotos_power/Diagrama_bloquesPRR.png)

Podremos deshabilitar los ***temporizadores*** , ***interface serie universal*** o ***ADC*** configurando adecuadamente el registro PRR.

Dentro de la libreria ***power.h*** de avr encontramos las siguientes macros que nos facilitan estas tareas:

> Nota: estas funciones las probé en el Attiny85 y parecen no funcionar

* power_adc_enable() - power_adc_disable()
* power_all_enable() - power_all_disable()
* power_timer0_enable() - power_timer0_disable()
* power_timer1_enable() - power_timer1_disable()
* power_usi_enable() - power_usi_disable()

Por otra parte tenemos el registro ***CLKPR*** que nos permite decrementar la frecuencia del reloj y con ello reducir el consumo.

![CLKPR](./fotos_power/CLKPR.png)

En la librería tenemos un tipo enumerado del tipo ***clock_div_t*** que nos ayudará a configurar el prescaler usado.

* clock_div_1, clock_div_2, clock_div_4, clock_div_8, clock_div_16, clock_div_32, clock_div_64, clock_div_128, clock_div_256 ( enumeraciones del tipo ***clock_div_t***) que corresponden con la configuración del registro ***CLKPR***

![CLKPS3:CLKPS0](./fotos_power/PrescalerCLOCK.png)

Mediante las macros:

* ***clock_prescale_set(clock_div_8);*** podemos configurar el prescaler del reloj, en este caso hemos dividido el reloj principal de 8MHz por 8 por lo que trabajaremos a 1 MHz ( delay() es correcto a 1 MHz )
* ***clock_div_t  clock_prescale_get();*** podemos obtener el prescaler configurado.
