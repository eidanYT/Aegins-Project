# Ensayo CAD R06 · Brazo 6R, arista y cara C1

| Campo | Registro |
| --- | --- |
| Tipo y alcance | Simulación cinemática e inspección de ensamble. Aplicable a [ICD-002](../interfaces/ICD-002.md) y al [avance M1 del PDR](../system/objetivos_pdr_y_desarrollo.md). |
| Configuración | Probeta bipiramidal nominal de arista 50 mm, montaje B, cara C1 horizontal, boquilla vertical y apoyo provisional. La arista y las seis pasadas cubren una cara de ocho. |
| Fuente | SOLIDWORKS Design Premium 2026 SP4.1. R06, 28 de noviembre de 2026, checkpoint local `ef50153`. Base R05, checkpoint local `fee753d`. |
| Ensamble | La reapertura de R06 resolvió cinco piezas externas propias y siete componentes virtuales. Se conservaron 64 claves y se guardó la postura inicial P01. |
| Procedimiento | Aplicar los ángulos programados a las relaciones de posición, resolver el ensamble y releer los giros y el punto de herramienta (TCP). Comparar con la consigna articular y el segmento cartesiano previsto. |

## Resultados y límites

- **R06, reproducción cinemática.** SOLIDWORKS resolvió 463 poses en una arista, seis pasadas sobre C1, aproximación, traslados y retirada. La diferencia máxima del TCP respecto al segmento previsto fue de 0,0169 mm en tramos de depósito previsto y 2,571 mm en traslados. La distancia vertical de la punta al plano de C1 estuvo entre 2,000 y 10,518 mm en las muestras. Son valores del modelo. [Contraste](r06/Contraste.json) · [Lecturas CAD](r06/Captura-CAD.json).
- **R05, interferencias estáticas.** Las 127 poses verificadas de este recorrido, entre claves y puntos medios, registraron cero interferencias volumétricas. R06 conserva la trayectoria y aporta lecturas más densas de ángulos y TCP. La repetición de interferencias y holguras entre sólidos en R06 queda pendiente.
- **Motion Study.** El piloto aislado recuperó la postura inicial de J6 y sus claves tras reabrir. La mayor desviación frente a interpolación lineal entre claves fue 0,7746°. SOLIDWORKS agotó memoria al abrir el ensamble de la variante completa, antes de calcular el estudio.
- **Acceso y fabricación.** Se obtuvieron dos candidatas por cinemática inversa para una aproximación a C2. Falta comprobarlas en SOLIDWORKS, definir la sujeción y completar secuencia y holguras de las otras caras. El ensayo físico requiere prototipo, geometría de boquilla, recorrido de manguera, respuesta del caudal y condiciones de curado.

## Capturas de la secuencia

| Recorrido de la arista | Pasadas de la cara C1 |
| --- | --- |
| ![Brazo y probeta durante la arista](r06/02-Arista.png) | ![Brazo y probeta durante las pasadas sobre C1](r06/04-Pasadas.png) |

Las dos capturas proceden del ensamble resuelto. El gráfico de trayectoria marca el depósito previsto. Las magnitudes de error son numéricas y corresponden a la configuración descrita.
