La aplicacion FumigacionesR tiene una plataforma de admnistrador que no esta ligada al portal que utiliza el usuario final. Esta plataforma esta destinada a los empleados de la empresa para que puedan revisar solicitudes de cotizacion y modificar los precios unitarios que se utilizan para hacer el calculo de las cotizacions. Para entrar al portal sigue estos pasos:

1) Accede a la URL de administrador: http://localhost:8080/fumigacionesr/admin.html e ingresa con tu usuario.
NOTA: El usuario por defecto de administrador es fumiadmin / fumiadmin123. Si es necesario se puede crear un usuario y contraseña nuevos en la base de datos. Si necesitas informacion sobre esto accede a la pagina "Funcionamiento tecnico" de esta Wiki.
![image](https://github.com/user-attachments/assets/35a4c4e4-a775-43ed-ab2c-4f64ad70a052)

2) Despues de iniciar sesion sera recibido por la pagina de administracion. Aqui hay dos opciones: Ver Solicitudes y Modificar Costos de Referencia. Primero trabajaremos con Ver Solicitudes. Haz click en ese boton.
![image](https://github.com/user-attachments/assets/1652fb0c-d5a7-4500-b4ee-d5327217b703)

3) En la pagina de listado de solicitudes tendras la lista de las solicitudes que se han recibido. Esta tabla incluye los datos que el cliente envio en el formulario y el costo estimado del servicio. Este costo esta calculado con base en los costos de referencia que veremos mas adelante. Tambien puedes modificar el Estatus de una solicitud a estado PENDIENTE, NUEVA o COMPLETADA dependiendo la situacion. Una vez que se modifique el estado se hace click en "Guardar Cambios" para retener las modificaciones hechas al estatus de la cotizacion.
![image](https://github.com/user-attachments/assets/aa382469-5c30-42e0-9b99-5b6f7d73f75a)

4) Pantalla "Modificar Costsos de Referencia". El calculo de las cotizaciones se hace automaticamente tomando en cuenta los valores que el cliente envia y los costos que se asignan en esta pagina. Las columna "Metro Cuadrado" significa el costo por metro cuadrado y se multiplicara por el tamaño de la propiedad que el cliente envio. Las siguientes columnas son costos fijos dependiendo la ubicacion. Si la ubicacion de la cotizacion es, por ejemplo, Monterrey, se agregaran $100.00 al calculo de la cotizacion. La columna "Servicio" tambien es un costo fijo que se suma al calculo. En esta pagina se pueden modificar los costos a discresion y al hacer click en "Guardar Cambios" estos se escribiran en la base de datos.
![image](https://github.com/user-attachments/assets/e7be0b7b-6f02-4999-ac95-b1c57c8c5695)
