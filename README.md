# Cisco NetAcad: Administración de Amenazas Cibernéticas
## Laboratorio 1.2.15: Medidas de Seguridad y Cumplimiento Normativo (HIPAA & PCI-DSS)

Este proyecto detalla la investigación de los marcos de cumplimiento normativo internacionales y el diseño de recomendaciones técnicas de seguridad basadas en el estándar **HIPAA (Health Insurance Portability and Accountability Act)** y **PCI-DSS (Payment Card Industry Data Security Standard)**. 

El objetivo es aplicar controles de seguridad (GRC) para mitigar riesgos legales y técnicos en una infraestructura informática corporativa o médica.

---

## 🏥 Parte 1: Marco de Cumplimiento HIPAA (Sección 164.312)

Análisis de las Salvaguardas Técnicas obligatorias para la protección de Datos Médicos Electrónicos Protegidos (ePHI):

*   **Control de Acceso (164.312 a):** Mecanismos técnicos para garantizar que solo usuarios autorizados accedan a la ePHI.
*   **Controles de Auditoría (164.312 b):** Registro continuo y centralizado de logs para examinar la actividad del sistema.
*   **Integridad (164.312 c):** Políticas técnicas para evitar alteraciones o destrucción maliciosa de información médica.
*   **Autenticación (164.312 d):** Verificación estricta de la identidad de las entidades que acceden a los recursos.
*   **Seguridad de Transmisión (164.312 e):** Cifrado de datos en tránsito para evitar interceptaciones en la red (Ataques Man-in-the-Middle).

---

## 🛠️ Parte 2: Soluciones Técnicas Recomendadas (Caso de Estudio)

Plan de mitigación técnico diseñado para la infraestructura de una clínica médica independiente:

1.  **Cuentas Únicas:** Eliminación de usuarios genéricos compartidos; asignación de credenciales únicas por empleado.
2.  **Cierre de Sesión:** Bloqueo automático de estaciones de trabajo tras 3 minutos de inactividad mediante GPO.
3.  **Cifrado de Almacenamiento:** Implementación de BitLocker (AES-256) en discos duros de estaciones de trabajo y servidores para proteger datos en reposo.
4.  **Cifrado de Red:** Uso mandatorio de túneles VPN IPsec y protocolos HTTPS/TLS 1.3 para comunicaciones externas.
5.  **Seguridad de Capa Endpoint:** Despliegue de soluciones EDR (Endpoint Detection and Response) para asegurar la integridad de archivos frente a malware.

---

## 💳 Parte 3: Cumplimiento Financiero (PCI-DSS)

Análisis detallado de los 6 objetivos de control esenciales y sus 12 requisitos mandatorios para la protección de infraestructuras de pago:

*   **Desarrollar y mantener redes y sistemas seguros:** Implementación de firewalls perimetrales y eliminación estricta de credenciales predeterminadas por defecto de fábrica (Requisitos 1 y 2).
*   **Proteger los datos de los titulares de tarjetas:** Cifrado criptográfico robusto para datos financieros tanto en reposo (almacenados) como en tránsito (Requisitos 3 y 4).
*   **Mantener un programa de gestión de vulnerabilidades:** Despliegue de controles antimalware actualizados y metodologías de desarrollo seguro de software y aplicaciones (Requisitos 5 y 6).
*   **Implementar medidas sólidas de control de acceso:** Restricción estricta de privilegios lógicos basada en el principio de *Menor Privilegio*, autenticación robusta y control de acceso físico a las instalaciones (Requisitos 7, 8 y 9).
*   **Monitorear y probar redes regularmente:** Trazabilidad absoluta mediante la recolección centralizada de logs de auditoría y ejecución periódica de pruebas de penetración y escaneos (Requisitos 10 y 11).
*   **Mantener una política de seguridad de la información:** Formalización de directrices corporativas, políticas de cumplimiento y concientización técnica para todo el personal de la entidad (Requisito 12).

---

## 🧠 Conclusión y Análisis de Riesgo para Pequeñas Organizaciones

Las normativas de cumplimiento como HIPAA y PCI-DSS no son marcos teóricos exclusivos de grandes corporaciones; aplican a cualquier escala de negocio que gestione datos sensibles. 

Las organizaciones más pequeñas suelen enfrentar desafíos críticos debido a limitaciones presupuestarias, falta de personal técnico especializado en ciberseguridad y la complejidad operativa de mantener infraestructuras seguras. Sin embargo, al ser consideradas "objetivos blandos" por los actores maliciosos, la implementación de controles básicos pero estrictos (MFA, segmentación de red, cifrado y gestión de logs) es indispensable para evitar incidentes de seguridad, fugas de datos y sanciones legales devastadoras que pongan en riesgo la continuidad del negocio.
