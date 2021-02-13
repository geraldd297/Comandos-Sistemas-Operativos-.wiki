top: Este comando muestra un resumen del estado del sistema y la lista de procesos que se están ejecutando en el mismo. Y como ejemplo este comando nos muestra en tiempo real todos los procesos ejecutados en la máquina y su consumo.

htop: Este un visor de procesos para Linux, similar al comando top, pero más visual para el usuario. Por ejemplo, da la posibilidad de moverse horizontal  y verticalmente, permite una gran multitud de opciones pero de forma más gráfica.

ps: Muestra una instantánea de los procesos actuales en el sistema. Algunos de sus parámetros son:

-e visualiza información sobre "todos" los procesos del sistema.

-j visualiza información sobre el PGID y SID.

 l visualiza "mucha" información sobre los procesos.

-f visualiza los parámetros con los que se levantó el proceso.

-a muestra también los procesos de otros usuarios.

-N niega el efecto de cualquier opción que se haya especificado.

-x enseña procesos que no están controlados por ninguna terminal.

-u pepe visualiza información de los procesos del usuario pepe.

Ejemplos:
ps -u root -N visualiza todos los procesos que no sean del usuario root.

ps -aux visualiza información detallada de todos los procesos.




