# RUNEFORGE ESTABLE 2026.12.28 Casa Tronco

Fecha del acta: 2026-12-28 04:17:31
Tag: v-estable-2026.12.28-casa-tronco
Raiz operativa: C:\RUNEFORGE_V2_CORE
Repo estable local: C:\runeforge-v2-nucleo

## Hito

Primer circuito nervioso cerrado de RUNEFORGE, probado en vivo:

iPhone Casa -> Homebridge -> evento -> watcher Tronco -> accion en PC -> evidencia JSON

## Estado medido al sellar

| Medida | Valor |
| --- | --- |
| Scripts en carpeta scripts | 348 |
| Eventos Casa acumulados | 55 |
| Acciones Casa acumuladas | 40 |
| RAM libre GB | 8.16 |
| Procesos | 202 |
| Homebridge puerto 41826 escuchando | True |
| Watcher Casa activo | 1 |
| Tarea RF Casa Tronco | Running |
| DVR 192.168.100.3 responde | True |
| Procesos VLC | 1 |
| Modo Noche activo | True |

## Celulas probadas

- RF Estado: mide RAM y procesos, deja JSON en 24 horas.
- RF Snapshot: captura PNG real de pantalla 1920x1080.
- RF Modo Noche: accion real con flag, metricas antes y despues, proteccion CCTV.
- CCTV: DVR por RTSP TCP, cache 300ms, protegido frente a Modo Noche.
- Limpieza de scripts: de 749 a 568, archivo reversible con manifiesto y aprobacion exacta.

## Contrato de celula

CELULA = heartbeat + evento + accion + politica + evidencia + rollback

Nada entra a RUNEFORGE sin cumplir ese contrato.

## Deuda declarada

- Seguridad P0: hay 6 archivos sensibles versionados por nombre en un repo publico. Rotar secretos y sacarlos del versionado.
- La raiz operativa tiene origin anduril-hubble. No mezclar historiales entre repos.
- Credencial RTSP del DVR por rotar antes de conectar snapshot de camara.
- ts de eventos y deduplicacion HomeKit en endurecimiento V263.
- Bus mayor NATS y politica Cedar todavia sin evidencia de ejecucion.
- Lote F01 de limpieza esperando aprobacion exacta.

## Siguiente secuencia

1. V263 Casa endurecida y auditoria de bus.
2. NATS minimo con publicacion rf.casa.accion.
3. CCTV como sensor con snapshot de camara.
4. Panel Tronco solo lectura.
5. Cierre de lotes F01 a F04.

## Regla de estabilidad

Auditoria solo lectura, aprobacion exacta, cambio reversible, evidencia. Sin git add masivo.
