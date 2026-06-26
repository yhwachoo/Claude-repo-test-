# Cloud Computing y modelos de servicio (Módulo V)

> Modelos de servicio y despliegue en la nube, y responsabilidad compartida.

## Modelos de servicio Cloud — la analogía de la pizza

Una forma clásica de entender quién administra qué es la **analogía de la pizza**, según cuánto haces tú vs. cuánto te da el proveedor:

| Modelo | Analogía | Administra el cliente | Administra el proveedor |
|--------|----------|------------------------|--------------------------|
| **On-Premise** | Pizza casera: compro los ingredientes y la preparo desde cero en casa | Todo | Nada |
| **IaaS** (Infraestructura como Servicio) | Pizza pre-hecha del supermercado que termino en mi horno | SO, runtime, apps, datos | Hardware, virtualización, red, almacenamiento |
| **PaaS** (Plataforma como Servicio) | Pizza a domicilio, lista para comer | Aplicaciones y datos | Hasta el runtime/middleware/SO |
| **SaaS** (Software como Servicio) | Voy al restaurante y pido del menú | (Solo uso/configuración) | Todo el stack |

### Stack de capas administradas

De abajo hacia arriba: **Redes → Almacenamiento → Servidores → Virtualización → Sistema Operativo → Middleware → Runtime → Datos → Aplicaciones**.

- **On-Premise (datacenter propio):** el cliente administra todas las capas.
- **IaaS:** el proveedor administra de Redes a Virtualización; el cliente, de SO hacia arriba.
- **PaaS:** el proveedor administra hasta el Runtime; el cliente administra Datos y Aplicaciones.
- **SaaS:** el proveedor administra todo el stack.

> Regla: **a más "as a Service", menos administra el cliente y más el proveedor.**

## Modelos de despliegue

| Modelo | Descripción |
|--------|-------------|
| **Cloud Pública** | Recursos, almacenamiento y software como servicio, accedidos por Internet con **pago por consumo**. Menores costos de entrada y tiempos de aprovisionamiento que la instalación in-house. |
| **Cloud Privada** | Plataforma cloud operada por un privado, replicando el modelo de autoservicio del cloud público pero acotado a la **red privada** de la compañía. Requiere inversión en software e infraestructura (incluida capacidad ociosa para crecimiento). |
| **Cloud Híbrida** | Combina nube privada que usa recursos de una nube pública (ej. responder a sobre-demanda). Típico: servidores web en pública, datos en privada; desarrollo en pública, producción en privada. |

## Modelo de Responsabilidad Compartida

En la nube, la seguridad es una **responsabilidad compartida** entre el proveedor y el cliente. La frontera **depende del modelo de servicio**:

- El **proveedor** es responsable de la **seguridad *de* la nube** (infraestructura física, virtualización, red base).
- El **cliente** es responsable de la **seguridad *en* la nube** (sus datos, identidades, configuraciones, accesos).

Cuanto más se mueve de IaaS → PaaS → SaaS, **más responsabilidad asume el proveedor** y menos el cliente — pero el cliente **siempre** conserva la responsabilidad sobre sus **datos y la gestión de identidades/accesos**.

## Diseño de arquitectura de seguridad

Los grandes proveedores publican guías de arquitectura de seguridad de referencia:

- **Microsoft Azure:** <https://learn.microsoft.com/es-es/azure/architecture/guide/security/security-start-here>
- **AWS (Security Reference Architecture):** <https://docs.aws.amazon.com/es_es/prescriptive-guidance/latest/security-reference-architecture/architecture.html>
- **Nubes pública/privada/híbrida (Azure):** <https://azure.microsoft.com/es-es/overview/what-are-private-public-hybrid-clouds/>

## Conexión con el resto del curso

El Módulo V conecta con el resto de los temas:
- **Zero Trust** es especialmente relevante en entornos **multinube** y de acceso externo.
- **CIS Benchmarks** cubren configuraciones seguras de **AWS, Azure, GCP** y contenedores.
- El **SIEM/SOC** debe unificar logs **on-premise y de la nube** para evitar puntos ciegos.
