El sistema consiste en 4 modulos totalmente independientes a la hora de compilado y generado de ejecutable, 
los cuales serán:
-programa mozos (se encuentra creado el esqueleto)
-programa barra (falta esqueleto y proyecto)
-programa cocina (falta esqueleto y proyecto)
-programa admin (falta esqueleto y proyecto)

y un programa servidor, que contendrá los accesos a la base de datos y conectará todos los programas individuales.

el servidor consiste en:
-metodos para la creación de objetos (paquete implementsInterfaces), estas clases implementan interfaces
definidas en el paquete interfaces, las cuales contienen métodos para acceder desde los programas clientes,
todo método que se desee llamar desde el cliente, debe estar definido en esta interface, e implementado

-modelos para instrumentación de activeJDBC(paquete models), aqui se encontrarán todos los modelos correspondiente a los nombres de las tablas de la base de datos

-Utils contendrá métodos y clases utiles al proyecto en sí, para evitar código repetido que se puede evitar

Cada programa independiente deberá tener:
-interfaces (paquete interfaces) definidas, EXACTAMENTE IGUALES a las del cliente, serán el puente de conexión del mismo con el servidor, el cliente solo podrá llamar a los métodos de la interface que tenga en su estructura
-controladores paquete (controllers), conectará la interfaz grafica (GUI) con los metodos de la interfaces para la conexión con servidor
-GUI (paquete gui), contendrá la parte gráfica del cliente.

Las librerías de la base de datos SÓLO estará del lado del servidor, no se podrá importar librería de este estilo en el cliente, ni tener modelos en el mismo. el envío de objetos remotos se hará mediante el objeto MAP desde servidor hacia cliente, y desde cliente a servidor se hará con los métodos pasando parametros individuales.

el puerto utlizado será 20000.

Al terminar un issue, se deberá etiquetar con TESTING, Y NO cerrar el issue, scrum master mirará el código y testeará desde la interfaz grafica el funcionamiento del mismo, comentando errores en el issue o cerrando el mismo. 

Los controladores e interfaces de ABMS(crear productos, categorias, usuarios, proveedores, etc) se deberan alojar en el proyecto adminTik, ya que solo el administrador tendrá acceso a la alta modificación y eliminación de cualquier servicio.