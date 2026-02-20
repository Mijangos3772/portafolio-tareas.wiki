# Unidad I. INTRODUCCIÓN A LOS SISTEMAS OPERATIVOS POSIX

## Historia de los S.O. POSIX

Los sistemas POSIX tienen su origen en Unix, creado en 1969 en Bell Labs por Ken Thompson y Dennis Ritchie. Con el tiempo surgieron muchas versiones diferentes de Unix, lo que causó problemas de compatibilidad.

Para solucionarlo, el IEEE creó en los años 80 el estándar POSIX (Portable Operating System Interface), con el fin de unificar reglas y hacer que los sistemas fueran compatibles entre sí.

Ejemplos actuales que cumplen con POSIX:

* Linux
* macOS
* FreeBSD

## Definición de los S.O. POSIX

POSIX es un conjunto de estándares que define cómo debe funcionar un sistema operativo para ser compatible con Unix.

No es un sistema operativo, sino una norma que:

* Define llamadas al sistema.
* Permite portabilidad de programas.
* Mantiene compatibilidad entre sistemas tipo Unix.

## Elementos de los S.O. POSIX

### Kernel

Es el núcleo del sistema. Administra:

* Procesos
* Memoria
* Archivos
* Dispositivos

### Sistema de archivos

Estructura en forma de árbol que inicia en / (raíz).

Ejemplos:

* /home
* /etc
* /bin

### Procesos

Un proceso es un programa en ejecución.
Cada uno tiene un identificador llamado PID.

### Shell

Es el intérprete de comandos que permite al usuario interactuar con el sistema (ejemplo: bash).

### Permisos

Se manejan permisos para:

* Usuario
* Grupo
* Otros

Tipos:

* r (lectura)
* w (escritura)
* x (ejecución)

## Conclusión

Los sistemas POSIX surgieron para estandarizar los sistemas tipo Unix y permitir compatibilidad entre ellos. Gracias a este estándar, hoy existen sistemas como Linux y macOS que mantienen una estructura común y facilitan la portabilidad de programas.


## Fuentes o  referencias:

- [LinuxPlace – Artículo sobre POSIX](https://linuxplace.net/articles/article_0044.php)

- [PhoenixNAP – ¿Qué es POSIX?](https://www.phoenixnap.mx/glosario/POSIX)

