## Objetos de Base de Datos
Los nombres de los objetos de Base de Datos deben tener prefijos que indiquen su tipo:

Tipo de objeto|Prefijo
--------------|-------
Tabla|t_
Vista|v_
Función|f_
Procedimiento|p_
Paquete|k_
Trigger|g_
Secuencia|s_
Object Type|o_

* Se recomienda que los nombres de las tablas se encuentren en plural.
* Se recomienda que los nombres de los campos se encuentren en singular.
* Los campos que sirven de identificador o código deben usar el prefijo id_

## Claves
Los nombres de las claves de tablas deben usar prefijos y construirse de la siguiente manera:

Tipo de clave|Prefijo|Nombre
-------------|-------|------
Clave primaria|pk_|Prefijo _ Tabla 1
Clave foránea|fk_|Prefijo _ Tabla principal _ Tabla referenciada 2
Clave única|uk_|Prefijo _ Tabla _ Campo(s) 2

1. Nombre de la tabla sin el prefijo t_
2. En caso de superar el límite de 31 caracteres se recomienda abreviar el nombre de la tabla principal con los primeros tres caracteres de cada palabra, empezando por la primera (si existe más de una), hasta sortear dicho límite.

## Triggers
Los nombres de los triggers de tablas deben usar prefijos y construirse de la siguiente manera:

Tipo de trigger|Prefijo|Nombre
---------------|-------|------
Trigger de auditoría|ga_|Prefijo _ Tabla 1
Trigger de secuencia|gs_|Prefijo _ Tabla 1
Trigger Before|gb_|Prefijo _ Tabla 1
Trigger After|gf_|Prefijo _ Tabla 1
Trigger Compound|gc_|Prefijo _ Tabla 1

1. Nombre de la tabla sin el prefijo t_

## Variables
* Las variables globales deben usar el prefijo g_
* Las variables locales deben usar el prefijo l_
* Los parámetros deben usar el prefijo p_
* Los cursores deben usar el prefijo c_
* Los rowtype deben usar el prefijo r_