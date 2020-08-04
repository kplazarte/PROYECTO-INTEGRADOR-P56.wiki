Existen tres tipos de usuarios:  
* Invitado quien no necesita registrarse para acceder a la información pública del portal.
* Administrador quien tiene acceso al módulo de seguridad.
* Usuario registrado que puede visualizar reportes especializados en el módulo de reportes.
> 
**Módulo Reportes** 📊
> 
Este módulo consiste en la creación y publicación de reportes avanzados, cuya fuente de información será la base de datos multidimensional (Almacén de datos), cada uno de los reportes deben ser presentados en una aplicación web, desde la cual el usuario ingresará o seleccionará los criterios de búsqueda para generar el reporte. Los reportes deberán ser para contestar las preguntas que cada grupo tendrá en el archivo de requerimientos del Datawarehouse.
Los tipos de reportes que deberán presentar son:
* Tipo texto
* Con gráficos de barras
* Con gráficos tipo pastel
> 
Además los reportes tienen que constar de al menos 3 ejes de análisis y deberán ser desarrollados en Pentaho Report Designer (PRD)
> 
**Módulo de invitado** ✉
> 
Este módulo se accede sin necesidad de autenticación. Muestra información básica de la aplicación para visitantes. Contiene un resumen de los indicadores que maneja el sistema y gráficas básicas. Los visitantes en esta parte no pueden aplicar filtros ni generar reportes. También debe mostrar información sobre los autores del sistema y los enlaces al repositorio de software.

Para poder comenzar con el modulo de invitado se debe primero crear un proyecto en Netbeans del tipo Web Apllication se le asigna un nombre y se selecciona el Framework Java Server Faces y el componente PrimeFaces
Posteriormente se comienza a crear las pantallas de invitado mediante PrimeFaces así como con estilos css donde se encuentra una pequeña reseña de lo que trata el programa y diferentes opciones para logearse mediante usuario o administrador así como los links hacia los repositorios y la wiki.

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/1.png)

También se crea un link contáctanos donde se encuentra el nombre de de los responsables del programas así como el correo electrónico de cada uno

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/1.1.png)

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/1.2.png)

En el modulo invitado también se procede a crear un link donde se encuentra un ejemplo de un reporte los cuales van hacer generados en el modulo de usuarios 

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/2.png)

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/2.1.png)
> 
**Módulo de Seguridad** 👮🏽‍♀️
> 
Este módulo permite la administración de usuarios (creación de usuarios, cambio de clave, bloqueo de usuarios y consulta de usuarios). Además, en este módulo se guarda el registro de las actividades realizadas en la base de datos mediante auditoría.  
Se realiza el diseño del login así como su configuración para que el administrador pueda loguearse según la base de datos que se tiene generada así como también que se verifiquen los campos 

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/3.png)

En la pagina del administrador se podrá crear usuarios ver usuarios modificar usuarios así como eliminar usuarios 

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/4.png)
Para crear un usuario los campos se encuentran verificados

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/5.png)

Ver Usuario

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/6.png)

Modificar Usuario

![](https://github.com/kplazarte/PROYECTO-INTEGRADOR-P56/blob/master/imagenes/7.png)