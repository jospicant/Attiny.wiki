## WatchDog

* el WatchDog tiene su propio **reloj interno de 128KHz**
* Hay 3 modos de operación:

  * **WDR (WatchDog Reset):** Cuando el temporizador se desborda provoca el **reset** del micro, nos vale para salir de cuelgues cuando un programa se queda colgado por algún motivo.

  * **WDT Interrupt:** Cuando el temporizador se desborda  (Interrupción por WatchDog habilitada) se ejecuta la ruitna de interrupción (El Flag de WDT Interrupt se activa) en vez de resetearse el micro, ejecuta la rutina de interrupción y continua donde se quedó.

  * Si **ambos modos** están habilitados, **el primer timeout** del WDT que se produzca trabaja como si solo estuviera el **WDT Interrupt** funcionando, por lo que se ejecutará la rutina de interrupción (se puede aprovechar para guardar información en EPROM ) pero  el WDT Interrupt será deshabilitado automáticamente por el sistema y en el **segundo timeout** del WDT, volverá a tomar el mando el WDR (producirá un reset por WDT). En la **inicialización** del micro **se debe volver a habilitar el WDT interrupt** si quieres mantener los dos modos habilitados.
  El tener los dos modos habilitados **es interesante por ejemplo para cuando quieras poder guardar los valores de las variables cuando se produzca un cuelgue inesperado ( no se sabe en que momento se puede producir )** y se aproveche la rutina de interrupción para hacer la copia de las variables importantes en el **primer timeout** antes de que el **segundo timeout** produzca un reset (el manejador de interrupciones debe terminar con un bucle infinito con el fin evitar daños desconocidos, provocar el segundo timeout y con este el reset del micro ) y no hayamos guardado las variables importantes ( nos puede valer para saber donde estábamos antes de colgarse el micro ), se usarán flags escritos en la EPROM para comprobarlos durante la inicialización para saber si realmente se han guardado las variables deseadas (podría ser que el maneajador de interrupciones no se hubiese ejecutado) y en la propia inicialización se resetearán dichos flags.

* Si se programa el fuse **WDTON** solo es posible el **modo WDR WatchDog Reset**

* Un **Reset** causado por otro motivo distinto del WatchDog dejará el WatchDog con su configuración por defecto establecida por sus fuses.

* Podemos ver el **flujo que se produce cuando el timer del WDT se desborda**, si el **borde** se dibuja con **líneas discontinuas**, es porque dicha operación la realiza el micro de forma automática y si el borde está en **línea continua**, en dicha operación interviene el código del programador:

![Flujo del WDT](./fotos/flujo_WDT.png)

* El flujo que se debe tener en cuenta cuando ambos WDT están habilitados y queremos hacer un **BACKUP** de nuestra  información ante un cuelgue inesperado de nuestro programa es el siguiente:

![Backup tras cuelgue](./fotos/Flujo_Backup_Ambos_WDT.png)

### WDT Interrupt como fuente para despertar al micro
