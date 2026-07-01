# Prueba de Práctica Extensa — Unidad 3: Teoría de Autómatas
**Grafos y Lenguajes Formales — Material de autoestudio basado en el estilo del Control Formativo 3 (UTEM)**

**Instrucciones:** Resuelva de forma rigurosa, mostrando *todo* el desarrollo (no solo el resultado final). Tiempo sugerido: 3 horas. El solucionario está en un archivo separado — no lo mire hasta terminar. Puntaje total: 100 pts.

---

## PARTE I — Gramáticas (20 pts)

**1.1 (5 pts) Teoría corta.**
a) Defina formalmente qué es una gramática G según Chomsky (1956), indicando cada componente de la tupla.
b) ¿Qué diferencia a una Gramática Regular (GR) de una Gramática Regular Extendida (GRE)? Mencione las dos condiciones bajo las cuales una GRE *sí* puede usar la producción vacía.
c) Enuncie el teorema que relaciona GR y GRE.

**1.2 (7,5 pts) Encuentre una GR equivalente para la siguiente GRE, aplicando el algoritmo visto en clases (muestre los 4 pasos):**

GE1 = (Σ={a,b}, N={S,A,B}, P={S→aA | bB, A→aA | a | ε, B→bB | b | ε}, S)

**1.3 (7,5 pts) Encuentre una GR equivalente para la siguiente GRE:**

GE2 = (Σ={a,b}, N={S,A,B}, P={S→aA | bB | ε, A→aA | b | ε, B→bB | a | ε}, S)

---

## PARTE II — Autómatas Finitos (35 pts)

**2.1 (5 pts) Teoría corta.**
a) Dé la definición formal (5-upla o quíntupla) de un AFD y explique qué la distingue de un AFND.
b) Explique en qué consiste una "movida espontánea" en un AFND-ε y para qué se usa.
c) Enuncie el teorema de equivalencia entre AFD, AFND y AFND-ε.

**2.2 (10 pts) AFND-ε → AFD.** Considere el autómata M1 con movidas espontáneas, definido sobre Σ={a,b}, Q={q0,q1,q2,q3}, F={q3}, y las siguientes transiciones:

```
δ(q0, ε) = {q1}
δ(q1, a) = {q1}
δ(q1, b) = {q2}
δ(q2, ε) = {q3}
δ(q3, b) = {q3}
```

Para M1:
a) Calcule la ε-clausura de cada estado.
b) Encuentre, en formato tabular, el AFND equivalente (sin ε) y sus nuevos estados finales.
c) Aplique el algoritmo de completación (construcción por subconjuntos) y encuentre el AFD equivalente. Indique claramente los estados alcanzables, márquelos como finales si corresponde, y dibuje (o describa) el diagrama final.
d) ¿Qué lenguaje L(M1) reconoce este autómata? Descríbalo por comprensión.

**2.3 (10 pts) AFND-ε → AFD, con estado inalcanzable.** Considere el autómata M2 sobre Σ={a,b}, Q={p0,p1,p2,p3,p4}, F={p3}, con:

```
δ(p0, a) = {p1}
δ(p1, ε) = {p2}
δ(p2, b) = {p3}
δ(p3, a) = {p3}
δ(p4, a) = {p4}
δ(p4, b) = {p4}
```

a) Encuentre el AFND equivalente (tabla completa, incluyendo la fila de p4).
b) Aplique el algoritmo de completación desde el estado inicial {p0}. **Identifique y elimine (tache) todos los estados inalcanzables.**
c) Dé el AFD final con sus estados renombrados (A, B, C, …), indicando estado inicial y finales.
d) ¿Qué lenguaje reconoce M2?

**2.4 (5 pts) Minimización.** Minimice el AFD obtenido en el ejercicio **2.2.c** usando el algoritmo de partición (Myhill-Nerode) visto en la guía de estudio. Muestre las particiones Π₀, Π₁, … hasta el punto fijo, y entregue el AFD mínimo resultante.

**2.5 (5 pts) AFD vs. AFND — diseño comparativo.** Sobre Σ={a,b}, diseñe un autómata que acepte todas las palabras que **contienen la subcadena "ba"** al menos una vez.
a) Resuélvalo como AFD: dé la quíntupla, la tabla de transición y el diagrama.
b) Resuélvalo como AFND, aprovechando el no determinismo para "adivinar" dónde comienza la subcadena "ba".
c) Compare: ¿el AFND necesitó menos estados que el AFD? Justifique.

---

## PARTE III — Expresiones Regulares (15 pts)

**3.1 (9 pts) Para cada expresión regular sobre Σ={a,b}, describa por comprensión el lenguaje L(r) que genera. Justifique brevemente (no basta solo el resultado):**

1. r1 = (a+b)\*a(a+b)\*
2. r2 = (b\*ab\*a)\*b\*
3. r3 = a\*b(a\*b)\*
4. r4 = (a+b)\*(aa+bb)(a+b)\*
5. r5 = (ab)\* + (ba)\*
6. r6 = a(a+b)\*b + b(a+b)\*a

**3.2 (6 pts) De RegEx a AFND-ε.** Construya, siguiendo el método de composición visto en clases (autómatas elementales + conexiones para concatenación, unión y estrella), el AFND-ε correspondiente a la expresión regular:

r = a(a+b)\*b

Entregue la lista de estados y la tabla de transiciones (incluyendo las transiciones ε), indicando estado inicial y final.

---

## PARTE IV — Gramáticas Libres de Contexto y Autómatas Apiladores (20 pts)

**4.1 (5 pts) GLC.** Diseñe una Gramática Libre de Contexto G=(Σ,N,P,S) tal que:

L(G) = {ω ∈ {a,b}\* / ω = aⁿbᵘ, n ≠ m}

(es decir, todas las palabras formadas por un bloque de a's seguido de un bloque de b's, donde la cantidad de a's es **distinta** de la cantidad de b's). Justifique por qué sus producciones garantizan n≠m.

**4.2 (7,5 pts) Autómata Apilador — desfase fijo.** Diseñe (tabla de transición formal, estilo TT | Γ | Q | símbolos) un autómata apilador que acepte:

L = {ω ∈ Σ\* / ω = aᵘbⁿ, con m = n+2}

*Nota:* puede usar movidas ε (sin consumir símbolo de entrada) si lo necesita; indique explícitamente la condición de aceptación que está usando (por estado final, por pila vacía, o ambas).

**4.3 (7,5 pts) Autómata Apilador — proporción.** Diseñe un autómata apilador que acepte:

L = {ω ∈ Σ\* / ω = aⁿb²ⁿ, n > 0}

*(Este es, de hecho, uno de los ejercicios propuestos en las diapositivas de la Unidad 3 — inténtelo usted mismo antes de revisar el solucionario.)*

---

## PARTE V — Máquinas de Turing (10 pts)

**5.1 (10 pts)** Diseñe una Máquina de Turing que, usando el sistema unitario (cada número natural k se representa como k barras `|`), calcule la función:

f(n,m) = |n − m|  (valor absoluto de la diferencia)

Formato de cinta de entrada: `… B B |×n − |×m B B …` (n barras, el símbolo `−` como separador, m barras). Entregue:
a) La tupla formal M=(Q,Σ,Γ,δ,S,B,F).
b) La tabla de transición completa (formato Q\cinta, con celdas (estado;símbolo;dirección)).
c) Trace la ejecución para dos ejemplos concretos: n=3,m=5 (debe dar resultado 2) y n=4,m=4 (debe dar resultado 0, cinta vacía o un solo símbolo indicando cero).

---

### Fin de la prueba — Puntaje total: 100 pts

*Sugerencia: tómese un descanso y luego revise sus respuestas contra el Solucionario antes de corregir errores conceptuales, no solo de cálculo.*
