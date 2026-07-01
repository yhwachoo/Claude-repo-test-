# Guía de Estudio — Unidad 3: Teoría de Autómatas
**Grafos y Lenguajes Formales — Prof. Yuri Cáceres Hernández — UTEM, Otoño 2026**

Basada en: GLF_U3C1 (Gramáticas), GLF_U3C2 (Autómatas Finitos), GLF_U3C3 (GLC, Autómatas Apiladores, Máquinas de Turing), GLF_U3C4 (Expresiones Regulares), Control Formativo 3, Apunte "Autómatas Finitos" (subconjuntos, minimización, traductores) y el ejercicio AFD vs AFND.

---

## 0. Mapa de la unidad

```
Gramáticas ──equivalen a──► Autómatas Finitos (AFD/AFND/AFND-ε) ──equivalen a──► Expresiones Regulares
     │                                                                      LENGUAJES REGULARES
     │ (se relaja la forma de las producciones)
     ▼
Gramáticas Libres de Contexto (GLC) ──equivalen a──► Autómatas Apiladores (PDA)
                                                        LENGUAJES LIBRES DE CONTEXTO
     │ (máquina más potente, sin restricción de pila)
     ▼
Máquinas de Turing ──reconocen──► Lenguajes decidibles / semidecidibles (recursivos / r.e.)
```

Jerarquía de Chomsky (de menor a mayor poder): **Regulares ⊂ Libres de Contexto ⊂ Decidibles ⊂ Semidecidibles**.

---

## 1. Gramáticas Formales

### 1.1 Conceptos base
- **Alfabeto (Σ):** conjunto finito de símbolos.
- **Palabra (ω):** combinación finita de símbolos de Σ, ω ∈ Σ*. `|ω|` = longitud. ω⁰ = ε.
- **Lenguaje (L):** subconjunto de Σ*. Puede definirse por extensión o por comprensión (propiedad p_L(ω)).

### 1.2 Definición de gramática (Chomsky, 1956)
G = (Σ, N, P, S), donde:
- Σ: alfabeto (terminales).
- N: conjunto finito de metasímbolos (no terminales).
- P: conjunto finito de producciones X → Y.
- S ∈ N: símbolo inicial (m.s.i.).
- Σ ∩ N = ∅.

**Árbol de derivación:** aplicación recursiva de producciones desde S hasta obtener una palabra terminada (solo símbolos de Σ).

### 1.3 Gramática Regular (GR) vs. Extendida (GRE)
Una gramática es **simple** si toda producción tiene la forma `X → sY` o `X → s`, con X,Y ∈ N y s ∈ Σ∪{ε}.

Una gramática **simple** es **Regular (GR)** si además:
- No usa ε, **salvo** que:
  1. ε aparece únicamente en una producción `S → ε`, y
  2. si `S → ε` ∈ P, entonces S no aparece en el lado derecho de ninguna otra producción.

Si es simple pero **no cumple** la restricción de ε ⇒ es **Gramática Regular Extendida (GRE)**.

**Teorema:** toda GRE tiene una GR equivalente, y viceversa. `L` es regular ⟺ ∃ G (GR o GRE) tal que L=L(G).

### 1.4 Algoritmo de transformación GRE → GR
Entrada: GRE `G=(Σ,N,P,S)`. Salida: GR `G'=(Σ,N',P',Z)`.

1. **¿S → ε ∈ P?** (¿ε ∈ L(G)?)
   - **Sí:** crear Z nuevo (Z∉N), N' = N∪{Z}; `PZ = {Z→α : ∀ S→α ∈ P}` (copiar *todas* las producciones de S, incluida la de ε, hacia Z).
   - **No:** Z = S, N' = N, PZ = ∅.
2. `P' = P ∪ PZ`.
3. Mientras exista `X → ε ∈ P'` con **X ≠ Z**: eliminarla, y por cada producción `Y → sX ∈ P'` agregar `Y → s`. Repetir hasta que solo quede (si corresponde) `Z → ε`.
4. **Limpieza:** eliminar de N' y P' todo metasímbolo que quede **inalcanzable** desde Z (nadie deriva hacia él).

> Ver ejemplos totalmente resueltos en el **Solucionario** de la Prueba de Práctica (Parte I).

### 1.5 Errores típicos a evitar
- Olvidar copiar TODAS las producciones de S hacia Z (no solo la de ε).
- Eliminar `Z → ε` (nunca se toca: es la única ε permitida).
- Olvidar el paso 4 (metasímbolos inalcanzables) — es un error muy común y se pierde puntaje.

---

## 2. Autómatas Finitos

### 2.1 Definiciones formales
- **AFD:** M = (Σ, Q, δ, q0, F). `δ: Q×Σ → Q` (función total, un único destino).
- **AFND:** admite transiciones múltiples (`δ: Q×Σ → P(Q)`) y omisión de transiciones.
- **AFND-ε:** además admite movidas espontáneas (transición con ε, sin leer entrada).
- **Teorema de equivalencia:** AFD ≡ AFND ≡ AFND-ε (los tres reconocen exactamente los lenguajes regulares).

### 2.2 Algoritmo de completación / construcción por subconjuntos (AFND-ε → AFND → AFD)
1. Calcular la **ε-clausura** de cada estado: `ECLOSE(q)` = todos los estados alcanzables desde q usando solo transiciones ε (incluye q mismo).
2. **Eliminar ε:** para cada estado q y símbolo a, `δ'(q,a) = ECLOSE( ∪_{p∈ECLOSE(q)} δ(p,a) )`. Nuevos finales: `F' = {q : ECLOSE(q) ∩ F ≠ ∅}`. Esto da el **AFND equivalente** (sin ε).
3. **Construcción de subconjuntos (AFND → AFD):** estado inicial `{q0}`; para cada conjunto de estados T ya generado y cada símbolo a: `δ_AFD(T,a) = ∪_{q∈T} δ'(q,a)`. Repetir **solo con los conjuntos alcanzables** desde `{q0}` (esto automáticamente descarta los estados originales inalcanzables).
4. **Estados finales del AFD:** todo subconjunto que contenga al menos un estado de F'.
5. Renombrar los subconjuntos como estados simples (q0, q1, …) para presentar la tabla final.

> "Estados inalcanzables" = estados (o combinaciones) del autómata original que **nunca aparecen** al hacer el recorrido desde `{q0}` — se descartan sin necesidad de calcular su fila.

### 2.3 Minimización de AFD (algoritmo de particiones — Myhill-Nerode)
1. Eliminar estados no alcanzables desde q0.
2. Eliminar estados desde los que no se puede llegar a ningún final.
3. Π₀ = {estados finales} ∪ {estados no finales} (2 grupos).
4. Refinar: en Π_{K+1}, dos estados s,t quedan en el mismo grupo **sólo si**, para todo símbolo a, s y t transitan (bajo δ) a estados que pertenecen **al mismo grupo** de Π_K.
5. Repetir incrementando K hasta que Π_K = Π_{K-1} (punto fijo).
6. Cada grupo final = un estado del AFD mínimo.

### 2.4 Relación Lenguaje ↔ Gramática ↔ Autómata
- De una GR/GRE `P = {X→sY, X→s, …}` se obtiene directamente un autómata: cada metasímbolo = un estado, cada producción `X→sY` = transición `δ(X,s)=Y`, cada `X→s` = transición a un estado final.
- Inversamente, de un AFD/AFND se obtiene una GRE análoga (y luego, si se requiere, se aplica el algoritmo GRE→GR).

### 2.5 Autómata como modelo / autómata traductor (ampliación desde el apunte)
- **Autómata-modelo:** M = ⟨E,A,δ⟩ (sin estado inicial ni finales) — solo describe el comportamiento de un proceso (ej. un grabador con estados OFF/ON/PAUSA/AVANCE/RETROCESO).
- **Autómata traductor:** M_T = ⟨E,A,δ,e0,F,S,γ⟩, agrega un alfabeto de salida S y una función de traducción `γ: E×A → S*`. Se extiende a cadenas igual que δ: `γ*(e,ε)=ε`; `γ*(e,ωa) = γ*(e,ω)·γ(δ*(e,ω),a)`. La traducción de ω solo es válida si `δ*(e0,ω) ∈ F` (la cadena debe ser aceptada por el reconocedor subyacente).

---

## 3. Gramáticas Libres de Contexto, Autómatas Apiladores y Máquinas de Turing

### 3.1 GLC (Gramática Libre de Contexto)
G=(Σ,N,P,S) es GLC si toda producción tiene la forma `X → α`, con X∈N y α∈(N∪Σ)*  (ya no se exige que α empiece con un terminal ni que tenga longitud acotada). Toda GR/GRE es un caso particular de GLC, pero no viceversa (ej. `S→aSb|ε` genera `{aⁿbⁿ}`, que **no** es regular).

### 3.2 Autómata Apilador (PDA)
Tupla `(Q, Σ, Γ, δ, q0, Z, F)`:
- Γ: alfabeto de la pila; Z: símbolo inicial de la pila.
- `δ: (q,x,Y) → (q',γ)` — según el estado, el símbolo leído y el tope de pila, se decide el nuevo estado y qué se apila (push) o desapila (pop).
- **Idea de diseño:** usar la pila para "contar" o "memorizar" la primera mitad de la palabra y comparar/descontar con la segunda mitad. Push mientras se lee la parte que se debe recordar; pop mientras se lee la parte que debe calzar con lo recordado.
- **Convención de aceptación usada en esta guía:** una cadena se acepta si al consumir toda la entrada el autómata queda en estado final **y** la pila contiene únicamente el símbolo de fondo Z (equivalente a "pila vacía"). Es importante fijar esta convención porque, si solo se exige estado final, pueden aceptarse cadenas incorrectas (ver ejemplo en el Solucionario, Parte IV).
- Un AFND-ε de la Unidad 2 es, en el fondo, un PDA que nunca usa la pila.

### 3.3 Máquina de Turing (MT)
`M = (Q, Σ, Γ, δ, S, B, F)`:
- Cinta infinita en ambos sentidos, cabezal que lee/escribe y se mueve « (izq) / » (der).
- `δ: Q×Γ → Q×Γ×{«,»}` (función parcial).
- Si M se detiene en estado final ⇒ acepta. Si se detiene en estado no final, o no se detiene ⇒ rechaza.
- **Lenguaje semidecidible (r.e.):** ∃ MT M tal que L=L(M) (M puede no detenerse para ω∉L).
- **Lenguaje decidible (recursivo):** ∃ MT M que **siempre se detiene**, con L=L(M).
- Técnica típica: "marcar y buscar pareja" (reemplazar un símbolo por otro ya procesado, ej. a→X, b→Y) para poder recorrer la cinta comparando cantidades — ver Ejemplo 3 de la diapositiva U3C3 y el ejercicio de resta unaria en el Solucionario.
- Para contar 3+ variables en paralelo (ej. `aⁿbⁿcⁿ`) se necesitan **múltiples cabezales** o **múltiples cintas** — ni un AFD/AFND ni un PDA alcanzan.

### 3.4 Jerarquía resumen
| Máquina | Lenguajes que reconoce |
|---|---|
| AFD / AFND / AFND-ε | Regulares |
| Autómata Apilador | Libres de contexto |
| MT que siempre se detiene | Decidibles |
| MT (general) | Semidecidibles |

---

## 4. Expresiones Regulares

### 4.1 Preliminares (operaciones sobre lenguajes)
- `L1·L2 = {ω1ω2 / ω1∈L1, ω2∈L2}`
- `Lⁿ = L·Lⁿ⁻¹`, `L⁰={ε}`
- `L* = ∪_{i≥0} Lⁱ` (clausura de Kleene, incluye ε) ; `L+ = ∪_{i≥1} Lⁱ` (excluye ε salvo que ε∈L)

### 4.2 Definición recursiva de RegEx
Base: si a∈Σ, `a` es RegEx y `L(a)={a}`; `ε` es RegEx, `L(ε)={ε}`; `ϕ` es RegEx, `L(ϕ)=∅`.
Compuestas (r,s RegEx): `L(rs)=L(r)L(s)`; `L(r+s)=L(r)∪L(s)`; `L(r*)=L(r)*`; `L(r+)=L(r)+`; `L((r))=L(r)`.

### 4.3 De RegEx a AFND-ε (construcción de Thompson, vista en clase)
- `a` (a∈Σ): autómata de 2 estados, transición `a`.
- `ε`: autómata de 2 estados unidos por ε.
- `rs` (concatenación): se conecta el final de A_r con el inicio de A_s mediante ε.
- `r+s` (unión): nuevo estado inicial y final, con ε hacia/desde A_r y A_s.
- `r*` (estrella): nuevo inicio/final envolviendo A_r, con ε de "salto" (0 repeticiones) y ε de "retorno" (repetir).
- **Regla de oro:** el autómata resultante siempre puede diseñarse con **un solo estado final sin transiciones salientes**.

> Ejemplo completo (a(a+b)*b) resuelto paso a paso en el Solucionario, Parte III.

---

## 5. Glosario rápido

| Término | Significado |
|---|---|
| m.s.i. | metasímbolo inicial (S) |
| GR / GRE | Gramática Regular / Regular Extendida |
| GLC / CFG | Gramática Libre de Contexto |
| AFD / AFND / AFND-ε | Autómata Finito Determinista / No Determinista / con movidas ε |
| PDA / a.a. | Autómata Apilador |
| MT | Máquina de Turing |
| ε-clausura | conjunto de estados alcanzables solo con transiciones ε |
| Estado inalcanzable | nunca se llega a él desde el estado/símbolo inicial |
| Decidible vs. semidecidible | la MT siempre se detiene vs. puede no detenerse |

---

## 6. Cómo estudiar con esta guía

1. **Domina primero el algoritmo GRE→GR** (Sección 1.4) — aparece siempre en las pruebas (ver Control Formativo 3).
2. **Practica la construcción por subconjuntos con ε** (Sección 2.2) hasta poder hacerla sin mirar la guía — es la parte más larga y donde se pierden más puntos por errores de ε-clausura.
3. **Aprende la minimización** (Sección 2.3): no estaba en las diapositivas del profesor pero es un complemento natural y clásico del tema — puede aparecer como pregunta "bonus" o de profundización.
4. **Para PDA y MT**, enfócate en el *patrón* (qué se apila/despega, qué se marca en la cinta) más que en memorizar tablas — en la prueba real construirás la tabla para un lenguaje nuevo.
5. Resuelve la **Prueba de Práctica Extensa** (archivo aparte) cronometrada, y **recién después** revisa el Solucionario.

**Formato de la prueba real (según Control Formativo 3):** 1 GRE→GR, 1 AFND-ε→AFD con marcado de finales/inalcanzables, 2 diseños de PDA, 1-2 diseños de MT con sistema unitario. La Prueba de Práctica Extensa sigue exactamente este mismo formato, más una parte de expresiones regulares y GLC.
