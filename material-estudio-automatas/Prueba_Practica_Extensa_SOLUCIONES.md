# Solucionario — Prueba de Práctica Extensa (Unidad 3: Teoría de Autómatas)

---

## PARTE I — Gramáticas

### 1.1 Teoría corta
a) **G = (Σ, N, P, S)**: Σ alfabeto (terminales); N conjunto finito de metasímbolos (no terminales), Σ∩N=∅; P conjunto finito no vacío de producciones X→Y; S∈N es el símbolo inicial (m.s.i.).

b) Ambas son gramáticas **simples** (`X→sY` o `X→s`). La **GR** no usa la producción vacía ε, **salvo** que: (1) ε aparezca únicamente en `S→ε`, y (2) si `S→ε`∈P, entonces S no aparezca en el lado derecho de ninguna otra producción. Si una gramática simple no cumple esas condiciones (usa ε en otro lado, o usa `S→ε` pero S sigue derivándose desde otro metasímbolo), es una **GRE**.

c) **Teorema:** toda GRE tiene una GR equivalente, y viceversa (ambas generan la misma familia de lenguajes: los regulares).

### 1.2 GE1 → GR

GE1 = (Σ={a,b}, N={S,A,B}, P={S→aA|bB, A→aA|a|ε, B→bB|b|ε}, S)

**Paso 1:** ¿`S→ε`∈P? **No.** ⇒ Z=S, N'=N={S,A,B}, PZ=∅.

**Paso 2:** P' = P (sin cambios todavía).

**Paso 3:** Producciones vacías: `A→ε` y `B→ε`.
- Eliminar `A→ε`. Producciones que terminan en A: `S→aA` (agrega `S→a`); `A→aA` (agrega `A→a`, ya existe).
- Eliminar `B→ε`. Producciones que terminan en B: `S→bB` (agrega `S→b`); `B→bB` (agrega `B→b`, ya existe).

**Paso 4:** ¿Inalcanzables? No — A y B siguen siendo alcanzables desde S.

**Resultado:**
```
GR1 = (Σ={a,b}, N'={S,A,B}, 
       P'={ S→aA | bB | a | b,
            A→aA | a,
            B→bB | b },
       S)
```

### 1.3 GE2 → GR

GE2 = (Σ={a,b}, N={S,A,B}, P={S→aA|bB|ε, A→aA|b|ε, B→bB|a|ε}, S)

**Paso 1:** ¿`S→ε`∈P? **Sí.** ⇒ Z nuevo (Z≠S, Z∉N), N'={Z,S,A,B}.
`PZ = {Z→α : ∀ S→α∈P} = {Z→aA | bB | ε}` (copia exacta de las producciones de S).

**Paso 2:** `P' = P ∪ PZ = { Z→aA|bB|ε, S→aA|bB|ε, A→aA|b|ε, B→bB|a|ε }`

**Paso 3:** Producciones vacías con X≠Z: `S→ε`, `A→ε`, `B→ε`.
- Eliminar `S→ε`: ¿alguien produce `...→sS`? Ninguna producción de Z, A o B termina en S ⇒ no se agrega nada, solo se borra `S→ε`.
- Eliminar `A→ε`: terminan en A → `Z→aA` (agrega `Z→a`), `S→aA` (agrega `S→a`), `A→aA` (agrega `A→a`, nuevo).
- Eliminar `B→ε`: terminan en B → `Z→bB` (agrega `Z→b`), `S→bB` (agrega `S→b`), `B→bB` (agrega `B→b`, nuevo).

Queda: `P' = { Z→aA|bB|a|b|ε, S→aA|bB|a|b, A→aA|b|a, B→bB|a|b }`

**Paso 4 (limpieza):** ¿Es S alcanzable desde Z? Revisando las producciones de Z (`Z→aA|bB|a|b|ε`) — **ninguna produce S**. S quedó **inalcanzable** ⇒ se elimina S de N' y todas sus producciones de P'.

**Resultado final:**
```
GR2 = (Σ={a,b}, N'={Z,A,B}, 
       P'={ Z→aA | bB | a | b | ε,
            A→aA | a | b,
            B→bB | a | b },
       Z)
```

---

## PARTE II — Autómatas Finitos

### 2.1 Teoría corta
a) **AFD:** M=(Σ,Q,δ,q0,F), con `δ:Q×Σ→Q` **total** (exactamente un destino por cada par estado-símbolo). Un **AFND** permite `δ:Q×Σ→P(Q)`, es decir, cero, una o varias transiciones por par estado-símbolo (transiciones múltiples y omisión de transiciones).

b) Una movida espontánea (ε) permite pasar de un estado a otro **sin leer ningún símbolo de entrada**. Se usa típicamente para "unir" o componer autómatas más simples (p.ej. al construir el autómata de una expresión regular por concatenación/unión/estrella) sin tener que fusionar estados manualmente.

c) **Teorema:** los autómatas AFD, AFND y AFND-ε son equivalentes: para cualquier lenguaje regular reconocible por uno de ellos, existe uno de cada uno de los otros dos tipos que reconoce exactamente el mismo lenguaje.

### 2.2 M1: AFND-ε → AFD

**a) ε-clausuras:**
```
ECLOSE(q0) = {q0, q1}      (q0 -ε-> q1)
ECLOSE(q1) = {q1}
ECLOSE(q2) = {q2, q3}      (q2 -ε-> q3)
ECLOSE(q3) = {q3}
```

**b) AFND equivalente (sin ε).** Para cada q y símbolo, `δ'(q,a) = ECLOSE(∪_{p∈ECLOSE(q)} δ(p,a))`:

```
δ'(q0,a) = ECLOSE(δ(q0,a)∪δ(q1,a)) = ECLOSE(∅∪{q1}) = {q1}
δ'(q0,b) = ECLOSE(δ(q0,b)∪δ(q1,b)) = ECLOSE(∅∪{q2}) = {q2,q3}
δ'(q1,a) = ECLOSE({q1}) = {q1}
δ'(q1,b) = ECLOSE({q2}) = {q2,q3}
δ'(q2,a) = ECLOSE(δ(q2,a)∪δ(q3,a)) = ECLOSE(∅∪∅) = ∅
δ'(q2,b) = ECLOSE(δ(q2,b)∪δ(q3,b)) = ECLOSE(∅∪{q3}) = {q3}
δ'(q3,a) = ECLOSE(∅) = ∅
δ'(q3,b) = ECLOSE({q3}) = {q3}
```

Nuevos finales: `F' = {q : ECLOSE(q)∩F≠∅} = {q2, q3}` (F={q3}).

Tabla AFND (sin ε):

| δ' | a | b |
|---|---|---|
| q0 | {q1} | {q2,q3} |
| q1 | {q1} | {q2,q3} |
| q2 | ∅ | {q3} |
| q3 | ∅ | {q3} |

**c) Construcción por subconjuntos → AFD.** Desde `{q0}`:

```
{q0}      --a--> {q1}          --b--> {q2,q3}
{q1}      --a--> {q1}          --b--> {q2,q3}
{q2,q3}   --a--> ∅              --b--> {q3}
{q3}      --a--> ∅              --b--> {q3}
∅         --a--> ∅              --b--> ∅
```

Todos alcanzables desde `{q0}`. Finales: los que contienen q2 o q3 → `{q2,q3}` y `{q3}`.

Renombrando: A=`{q0}` (inicial), B=`{q1}`, C=`{q2,q3}` (final), D=`{q3}` (final), E=∅ (trampa):

| δ_AFD | a | b |
|---|---|---|
| **A** (inicial) | B | C |
| B | B | C |
| **C** (final) | E | D |
| **D** (final) | E | D |
| E | E | E |

AFD = ({A,B,C,D,E}, {a,b}, δ_AFD, A, {C,D}).

**d) Lenguaje:** L(M1) = { ω ∈ {a,b}\* / ω = aⁿbᵘ, n≥0, m≥1 } = a\*bb\* (cero o más a's, seguidas de **al menos una** b).

### 2.3 M2: AFND-ε → AFD (con estado inalcanzable)

**ε-clausuras:** ECLOSE(p0)={p0}; ECLOSE(p1)={p1,p2}; ECLOSE(p2)={p2}; ECLOSE(p3)={p3}; ECLOSE(p4)={p4}.

**a) AFND equivalente completo** (se incluye p4 aunque resulte inalcanzable):

| δ' | a | b |
|---|---|---|
| p0 | {p1,p2} | ∅ |
| p1 | ∅ | {p3} |
| p2 | ∅ | {p3} |
| p3 | {p3} | ∅ |
| p4 | {p4} | {p4} |

F' = {p3} (ECLOSE(p3)={p3}∋p3; ningún otro estado tiene p3 en su ε-clausura).

**b) Subconjuntos desde {p0}:**

```
{p0}      --a--> {p1,p2}   --b--> ∅
{p1,p2}   --a--> ∅          --b--> {p3}
{p3}      --a--> {p3}       --b--> ∅
∅         --a--> ∅          --b--> ∅
```

**p4 nunca aparece** en ningún conjunto generado a partir de `{p0}` ⇒ **p4 es un estado inalcanzable** y se elimina (se tacha) del autómata; nunca se necesitó calcular nada más con él.

**c) AFD final.** Renombrando: A=`{p0}` (inicial), B=`{p1,p2}`, C=`{p3}` (final), E=∅ (trampa):

| δ_AFD | a | b |
|---|---|---|
| **A** (inicial) | B | E |
| B | E | C |
| **C** (final) | C | E |
| E | E | E |

AFD = ({A,B,C,E}, {a,b}, δ_AFD, A, {C}).

**d) Lenguaje:** L(M2) = { ω / ω = ab·aᵏ, k≥0 } = a·b·a\* (una a, una b, y luego cero o más a's).

### 2.4 Minimización del AFD de 2.2

AFD de 2.2: A(inicial,¬final): a→B, b→C. B: a→B, b→C. C(final): a→E, b→D. D(final): a→E, b→D. E: a→E, b→E.

**Π₀** = { {A,B,E} (no finales), {C,D} (finales) }

Analizar grupo {A,B,E} contra Π₀:
- A: a→B (grupo {A,B,E}), b→C (grupo {C,D})
- B: a→B (grupo {A,B,E}), b→C (grupo {C,D}) → **igual que A**
- E: a→E (grupo {A,B,E}), b→E (grupo **{A,B,E}**) → **distinto de A y B** (su b va al mismo grupo, no al de {C,D})

⇒ se separa: {A,B} y {E}.

Analizar grupo {C,D}:
- C: a→E ({E}), b→D ({C,D})
- D: a→E ({E}), b→D ({C,D}) → igual, no se separan.

**Π₁** = { {A,B}, {E}, {C,D} }

Re-chequear con Π₁: A y B siguen coincidiendo (a→{A,B}, b→{C,D} ambos); C y D siguen coincidiendo (a→{E}, b→{C,D} ambos). **Π₂ = Π₁ → punto fijo.**

**AFD mínimo:** m0={A,B} (inicial, ¬final), m1={E} (trampa), m2={C,D} (final).

| δ_min | a | b |
|---|---|---|
| **m0** (inicial) | m0 | m2 |
| **m2** (final) | m1 | m2 |
| m1 | m1 | m1 |

3 estados — coherente con L = a\*bb\* (m0="aún en la fase de a's o sin b's", m2="ya vi al menos una b, sigo bien", m1="trampa: una a después de haber empezado con b's, lo que ya no calza con a\*b\*").

### 2.5 AFD vs. AFND — "contiene la subcadena ba"

**a) AFD.** Idea: recordar si el último símbolo leído fue 'b' (candidato a iniciar "ba").
- q0: estado general (aún no se ha visto "ba"; el símbolo anterior no era relevante o no hay historia).
- q1: el último símbolo leído fue 'b' (posible inicio de "ba").
- q2: ya se vio "ba" (absorbente, final).

Q={q0,q1,q2}, Σ={a,b}, s=q0, F={q2}.

| δ | a | b |
|---|---|---|
| **q0** (inicial) | q0 | q1 |
| q1 | q2 | q1 |
| **q2** (final) | q2 | q2 |

Diagrama: q0 --a--> q0 (loop); q0 --b--> q1; q1 --b--> q1 (loop); q1 --a--> q2; q2 --a,b--> q2 (loop).

**b) AFND.** Se usa no determinismo para "bifurcar" en cada b: seguir en q0 (por si no es el inicio de "ba") o intentar "esta b sí inicia un ba" (ir a q1).

Q={q0,q1,q2}, Σ={a,b}, s=q0, F={q2}.

| δ | a | b |
|---|---|---|
| **q0** (inicial) | {q0} | {q0, q1} |
| q1 | {q2} | ∅ |
| **q2** (final) | {q2} | {q2} |

**c) Comparación:** el AFND **no** redujo la cantidad de estados (sigue teniendo 3): en este lenguaje la "memoria" necesaria (¿vi una b reciente sin su a? / ¿ya vi ba?) es la misma para ambos modelos. La ventaja del no-determinismo no es siempre reducir estados, sino **simplificar el diseño** al no tener que definir explícitamente qué pasa en cada combinación (el AFND puede dejar `δ(q1,b)=∅`, "el hilo muere", en vez de tener que definir una transición de retorno explícita). Esto coincide con la conclusión del ejercicio "Avanzado" del material AFD-vs-AFND: cuando el AFD ya es compacto/mínimo, el AFND equivalente no necesariamente usa menos estados.

---

## PARTE III — Expresiones Regulares

### 3.1 L(r) para cada expresión

1. **r1 = (a+b)\*a(a+b\*)** → *(leyendo literal: (a+b)\*a(a+b)\*)* — cualquier prefijo, luego una 'a' obligatoria, luego cualquier sufijo.
   **L(r1) = { ω∈{a,b}\* / ω contiene al menos una 'a' }.**

2. **r2 = (b\*ab\*a)\*b\***: cada repetición de `(b*ab*a)` consume exactamente 2 símbolos 'a' (con cualquier cantidad de b's intercaladas), y al final se permiten b's sueltas.
   **L(r2) = { ω∈{a,b}\* / la cantidad de a's en ω es par (incluye 0) }.**
   *Verificación:* "aba" → un tramo `b*ab*a` con b* vacío, a, b* = "b", a ⇒ genera "aba" (2 a's). "ab" (1 a, impar) no se puede generar con ningún número de repeticiones + b* final. ✓

3. **r3 = a\*b(a\*b)\* = (a\*b)+**: cada bloque `a*b` es "cero o más a's seguidas de una b"; se repite 1 o más veces.
   **L(r3) = { ω∈{a,b}\* / ω ≠ ε y ω termina en 'b' }** (toda cadena no vacía que termina en b puede partirse únicamente en bloques a\*b, y viceversa).

4. **r4 = (a+b)\*(aa+bb)(a+b)\***: cualquier prefijo, luego "aa" o "bb", luego cualquier sufijo.
   **L(r4) = { ω / ω contiene 'aa' o 'bb' como subcadena }** (equivalente a: ω no es estrictamente alternada).

5. **r5 = (ab)\* + (ba)\***: repeticiones puras de "ab" (0 o más veces) unidas con repeticiones puras de "ba" (0 o más veces).
   **L(r5) = { (ab)ⁿ : n≥0 } ∪ { (ba)ⁿ : n≥0 }** = cadenas estrictamente alternadas de longitud par que empiezan en 'a', más las que empiezan en 'b' (ambos conjuntos comparten a ε).

6. **r6 = a(a+b)\*b + b(a+b)\*a**: cadena que empieza con 'a' y termina con 'b', o empieza con 'b' y termina con 'a'.
   **L(r6) = { ω / |ω|≥2, el primer símbolo de ω es distinto del último }.**

### 3.2 RegEx → AFND-ε: r = a(a+b)\*b

**Construcción por bloques (Thompson):**
- `A_a2` (la primera 'a'): estados {qa0,qa1}; `qa0 -a-> qa1`.
- `A_(a+b)` (unión elemental): estados {p0,p1,p2,p3}; `p0 -ε-> p1`, `p0 -ε-> p2`; `p1 -a-> p3`; `p2 -b-> p3`.
- `A_(a+b)*` (estrella sobre el bloque anterior): nuevos {n_s, n_f}; `n_s -ε-> p0` (entrar a iterar), `n_s -ε-> n_f` (0 repeticiones); `p3 -ε-> p0` (repetir), `p3 -ε-> n_f` (salir).
- `A_b2` (la 'b' final): estados {qb0,qb1}; `qb0 -b-> qb1`.
- **Concatenación:** `qa1 -ε-> n_s`; `n_f -ε-> qb0`.

**Estado inicial:** qa0. **Estado final:** qb1.

Tabla de transición completa:

| Estado | a | b | ε |
|---|---|---|---|
| qa0 | qa1 | — | — |
| qa1 | — | — | n_s |
| n_s | — | — | {p0, n_f} |
| p0 | — | — | {p1, p2} |
| p1 | p3 | — | — |
| p2 | — | p3 | — |
| p3 | — | — | {p0, n_f} |
| n_f | — | — | qb0 |
| qb0 | — | qb1 | — |
| **qb1** (final) | — | — | — |

*(10 estados en total — es normal que la construcción "de libro" genere más estados que un diseño manual directo; por eso luego se aplica el algoritmo de completación para obtener un autómata más compacto si se requiere.)*

---

## PARTE IV — GLC y Autómatas Apiladores

### 4.1 GLC para L = {aⁿbᵘ / n≠m}

**Idea:** generar primero una "base" con igual cantidad de a's y b's (`S→aSb`), y luego, en vez de cerrar con ε (que daría n=m), cerrar obligatoriamente agregando **al menos un símbolo extra** de un solo tipo (todas a's extra, o todas b's extra).

```
G = (Σ={a,b}, N={S,A,B}, 
     P = { S → aSb | A | B,
           A → aA | a,      (agrega ≥1 a's extra → más a's que b's)
           B → bB | b },    (agrega ≥1 b's extra → más b's que a's)
     S)
```

**Justificación:** cada aplicación de `S→aSb` agrega una a y una b en pares (no cambia la diferencia n−m). En algún momento la derivación **debe** salir del ciclo usando `S→A` o `S→B` (nunca ambas), y A o B agregan una cantidad **positiva** (≥1) de símbolos de un solo tipo. Por lo tanto, sea k = número de veces que se aplicó `S→aSb` y j≥1 el número de símbolos extra: si se usó A, el total es n=k+j, m=k, con n−m=j>0 (n>m); si se usó B, n=k, m=k+j, con m−n=j>0 (m>n). En ambos casos n≠m, y cualquier diferencia positiva o negativa es alcanzable eligiendo k y j adecuados.

### 4.2 PDA para L = {aᵘbⁿ / m=n+2}

**Convención de aceptación:** estado final alcanzado tras consumir toda la entrada (no se exige pila vacía en este ejercicio particular, dado que se usan movidas ε explícitas para "descartar" el desfase).

**Idea:** apilar una X por cada 'a'; desapilar una X por cada 'b' leída; en algún punto (de forma no determinista, vía ε), "gastar" 2 X's adicionales sin leer entrada — esto solo tendrá éxito si en ese momento sobran exactamente 2 X's, es decir, si m=n+2.

Q={q0, q_off, qf}, Σ={a,b}, Γ={X,Z}, F={qf}, estado inicial q0, símbolo inicial de pila Z.

| Γ, Estado | a | b | ε |
|---|---|---|---|
| Z, q0 | q0 \ push(X) | — | — |
| X, q0 | q0 \ push(X) | q0 \ pop() | q0 → q_off \ pop() |
| X, q_off | — | — | q_off → qf \ pop() |
| Z, qf | — | — | — *(aceptar aquí: entrada consumida y en qf)* |

**Recorrido de verificación (m=3,n=1 → debe aceptar):** "aaab": push,push,push (X X X Z); leer b: pop (X X Z, q0); ε: pasa a q_off, pop (X Z); ε: pasa a qf, pop (Z). Entrada consumida, estado qf ⇒ **acepta.** ✓

**Recorrido de verificación (m=2,n=2 → debe rechazar, ya que 2≠2+2):** "aabb": push,push (XXZ); leer b: pop (XZ,q0); leer b: pop (Z,q0) — aquí ya no queda ninguna X para hacer las 2 movidas ε de descarte, y además ya no queda entrada por leer ni forma de llegar a qf ⇒ **rechaza.** ✓

### 4.3 PDA para L = {aⁿb²ⁿ / n>0}

*(Ejercicio propuesto en las diapositivas U3C1/U3C3 — aquí resuelto completo.)*

**Idea:** por cada 'a' apilar una X; las b's se consumen **de dos en dos** por cada X (se necesita un estado intermedio para "contar hasta 2").

Q={q0,q1}, Σ={a,b}, Γ={X,Z}, F={q0}, estado inicial q0, pila inicial Z.
**Convención de aceptación:** estado final **y** pila reducida a solo Z (equivalente a pila vacía) — necesaria aquí para no aceptar cadenas con cantidades incorrectas de b's (ver nota abajo).

| Γ, Estado | a | b |
|---|---|---|
| Z, q0 | q0 \ push(X) | qfail |
| X, q0 | q0 \ push(X) | q1 (no hace pop, mantiene X) |
| X, q1 | qfail | q0 \ pop() |
| Z, q1 | qfail | qfail |

**Lógica:** en q0 con X arriba, la primera 'b' de cada pareja solo cambia de estado a q1 (sin gastar la X); la segunda 'b' de la pareja (en q1) recién ahí hace `pop()` y regresa a q0. Así, cada X se "gasta" exactamente cuando se han leído 2 b's asociadas a ella.

**Verificación "aabbbb" (n=2, 2n=4):** a: push (XZ). a: push (XXZ). b: (X,q0)→q1, pila XXZ. b: (X,q1)→q0\pop(), pila XZ. b: (X,q0)→q1, pila XZ. b: (X,q1)→q0\pop(), pila Z. Fin de entrada, estado q0 (final) y pila=Z ⇒ **acepta.** ✓

**Verificación "aabb" (n=2 pero solo 2 b's, no 4 → debe rechazar):** a,a: pila XXZ. b: (X,q0)→q1, pila XXZ. b: (X,q1)→q0\pop(), pila XZ. Fin de entrada: estado q0 (final) **pero** pila=XZ≠Z ⇒ **no cumple la condición de pila vacía ⇒ rechaza.** ✓ *(Este es exactamente el motivo por el que se exige explícitamente "pila = Z" y no solo "estado final": si solo se exigiera estado final, esta cadena incorrecta se aceptaría por error.)*

---

## PARTE V — Máquina de Turing: f(n,m) = |n−m|

**Estrategia:** "tachar" de a un símbolo por lado (uno de la izquierda, uno de la derecha) hasta que un lado se agote; lo que sobre del otro lado es el resultado. Alfabeto de cinta: {`|`, `−`, `X`, `Y`, `B`} (X=marca izquierda usada, Y=marca derecha usada).

**a) Tupla formal:**
M = (Q, Σ, Γ, δ, q0, B, F), con Q={q0, q1a, q1b, q2, qL, qR, qéxito}, Σ={`|`,`−`}, Γ=Σ∪{X,Y,B}, F={qéxito}.

**b) Tabla de transición** (celdas: (estado_siguiente; símbolo a escribir; dirección)):

| Estado | `\|` | `−` | X | Y | B |
|---|---|---|---|---|---|
| q0 (inicio) | (q1a;X;») | (qL;−;») | — | — | — |
| q1a (cruzar hacia la derecha) | (q1a;\|;») | (q1b;−;») | (q1a;X;») | — | — |
| q1b (buscar `\|` derecha sin marcar) | (q2;Y;«) | — | — | (q1b;Y;») | (qR;B;«) |
| q2 (retornar a la izquierda) | (q1a;X;») | (q2;−;«) | (q2;X;«) | (q2;Y;«) | (qL;B;») |
| qL (limpieza: la izquierda se agotó; el resultado son los `\|` derechos aún sin marcar) | (qL;\|;») | (qL;B;») | (qL;B;») | (qL;B;») | (qéxito;B;«) |
| qR (limpieza: la derecha se agotó; el resultado son los `\|` izquierdos aún sin marcar) | (qR;\|;«) | (qR;B;«) | (qR;B;«) | (qR;B;«) | (qéxito;B;») |

**Lógica resumida:** q0/q1a/q1b/q2 forman un ciclo que marca **una `|` izquierda (→X) y una `|` derecha (→Y)** por vuelta, y regresa. Si en algún momento q0 (o q2, al volver) encuentra `−` en vez de una `|` izquierda sin marcar ⇒ la izquierda se agotó primero (rama **qL**: el resultado son las `|` derechas que quedaron *sin* convertir a Y). Si en q1b se llega a `B` sin hallar una `|` derecha sin marcar ⇒ la derecha se agotó primero (rama **qR**: el resultado son las `|` izquierdas que quedaron sin convertir a X, es decir, las que siguen siendo `|`, a la izquierda del separador). Ambas ramas terminan en una limpieza que borra X, Y y `−`, dejando solo las barras `|` del resultado, y se detienen en **qéxito**.

**c) Trazas:**

*n=3, m=5 (esperado: |5−3|=2):* Cinta inicial: `|||−|||||`.
- Ronda 1: marca la 1ª `|` izq→X, cruza, marca la 1ª `|` der→Y, vuelve. Cinta: `X||−Y||||` (posiciones relativas).
- Ronda 2: marca 2ª izq→X, 2ª der→Y. Cinta: `XX|−YY|||`.
- Ronda 3: marca 3ª (última) izq→X. Al buscar la siguiente izq, q0/q2 encuentra `−` directamente ⇒ **rama qL**. En este punto ya se marcaron 3 Y's a la derecha (una por cada ronda) y quedan **2 `|` derechas sin marcar** (5−3=2).
- Limpieza qL borra X's, `−`, Y's, y conserva las 2 `|` intactas ⇒ resultado final en la cinta: `||` (2 barras). ✓

*n=4, m=4 (esperado: 0):* Cinta inicial: `||||−||||`.
- 4 rondas marcan las 4 izquierdas (→X) y las 4 derechas (→Y) exactamente en paralelo.
- Al iniciar una 5ª ronda, q0/q2 encuentra `−` (izquierda agotada) ⇒ rama qL. A la derecha **ya no queda ninguna `|` sin marcar** (todas son Y) ⇒ tras la limpieza no queda ningún símbolo `|` en la cinta.
- Resultado: cinta vacía (solo blancos B) ⇒ representa **0**. ✓

*(Nota: si se hubiese pedido específicamente n≥m con resultado siempre no negativo sin valor absoluto, basta con usar solamente la rama qL y omitir qR; se incluyeron ambas ramas para cubrir el caso general |n−m| pedido en el enunciado.)*
