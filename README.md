# Modelo de optimización de stats — Paladín (Ragnarok: The New World)

Documento de respaldo para `paladin_dps_optimizer.html`. Registra las fuentes, experimentos, fórmulas derivadas y el algoritmo de optimización, para que el modelo sea auditable y reproducible.

**Alcance:** el modelo optimiza únicamente **STR, INT y VIT**, y únicamente en función de dos skills: **Gloria Domini** (Pressure) y **Martyr's Reckoning**. No considera AGI/DEX/LUK, ataques básicos, ni otras skills del kit (Piety Faith, Battle Chant, procs de equipo, etc.). Ver [Limitaciones](#limitaciones-y-supuestos-no-verificados) al final.

---

## 1. Fuentes de datos

| Fuente | Uso |
|---|---|
| Capturas de pantalla del juego (tooltips de stats, panel de atributos, panel de skills) | Fórmulas por punto de STR/INT/VIT; fórmulas exactas de Gloria Domini, Martyr's Reckoning, Shield Spell |
| Experimentos cronometrados dentro del juego | Validar/rechazar hipótesis sobre regeneración de SP |
| [rothenewworld.wiki](https://www.rothenewworld.wiki) | Confirmación cruzada de la tabla de niveles de Martyr's Reckoning (coincide exacto en nivel 10 con la captura del juego) |
| Guía de comunidad taiwanesa (foro Bahamut, build de 十字軍/Crusader-Paladín, ruta 聖戰) | Validación cualitativa de qué stats importan (STR/INT para daño, VIT descartado en esa guía — cuestionado y re-analizado aquí) |

---

## 2. Fórmulas por punto de stat (confirmadas por tooltip in-game)

| Stat | Efecto por punto |
|---|---|
| **STR** | Melee P.ATK +1, Weight Limit +30, HP +15 |
| **INT** | Max SP +10, Max SP% +0.2%, M.ATK +1, M.DEF +0.5 |
| **VIT** | Max HP +40, Max HP% +0.1%, P.DEF +0.5, M.DEF +0.3 |

De aquí se derivan las fórmulas de estado:

```
ATK(STR_total)   = ATK_flat  + STR_total
MATK(INT_total)  = MATK_flat + INT_total

MaxHP(STR_total, VIT_total) = (HP_flat + 15·STR_total + 40·VIT_total) × (1 + 0.001·VIT_total)
MaxSP(INT_total)             = (SP_flat + 10·INT_total) × (1 + 0.002·INT_total)
```

`ATK_flat`, `MATK_flat`, `HP_flat`, `SP_flat` son constantes de personaje/equipo (ver §4).

**Nota sobre "Others Required":** en la UI del juego, la columna junto a cada stat (ej. "STR: 1 · 31") no es un requisito — es la contribución de fuentes externas (equipo + buffs). El total real de cada stat es `Base + Others`. Los puntos de presupuesto (813 en este ejemplo) solo compran la columna `Base`.

---

## 3. Experimentos de validación

### 3.1 Confirmación de las fórmulas de stat (equipo removido)

| Estado | STR/INT/VIT total | ATK | M.ATK | Max HP | Max SP |
|---|---|---|---|---|---|
| Base (todo en 1) | 1/1/1 | 237 | 175 | 12,268 | 533 |
| INT subido a 50 (STR/VIT en 1) | 1/50/1 | 237 (sin cambio ✅) | 224 | 12,268 (sin cambio ✅) | 1,124 |

Verificación: `MATK_flat = 175 - 1 = 174` (con INT=1) y `224 - 50 = 174` (con INT=50) → **coincide exacto**, confirma que M.ATK es puramente aditivo respecto a INT y que STR/VIT no lo afectan.

### 3.2 Regeneración de SP — hipótesis rechazada y hallazgo real

**Hipótesis inicial (rechazada):** se probó la fórmula clásica de iRO Wiki (`SPR = 1 + floor(MaxSP/100) + floor(INT/6)`), asumiendo que el regen escala con el pool y con INT.

**Experimento (fuera de combate, de pie, sin Shield Spell activo):**

| INT total | Max SP | SP inicial→final | Tiempo | Tasa medida |
|---|---|---|---|---|
| 1 | 533 | 0→533 | 134 s | 3.98 SP/s |
| 50 | 1,124 | 0→1,124 | 279 s | 4.03 SP/s |

**Resultado: la tasa es constante (~4.0 SP/s) sin importar INT o Max SP.** Esto rechaza la fórmula clásica de iRO y confirma que, en este juego, el regen pasivo de SP es un **valor fijo (R0 = 4 SP/s)**, no derivado del stat ni del pool. Coincide con el valor "SP Recovery: 20" mostrado en pantalla, interpretado como **20 SP cada 5 segundos** (`20/5 = 4 SP/s`), también constante — el número en pantalla no cambió entre ambas pruebas, lo cual es consistente con esta conclusión.

**Caveat:** este experimento se hizo *fuera de combate*. No se validó si el regen cambia dentro de combate — ver [Limitaciones](#limitaciones-y-supuestos-no-verificados).

### 3.3 Shield Spell (Lv.5) — fuente adicional de regen

Tooltip in-game (no verificado con experimento cronometrado independiente, tomado literal):

> Por 600s: restaura 0.5% SP cada 5s; restaura 1% HP cada 10s; P.ATK y M.ATK +150; Todos los stats +10; P.DEF +10%, M.DEF +5%.

Se confirmó indirectamente que el buff estaba activo en el estado de referencia del personaje: la columna "Others" de STR/INT/VIT subió exactamente +10 entre dos capturas (antes/después de tener el buff activo), calzando con el "+10 a todos los stats" del tooltip.

**Modelo de regen total adoptado (con Shield Spell activo):**

```
R_SP_total(INT) = R0 + 0.001 × MaxSP(INT)        [0.001 = 0.5%/5s]
```

---

## 4. Derivación de las constantes "planas" (flat) del personaje

En vez de descomponer cada pieza de equipo por separado, se despejan las constantes directamente desde el estado real en pantalla (con equipo + Shield Spell activos), usando las fórmulas del §2 a la inversa:

**Estado de referencia usado (con gear + Shield Spell, sin puntos de presupuesto asignados):**

```
STR_total = 32     INT_total = 28     VIT_total = 41
ATK = 1136         M.ATK = 667
Max HP = 40,858    Max SP = 846
```

**Despeje:**

```
ATK_flat  = ATK  - STR_total   = 1136 - 32  = 1,104
MATK_flat = MATK - INT_total   = 667  - 28  = 639

HP_flat = MaxHP/(1 + 0.001·VIT_total) - 15·STR_total - 40·VIT_total
        = 40858/1.041 - 15·32 - 40·41
        ≈ 37,128.8

SP_flat = MaxSP/(1 + 0.002·INT_total) - 10·INT_total
        = 846/1.056 - 10·28
        ≈ 521.1
```

Estas constantes representan "todo lo que no es stat" (nivel, arma, armadura, buffs activos) empaquetado como un solo número por variable — matemáticamente equivalente a sumar cada pieza de equipo por separado, pero mucho más simple de mantener.

---

## 5. Fórmulas de las skills (nivel 10 / Shield Spell nivel 5)

### Gloria Domini (Pressure)
```
D_GD = k1 × (ATK + MATK) + k2
k1 = 14      (1400%)
k2 = 900
Cooldown = 0.5s      Costo = 20 SP
```

### Martyr's Reckoning
```
Bono_MR = hits × min( c1 × p × MaxHP,  c2 × ATK )
hits = 5             c1 = 1.10 (110%)
p = 0.05 (5% HP/golpe)      c2 = 20 (2000%)
Cooldown = 12s        Costo = 30 SP
```
Ignora 50% de P.DEF, "true hit" (no puede fallar). Confirmado exacto contra la tabla de niveles 1-30 de rothenewworld.wiki (nivel 10 coincide con la captura del juego).

---

## 6. Dos modelos de sostenibilidad de SP (frecuencia de casteo de Gloria Domini)

Gloria Domini cuesta 20 SP / 0.5s = 40 SP/s si se castea sin parar — muy por encima de cualquier regen pasivo razonable. Se modelan dos escenarios:

**Modelo A — "SP real" (sin asumir pociones):**
```
f_GD = min( 1/CD_GD,  R_SP_total(INT) / costo_GD )
```
La frecuencia de cast queda limitada por tu regen real. INT tiene entonces un "efecto doble": sube M.ATK **y** sube la frecuencia sostenible de cast (vía Max SP).

**Modelo B — "SP resuelto externamente" (pociones/food cubren el gasto):**
```
f_GD = 1 / CD_GD     (constante, = 2 casts/s, el máximo que permite el cooldown)
```
Aquí INT pierde el "efecto doble": solo aporta M.ATK, igual que STR aporta solo ATK. El HTML permite alternar entre ambos modelos con un checkbox.

---

## 7. Función objetivo (DPS combinado)

```
DPS_total(STR, INT, VIT) = f_GD(INT) × [k1×(ATK+MATK)+k2]   +   hits×min(c1·p·MaxHP, c2·ATK) / CD_MR
```

Sujeto a: `costo(x_STR) + costo(x_INT) + costo(x_VIT) ≤ presupuesto`

---

## 8. Costo escalonado por punto de stat

Confirmado en la UI del juego: el costo del próximo punto sube cada 10 puntos comprados.

```
costo(n) = 2 + floor((n-1)/10)     [n = punto de stat número n que estás comprando, empieza en 1]
```
Ej.: puntos 1-10 cuestan 2 c/u, 11-20 cuestan 3 c/u, 21-30 cuestan 4 c/u, etc. El costo total para comprar `x` puntos es la suma acumulada de `costo(n)` para `n=1..x`.

---

## 9. Algoritmo de optimización

El problema (maximizar una función no lineal sujeta a un presupuesto con costos escalonados por variable) no tiene solución algebraica cerrada. Se resuelve en dos fases:

**Fase 1 — Greedy (compra incremental):** en cada paso, calcula qué stat da mejor razón `ΔDPS / costo_del_próximo_punto`, lo compra, repite hasta agotar presupuesto o hasta que ningún punto restante mejore el DPS.

**Fase 2 — Refinamiento por intercambios:** el greedy puro puede quedar atascado cerca del óptimo pero no exactamente en él (problema clásico de mochila/knapsack con costos discretos). Se agrega una pasada que prueba "vender el último punto de un stat, comprar uno de otro" repetidamente mientras eso siga mejorando el DPS total.

**Validado numéricamente:** sin la Fase 2, el algoritmo entregaba `STR+80/INT+72` con 1 punto de presupuesto sin usar (DPS = 57,508.72). Con la Fase 2, converge a `STR+81/INT+71` usando el 100% del presupuesto (DPS = 57,509.08) — la mejora es marginal (~0.0006%) pero confirma que la Fase 2 es necesaria para el óptimo real, no solo el aproximado.

**Nota sobre la tabla de "valor marginal" que muestra el HTML:** la razón (ΔDPS/costo) de un stat puede aparecer más alta que la de otro sin que eso implique que la distribución actual sea subóptima — el costo escalonado hace que ese número cambie punto a punto. Lo que garantiza el óptimo es la búsqueda por intercambios (Fase 2), no leer la tabla de razones de forma aislada.

---

## 10. Resultado numérico de referencia (presupuesto = 813 puntos)

### Escenario B (SP resuelto por pociones) — el que usa el HTML por defecto

```
Asignación óptima:  STR +81   INT +71   VIT +2      (presupuesto usado: 813/813)
Totales resultantes: STR 113   INT 99    VIT 43
ATK 1,217   M.ATK 738   Max HP 42,287   Max SP 1,810

DPS Gloria Domini:      56,540
DPS Martyr's Reckoning:    969
DPS total:              57,509

Baseline (0 puntos invertidos): 53,220
Delta: +8.06%
```

**Por qué el delta es "solo" 8%:** el equipo ya aporta un `(ATK+MATK)` base de 1,803 antes de cualquier punto de stat. El costo escalonado limita la compra a solo ~154 puntos nuevos de stat con 813 de presupuesto, lo cual mueve ese término apenas un +8.6% — casi 1:1 con el delta de DPS observado. Bajo este modelo, **el equipo domina el daño, y la asignación de stats es un ajuste fino, no el apalancamiento principal.**

### Escenario A (SP real, sin pociones) — para comparación

```
Óptimo bajo este modelo:  STR +13   INT +111   VIT +0
Baseline (0 puntos): 7,270
Con la asignación óptima de este escenario: 9,921
Delta: +36.4%
```

Bajo este modelo, INT domina fuertemente (recibe ~89% de los puntos) porque además de M.ATK, habilita directamente la frecuencia de casteo sostenible — sin él, Gloria Domini queda severamente limitada por SP (`f_GD ≈ 0.32` casts/s de un máximo posible de 2).

**Conclusión práctica:** qué tan relevante es la asignación de stats, y qué tanto pesa INT específicamente, depende por completo de si en combate real logras sostener el gasto de SP de Gloria Domini vía pociones/food. Si sí → Escenario B (equipo manda, STR≈INT). Si no → Escenario A (INT manda, por mucho).

---

## 11. Por qué STR tiene una ventaja diminuta pero real sobre INT (Escenario B)

Con SP resuelto externamente, en teoría STR e INT deberían valer exactamente lo mismo por punto, porque ambos suman +1 al término compartido `(ATK+MATK)` de Gloria Domini. Pero STR también da **+15 HP por punto**, algo que INT no hace — y Martyr's Reckoning, en este build, está limitado por el término de HP (no por el de ATK):

```
Término HP:  0.055 × MaxHP  ≈ 2,326    ← el que aplica (mínimo)
Término ATK: 20 × ATK       ≈ 24,340
```

Como el término HP es el que manda, cada punto de STR aporta una fracción extra de daño vía Martyr's Reckoning que INT no aporta. El efecto es minúsculo (delta bruto de 28.36 para STR vs 28.00 para INT, por punto) pero consistente, y por eso el óptimo final se inclina levemente hacia STR (81) sobre INT (71) en vez de repartir 76/76.

---

## 12. Por qué VIT nunca resulta competitivo en este build

Valor marginal bruto por punto (Escenario B, en el óptimo):

```
STR:  28.36 DPS/punto
INT:  28.00 DPS/punto
VIT:   1.89 DPS/punto      (~15x menor)
```

VIT solo alimenta Martyr's Reckoning (vía HP), y esa skill representa apenas ~1.7% del DPS total (dispara cada 12s contra los 0.5s de Gloria Domini). Su valor marginal crece muy lentamente con más VIT invertido (por el término % compuesto), pero para igualar a STR/INT necesitaría un total de VIT del orden de **~14,750** — inalcanzable incluso volcando el presupuesto entero ahí. Conclusión: dentro de cualquier presupuesto realista, VIT pierde por goleada frente a STR/INT para efectos de DPS puro (sigue siendo relevante para supervivencia, fuera del alcance de este modelo).

---

## Limitaciones y supuestos no verificados

- **Regen de SP en combate no medido.** El experimento del §3.2 se hizo fuera de combate, de pie quieto. Si el juego reduce el regen en combate (común en Ragnarok), el Escenario A subestimaría el problema real de sustain.
- **Shield Spell (0.5% SP/5s) tomado literal del tooltip**, sin experimento cronometrado independiente que lo confirme con el buff activo.
- **`HP_flat` derivado de un solo punto de datos** (STR y VIT nunca se variaron independientemente en los experimentos) — a diferencia de `SP_flat`, que sí se validó con dos puntos consistentes entre sí.
- **El modelo ignora todo lo demás del kit:** ataques básicos, Piety Faith, Battle Chant, el proc gratuito de Grand Cross del arma (Miracle Reborn, 25.8% de probabilidad), y cualquier multiplicador de daño de skill específico del equipo que no aplique a Gloria Domini/Martyr's Reckoning directamente.
- **AGI/DEX/LUK se asumen irrelevantes para DPS** en este build, basado en la guía de comunidad traducida — no se re-derivó matemáticamente dentro de este documento.
- **El algoritmo (greedy + intercambios) es una heurística.** Se validó contra fuerza bruta en el punto específico analizado (§9), pero no hay una prueba formal de optimalidad global para todo el espacio de parámetros.

---

## Archivos relacionados

- `paladin_dps_optimizer.html` — calculadora interactiva que implementa este modelo completo, con todos los parámetros editables.
