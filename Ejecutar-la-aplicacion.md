Una vez que tenemos instalado JDK23, GlassFish7 y SQL Server estamos listos para ejecutar nuestra aplicacion y empezar a trabajar con ella. Vamos a seguir los siguientes pasos:

1) Asegurate de que el servicio "SQL Server (SQLEXPRESS) esta corriendo. Vamos a empezar configurando la base de datos para que trabaje con la aplicacion. Necesitamos crear algunos objetos en la base de datos. Puedes utilizar SQL Server Management Studio para conectarte a tu base de datos y correr los siguientes scripts:

a) Crear la base de datos "fumigaciones" -  Esta es la base de datos de la aplicacion y donde se guarda la informacion de las cotizaciones, costos y usuarios. Correr script "Crear DB.sql" incluido en el release BETA 1.0.

b) Crear tablas de la base de datos - Se crearan tres tablas: Cotizaciones, usuariosAdmin y costos. Ejecuta el script "Crear Tablas.sql" incluido en el release BETA 1.0.

c) Crear usuario administrador - Se creara un usuario llamado "fumires" que tendra acceso a la base de datos y sera el usuario que la aplicaicion utilizara para conectarse. Ejecuta el script "Crear Usuario.sql" incluido en el release BETA 1.0.

 

2) Descarga el archivo .WAR de la aplicacion desde el release BETA 1.0 aqui en GitHub. El link es: https://github.com/Agamo77/proyectointegrador/releases/download/BETA1/fumigacionesr.war . Este archivo contiene la aplicacion y sera utilizado por GlassFish7 para desplegarla.

3) Navega a tu instalacion de glassfish y copia el archivo fumigacionesr.war en glassfish7\glassfish\domains\domain1\autodeploy. Con esto haremos que el servidor despliegue la aplicacion automaticamente al iniciar.

4) Iniciemos el servidor GlassFish. Navega a \glassfish7\bin y abre una terminal cmd. Escribe el siguiente comando: asadmin start-domain. El servidor debe iniciar sin marcar ningun error. Debes recibir el mensaje "Command start-domain executed successfully.".

5) Probemos el acceso. Minimiza la ventana de CMD (NO LA CIERRES PORQUE ESTO DETIENE EL SERVIDOR) y navega a la direccion http://localhost:8080/fumigacionesr/ a traves de tu navegador. Deberias ver la pagina principal que dice "Bienvenido a Fumigaciones Residenciales!". Ahora accede a http://localhost:8080/fumigacionesr/admin.html. Deberias recibir la pantalla de "Acceso de Administrador".

6) Si las dos direcciones mencionadas en el punto 5 estan disponibles felicidades! La aplicacion esta funcionando!
