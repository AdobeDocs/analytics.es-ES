---
title: Datos DMA en fuentes de datos
description: Obtenga información acerca del próximo cambio en los datos DMA de Nielsen en las fuentes de datos y cómo seguir recibiendo datos DMA si su organización tiene una licencia con Nielsen.
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# Datos DMA en fuentes de datos

Nielsen ha actualizado los términos de licencia de sus datos de área de mercado designada (DMA) en relación con las fuentes de datos. A partir del **31 de marzo de 2027**, los datos DMA en el nivel de evento de las fuentes de datos se rellenarán únicamente si su organización tiene un acuerdo de licencia directamente con Nielsen. Este cambio puede afectar a sus procesos empresariales.

>[!IMPORTANT]
>
>Los cambios en las canalizaciones de datos existentes pueden requerir planificación. Evalúe cualquier dependencia descendente de los datos DMA y, si es necesario, complete el proceso de licencia con Nielsen antes del 31 de marzo de 2027 para evitar interrupciones. Ver [Seguir recibiendo datos DMA en fuentes de datos](#keep-receiving-dma-data).

## Qué está cambiando {#changing}

A partir del 31 de marzo de 2027, las siguientes columnas de fuentes de datos se rellenan únicamente para organizaciones que tienen un acuerdo de licencia directa con Nielsen:

* `geo_dma`
* `m_geo_dma`

En el caso de las organizaciones sin un acuerdo de licencia directa, estas columnas permanecen en las fuentes de datos para que las configuraciones y los esquemas de fuentes existentes sigan funcionando. Sin embargo, en los archivos de fuentes de datos recién enviados, estas columnas contienen una cadena vacía (`""`) en lugar de un valor DMA.

## Lo que no está cambiando {#not-changing}

* **Datos DMA en Analysis Workspace, Data Warehouse e informes programados:** Los datos DMA en estas herramientas no se ven afectados. No se requieren licencias adicionales con Nielsen para seguir usándolo.
* **Archivos de fuentes de datos entregados anteriormente:** Los archivos de fuentes de datos entregados antes del 31 de marzo de 2027 siguen incluyendo valores DMA. Los archivos no se cambian después del envío.

## Seguir recibiendo datos DMA en fuentes de datos {#keep-receiving-dma-data}

Complete los siguientes pasos para determinar si su organización necesita datos DMA en fuentes de datos y, si lo necesita, para seguir recibiéndolos después del 31 de marzo de 2027.

### Paso 1: Determinar si utiliza datos DMA

Revise cómo su organización utiliza fuentes de datos y determine si algún proceso o consulta descendente depende de las columnas `geo_dma` o `m_geo_dma`.

* Si confía en los datos DMA, continúe con [Paso 2](#obtain-license).
* Si no necesita datos DMA, asegúrese de que la fuente de datos funcione correctamente cuando estas columnas estén vacías.

### Paso 2: Obtener una licencia de Nielsen {#obtain-license}

Para analizar los datos DMA de la licencia de su caso de uso, póngase en contacto con su representante de Nielsen o envíe un correo electrónico a [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com).

Inicie este proceso mucho antes del 31 de marzo de 2027 para evitar una interrupción en el servicio.

### Paso 3: Confirmar la licencia de Nielsen con Adobe

Una vez establecido el acuerdo con Nielsen, [póngase en contacto con el Servicio de atención al cliente](https://experienceleague.adobe.com/es?support-solution=Analytics?lang=es#support). A continuación, Adobe puede habilitar los datos DMA para su organización.

Una vez habilitados los datos DMA, las columnas `geo_dma` y `m_geo_dma` siguen rellenándose en los archivos de fuente de datos recién entregados.

Si tiene alguna pregunta sobre cómo afecta este cambio a su implementación, póngase en contacto con el equipo de su cuenta de Adobe.
