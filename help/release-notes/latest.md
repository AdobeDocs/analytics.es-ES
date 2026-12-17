---
title: Notas de la versión de Adobe Analytics actual
description: Ver las notas de la versión actuales de Adobe Analytics
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# Notas de la versión actuales de Adobe Analytics (de octubre a diciembre de 2026)

**Última actualización**: 16 de diciembre de 2026

Estas notas de la versión abarcan el periodo de lanzamiento de octubre de 2026. Las versiones de Adobe Analytics funcionan con un [modelo de entrega continua](releases.md) que permite un enfoque más escalable y gradual de la implementación de funcionalidades. Por lo tanto, estas notas de la versión se actualizan varias veces al mes. Compruébelas regularmente.

## Nuevas funciones o mejoras {#features}

| Función y descripción | [Inicio del despliegue](releases.md) | [Disponibilidad general](releases.md) |
| ----------- | ---------- | ---- |
| **Permiso de solo lectura para el servidor MCP de Adobe Analytics**<br/> Los administradores ahora pueden dar a los usuarios acceso de solo lectura al servidor MCP de Adobe Analytics. El nuevo elemento de permiso [!UICONTROL Acceso de solo lectura MCP] proporciona a los usuarios acceso a todas las herramientas de solo lectura, sin permitirles crear proyectos, segmentos o métricas calculadas.<p>Se cambió el nombre del elemento de permiso [!UICONTROL MCP Access] actual a [!UICONTROL MCP Full Access]. Los usuarios con este permiso mantienen el acceso a todas las herramientas, incluidas las que crean, cambian o eliminan componentes.</p><p>Para obtener más información, consulte [Configurar permisos](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) en la documentación del servidor MCP de Adobe Analytics.</p> | | 6 de octubre de 2026 |
| **Lienzo de Recorridos: comparar porcentajes**<br/> Al comparar un recorrido con un período anterior, ahora puede habilitar la nueva opción [!UICONTROL Comparar porcentajes] para mostrar el cambio en puntos porcentuales para cada nodo, flecha y visita en orden previsto. Esto resulta útil al comparar tasas, como la retención entre nodos o las visitas en el orden previsto, porque la comparación sigue siendo precisa incluso cuando el número de personas en el recorrido difiere entre intervalos de fechas.<p>Para obtener más información, consulte &quot;Comparar porcentajes&quot; en [Configuración de una visualización de lienzo de Recorrido](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 de octubre de 2026 |
| **Etiquetas de leyenda concisas en las visualizaciones**<br/> Ahora puede acortar las etiquetas de leyenda de visualización, lo que le permitirá distinguirlas de un vistazo. La configuración [!UICONTROL Etiquetas concisas] se centra de forma inteligente en la información que diferencia una etiqueta de otra eliminando los nombres de métricas, segmentos, elementos de dimensión o intervalos de fechas que comparte cada etiqueta.<p>Sin etiquetas concisas, cada etiqueta de leyenda repite los nombres compartidos, lo que puede dar como resultado etiquetas largas cuyas diferencias solo son visibles al pasar el ratón por encima.</p><p>Las etiquetas concisas están desactivadas de forma predeterminada y están disponibles para las visualizaciones de áreas, barras, combinaciones, anillos, histogramas, barras horizontales, líneas y Venn, incluidas las versiones apiladas.</p><p>Para obtener más información, vea [Etiquetas concisas](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 de octubre de 2026 |
| **Generar automáticamente descripciones para componentes y proyectos** <br/>Ahora puede generar automáticamente descripciones para dimensiones, métricas, métricas calculadas, segmentos e intervalos de fechas. Esto ayuda a los usuarios de Workspace a comprender qué componentes utilizar, especialmente en organizaciones con bibliotecas de componentes grandes. <p>Puede generar una descripción para un solo componente o generar descripciones para muchos componentes al mismo tiempo. Para obtener más información, vea [Generar descripciones automáticamente](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>También puede generar descripciones para proyectos de Workspace al [guardar un proyecto](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md) o desde [Información y configuración del proyecto](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 de octubre de 2026 | 18 de noviembre de 2026 |
| **Mejoras en los datos de clasificación en los informes de Data Warehouse**<br/> Los datos de clasificación ahora son más precisos en los informes de Data Warehouse. Con estas mejoras, es posible que observe las siguientes diferencias en los informes de Data Warehouse:<ul><li>**Valores en blanco donde anteriormente veía valores de clasificación**: cuando se elimina un valor de clasificación de un conjunto de clasificaciones, Data Warehouse ahora muestra correctamente un valor en blanco. Anteriormente, un valor de clasificación eliminado podía seguir apareciendo en informes posteriores.</li><li>**Valores de clasificación más completos**: en algunos casos, Data Warehouse anteriormente solo mostraba uno de varios valores de clasificación diferentes. Data Warehouse ahora muestra cada valor.</li><li>**Los valores de clasificación pueden representarse de forma diferente en Analysis Workspace (poco común)**: Data Warehouse puede mostrar todos los valores de clasificación asociados, mientras que Analysis Workspace presenta un solo valor. Como resultado, los valores de clasificación pueden diferir ocasionalmente entre Data Warehouse y Analysis Workspace.</li></ul><p>Para obtener más información, consulte [Dimensiones de clasificación en Data Warehouse](/help/export/data-warehouse/component-support.md#classifications).</p> | 14 de octubre de 2026 | Enero de 2027 |
| **Se ha mejorado el manejo de espacios en los segmentos de Data Warehouse**<br/> Para alinearse más estrechamente con Analysis Workspace, Data Warehouse ahora conserva espacios en los valores de los segmentos. Esto incluye espacios al principio, al medio o al final de un valor.<p>Anteriormente, Data Warehouse gestionaba los espacios de la siguiente manera:</p><ul><li>Se eliminaron los espacios al principio y al final de un valor de segmento.</li><li>Los espacios entre palabras se trataban como separadores de los operadores &quot;contiene&quot;, por lo que cada palabra se evaluaba como un valor independiente.</li><li>Los valores que solo contenían espacios se ignoraban para los operadores &quot;contiene&quot;.</li></ul><p>Como resultado de este cambio, algunos informes de Data Warehouse que utilizan segmentos pueden arrojar resultados diferentes. Si los segmentos utilizan valores que incluyen espacios, compruebe que esos informes devuelven los resultados esperados.</p><p>Para obtener más información, vea [Espacios en los valores de segmento](/help/components/segmentation/seg-reference/seg-operators.md#spaces).</p> | | 4 de enero de 2027 |
| **Integración de Adobe Brand Visibility**<br/> Conecte Adobe Brand Visibility con los datos de Adobe Analytics de su organización para que pueda medir cómo la detección impulsada por IA se traduce en participación real en el sitio web y resultados comerciales.<p>(Vínculo a la documentación a continuación).</p> | | POR DETERMINAR <br/> (planeado originalmente para octubre de 2026) |
| **CX Enterprise Coworker: Analice los datos de Adobe Analytics en el chat de compañeros** <br/>Adobe CX Enterprise Coworker Chat ahora puede realizar análisis de datos avanzados que anteriormente solo eran posibles en Analysis Workspace. El chat de compañeros accede a los datos de sus grupos de informes de Adobe Analytics, lo que le permite explorar esos datos y obtener respuestas a las preguntas que se hacen en lenguaje natural.<p>Para obtener más información, consulte [Analizar datos con el chat de compañeros](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-overview) en la documentación de Adobe CX Enterprise Coworker.</p> | 2 de octubre de 2026 | 29 de octubre de 2026<p>(Originalmente planificado para el 25 de septiembre de 2026)</p> |
| **CX Enterprise Coworker: análisis de la causa raíz de los datos de Adobe Analytics**<br/> Ahora el chat de compañeros puede investigar por qué ha cambiado una métrica en los grupos de informes de Adobe Analytics, en lugar de informar únicamente de que ha cambiado. Pregunte por un cambio en una métrica conocida durante un periodo conocido, como &quot;¿Por qué aumentaron los ingresos el martes?&quot;, y Coworker Chat mostrará las dimensiones y segmentos que contribuyeron al cambio.<p>Para obtener más información, consulte [Resumen del rendimiento empresarial](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance) en la documentación de Adobe CX Enterprise Coworker.</p> | 13 de octubre de 2026 | 29 de octubre de 2026 |
| **CX Enterprise Coworker: Abrir visualizaciones en Analysis Workspace**<br/> Cuando Coworker Chat cree una visualización a partir de los datos de Adobe Analytics, ahora puede abrirla en un nuevo proyecto de Analysis Workspace para un análisis más profundo y un control más granular. <p>Para obtener más información, consulte [Abrir una visualización en Analysis Workspace](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace) en la documentación de Adobe CX Enterprise Coworker.</p> | 13 de octubre de 2026 | 29 de octubre de 2026 |
| **CX Enterprise Coworker: migrar proyectos a Customer Journey Analytics**<br/> Ahora puede usar Coworker para migrar proyectos de Adobe Analytics y sus componentes asociados a Customer Journey Analytics. El compañero comprueba que las dimensiones y métricas del proyecto están asignadas a la vista de datos de Customer Journey Analytics, le ayuda a asignar cualquier dimensión que no esté disponible y, a continuación, vuelve a crear el proyecto en Customer Journey Analytics. Los usuarios con el permiso [!UICONTROL Migración de componentes] pueden migrar proyectos con Compañero de trabajo, aunque no sean administradores. <p>Anteriormente, solo se podían migrar proyectos en la interfaz de usuario de Adobe Analytics o con las API de Adobe Analytics 2.0.</p><p>Para obtener más información, consulte [Migrar proyectos de Adobe Analytics a Customer Journey Analytics con Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja) en la documentación de Adobe CX Enterprise Coworker.</p> | 26 de octubre de 2026 | 29 de octubre de 2026 |

### Correcciones en Adobe Analytics

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN--, AN-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-, Y-Y-Y-, Y-, Y-Y-Y-, Y-Y-Y-, Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-, Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-
**Clasificaciones**: AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-502917, AN-503092, AN-501788, AN-501783, AN-503575, AN, AN-503165, AN-503860, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498, AN-498821, AN-498768, AN-498556, AN-, AN-, AN-, AN-, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-, AN-, AN-406222, AN-349920, AN-510479, AN-514768, AN-504243, AN-512641 514649 496741 406130
**Fuentes de datos y Data Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171, AN-502897, AN-503551, AN-, AN-, AN-, AN-, AN-
**Migración**: AN-504339, AN-505417
**Exportaciones**: AN-505906, AN-502102, AN-497063
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Informes**: AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**Grupos de informes**: AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**Informes programados**: AN-512029, AN-498635, AN-494373, AN-493900
**Segmentación**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**Otros**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Avisos importantes para los administradores de Adobe Analytics {#admin}

| Aviso | Fecha de incorporación o actualización | Descripción |
| --- | --- | --- |
| **Próximo cambio en los datos DMA en las fuentes de datos** | 15 de diciembre de 2026 | Nielsen ha actualizado los términos de licencia de sus datos de área de mercado designada (DMA) en relación con las fuentes de datos. A partir del **31 de marzo de 2027**, las columnas `geo_dma` y `m_geo_dma` de las fuentes de datos se rellenan únicamente para las organizaciones que tienen un acuerdo de licencia directamente con Nielsen. Para todas las demás organizaciones, estas columnas permanecen en las fuentes de datos para que las configuraciones de fuentes existentes sigan funcionando, pero contienen una cadena vacía (`""`) en los archivos recién enviados.<p>Este cambio no afecta a los datos DMA en Analysis Workspace, Data Warehouse ni en informes programados. Los archivos de fuentes de datos entregados antes del 31 de marzo de 2027 no cambian.</p><p>Si su organización depende de los datos DMA en las fuentes de datos, inicie el proceso de licencias de Nielsen mucho antes del 31 de marzo de 2027 para evitar interrupciones.</p><p>Para obtener más información, incluido cómo habilitar los datos DMA para su organización después de obtener una licencia de Nielsen, consulte [Datos DMA en fuentes de datos](/help/export/analytics-data-feed/c-df-contents/dma-data.md).</p> |

### Avisos de final de la vida útil {#eol}

| Final de la vida útil de producto o función | Fecha de incorporación o actualización | Descripción |
| --- | --- | --- |
| **Report Builder heredado** | 18 de junio de 2025 | El complemento heredado de Report Builder se retiró en junio de 2026. Todos los usuarios deberían empezar a actualizar sus libros heredados al [nuevo Report Builder](/help/analyze/report-builder/rb-overview.md). El nuevo Report Builder está disponible para los clientes de Adobe Analytics y Customer Journey Analytics. Tiene [casi paridad de características](/help/analyze/report-builder/convert-workbooks.md#unsupported), además de muchas nuevas características convenientes y mejoras en la interfaz de usuario. Para facilitar el proceso de actualización, el nuevo Report Builder incluye una sencilla función de conversión de libros. El nuevo Report Builder solo está disponible como complemento en Microsoft Store. Muchas organizaciones requieren un proceso de aprobación interno para poder poner el complemento a disposición de los usuarios. Deje tiempo para este proceso y empiece a trabajar con su organización ahora para asegurarse de que dispone de tiempo suficiente para actualizar los libros antes de la fecha límite. |
| **API de Adobe Analytics (versión 1.4)** | 17 de julio de 2024 | El **31 de agosto de 2026**, los siguientes servicios de la API heredada de Analytics llegaron al final de su vida útil y se cerraron, y todas las integraciones creadas con estos servicios ya no funcionan:<ul><li>API de Adobe Analytics (versión 1.4)</li><li>Autenticación WSSE de Adobe Analytics</li></ul><p>Las integraciones que usan la API de Adobe Analytics (versión 1.4) deben migrarse a la [API de Adobe Analytics 2.0](https://developer.adobe.com/analytics-apis/docs/2.0/), mientras que las integraciones de WSSE deben migrarse a un protocolo de autenticación basado en OAuth en [Adobe Developer Console](https://developer.adobe.com/console).</p><p>Consulte las [preguntas frecuentes sobre el final de la vida útil de la API de Adobe Analytics 1.4](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/) para obtener respuestas a dudas comunes y más indicaciones.</p> |

## AppMeasurement

Para obtener las últimas actualizaciones de las versiones de AppMeasurement, consulte las [notas de la versión de AppMeasurement](https://github.com/adobe/appmeasurement/releases).

## Funciones aplazadas

| Función y descripción | [Inicio del despliegue](releases.md) | [Disponibilidad general](releases.md) |
| -----------|-----------|-----------|
| **Servicios de medios de streaming: compatibilidad con los datos programados** <br/>Ahora puede cargar datos programados de contenido de medios de streaming transmitidos en directo en el pasado para realizar un seguimiento más fácil y preciso del número de espectadores.<p>Los siguientes son ejemplos de contenidos en directo compatibles con la carga de datos de programación:</p><ul><li>Plataformas FAST (Free Ad Supported TV)</li><li>Streams locales</li><li>Deportes en directo</li></ul><p>La carga de datos de programación le permite realizar un seguimiento de los datos del número de espectadores de los programas individuales que se emitieron durante el tiempo designado en el archivo de carga. Incluso puede recopilar datos del número de espectadores de temas específicos o segmentos de programa.</p><p>Estas funciones están disponibles independientemente de cómo haya implementado la recopilación de medios de streaming.</p><p>Anteriormente, era difícil vincular con precisión una sesión determinada a programas específicos cuando se analizaba contenido en directo, y no era posible vincular una sesión determinada a temas o segmentos de programa individuales.</p><p>Para obtener más información, consulte [Cargar datos de programación para rastrear contenido en vivo](https://experienceleague.adobe.com/es/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 de octubre de 2025 | Por determinar<p>(Originalmente planificado para el 29 de octubre de 2025)</p> |


>[!MORELIKETHIS]
>
>* [Notas de la versión anteriores de 2026](/help/release-notes/2026.md)
>* [Notas de la versión de Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=es)
>* [Notas de la versión de los servicios de medios de streaming](https://experienceleague.adobe.com/es/docs/media-analytics/using/release-notes/release-notes)
>* Últimas actualizaciones de la versión para [productos de Adobe CX Enterprise](https://business.adobe.com/es/products/adobe-experience-cloud-products.html)

