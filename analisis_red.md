# Análisis de red del incidente

## Descripción general

Este documento presenta un análisis simulado de la infraestructura de red relacionada con un incidente de phishing. Toda la información utilizada es ficticia y tiene fines educativos para practicar la documentación y respuesta ante incidentes de seguridad.

## Segmentos simulados de red

| Segmento | Rango IP | Uso | Riesgo |
|---|---|---|---|
| Administración | 192.168.20.0/24 | Equipos administrativos | Alto |
| Docentes | 192.168.30.0/24 | Equipos de profesores | Medio |
| Invitados | 192.168.40.0/24 | Acceso temporal | Medio |
| Servidores | 192.168.10.0/24 | Servicios internos | Alto |

## Activo posiblemente afectado

| Equipo | IP simulada | Segmento | Riesgo |
|---|---|---|---|
| PC-ADMIN-03 | 192.168.20.35 | Administración | Alto |

El equipo afectado pertenece al segmento administrativo, por lo que requiere atención prioritaria debido al posible acceso a información institucional.

## Servicios relevantes

| Servicio | IP | Puerto | Observación |
|---|---|---|---|
| Servidor académico | 192.168.10.10 | 443 | Acceso web seguro |
| Servidor de archivos | 192.168.10.20 | 445 | Revisar permisos de acceso |
| Gateway | 192.168.20.1 | 53/80/443 | Control de comunicación de red |

## Posibles riesgos identificados

- Posible robo de credenciales mediante phishing.
- Comunicación con dominios sospechosos.
- Riesgo de acceso no autorizado a servicios internos.
- Posible movimiento lateral hacia otros equipos de la red.
- Exposición de información institucional.

## Medidas de contención propuestas

- Aislar temporalmente el equipo afectado de la red.
- Revisar conexiones salientes del equipo comprometido.
- Bloquear dominios sospechosos mediante DNS o firewall.
- Verificar la segmentación entre redes administrativas, docentes e invitados.
- Limitar el acceso a servidores internos únicamente a usuarios autorizados.
- Revisar registros de conexión para detectar actividad anormal.

## Recomendaciones de seguridad

- Mantener separadas las redes según el nivel de confianza.
- Aplicar controles de acceso entre segmentos.
- Monitorear equipos administrativos por ser activos críticos.
- Implementar autenticación multifactor para reducir riesgos.

## Conclusión

El análisis de red permite identificar los segmentos afectados, priorizar los activos críticos y establecer medidas de contención para reducir el impacto de un incidente de phishing.