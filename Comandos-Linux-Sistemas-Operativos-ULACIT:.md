top: Este comando muestra un resumen del estado del sistema y la lista de procesos que se están ejecutando en el mismo. 
Y como ejemplo este comando nos muestra en tiempo real todos los procesos ejecutados en la máquina y su consumo.
---------------------------------------------------------------------------------------------------------------------------------------------------------
htop: Este un visor de procesos para Linux, similar al comando top, pero más visual para el usuario. 
Por ejemplo, da la posibilidad de moverse horizontal  y verticalmente, permite una gran multitud de opciones pero de forma más gráfica.
---------------------------------------------------------------------------------------------------------------------------------------------------------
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

---------------------------------------------------------------------------------------------------------------------------------------------------------
kill: Este es un comando que envía una señal de terminación. Su traducción directa es «matar» y prácticamente es lo que hace con los programas sobre los que lo ejecutamos.
Algunos de los parámetros que tiene el comando kill son:

kill -9 -1: Mata todos los procesos posibles y cierra todo.

kill -l Muestra una lista de todas las señales.

Kill 0  Para todos los procesos excepto su shell de inicio de sesión.

kill -1 Colgar, se genera cuando nos desconectamos del terminal.

kill -2 Interrupción, se genera cuando se pulsa Ctrl+C

kill %1 mata el trabajo número 1 

kill -9 $$ sale del shell actual sin guardar el historial de comandos.

kill -3 Salir.
---------------------------------------------------------------------------------------------------------------------------------------------------------
history: Muestra el historial de todos los comandos utilizados en la terminal. 
Algunos de sus parámetros son:

History | grep Update: Busca todos los comandos que hayan usado el término “update”.

Es posible que solo deseemos ver una cantidad determinada de comandos ejecutados, por ejemplo, los últimos 7, para ello ingresaremos lo siguiente: history 7
---------------------------------------------------------------------------------------------------------------------------------------------------------
Pstree: Este comando ver el árbol de procesos activos, en nuestros sistemas GNU Linux.

Con el parámetro “-a” , muestra la línea de comandos utilizada. Por ejemplo, si el comando usa la ruta a un fichero de configuración.

Utilizando el parámetro “-g”, muestra los procesos agrupados por grupo.

Los datos de salida del programa están ordenados de manera alfabética. En cambio, se puede indicar que la salida sea basada en los números de PID, utilizando el parámetro “-n”

Por defecto se inhabilita la visualización en el árbol de los nombres repetidos. Para evitar esto, podemos utilizar el parámetro “-c”

Ejemplo de un pstree: 
systemd─┬─2*[agetty]
        ├─avahi-daemon───avahi-daemon
        ├─cron
        ├─dbus-daemon
        ├─dhcpcd
        ├─fail2ban-server───2*[{fail2ban-server}]
        ├─master─┬─pickup
        │        ├─qmgr
        │        └─tlsmgr
        ├─monit───{monit}
        ├─ntpd
        ├─rsyslogd─┬─{in:imklog}
        │          ├─{in:imuxsock}
        │          └─{rs:main Q:Reg}
        ├─snmpd
        ├─sshd───sshd───bash───pstree
        ├─systemd-journal
        ├─systemd-logind
        ├─systemd-udevd
        └─thd
---------------------------------------------------------------------------------------------------------------------------------------------------------
Neofetch: Reunirá información el escritorio o servidor. La información que muestre la herramienta dependerá de la distribución que esté ejecutando.

---------------------------------------------------------------------------------------------------------------------------------------------------------
Sudo/ sudo su : para permitir que el usuario creado durante la instalación pueda ejecutar todos los comandos de administración.

