# Banco de preguntas y respuestas

Preguntas de repaso por tema. Las respuestas están en bloques colapsables (`<details>`): intenta responder antes de abrirlas.

---

## 1. Modelo OSI

**1.1. ¿Cuántas capas tiene el modelo OSI y quién lo desarrolló?**
<details><summary>Respuesta</summary>7 capas, desarrollado por la ISO (Organización Internacional de Normalización).</details>

**1.2. ¿Es OSI un protocolo? Explica.**
<details><summary>Respuesta</summary>No. Es un **modelo de referencia** conceptual para ordenar cómo viajan los datos y estandarizar la comunicación entre sistemas heterogéneos; no es un protocolo concreto.</details>

**1.3. Nombra las 7 capas de la 7 a la 1 con su PDU.**
<details><summary>Respuesta</summary>7 Aplicación (Datos), 6 Presentación (Datos), 5 Sesión (Datos), 4 Transporte (Segmentos), 3 Red (Paquetes), 2 Enlace (Tramas), 1 Física (Bits).</details>

**1.4. ¿En qué capa operan TCP y UDP? ¿Y la dirección IP? ¿Y la dirección MAC?**
<details><summary>Respuesta</summary>TCP/UDP → Capa 4 (Transporte). IP → Capa 3 (Red). MAC → Capa 2 (Enlace de datos).</details>

**1.5. ¿Qué ocurre en el emisor y en el receptor respecto al encapsulamiento?**
<details><summary>Respuesta</summary>En el emisor se **encapsula** de capa 7 a 1; en el receptor se **desencapsula** de capa 1 a 7.</details>

**1.6. Asocia un control de seguridad a cada grupo de capas.**
<details><summary>Respuesta</summary>Capas 6-7: TLS/HTTPS/SSH (cifrado y autenticación). Capa 4: firewall stateful. Capas 2-3: VLANs y ACLs/routing. Capas 1-2: Port Security, 802.1X, control físico.</details>

**1.7. En el ejemplo de acceder a www.google.com, ¿qué hace la capa 7 con DNS y la capa 4 con TCP?**
<details><summary>Respuesta</summary>Capa 7 (DNS): resuelve el nombre de dominio a una dirección IP. Capa 4 (TCP): establece una conexión fiable mediante el handshake de 3 vías.</details>

---

## 2. CIS Controls v8.1

**2.1. ¿Cuántos Controles, Safeguards e Implementation Groups tiene CIS v8.1?**
<details><summary>Respuesta</summary>18 Controles, 153 Safeguards y 3 Implementation Groups (IG1, IG2, IG3).</details>

**2.2. ¿Cuál es la diferencia entre un CIS Control y un CIS Benchmark?**
<details><summary>Respuesta</summary>Los **Controles** dicen QUÉ proteger (política y procesos); los **Benchmarks** dicen CÓMO configurar técnicamente una tecnología específica (Windows, AWS, K8s, etc.).</details>

**2.3. ¿Cuántos safeguards tiene cada IG y a quién está dirigido cada uno?**
<details><summary>Respuesta</summary>IG1: 56 (higiene básica, PyMEs sin equipo de seguridad). IG2: 130 total / +74 (empresa madura con TI dedicada). IG3: 153 total / +23 (alta seguridad, datos sensibles, frente a APTs). Son acumulativos.</details>

**2.4. ¿Qué novedades introdujo la versión 8.1 (2024)?**
<details><summary>Respuesta</summary>Alineación con NIST CSF 2.0, incorporación de la función **Govern** y de la clase de activo **Documentation**, y precisión del glosario.</details>

**2.5. Menciona los metadatos que describen un Safeguard (anatomía).**
<details><summary>Respuesta</summary>ID jerárquico (Control.Safeguard), Asset Type, Security Function (NIST), Implementation Group, mapeo NIST CSF 2.0 y criterio de medición. Ejemplo: 6.5 "Require MFA for Administrative Access".</details>

**2.6. ¿Cuáles son las 6 Security Functions de NIST CSF 2.0?**
<details><summary>Respuesta</summary>Govern, Identify, Protect, Detect, Respond, Recover.</details>

**2.7. ¿Para qué sirven CIS-CAT Pro, CIS Build Kits y CIS Hardened Images?**
<details><summary>Respuesta</summary>CIS-CAT Pro: evalúa la configuración contra el Benchmark. Build Kits: scripts/plantillas que aplican el endurecimiento. Hardened Images: VMs pre-endurecidas en marketplaces de nube.</details>

**2.8. Diferencia entre Profile Level 1 y Level 2 de un Benchmark.**
<details><summary>Respuesta</summary>L1: configuración básica, bajo impacto operacional, punto de partida. L2: defensa en profundidad/alta seguridad, mayor impacto, puede romper apps legadas, requiere pruebas exhaustivas.</details>

---

## 3. OWASP Top 10

**3.1. ¿Qué es OWASP y qué es el OWASP Top 10?**
<details><summary>Respuesta</summary>OWASP es una fundación sin fines de lucro que mejora la seguridad del software. El Top 10 es un ranking de los 10 riesgos más críticos en aplicaciones web, basado en datos estadísticos reales, actualizado cada 3-4 años.</details>

**3.2. ¿Cuál es la fórmula de riesgo y qué factores usa?**
<details><summary>Respuesta</summary>Riesgo = Promedio de probabilidad de ocurrir × Impacto. Factores: explotabilidad, prevalencia, detectabilidad e impacto técnico.</details>

**3.3. ¿Qué es A01 (Broken Access Control) y da un ejemplo?**
<details><summary>Respuesta</summary>El sistema no valida qué puede hacer cada usuario. Ejemplo: modificar el ID/URL para entrar al perfil de otra persona o de un administrador.</details>

**3.4. Explica A05 (Inyección).**
<details><summary>Respuesta</summary>El sistema confunde datos del usuario con órdenes de código, permitiendo ejecutar comandos maliciosos (ej. inyección SQL).</details>

**3.5. ¿Qué representa A03 en la edición del curso?**
<details><summary>Respuesta</summary>Fallos en la Cadena de Suministro de Software: usar librerías/dependencias/herramientas de terceros infectadas o alteradas por atacantes.</details>

**3.6. ¿Por qué el Top 10 sirve a los auditores?**
<details><summary>Respuesta</summary>Proporciona una guía estándar y mínima de qué buscar al evaluar la seguridad de un sitio web, basada en riesgos reales priorizados.</details>

---

## 4. SOC

**4.1. ¿Qué es un SOC y cuáles son sus tres pilares?**
<details><summary>Respuesta</summary>Instalación centralizada que monitorea, detecta, analiza y responde a incidentes en tiempo real (24/7/365). Pilares: Personas, Procesos y Tecnología.</details>

**4.2. Nombra las tres herramientas tecnológicas principales del SOC y su rol.**
<details><summary>Respuesta</summary>SIEM (cerebro: recolecta y correlaciona logs), EDR/XDR (monitorea endpoints en tiempo real), SOAR (automatiza respuestas).</details>

**4.3. Describe los 3 niveles de madurez de un SOC.**
<details><summary>Respuesta</summary>Nivel 1 Reactivo (actúa cuando el ataque ya es evidente, sin manuales). Nivel 2 Proactivo (threat hunting, monitoreo formalizado). Nivel 3 Optimizado (documentado, alineado a COBIT/CIS, métricas formales, IA).</details>

**4.4. ¿Qué significan MTTD y MTTR?**
<details><summary>Respuesta</summary>MTTD = Tiempo Medio de Detección. MTTR = Tiempo Medio de Respuesta. Un buen SOC contiene un ataque en minutos, no en días.</details>

**4.5. ¿Qué es la "fatiga de alertas" y por qué es un riesgo?**
<details><summary>Respuesta</summary>Es la saturación por exceso de falsos positivos, que provoca que los analistas pasen por alto un ataque real. Por eso la gestión de falsos positivos es un control crítico de auditoría.</details>

**4.6. ¿Qué cuatro controles críticos verifica un auditor en un SOC?**
<details><summary>Respuesta</summary>1) Gestión de falsos positivos, 2) Tiempos de respuesta/métricas SLA (MTTD/MTTR), 3) Visibilidad y cobertura (puntos ciegos), 4) Plan de continuidad y playbooks.</details>

---

## 5. SIEM

**5.1. ¿Qué dos conceptos combina un SIEM?**
<details><summary>Respuesta</summary>SIM (gestión de información: histórico y reportes) y SEM (gestión de eventos: monitoreo en tiempo real).</details>

**5.2. Enumera los 4 componentes clave del SIEM.**
<details><summary>Respuesta</summary>Agregación, Correlación, Alertas y Reporting.</details>

**5.3. Describe el flujo de trabajo del SIEM.**
<details><summary>Respuesta</summary>1) Ingesta (logs crudos), 2) Normalización (formato estándar), 3) Análisis (reglas de correlación), 4) Respuesta (ticket o acción automatizada).</details>

**5.4. Da tres ejemplos de uso del SIEM.**
<details><summary>Respuesta</summary>Fuerza bruta (50 logins fallidos + uno exitoso desde IP inusual), amenaza interna (descarga masiva fuera de horario), movimiento lateral (accesos remotos + cambios de privilegios).</details>

**5.5. ¿Qué relación tiene el SIEM con el SOC?**
<details><summary>Respuesta</summary>El SIEM es el "cerebro neurálgico del SOC". Su éxito depende de integrarse con SOAR y Threat Intelligence y de calibrarse para reducir falsos positivos.</details>

**5.6. ¿Qué normativas de cumplimiento facilita el SIEM?**
<details><summary>Respuesta</summary>GDPR, PCI-DSS y HIPAA, mediante reportes automatizados y una pista de auditoría inalterable.</details>

---

## 6. Zero Trust

**6.1. ¿Cuál es el lema de Zero Trust y qué protege?**
<details><summary>Respuesta</summary>"Nunca confiar, siempre verificar". Protege los recursos, no los segmentos/perímetros de red.</details>

**6.2. Enumera los 3 principios de Zero Trust.**
<details><summary>Respuesta</summary>1) Comprobación explícita, 2) Privilegio mínimo (JIT/JEA), 3) Asumir la brecha (minimizar el radio de explosión).</details>

**6.3. ¿Qué son el PDP y el PEP?**
<details><summary>Respuesta</summary>PDP (Policy Decision Point) evalúa en tiempo real identidad, contexto y riesgo. PEP (Policy Enforcement Point) habilita, restringe o bloquea la conexión (acción física).</details>

**6.4. Menciona los 5 pilares de implementación/evaluación de Zero Trust.**
<details><summary>Respuesta</summary>1) Superficie de protección, 2) Mapeo de flujo de datos, 3) Microsegmentación de la red, 4) Políticas de menor privilegio, 5) Monitoreo continuo.</details>

**6.5. ¿Qué significan JIT y JEA?**
<details><summary>Respuesta</summary>Just-in-Time (acceso solo cuando se necesita) y Just Enough Administration (solo los privilegios suficientes).</details>

**6.6. En el caso BancoEstado 2020, ¿qué falló y cómo lo habría mitigado Zero Trust?**
<details><summary>Respuesta</summary>Falló: confianza implícita en dispositivos corporativos y ausencia de verificación continua, lo que permitió la propagación del ransomware. Zero Trust lo habría mitigado con verificación continua, monitoreo/detección de anomalías y aislamiento automático, conteniendo la propagación.</details>

**6.7. En el fraude interno de BancoEstado, ¿qué principio de Zero Trust fue clave que faltara?**
<details><summary>Respuesta</summary>El privilegio mínimo (había exceso de privilegios y confianza implícita en usuarios autorizados, sin monitoreo continuo). Identidad verificada + privilegios mínimos + acceso just-in-time lo habrían contenido.</details>

---

## 7. Cloud (Módulo V)

**7.1. En la analogía de la pizza, ¿qué representan On-Premise, IaaS, PaaS y SaaS?**
<details><summary>Respuesta</summary>On-Premise: pizza casera desde cero. IaaS: pizza pre-hecha que termino en mi horno. PaaS: pizza a domicilio lista para comer. SaaS: ir al restaurante y pedir del menú.</details>

**7.2. En PaaS, ¿qué administra el cliente y qué el proveedor?**
<details><summary>Respuesta</summary>El cliente administra Aplicaciones y Datos; el proveedor administra desde el Runtime/Middleware/SO hacia abajo (virtualización, servidores, almacenamiento, red).</details>

**7.3. Diferencia entre nube pública, privada e híbrida.**
<details><summary>Respuesta</summary>Pública: recursos como servicio por Internet con pago por consumo. Privada: plataforma cloud operada por un privado en su red, con inversión propia. Híbrida: combina ambas (ej. web en pública, datos en privada).</details>

**7.4. ¿Qué es el Modelo de Responsabilidad Compartida?**
<details><summary>Respuesta</summary>La seguridad se reparte entre proveedor (seguridad *de* la nube: infraestructura) y cliente (seguridad *en* la nube: datos, identidades, configuración). A más "as a Service", más asume el proveedor, pero el cliente siempre conserva sus datos e identidades.</details>

---

## 8. DevSecOps

**8.1. ¿Qué es DevSecOps y de qué enfoque evoluciona?**
<details><summary>Respuesta</summary>Es la integración nativa y continua de la seguridad en todo el ciclo de vida del software. Evoluciona de DevOps, sumándole la seguridad de forma automatizada en todas las etapas.</details>

**8.2. ¿Qué significa el principio "Shift Left"?**
<details><summary>Respuesta</summary>Mover la seguridad hacia las etapas tempranas del desarrollo, en lugar de dejarla al final, para detectar y corregir vulnerabilidades cuanto antes (menor costo y riesgo).</details>

**8.3. ¿Qué diferencia hay entre SAST y DAST?**
<details><summary>Respuesta</summary>SAST analiza el código fuente estático (sin ejecutarlo), en la fase de codificación. DAST prueba la aplicación en ejecución (caja negra), simulando ataques reales, en la fase de pruebas.</details>

**8.4. ¿Qué es "Policy-as-Code" y para qué sirve en auditoría?**
<details><summary>Respuesta</summary>Definir las políticas de seguridad/normativas como código para que el sistema evalúe automáticamente cada cambio; si una regla no se cumple, bloquea el despliegue antes de producción. Hace el cumplimiento repetible y auditable.</details>

**8.5. ¿Por qué se dice que en DevSecOps la responsabilidad es compartida?**
<details><summary>Respuesta</summary>Porque elimina los silos: la seguridad deja de ser tarea exclusiva de un equipo y pasa a ser responsabilidad de desarrollo, operaciones y seguridad por igual.</details>

**8.6. Menciona un caso práctico de DevSecOps y su resultado.**
<details><summary>Respuesta</summary>Capital One: integró IaC + AWS Inspector/GuardDuty/Qualys en CI/CD → MTTD reducido 78% y auditorías 90% más rápidas. (También: Netflix con Security Monkey; Adobe con OPA, ahorrando US$1.8M/año.)</details>

---

## Preguntas integradoras

**I.1. ¿Cómo se relacionan SIEM, SOC y SOAR?**
<details><summary>Respuesta</summary>El SOC es la función operativa (personas+procesos+tecnología). El SIEM es su cerebro (correlaciona logs). El SOAR automatiza respuestas. EDR/XDR aporta visibilidad en endpoints.</details>

**I.2. ¿Cómo se complementan CIS Controls y OWASP Top 10?**
<details><summary>Respuesta</summary>CIS Controls cubre la seguridad de infraestructura/organización (QUÉ y, con Benchmarks, CÓMO). OWASP Top 10 se enfoca en los riesgos de aplicaciones web. Juntos cubren infraestructura + aplicación.</details>

**I.3. ¿Cómo usa un auditor el Modelo OSI ante un incidente?**
<details><summary>Respuesta</summary>Para ubicar el problema preguntando "¿en qué capa está el fallo o el control?", aplicando defensa en profundidad capa por capa.</details>

**I.4. Relaciona Zero Trust con el modelo de responsabilidad compartida en la nube.**
<details><summary>Respuesta</summary>En entornos multinube y de acceso externo, Zero Trust protege recursos individuales sin confiar en el perímetro; el cliente, responsable de la seguridad "en" la nube (datos e identidades), aplica verificación explícita, privilegio mínimo y monitoreo continuo.</details>
