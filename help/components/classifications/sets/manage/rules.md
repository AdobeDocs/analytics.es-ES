---
title: Reglas de conjuntos de clasificaciones
description: Aprenda a utilizar las reglas de conjuntos de clasificaciones para definir reglas para los datos de clasificación.
feature: Classifications
exl-id: 604dbd2e-decd-4b18-b170-94337e6cc71a
TQID: 'https://experienceleague.adobe.com/GWzXfm7S6KD4k6CG-yElJesnQzhfCAcCwNZII0zQ1HM'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
  - id: 00071d55-23eb-5795-a8d9-9d9b784f2791
    internal-label: Classifications
subfeature_v2:
  - id: c89b8d67-4154-4bfd-87fa-95e9c48afc6a
    internal-label: Data classifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 5ca8959b37d41b78a6c70fa248cab94cd9866def
workflow-type: tm+mt
source-wordcount: '1757'
ht-degree: 13%
---
# La clasificación establece reglas

Las reglas se utilizan para admitir clasificaciones automáticas en escenarios en los que la dimensión clave cambia constantemente. La actualización de clasificaciones mediante [upload](/help/components/classifications/sets/manage/schema.md#upload) o [automation](/help/components/classifications/sets/manage/schema.md#automate) se convierte en un proceso engorroso o carece de la clasificación adecuada para los nuevos valores de dimensión. Por ejemplo, campañas internas, códigos de seguimiento o SKU de productos.

La dimensión debe contener valores que le permitan aplicar una o más reglas para poder derivar datos de clasificación de los valores de dimensión.

Usted define las reglas en el contexto de un conjunto de clasificación. Este contexto implica que las reglas se aplican (cuando se activan) a todos los grupos de informes y combinaciones de dimensiones clave suscritas al conjunto de clasificaciones. Esta implementación es diferente al funcionamiento del generador de reglas de clasificación heredado. En el Generador de reglas de clasificación, defina una o más reglas como parte de un conjunto de reglas por separado y, a continuación, asocie el conjunto de reglas a uno o más grupos de informes. En la nueva interfaz, las reglas dentro del conjunto de clasificaciones también se denominan conjunto de reglas. Sin embargo, los conjuntos de reglas se definen en la misma interfaz en la que se configuran otros atributos de conjuntos de clasificaciones.

>[!IMPORTANT]
>
>El contexto diferente que utiliza el nuevo generador de reglas implica que las subclasificaciones se evalúan en función del valor de la columna de clasificación principal inmediata y no del valor de dimensión raíz original.



Para definir un conjunto de reglas para un conjunto de clasificaciones:

1. **[!UICONTROL Componentes]** de Select en la barra de menús superior de Adobe Analytics y, a continuación, seleccione **[!UICONTROL Conjuntos de clasificaciones]**.
1. En **[!UICONTROL Conjuntos de clasificaciones]**, seleccione la pestaña **[!UICONTROL Conjuntos de clasificaciones]**.
1. En el administrador **[!UICONTROL Conjuntos de clasificaciones]**, seleccione el conjunto de clasificaciones para el que desea definir las reglas.
1. En el cuadro de diálogo **[!UICONTROL Conjunto de clasificaciones: _nombre del conjunto de clasificaciones_]**, seleccione la pestaña **[!UICONTROL Reglas]**.

   * Si accede a la interfaz **[!UICONTROL Rules]** por primera vez, o si utiliza el generador heredado, aparecerá un cuadro de diálogo para ayudarle a empezar. Las opciones son:

     * **Migrar reglas existentes**. Importe las reglas de clasificación actuales y continúe trabajando con ellas en la nueva interfaz. Las reglas existentes se conservan y se convierten al nuevo formato.
       * Select **[!UICONTROL Migrar reglas]** para continuar.
       * En el diálogo **[!UICONTROL Confirmar migración]**, lea las implicaciones de la migración.
         * Select **[!UICONTROL Migrar reglas]** para confirmar la migración. Una vez completada la migración, use la [interfaz del conjunto de reglas](#rule-set-interface) para crear nuevas reglas y editar las reglas migradas existentes.
         * Select **[!UICONTROL Cancelar]** para cancelar la migración

     * **Empiece de nuevo**. Cree nuevas reglas de clasificación desde cero con el nuevo generador de reglas. Select utiliza esta opción si desea rediseñar la lógica de clasificación o empezar a usar nuevas reglas de clasificación.
       * Select **[!UICONTROL Crear nuevas reglas]** para continuar.
       * En el cuadro de diálogo **[!UICONTROL Confirmar inicio reciente]**, lea las implicaciones de un nuevo inicio.
         * Select **[!UICONTROL Empiece de nuevo]** para confirmar un nuevo inicio y descartar las reglas existentes. Use la [interfaz del conjunto de reglas](#rule-set-interface) para crear nuevas reglas.
         * Seleccione **[!UICONTROL Cancelar]** para cancelar.


     * **Usar interfaz heredada**. Continúe utilizando la interfaz anterior del generador de reglas. Puede migrar a la nueva experiencia en cualquier momento cuando esté listo.
       * Select **[!UICONTROL Vaya a la interfaz heredada]** para continuar. Se le dirigirá a la interfaz heredada de **[!UICONTROL Generador de reglas de clasificación]**.

   * Si ya ha migrado reglas o ha creado nuevas reglas para un conjunto de clasificaciones, acaba directamente en la interfaz del conjunto de reglas.



## Interfaz de conjunto de reglas {#rule-set-interface}

>[!CONTEXTUALHELP]
>id="classificationsets_rules_samplekeys"
>title="Claves de muestra"
>abstract="Escriba o pegue las claves de prueba para probar el conjunto de reglas. Cada línea se corresponde con un valor de clave distinta. Seleccione **[!UICONTROL Probar conjunto de reglas]** para mostrar un cuadro de diálogo con los resultados."


Para crear o editar reglas, utilice la interfaz Conjunto de reglas.

![Interfaz del conjunto de reglas](assets/rulesets-ui.png)

| | Nombre | Descripción |
|---|---|---|
| 1 | **[!UICONTROL Funciones]** | Utiliza el área **[!UICONTROL Funciones]** para seleccionar y arrastrar y soltar las funciones en el generador de conjuntos de reglas. |
| 2 | **Generador de conjuntos de reglas** | El conjunto de reglas se crea mediante una o varias reglas. Una regla es la implementación de una función y siempre está asociada a una sola función. Una función puede tener varios operadores. Para crear una regla, arrastre y suelte una función en el generador de conjuntos de reglas. El tipo de función define la interfaz de la regla. <br/>Consulte la [Interfaz de regla](#rule-interface) para obtener más información.<br/>Puede insertar funciones en cualquier lugar, y las funciones se ejecutan en secuencia para determinar los valores finales de las clasificaciones.<br/>Use **[!UICONTROL Contraer todo]** para contraer todas las reglas y use **[!UICONTROL Expandir todo]** para expandir todas las reglas. |
| 3 | **[!UICONTROL Estado]** | Mostrar el estado y la última fecha de modificación del conjunto de reglas. <br/>Select **[!UICONTROL Activar]** para activar el conjunto de reglas. <br/>Select **[!UICONTROL Desactive]** para desactivar el conjunto de reglas. |
| 4 | **[!UICONTROL Sobrescribir valores]** | Select muestra cómo sobrescribir valores. <ul><li>**[!UICONTROL Sobrescribir cualquier valor existente]**. Sobrescribe un valor que ya existe en los datos de clasificación.</li><li>**[!UICONTROL Sobrescribir solo los valores sin establecer]**. Sobrescribe solo los valores que no estén configurados (no configurados).</li></ul>Ejemplo:<table><thead><tr><th scope="col">Configuración</th><th scope="col">Datos existentes</th><th scope="col">Resultado de regla</th><th scope="col">Resultado</th></tr></thead><tbody><tr><td>Sobrescribir cualquier valor existente</td><td>Socio</td><td>Correo electrónico</td><td>**Correo electrónico**</td></tr><tr><td>Sobrescribir solo los valores no establecidos</td><td>Socio</td><td>Correo electrónico</td><td>**Socio**</td></tr><tr><td>Sobrescribir solo los valores no establecidos</td><td>*Anular*</td><td>Correo electrónico</td><td>**Correo electrónico**</td></tr></tbody></table> |
| 5 | **[!UICONTROL Retrospectiva]** | Especifique la ventana retrospectiva para el conjunto de reglas.<br/>Select tiene una opción (de 1 mes a 6 meses) en el menú desplegable.<br/>Select **[!UICONTROL Realice una retrospectiva]** para realizar una retrospectiva utilizando el período retrospectivo seleccionado. |
| 6 | **[!UICONTROL Opciones de prueba]** | Utilice valores de dimensión clave de muestra para probar las clasificaciones: <ul><li>Agregue o pegue valores en el área de texto **[!UICONTROL Claves de muestra]**.<br/>Compruebe **[!UICONTROL Recordar claves de ejemplo]** para asegurarse de que las claves de ejemplo persisten en un uso diferente de la interfaz del conjunto de reglas.</li><li>Select **[!UICONTROL Prueba el conjunto de reglas]** para probar tu conjunto de reglas.</li></ul> |


## Interfaz de regla

Puede definir cada regla individual dentro del conjunto de reglas en la interfaz de reglas. La interfaz consta de los siguientes elementos:

![Interfaz de regla](assets/rule-ui.png)

| | Descripción |
|---|---|
| 1 | Nombre de la función seleccionada y entrada introducida para la función. |
| 2 | Entrada de la función seleccionada. La entrada depende de la función seleccionada. Por ejemplo, para la función **[!UICONTROL Expresión regular]**, la entrada es una expresión regular. Y para la función **[!UICONTROL Split]**, la entrada es un token. Introduzca la entrada adecuada para la función específica. Por ejemplo, `^(.+)\:(.+)\:(.+)$` para una expresión regular que identifica tres clasificaciones en un código de campaña interno. |
| 3 | Cada operación establece una clasificación específica en un valor. <br/>Select ha agregado una clasificación al menú desplegable **[!UICONTROL Establecer clasificación]** y ha introducido un valor para **[!UICONTROL to]**. <br/>Use ![CrossSize400](/help/assets/icons/CrossSize400.svg) para eliminar una operación de la lista. |
| 4 | Select ![Agregar](/help/assets/icons/Add.svg) **[!UICONTROL Agregar operación]** para agregar una operación adicional a la función. |
| 5 | Select ![ChevronDown](/help/assets/icons2/ChevronDown.svg) para contraer la regla. Select ![ChevronLeft](/help/assets/icons/ChevronLeft.svg) para expandir la regla.<br/>Select ![CrossSize400](/help/assets/icons/CrossSize400.svg) para eliminar la regla. |

## Referencia de función

Para cada función admitida, consulte los detalles siguientes sobre los casos de uso de entrada y muestra necesarios.


### Comienza con...

Establece una clasificación basada en un valor específico con el que comienza la dimensión clave.

+++ Detalles 

#### Entrada requerida

Escriba un valor para **[!UICONTROL Comienza con]**. Por ejemplo: `em`.

#### Caso de uso

Desea definir una regla para asignar `Email` como el valor de la clasificación **[!UICONTROL Channel]** cuando el valor de la dimensión clave Internal Campaign comience por `em` (por ejemplo: `em:FY2025:Summer Sale`).

>[!BEGINTABS]

>[!TAB Regla]

![Regla - Comienza Con](assets/rule-startswith.png)

>[!TAB Resultados de pruebas]

![Regla - Comienza Con Los Resultados De La Prueba](assets/rule-startswith-test.png)

>[!ENDTABS]

+++



### Finaliza con...

Establece una clasificación basada en un valor específico con el que termina la dimensión clave.

+++ Detalles 

#### Entrada requerida

Escriba un valor para **[!UICONTROL Finaliza con]**. Por ejemplo: `2025`.

#### Caso de uso

Desea definir una regla para asignar `2025` como el valor de la clasificación **[!UICONTROL Year]** cuando el valor de la dimensión clave Internal Campaign contenga `2025` (por ejemplo: `em:Summer Sale:FY2025`).

>[!BEGINTABS]

>[!TAB Regla]

![Regla - Finaliza Con](assets/rule-endswith.png)

>[!TAB Resultados de pruebas]

![Regla - Termina Con Resultados De Prueba](assets/rule-endswith-test.png)

>[!ENDTABS]

+++


### Contiene..

Establece una clasificación basada en un valor específico que contiene la dimensión clave.

+++ Detalles 

#### Entrada requerida

Escriba un valor para **[!UICONTROL Contiene]**. Por ejemplo: `Winter`.

#### Caso de uso

Desea definir una regla para asignar `Winter Sale` como un valor a la clasificación **[!UICONTROL Type]** cuando el valor de la dimensión clave Internal Campaign contenga `Winter` (por ejemplo: `fb:Winter:FY2024`).


>[!BEGINTABS]

>[!TAB Regla]

![Regla - Contiene](assets/rule-contains.png)

>[!TAB Resultados de pruebas]

![Regla: contiene resultados](assets/rule-contains-test.png)

>[!ENDTABS]

+++


### Devuelve como resultado

Establece una clasificación basada en un valor específico que coincide con el valor de dimensión clave.

+++ Detalles 

#### Entrada requerida

Escriba un valor para **[!UICONTROL coincidencias]**. Por ejemplo: `em:Summer:2025`.

#### Caso de uso

Desea definir una regla para asignar `Email` como valor a la clasificación **[!UICONTROL Channel]**, `Summer Sale` como valor a la clasificación **[!UICONTROL Type]** y `2025` a la clasificación **[!UICONTROL Year]**. Pero solo cuando el valor de la dimensión clave Campaña interna coincide con `em:Summer:2025`.


>[!BEGINTABS]

>[!TAB Regla]

![Regla - Coincide](assets/rule-matches.png)

>[!TAB Resultados de pruebas]

![Regla - Coincide](assets/rule-matches-test.png)

>[!ENDTABS]

+++


### Expresión regular

Establece una o varias clasificaciones en función de una expresión regular aplicada al valor de dimensión clave.

+++ Detalles 

#### Entrada requerida

Escriba un valor para **[!UICONTROL Expresión regular]**. Por ejemplo: `^(.+)\:(.+)\:FY(.+)$`.

#### Caso de uso

Defina una regla para asignar valores a las clasificaciones **[!UICONTROL Channel]**, **[!UICONTROL Type]** y **[!UICONTROL Year]** aplicando la expresión regular `^(.+)\:(.+)\:FY(.+)$` y utilizando grupos de coincidencia (`$1`, `$2` y `$3`) a la dimensión de clave de campaña interna.

>[!BEGINTABS]

>[!TAB Regla]

![Regla - Expresión regular](assets/rule-regex.png)

>[!TAB Resultados de pruebas]

![Regla - Resultados de prueba de expresión regular](assets/rule-regex-test.png)

>[!ENDTABS]



#### Tabla de referencia

Consulte a continuación una tabla de referencia de expresiones regulares.

| Expresión regular | Descripción |
|---|---|
| `(?ms)` | Hacer coincidir toda la expresión regular con una entrada de varias líneas, lo que permite que el comodín `.` coincida con cualquier carácter de nueva línea |
| `(?i)` | Haga coincidir toda la expresión regular para que no distinga mayúsculas de minúsculas |
| `[abc]` | Un solo carácter de: a, b o c. |
| `[^abc]` | Cualquier carácter individual distinto de: a, b o c. |
| `[a-z]` | Cualquier carácter individual del intervalo a-z. |
| `[a-zA-Z]` | Cualquier carácter individual del intervalo a-z o A-Z. |
| `^` | Inicio de línea (coincide con el comienzo de la línea). |
| `$` | Coincide con el final de la línea (o antes de la nueva línea al final) |
| `\A` | Inicio de cadena. |
| `\z` | Final de cadena. |
| `.` | Coincide cualquier carácter (excepto una nueva línea). |
| `\s` | Cualquier carácter de espacio en blanco. |
| `\S` | Cualquier carácter que no sea un espacio en blanco. |
| `\d` | Cualquier dígito. |
| `\D` | Cualquier carácter que no sea un dígito. |
| `\w` | Cualquier carácter de palabra (letra, número o guión bajo). |
| `\W` | Cualquier carácter que no sea de palabra. |
| `\b` | Cualquier límite de palabra. |
| `(...)` | Capturar todo lo incluido. |
| `(a\b)` | a o b |
| `a?` | Cero o uno de a. |
| `a*` | Cero o más de a. |
| `a+` | Uno o más de a. |
| `a{3}` | Exactamente 3 de a. |
| `a{3,}` | 3 o más de a. |
| `a{3,6}` | Entre 3 y 6 de a. |

+++


### División

Divide el valor de dimensión clave, en función de un token, en una o varias clasificaciones.

+++ Detalles

#### Entrada requerida

Escriba un valor para **[!UICONTROL Split]**. Por ejemplo: `:`.

#### Caso de uso

Desea definir una regla que divida los valores de la dimensión clave Campaña interna en las clasificaciones **[!UICONTROL Canal]**, **[!UICONTROL Tipo]** y **[!UICONTROL Año]** en función del `:` **[!UICONTROL Token]**.

>[!BEGINTABS]

>[!TAB Regla]

![Regla - División](assets/rule-split.png)

>[!TAB Resultados de pruebas]

![Regla - Dividir resultados de prueba](assets/rule-split-test.png)

>[!ENDTABS]

+++

## Prioridad de reglas

La última regla determina el valor de la clasificación si:

* Un valor de dimensión clave coincide con varias reglas.
* El conjunto de reglas contiene reglas con la misma operación **[!UICONTROL Set Classification]**.

Clasifique la operación **[!UICONTROL Set Classification]** más importante como parte de la última regla del conjunto de reglas.

Si crea varias reglas que no comparten la misma operación de **[!UICONTROL Establecer clasificación]**, el orden de procesamiento no importa.


### Ejemplo

Desea clasificar con la clasificación **[!UICONTROL Type]** qué tipo de búsqueda realizan los usuarios usando la cadena de búsqueda como dimensión clave. Por ejemplo, con este conjunto de reglas:

![Prioridad de reglas](assets/rule-priority.png)

* Cuando un usuario busca `Cowboys with Tony Romo`, `Team` se clasifica como **[!UICONTROL Tipo]**.
* Cuando un usuario busca `Cowboys vs. Broncos with Tony Romeo`, `Player` se clasifica como **[!UICONTROL Tipo]**.
* Cuando un usuario busca `Cowboys vs. Broncos`, `Team` se clasifica como **[!UICONTROL Tipo]**.
