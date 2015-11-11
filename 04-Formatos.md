##Formatos

La información recolectada en estos campos será la que en primera instancia identifique de manera única a cada solicitante y después haga una comparación relevante de los mismos una vez que terminan de una u otra forma su atención en el espacio.

#Ingreso

Este formato sirve para almacenar la información de los solicitantes antes de que se les de entrada al programa de atención y conocer un panorama general de las condiciones y estado actual de los estudiantes y poder así decidir la forma más prudente de atender su caso particular.

La información recoletada es muy particular y específica, como ya se ha mencionado y consta de:
- *Datos Personales*: Sección que incluye **Nombre, Apellido Paterno, Apellido Materno, Fecha de Nacimiento** y **Sexo**.

- *Datos Escolares*: Sección que incluye **Número de Cuenta, Carrera, Año de Inicio, Semestre en Curso** y **Número de materias Reprobadas**.

- *Contactos*: Básicamente consta de **Número Telefónico, Celular** y **Correo Electrónico** (De los cuales, se pedirá al menos como dato necesario un correo electrónico). 

- *Datos de Ingreso*: Esta sección comprende la parte más relevante en cuanto al principio de la atención se refiere. Incluye: **Motivos de Consulta, Estado Actual*, Forma en la que se enteró de ESPORA, Dinero del que dispone, Atención previa, Áreas afectadas** y **Horarios**.

*En particular, el dato de "Estado Actual" es relevante para [LUE](https://github.com/espora/espora/wiki/05-LUE), ya que bajo este dato se puede atender antes o después a algunos solicitantes si su situación tiene prioridad.

*Además se guardará el nombre de los [Terapeutas](https://github.com/espora/espora/wiki/03-Terapeutas) que hayan contactado y/o atendido al paciente.*


#Egreso

Este formato asocia la información de ingreso de un paciente para detectar inmediatamente cualquier cambio después de que el mismo concluyó su atención ya sea bueno o incluso un resultado no deseado o poco satisfactorio.

Ya que el formato guarda relación directa con la información de un paciente, se busca encontrar mejoras registrando nuevos datos sobre algunos puntos específicos y para analizar los posibles cambios.

Para esto, las categorías son las siguientes: **Información de Egreso** y **Evaluación del Tratamiento**.

Información de Egreso
---------

Busca encontrar las relaciones antes explicadas y comprende:

- **Cuánto cree que le ayudó el tratamiento** (Posee cinco posibles valores desde "No ayudó nada" hasta "Ayudó Totalmente" y guarda relación con el siguiete rubro) 

- **Áreas afectadas que detectaron mejorías** (Busca identificar las diferencias con la información de Ingreso)

- **Estado Final** (Busca identificar las diferencias con la información de Ingreso) 

- **Fecha de finalización** (Busca identificar las diferencias con la información de Ingreso)

- **Número de Sesiones** (Comprende casos especiales dependiendo del número de Sesiones como se explica acontinuación)

- **Status Final** (Se tienen cuatro posibles valores dependiendo de la forma en la que se desenvolvió el tratamiento y las condiciones que el paciente presentó para el mismo)


Evaluación del Tratamiento
---------

- **Calificación Numérica**: Un valor del 1 al 10 para calificar la calidad de la ateción recibida.

- **Recomendación del Servicio**: Posee cinco valores que estiman cúanto recomenarían los pacientes los servicios de ESPORA.

- **Cualidades y Defectos**: Los pacientes podrán destacar las cosas que les agradaron de los servicios que recibieron así como las que les desagradaron con el objetivo de mantener y mejorar eventualmente.


Status Final
-----

Es importante establecer las diferencias que hay entre estos estados.

ESPORA posee un número estimado de Sesiones para dar por terminado el tratamiento (12 ó más en algunos casos).

- **Finalizado**: Con este estado se marcan los pacientes que determinaron como terminado su tratamiento llenando su formato de Egreso después de las aproximadamente 12 sesiones.

- **Interrumpido**: Los pacientes que por distintas razones, desean continuar su tratamiento, pero se ven imposibilitados a hacerlo. Contactan a los terapeutas para confirmar que no podrá continuar con sus citas. Entonces se marca con esta etiqueta en tanto el interesado avise.

*Para este caso se implementará a futuro que de igual forma se llene un fomato de egreso hasta la sesión que se haya llegado para no perder información según lo pautado por los terapeutas.*

- **Abandono**: Este estado marca a aquellos pacientes que no terminaron su tratamiento por diversas causas; se llegó al máximo número de faltas, dejó de tener contacto con los terapeutas, perdió interés o incluso aquel que termina con todas sus sesiones pero tanto él, como los casos anteriores; el hecho de no llenar su formato de egreso lo marca dentro de este estado.

- **Canalizado**: Se tiene como marca, si a lo largo de las primeras sesiones (3 ó 4) se detecta un problema más complicado de lo que los terapeutas están capacitados a tratar. Se le envía a un lugar especializado y dentro del sistema se marca las características que presentó así como el lugar al que fue enviado.

*Para este caso se implementará a futuro que de igual forma se llene un fomato de egreso hasta la sesión que se haya llegado para no perder información. Además del caso especial en el que el paciente siga en cita con los terapeutas de ESPORA además de su tratamiento específico. Según lo pautado por los terapeutas*

*Ya que se maneja información "delicada" todo formato podrá imprimirse y ser firmado por los pacientes para asegurar su validez.*