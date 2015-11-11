## LUE (Lista Única de Espera)

Estructura
----------

La información que LUE almacena, es obtenida de “*[FI](https://github.com/espora/espora/wiki/04-Formatos)*” y se desplega ante los terapeutas en una pestaña específica; no obstante la lista muestra únicamennte información general de los solicitantes para identificarlos lo más eficientemente posible.

Dicha información está compuesta por los siguientes rubros:
- Número de Cuenta
- Nombre completo
- Fecha de Solicitud 
- Condición
- Status

Acciones
--------
Todos los solicitantes son desplegados para cada terapeuta que consulte LUE; pero para facilitar el proceso de emparejamiento Terapeuta-Solicitante, la lista cuenta con: **Buscador, Filtro** y **Ordenador**.

- Buscador: El terapeuta puede buscar en un campo de texto la característica deseada (bajo la información general) para realizar una búsqueda especifica sobre un grupo de solicitantes o sobre uno en particular.

- Filtro: El usuario puede además filtrar a los solicitantes de modo que sólo aparezcan en la lista aquellos que coincidan en sus horarios de atención y no tenga que buscarlos en la lista completa.

- Ordenador: Esta acción permite ordenar la lista desplegada con base a cualquiera de los campos que esta contiene; ya sea en nombre alfabético por los nombres o incluso por antigüedad de solicitud y más importante aún, sobre la condición en la que se encuentren; ya que se desea atender lo antes posible a aquellos solicitantes que lleguen con una condición grave.

*La combinación de estas tres acciones busca mejorar el control que un terapeuta tiene en la lista y hacer más eficiente el ingreso de los solicitantes al programa.* 

Una vez que estás acciones se han aplicado a gusto del terapeuta, el mismo podrá desplegar el resto de la infromación relevante del solicitante, la cual concierne principalmente a los contactos del mismo.

*Es tarea del usuario contactar al solicitante por la vía que mejor le parezca, ya sea por correo electrónico o por los teléfonos del mismo. Hasta este momento todo solicitante tiene la marca de* **Sin Contactar**.

Una vez que esta operación se haya realizado, el terapeuta podrá marcar con un botón que el solicitante fue **En Espera de Respuesta** y así mismo esta etiqueta aparecerá en la lista para que ningún otro usuario trate de contactarlo nuevamente.

Finalmente, una vez que el solicitante responde, pueden presentarse dos escenarios. 
Si responde afirmativamente, se agenda la futura atención del mismo, pasará a ser un Paciente y permanece con la marca **En Tratamiento** y saldrá de la lista de espera para ser agregado al FOSTI del terapeuta.
En otro caso, puede responder que ya no desea la atención, en cuyo caso también saldrá de la lista de espera pero será marcado con **No Interesado** y no se agendará ninguna cita; esto se debe a que se desea guardar el historial de la cantidad de solicitudes hechas, además los solicitantes con este tipo de marca podrán reincidir en casos de cambiar de opinión nuevamente.

*Se desea implementar un caso para saltar este paso en caso de que el contacto se haga por via telefónica.*