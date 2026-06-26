# OWASP Top 10

> Open Web Application Security Project — el estándar base de seguridad en aplicaciones web.

## ¿Qué es OWASP?

**OWASP** es una **fundación sin fines de lucro mundial** que trabaja para mejorar la seguridad del software. Centra sus esfuerzos en **material público** (documentación y herramientas). Su documentación es el **estándar base de la industria de ciberseguridad**: cumplir el OWASP Top 10 es el **mínimo requerido** para cualquier empresa que necesite ciberseguridad.

## ¿Qué es el OWASP Top 10?

- Ranking de los **10 riesgos de seguridad más críticos** para aplicaciones web.
- Centrado en **seguridad de aplicaciones web**; se actualiza **cada 3-4 años** (versión más reciente: 2025).
- Existen también Top 10 para **APIs** y **aplicaciones móviles** (OWASP Mobile / API Top 10).
- **No** se basa en lo que "un experto imagina", sino en el **análisis estadístico de miles de vulnerabilidades reales** reportadas por empresas de todo el mundo.

## Objetivos

- **Educar** a desarrolladores, arquitectos y profesionales sobre los fallos más comunes y críticos.
- Crear una **cultura preventiva** de código.
- Establecer un **estándar mínimo** y servir de base para toda empresa.
- Indicar en qué amenazas **enfocarse primero** y optimizar esfuerzos.
- Ser una **guía para auditores** sobre qué buscar al evaluar la seguridad de un sitio web.

## Metodología de clasificación de riesgos

Se construye con datos aportados por organizaciones, encuestas y colaboradores (vía GitHub). Los datos se analizan cuantitativa y cualitativamente, asignando valores de:

- **Explotabilidad** (Exploitability)
- **Prevalencia** (Prevalence)
- **Detectabilidad** (Detectability)
- **Impacto técnico** (Impact)

**Fórmula:** `Riesgo = Promedio de probabilidad de ocurrir × Impacto`

El Top 10 se ordena de **mayor a menor riesgo**.

## El Top 10 (según el material del curso)

| # | Riesgo (ES) | Riesgo (EN) | Descripción |
|---|-------------|-------------|-------------|
| A01 | Control de Acceso Roto | Broken Access Control | El sistema no valida qué puede hacer cada usuario (ej. modificar la URL para entrar al perfil de otro o de un admin). |
| A02 | Configuración Incorrecta de Seguridad | Security Misconfiguration | Servidores mal configurados, funciones innecesarias activas, contraseñas de fábrica (`admin/admin`). |
| A03 | Fallos en la Cadena de Suministro de Software | Software Supply Chain Failures | Usar librerías/dependencias/herramientas de terceros infectadas o alteradas por atacantes. |
| A04 | Fallos Criptográficos | Cryptographic Failures | Datos sensibles (contraseñas, tarjetas) expuestos por falta de cifrado o algoritmos obsoletos. |
| A05 | Inyecciones | Injection | El sistema confunde datos del usuario con órdenes de código (ej. inyección SQL). |
| A06 | Diseño Inseguro | Insecure Design | Defectos nacidos en la planificación; no se pensó en seguridad antes de programar (falta de modelado de amenazas). |
| A07 | Fallas de Identificación y Autenticación | Identification & Authentication Failures | Permite fuerza bruta, uso de credenciales filtradas o suplantación de sesiones. |
| A08 | Fallas en la Integridad de Datos y Software | Software & Data Integrity Failures | Modificaciones no autorizadas en código o datos en tránsito/actualización sin verificación. |
| A09 | Fallos de Registro y Alerta de Seguridad | Security Logging & Alerting Failures | No dejar rastro (bitácoras), lo que impide detectar ataques en tiempo real. |
| A10 | Mal Manejo de Condiciones Excepcionales | Mishandling of Exceptional Conditions | Errores/caídas mal gestionadas que exponen datos internos o rompen la seguridad. |

> **Nota:** las presentaciones del Top 10 pueden variar el nombre/orden exacto entre versiones. Esta tabla refleja las categorías tal como las presenta el material del curso (edición 2025).

## Ejemplos de uso

- **Diseño defensivo (A01):** al construir un login, el equipo usa la categoría *Broken Access Control* para asegurar que un usuario **no** pueda acceder a datos de otro cambiando el ID en la URL.
- **Fuga por errores (A10):** un atacante provoca fallos intencionales para forzar mensajes de error; al leerlos obtiene rutas ocultas y configuraciones internas del servidor.

## Conclusiones

- El cambio constante del Top 10 ejemplifica cómo la ciberseguridad **evoluciona** con las nuevas tecnologías.
- Usarlo como estándar **desde la base del desarrollo** mitiga errores de diseño temprano, reduciendo costos y pérdidas por ataques.
- Su carácter **público y colaborativo** (comunidad global) genera una base mínima común y visibiliza los riesgos.

## Referencias oficiales

- Metodología de riesgo: <https://owasp.org/www-community/OWASP_Risk_Rating_Methodology>
- Proyecto Top 10: <https://github.com/OWASP/Top10>
- Mobile Top 10: <https://github.com/owasp/www-project-mobile-top-10>
