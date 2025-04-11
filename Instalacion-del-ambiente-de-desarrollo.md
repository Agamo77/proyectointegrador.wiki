Para instalar el ambiente de desarrollo y poder trabajar con la aplicacion seguiremos los siguientes pasos:

1) Instalar JDK 23:
Accede a https://www.oracle.com/java/technologies/javase/jdk23-archive-downloads.html y descarga Java SE Development Kit 23. Escoge el tipo de descarga que corresponda a tu sistema operativo. Una vez que descarges el instalador haz doble click sobre el.

a) En la primer pantalla haz click en NEXT
b) En la segunda pantalla escoge la ubicacion en donde quieres instalarlo y haz click en NEXT
c) El wizard se encargara de la instalacion. Al terminar haz click en FINISH.
d) Verifica que esta bien instalado abriendo una terminal cmd y corriendo el siguiente comando: echo %JAVA_HOME% . Si esta bien instalado la terminal te devolvera el path en donde esta instalado.


2) Instalar GlassFish
a) Accede a https://projects.eclipse.org/projects/ee4j.glassfish y descarga GlassFish 7
b) El archivo será un .zip. Descomprímelo donde tú quieras (ejemplo: C:\glassfish7)
c) Abre una terminal CMD en glassfish7\bin y corre el comando asadmin start-domain para iniciar el servidor.
d) Valida que esta arriba accediendo al panel de administracion en http://localhost:4848. Deberias poder entrar al panel y ver las opciones disponibles.

3) Instalar SQL Server Express
SQL Server Express es la base de datos que utiliza nuestra aplicacion y puedes conseguirlo gratis de Microsoft.
a) Accede a https://www.microsoft.com/en-us/sql-server/sql-server-downloads y selecciona la descarga de Express edition que esta en la parte inferior derecha de la pantalla. Ejecuta el instalador que descargaste.
b) En el instalador, selecciona la opcion de instalacion BASIC, acepta los terminos y condiciones y termina la instalacion. No hay necesidad de hacer modificaciones a los defaults del wizard.
c) El nombre de tu instancia es muy importante y por default sera localhost\SQLEXPRESS
d) Accede a services.msc y asegurate de que el servicio llamado "SQL Server (SQLEXPRESS)" este corriendo