## ## Clase 1 20/01/26

Pequeña introducción de la clase que veremos que vamos a utilizar para las tareas como tambien la rubrica de clase 
Porcentajes:
Examen 30%
Participacion 30%
Tareas 40%
no hubo mucho.

## ## clase 2 22/01/26

llegue tarde asi que no supe mucho de la clase pero lo que entendi fue vincular la carpeta de archivos a la aplicación o pagina de github estubo checando y aclarando si había dudas o problemas para poder hacerlo 

## ## clase 3 03/02/26

no asistí

## ## Clase 4 05/02/26

fue participaciones y una explicacion de los comandos basicos y unos nuevos Comandos 
Apuntes
Conexión SSH
ssh user@hostname -p 2222
Comprimir / Descomprimir
tar xzvf archive.tar.gz
Buscar archivos y texto
find -type f -print | xargs grep -i "test"
Permisos (chmod)
Valores numéricos:
4 = read (r)
2 = write (w)
1 = execute (x)
Ejemplos:
chmod 644 /etc/hosts
chmod -R g+wx,o-rwx /var/log/*
chmod 760 test.txt
chmod 700 test.txt
chmod 400 test.txt
Ejemplos numéricos:
777 → rwxrwxrwx
640 → rw-r-----
541 → r-xr----x
Cambiar propietario (chown)
chown [usuario:grupo] filename.txt
chown root:mgmt test.txt
chown usuario:grupo filename
chown --help
Editar archivos con sed
sed -i 's/^PASS_MIN_DAYS.*/PASS_MIN_DAYS 7/' /etc/login.defs


## ## Clase 5 10/02/26

La clase fue de comandos y prueba
![imagen](
<img width="1142" height="642" alt="Screenshot 2026-02-24 080821" src="https://github.com/user-attachments/assets/a811bf94-f4aa-40a3-adbf-ab59a24e9dd9" />
<img width="1142" height="642" alt="Screenshot 2026-02-24 080821" src="https://github.com/user-attachments/assets/a811bf94-f4aa-40a3-adbf-ab59a24e9dd9" />
)

## ## clase 6 19/02/26

Participacion de clase de explicar para que sirve la linea de codigo 

apuntes Comandos básicos
ssh → conectarte a otra máquina
touch → crear o cambiar el nombre de un archivo
mv → mover archivo de un lado a otro
tree → ver estructura de directorios
watch → ver en vivo dónde está algo
Procesos
ps
Administrador de tareas (procesos)
Usuarios
who
whoami
Eliminar archivos
rm
Para eliminar un archivo
Directorio actual
pwd
$pwd
Pipes
|
Permite encadenar comandos
Ver permisos
ls -al
Estructura: rwx rwx rwx
user  | group | others

