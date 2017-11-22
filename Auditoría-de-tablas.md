* Todas las tablas deben tener cuatro campos de Auditoría:

Campo|Descripción
-----|-----------
USUARIO_INSERCION|Usuario que realizó la inserción del registro.
FECHA_INSERCION|Fecha en que se realizó la inserción del registro.
USUARIO_MODIFICACION|Usuario que realizó la última modificación en el registro.
FECHA_MODIFICACION|Fecha en que se realizó la última modificación en el registro.

  **Nota:** Se provee una herramienta para la generación de estos campos.

* Todas las tablas deben tener un trigger de Auditoría, que se encarga de los datos de los campos de Auditoría.

  **Nota:** Se provee una herramienta para la generación de este trigger.