# Memoria compartida de agentes — Wasm-Kalpixk_IA_DevOps

> Una sola bitácora para todos los agentes y herramientas. Léela antes de trabajar; agrega UNA entrada al terminar.
> Formato: fecha · área · problema · técnica · resultado. No dupliques. Esta memoria sobrevive aunque cambie la herramienta.

| Fecha | Área | Problema | Técnica aplicada | Resultado |
|---|---|---|---|---|
| 2026-04-09 | React | Estados derivados (`events.reduce/filter`) recalculados en cada render del dashboard. | Envolver en `useMemo` con `[events]` como dependencia. | Menos CPU con alta frecuencia de logs. |
| 2026-04-13 | React | Listas con índice como `key` remontan todas las filas con cada evento. | Claves estables (timestamp + log) y `React.memo` en la fila. | Sin remontaje O(N). |
| 2025-04-15 | Python/ML | Listas por comprensión en bucles de predicción. | Vectorizar con NumPy (`np.clip`, `np.abs`). | Mayor throughput en MI300X. |
| 2024-05-18 | Seguridad | Ruido adversarial (FGSM/PGD) puede cegar autoencoders. | Auditar rugosidad del tensor (`v7_audit_tensor`) antes de inferir. | Detectable a nivel de bit. |
| 2024-05-22 | Seguridad | JIT spraying y evasión por deduplicación de buffers. | Entropía caótica no lineal y relleno polimórfico (JIT Shield). | Alineación de shellcode interrumpida. |
| 2026-11-08 | Seguridad | Parámetros de paginación no acotados (`limit <= 0` o `> 500`) en `/api/alerts` con riesgo de bypass en SQLite y DoS. | Validación estricta con `Query(ge=1, le=500)` y clamping defensivo. | HTTP 422 en valores inválidos y protección contra DoS. |
| 2026-12-29 | Documentación | Sin cita de software | CITATION.cff enlaza autor, fuente y ficha sin anticipar versiones ni DOI | Metadatos CFF 1.2.0. Revisar CI antes de integrar. |
