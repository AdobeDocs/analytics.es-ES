---
title: Eliminación de bots en Adobe Analytics
description: Eliminación de bots en Adobe Analytics
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# Eliminación de bots en Adobe Analytics

Adobe Analytics ofrece varias opciones para eliminar el tráfico de bots de los informes:

## Usar reglas de bots

Los métodos de filtrado de bots estándar y personalizados se admiten en **[!UICONTROL Analytics]** > **[!UICONTROL Administración]** > **[!UICONTROL Grupos de informes]** > **[!UICONTROL Editar configuración]** > **[!UICONTROL General]** > **[!UICONTROL Reglas de bots]**:

| Tipo de regla | Descripción |
|--- |--- |
| Reglas de bots estándar IAB | Al seleccionar **[!UICONTROL Habilitar las reglas de filtrado de bots de la IAB]**, se utiliza la Lista internacional de arañas web y bots de la [IAB](https://www.iab.com/) (International Advertising Bureau&#39;s) para eliminar el tráfico de bots. La mayoría de los clientes selecciona esta opción como mínimo. |
| Reglas de bots personalizadas | Puede definir y agregar reglas de bots personalizadas basadas en agentes de usuario, direcciones IP o intervalos de IP. |

Para obtener más información, consulte [Comprender y configurar las reglas de bots](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Uso de la puntuación de bots de Edge Network {#edge-bot-score}

Si envía datos a Adobe Analytics a través de Adobe Experience Platform Edge Network, también puede usar [detección de bots de secuencia de datos](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/bot-detection). La detección de bots de secuencia de datos agrega una puntuación de bots desde `0` hasta `1` a cada evento, donde `0` significa que el evento no se considera tráfico de bots. Según la configuración del flujo de datos, la puntuación puede incluir valores decimales que reflejen la confianza de Edge Network en que un evento proviene de un bot.

Los datos de Analytics enviados a través de Edge Network pasan por ambos sistemas: la detección de bots de secuencia de datos agrega la puntuación de bots y, a continuación, Analytics aplica las [reglas de bots](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md) del grupo de informes. Las reglas de bots de Analytics no utilizan la puntuación de bots, por lo que la puntuación no elimina ningún dato de los informes por sí sola. Dado que las reglas de bots de Analytics ya eliminan las visitas con las que coinciden, la puntuación de bots es más útil para el tráfico que esas reglas no detectan, como los eventos marcados por detección basada en señales o por reglas de detección de bots de conjuntos de datos. Para utilizar la puntuación de bots en los informes:

1. Cree una [regla de procesamiento](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md) que copie la variable de datos de contexto `a.x.botdetection.score` en un eVar. La puntuación se obtiene como esta variable de datos de contexto porque `botDetection.score` no es uno de los [campos XDM que Analytics asigna automáticamente](/help/implement/aep-edge/xdm-var-mapping.md).
1. En la configuración [settings](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md) de eVar, establezca **[!UICONTROL Caduca después de]** en **[!UICONTROL Visita]** para que cada puntuación se aplique únicamente al evento del que provino.
1. [Genere un segmento](/help/components/segmentation/segmentation-workflow/seg-build.md) que excluya los valores de puntuación de bots que considere tráfico de bots. Aplique el segmento a sus proyectos de Analysis Workspace o utilícelo en un [grupo de informes virtuales](/help/components/vrs/vrs-about.md) para eliminar ese tráfico de todos los informes.

>[!TIP]
>
>Los valores de eVar son texto, por lo que los segmentos no pueden comparar numéricamente las puntuaciones de bots. En su lugar, use operadores de texto, como **[!UICONTROL igual a]** `1` o **[!UICONTROL comienza con]** `0.9`.

Para informar también sobre el nombre del bot o la regla que coincidió, asigne `a.x.botdetection.name` a un segundo eVar.

## Uso de una combinación de Herramientas de Adobe

Además, como los bots cambian rápidamente, Adobe ofrece otras funciones útiles que, combinadas correctamente y de forma regular, pueden ayudar a eliminar estos enemigos de la calidad de los datos. Estas funciones son: Servicio de ID de visitante, segmentación, Data Warehouse, atributos del cliente y grupos de informes virtuales. A continuación, se muestra una descripción general de cómo puede aprovechar estas herramientas.

### Paso 1: Pase el ECID de sus visitantes a un ID declarado nuevo {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

Para empezar, le recomendamos que cree un nuevo ID declarado en el [Servicio principal de Personas](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=es). Pase el ECID de su visitante a este nuevo ID declarado, lo cual se puede realizar rápida y fácilmente con [tags en Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=es). Usemos el nombre “ECID” para el ID declarado.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

Así es como se puede capturar este ID mediante el elemento de datos. Asegúrese de completar correctamente el ID de organización de IMS en el elemento de datos.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Una vez configurado este elemento de datos, siga [estas instrucciones](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=es) para pasar los ID declarados a la herramienta ECID con etiquetas en Adobe Experience Platform.

### Paso 2: Use la segmentación para identificar bots

Ahora que el ECID de su visitante se ha pasado a un ID declarado, puede utilizar la [segmentación en Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) para identificar a los visitantes que actúan como bots. Los bots suelen definirse por su comportamiento: visitas de acceso único, agentes de usuario inusuales, información desconocida sobre dispositivos y exploradores, sin referentes, visitantes nuevos, páginas de aterrizaje inusuales, etc. Utilice los capacidades de los desgloses y la segmentación de Workspace para identificar los bots que han evadido el filtrado de IAB y las reglas de bots del grupo de informes. Por ejemplo: a continuación se muestra una captura de pantalla de un segmento que puede usar:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Paso 3: Exporte todos los [!DNL ECIDs] desde el segmento a través de Data Warehouse {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Ahora que ha identificado los bots mediante segmentos, el paso siguiente es utilizar Data Warehouse para extraer todos los ECID asociados a este segmento. Esta captura de pantalla muestra cómo debe configurar la solicitud de [Data Warehouse](/help/export/data-warehouse/data-warehouse.md):

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

Recuerde usar [!UICONTROL ID de visitante de Experience Cloud] como dimensión y aplicar el segmento Bots.

### Paso 4: Devuelva esta lista a Adobe como atributo de cliente

Una vez que llegue el informe de Data Warehouse, tendrá una lista de los ECID que deben filtrarse a partir de los datos históricos. Copie y pegue estos ECID en un archivo .CSV en blanco con solo dos columnas, ECID e Indicador de bots.

* **ECID**: Asegúrese de que el encabezado de esta columna coincide con el nombre que dio al nuevo ID declarado antes.
* **Indicador de bots**: Agregue &quot;Indicador de bots&quot; como dimensión de esquema de atributo de cliente.

Use este archivo .CSV como archivo de importación de atributos del cliente y, a continuación, suscriba los grupos de informes al atributo del cliente como se describe en esta [publicación de blog](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers).

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Paso 5: Cree un segmento que aproveche el nuevo atributo de cliente

Una vez que el conjunto de datos se haya procesado e integrado en Analysis Workspace, cree otro segmento que aproveche la nueva dimensión de atributos del cliente “Indicador de bots” y un contenedor de [!UICONTROL Exclusión]:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Paso 6: Utilice este segmento como filtro de grupo de informes virtuales

Finalmente, cree un [grupo de informes virtuales](/help/components/vrs/vrs-about.md) que use este segmento para filtrar los bots identificados:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

Este grupo de informes virtuales recién segmentado ahora generará un conjunto de datos más limpio, con los bots identificados eliminados.

### Paso 7: Repita los pasos 2, 3 y 4 con regularidad

Configure, por lo menos, un recordatorio mensual para identificar y filtrar nuevos bots, tal vez antes del análisis programado de forma regular.

>[!MORELIKETHIS]
>
>* [Mejor bloqueo de bots (Parte 1): Conceptos básicos](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=es)
>* [Mejor bloqueo de bots (Parte 2): Identificar bots y aprovechar CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=es)
>* [Mejor Bloqueo De Bots (Parte 3): The Hit Governor](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=es)

