---
schema: nabla-phi-note/v1
title: Ortogonalidad
aliases:
  - Cuatro subespacios fundamentales
  - Los cuatro subespacios fundamentales de una matriz
  - Espacio nulo izquierdo
asignatura: Álgebra Lineal y Geometría Analítica
rama:
  - Álgebra lineal
tipo:
  - lección
  - ampliación
nivel: universitario-introductorio
estado: borrador
capa: curricular
alcance: ampliación curricular externa
requiere:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Sumas de subespacios y suma directa|Sumas de subespacios y suma directa]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz|Bases y rango de los espacios asociados a una matriz]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz|Espacios asociados a una matriz]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Matrices|Matrices]]"
fsrs_goal: Identifica los cuatro subespacios de una matriz y sus espacios ambiente, calcula sus dimensiones y ortogonalidades, justifica la igualdad de rangos y determina cuándo A^T A es invertible y cuál es la única solución en Row(A) para un sistema compatible.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - ampliacion
  - fcul
---


# Ortogonalidad

Si un sistema $Ax=b$ tiene varias soluciones, ¿cuál queda más cerca del origen? La respuesta sale de comparar el núcleo con el espacio fila. La matriz

$$
A=\begin{pmatrix}1&1\\2&2\end{pmatrix}
$$

da un ejemplo sencillo: para $b=(3,6)^T$, las soluciones forman la recta $x_1+x_2=3$. En el [[#Ejemplo trabajado — los cuatro espacios de la matriz inicial|cálculo final]] se ve cómo el espacio fila permite escoger un solo punto de esa recta.

> [!contexto] Ampliación curricular
> Esta ampliación de la unidad 03 usa el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/06 Espacios euclídeos/01 Producto interno, norma y ángulo#Producto interno real|producto interno y la norma]] para relacionar los espacios de una matriz. Trabajamos sobre $\mathbb R$ con el producto escalar euclídeo. Las extensiones complejas requieren conjugación, como se precisa al final.

## Complementos ortogonales de los espacios de una matriz

Para una matriz real $A$ de tamaño $m\times n$ hay dos pares que podemos comparar. En $\mathbb R^n$ están el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio fila|espacio fila]] y el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo o espacio nulo|núcleo]]. En $\mathbb R^m$ están el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio columna|espacio columna]] y el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo izquierdo|núcleo izquierdo]]. Ya conocemos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz#Las cuatro dimensiones|sus dimensiones]]; el producto escalar permite averiguar cómo quedan situados.[^cuatro]

### Producto escalar euclídeo

> [!definicion] Producto escalar euclídeo
> Para $x,y\in\mathbb R^d$,
>
> $$
> x\cdot y=x^Ty=\sum_{i=1}^d x_iy_i.
> $$

Dos vectores son **ortogonales** si este producto vale cero. Por ejemplo, $(1,1)\cdot(-1,1)=-1+1=0$.[^ortogonal]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cuándo son ortogonales dos vectores reales con el producto euclídeo?
===
> [!important] Respuesta
> Cuando $x^Ty=\sum_i x_iy_i=0$.
```

### Norma euclídea

> [!definicion] Norma euclídea
> Para $x\in\mathbb R^d$,
>
> $$
> \|x\|=\sqrt{x^Tx}=\sqrt{\sum_{i=1}^d x_i^2}.
> $$

Por ejemplo, $\|(3,4)\|=5$. La suma de cuadrados garantiza $\|x\|^2\ge0$ y $\|x\|^2=0\iff x=0$; esta última equivalencia se utilizará en las pruebas siguientes.[^ortogonal]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué propiedad de la norma euclídea permite concluir que un vector es cero?
===
> [!important] Respuesta
> $\|x\|^2=\sum_i x_i^2=0$ si y sólo si $x=0$, porque los sumandos son no negativos.
```


### Complemento ortogonal

> [!definicion] Complemento ortogonal
> Para $S\le\mathbb R^d$, su **complemento ortogonal** es
>
> $$
> S^\perp=\{x\in\mathbb R^d:s^Tx=0\text{ para todo }s\in S\}.
> $$

Se utiliza el [[Matemáticas/Álgebra lineal/Espacios vectoriales/11 Producto escalar y Gram–Schmidt|producto escalar euclídeo]] $s^Tx=\sum_{i=1}^d s_ix_i$. Ser ortogonal al subespacio exige serlo a **todos** sus vectores; basta comprobarlo en sus generadores por linealidad. Por ejemplo, $(1,1)\cdot(-1,1)=0$ y, por tanto, las rectas que generan son perpendiculares.[^ortogonal]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué vectores forman el complemento ortogonal $S^\perp$ en $\mathbb R^d$?
===
> [!important] Respuesta
> Los que tienen producto escalar cero con todos los vectores de $S$. Basta verificarlo con un sistema generador de $S$.
```

### Núcleo y espacio fila

#### Propiedad

> [!teorema] Núcleo y espacio fila
> Para una matriz real $A$,[^ortogonal]
>
> $$
> \boxed{\operatorname{Nul}(A)=\operatorname{Row}(A)^\perp.}
> $$

#### Demostración

> [!demostracion] Demostración
> La componente $i$ de $Ax$ es el producto de la fila $f_i$ por $x$. Por tanto,
>
> $$
> Ax=0\iff f_ix=0\quad\forall i\in\{1,\ldots,m\}.
> $$
>
> Si esto se cumple, para cualquier combinación de filas $s=\sum_i\alpha_if_i$ se tiene $sx=\sum_i\alpha_i(f_ix)=0$. Así, $x$ es ortogonal a todo el espacio fila.
>
> Recíprocamente, si $x$ es ortogonal al espacio fila, lo es a cada fila individual, pues cada una pertenece a él. Todas las componentes de $Ax$ son cero, luego $x\in\operatorname{Nul}(A)$. Las dos inclusiones prueban la igualdad. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué relación ortogonal une núcleo y espacio fila de una matriz real?
===
> [!important] Respuesta
> $\operatorname{Nul}(A)=\operatorname{Row}(A)^\perp$, dentro de $\mathbb R^n$.
```

### Núcleo izquierdo y espacio columna

#### Propiedad

> [!teorema] Núcleo izquierdo y espacio columna
> Para una matriz real $A$,[^ortogonal]
>
> $$
> \boxed{\operatorname{Nul}(A^T)=\operatorname{Col}(A)^\perp.}
> $$

#### Demostración

> [!demostracion] Demostración
> Aplicamos la propiedad anterior a $A^T$. Su espacio fila, leído como espacio de coordenadas, es el generado por las columnas de $A$. Por tanto $A^Ty=0$ equivale a ser ortogonal a cada columna y, por linealidad, a todo su generado. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué relación ortogonal une núcleo izquierdo y espacio columna de una matriz real?
===
> [!important] Respuesta
> $\operatorname{Nul}(A^T)=\operatorname{Col}(A)^\perp$, dentro de $\mathbb R^m$.
```


![Dos paneles para A=((1,1),(2,2)): dominio con rectas fila y núcleo perpendiculares y codominio con columna y núcleo izquierdo perpendiculares.](assets/06-cuatro-subespacios.svg)

*Cada par está dibujado en su propio ambiente. $A$ anula la dirección $(-1,1)$ y lleva $(1,1)$ a $(2,4)$.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/06-cuatro-subespacios.excalidraw|Dibujo editable]].

## Soluciones de un sistema compatible

### Todas las soluciones difieren en un vector del núcleo

Si $Ax_0=b$, todas las soluciones se obtienen sumando a $x_0$ un elemento del núcleo: $x=x_0+z$, con $z\in N(A)$. La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/08 Sistemas de ecuaciones lineales#Solución general como particular más homogénea|demostración de la fórmula de solución general]] verifica las dos direcciones.[^soluciones]

Con esa descripción podemos buscar una solución con una condición adicional: que pertenezca al espacio fila. La descomposición que sigue permite encontrarla a partir de cualquier solución particular.

### Descomposición ortogonal del dominio

#### Propiedad

> [!teorema] Descomposición ortogonal del dominio
> Para una matriz real $A$,[^ortogonal]
>
> $$
> \boxed{\mathbb R^n=\operatorname{Row}(A)\oplus\operatorname{Nul}(A).}
> $$

#### Demostración

> [!demostracion] Demostración
> La intersección es trivial: si $x$ está en ambos subespacios, es ortogonal a todo el espacio fila y en particular a sí mismo. Entonces $x^Tx=\sum_i x_i^2=0$, lo que sobre $\mathbb R$ obliga a $x=0$.
>
> Si $r=r(A)$, las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz#Las cuatro dimensiones|dimensiones del espacio fila y del núcleo]] suman $r+(n-r)=n$. Por [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Sumas de subespacios y suma directa#Dimensión de una suma|Grassmann]], la suma tiene dimensión $n$; como es subespacio de $\mathbb R^n$, coincide con él. La intersección trivial hace que la suma sea directa. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué descomposición directa del dominio proporcionan el espacio fila y el núcleo?
===
> [!important] Respuesta
> $\mathbb R^n=\operatorname{Row}(A)\oplus\operatorname{Nul}(A)$ para matrices reales con producto euclídeo; los sumandos son ortogonales.
```

### Única solución en el espacio fila

#### Propiedad

> [!teorema] Única solución en el espacio fila
> Si $Ax=b$ es compatible, existe una única solución $x_r\in\operatorname{Row}(A)$.[^soluciones]
>

#### Demostración

> [!demostracion] Demostración
> Tomamos una solución $x_0$ y la descomponemos de forma única como $x_0=x_r+x_n$, con $x_r\in\operatorname{Row}(A)$ y $x_n\in\operatorname{Nul}(A)$. Entonces
>
> $$
> Ax_r=A(x_0-x_n)=b-0=b.
> $$
>
> Esto prueba existencia. Si $u,v$ son soluciones del espacio fila, $A(u-v)=0$, luego $u-v$ pertenece al núcleo. También pertenece al espacio fila por cierre. Como la intersección es trivial, $u-v=0$ y $u=v$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cuántas soluciones de un sistema real compatible pertenecen al espacio fila?
===
> [!important] Respuesta
> Exactamente una: la componente en el espacio fila de cualquier solución, en la descomposición ortogonal del dominio.
```

### La solución del espacio fila tiene norma mínima

#### Propiedad

> [!teorema] La solución del espacio fila tiene norma mínima
> Entre las soluciones de un sistema compatible, $x_r\in\operatorname{Row}(A)$ es la única de menor norma euclídea.[^minima]
>

#### Demostración

> [!demostracion] Demostración
> Toda otra solución es $x_r+z$, con $z\in\operatorname{Nul}(A)$. Como $x_r^Tz=0$,
>
> $$
> \begin{aligned}
> \|x_r+z\|^2
> &=(x_r+z)^T(x_r+z)\\
> &=\|x_r\|^2+2x_r^Tz+\|z\|^2\\
> &=\|x_r\|^2+\|z\|^2\ge\|x_r\|^2.
> \end{aligned}
> $$
>
> La igualdad sólo ocurre si $z=0$. Por tanto el mínimo es único y se alcanza en $x_r$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Por qué la solución en el espacio fila es la de menor norma euclídea?
===
> [!important] Respuesta
> Toda otra solución es $x_r+z$ con $z\in\ker A$ y $x_r\perp z$; así $\|x_r+z\|^2=\|x_r\|^2+\|z\|^2$, mayor salvo si $z=0$.
```

## Invertibilidad de $A^TA$

### Cuándo es invertible $A^TA$

#### Propiedad

> [!teorema] Cuándo es invertible $A^TA$
> Para $A\in M_{m\times n}(\mathbb R)$,[^gram]
>
> $$
> \boxed{A^TA\text{ invertible}\iff\operatorname{Nul}(A)=\{0\}\iff r(A)=n.}
> $$

#### Demostración

> [!demostracion] Demostración
> Primero comparamos los núcleos. Si $Ax=0$, entonces $A^TAx=A^T0=0$. Recíprocamente, si $A^TAx=0$, multiplicamos por $x^T$:
>
> $$
> 0=x^TA^TAx=(Ax)^T(Ax)=\|Ax\|^2.
> $$
>
> La suma de cuadrados sólo puede ser cero si $Ax=0$. Por tanto $\operatorname{Nul}(A^TA)=\operatorname{Nul}(A)$.
>
> La matriz $A^TA$ es cuadrada de orden $n$, así que es invertible si y sólo si su núcleo es trivial. Rango–nulidad da la equivalencia final con $r(A)=n$, es decir, independencia de todas las columnas de $A$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cuándo es invertible $A^TA$ para una matriz real?
===
> [!important] Respuesta
> Cuando las columnas de $A$ son independientes: $\ker A=\{0\}$, equivalente a $r(A)=n$. En particular, es imposible si $m<n$.
```

## Ejemplo trabajado — los cuatro espacios de la matriz inicial

Para $A=\begin{pmatrix}1&1\\2&2\end{pmatrix}$, las bases calculadas son

$$
\begin{aligned}
\operatorname{Col}(A)&=\langle(1,2)\rangle,&
\operatorname{Nul}(A)&=\langle(-1,1)\rangle,\\
\operatorname{Row}(A)&=\langle(1,1)\rangle,&
\operatorname{Nul}(A^T)&=\langle(-2,1)\rangle.
\end{aligned}
$$

Todas tienen dimensión uno, de acuerdo con $m=n=2$ y $r=1$. Se verifica la ortogonalidad mediante

$$
(1,1)\cdot(-1,1)=0,\qquad (1,2)\cdot(-2,1)=0.
$$

Además, $A^TA=\begin{pmatrix}5&5\\5&5\end{pmatrix}$ es singular.

Para $b=(3,6)^T$, el sistema queda $x_1+x_2=3$. Sus soluciones son $(t,3-t)^T$. Pedir que la solución esté en $\operatorname{Row}(A)$ exige $x_1=x_2$, por lo que

$$
x_r=\begin{pmatrix}3/2\\3/2\end{pmatrix},\qquad Ax_r=\begin{pmatrix}3\\6\end{pmatrix}.
$$

Su norma al cuadrado es $9/2$. Para cualquier otra solución,

$$
t^2+(3-t)^2=\frac92+2\left(t-\frac32\right)^2,
$$

lo que confirma el mínimo en $t=3/2$.

## Alcance real y caso complejo

> [!warning] Condiciones de validez
> La prueba de $\ker(A^TA)=\ker A$ utiliza positividad del producto euclídeo. No vale con la traspuesta ordinaria sobre cualquier cuerpo. Para $A=\begin{pmatrix}1\\i\end{pmatrix}$, por ejemplo, $A^TA=1+i^2=0$ aunque la columna sea no nula.

En $\mathbb C$ se usa el producto hermítico $\langle x,y\rangle=x^*y$ y el [[Matemáticas/Álgebra lineal/Conjugada transpuesta de una matriz|adjunto]] $A^*=\overline A^T$. Las fórmulas correctas son

$$
\ker A=(\operatorname{im}A^*)^\perp,\qquad
\ker A^*=(\operatorname{im}A)^\perp,
$$

$$
A^*A\text{ invertible}\iff\ker A=\{0\}.
$$

Aquí $\operatorname{im}A^*$ es el generado por las columnas de $A^*$, es decir, por las filas **conjugadas** de $A$ leídas como columnas; no debe confundirse con el espacio de filas sin conjugar. La prueba utiliza $x^*A^*Ax=\|Ax\|^2$ y la positividad hermítica.[^complejo]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Qué sustituye a la traspuesta en las relaciones ortogonales para matrices complejas?
===
> [!important] Respuesta
> El adjunto $A^*=\overline A^T$, con producto hermítico. Se usa $A^*A$, no $A^TA$, y $\ker A=(\operatorname{im}A^*)^\perp$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cuándo es invertible $A^*A$ para una matriz compleja?
===
> [!important] Respuesta
> Cuando las columnas de $A$ son independientes, equivalentemente, $\ker A=\{0\}$. Se usa el producto hermítico y $A^*$ es la conjugada transpuesta.
```

## 📚 Fuentes

### Alcance

Ampliación sobre las relaciones ortogonales entre los espacios de una matriz. Las definiciones, las bases y sus dimensiones se recuperan desde las notas correspondientes.

### Fuentes académicas

[^cuatro]: Gilbert Strang, MIT OpenCourseWare, [*The Four Fundamental Subspaces*, resumen de la sesión 10](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/62a9db9eeab190694d40afe4734068ca_MIT18_06SCF11_Ses1.10sum.pdf), pp. 1–2: definiciones, ambientes, bases y dimensiones. El ejemplo $A=((1,1),(2,2))$ se conserva y calcula aquí.
[^ortogonal]: Dan Margalit y Joseph Rabinoff, [*Interactive Linear Algebra*, §6.2](https://textbooks.math.gatech.edu/ila/orthogonal-complements.html), proposición sobre el complemento ortogonal de un espacio columna, propiedades de $S^\perp$ y relación con el espacio fila. Adaptación del argumento por productos escalares con generadores; las dimensiones completan la descomposición directa.
[^soluciones]: FCUL, Aula 10, diapositiva 4: solución particular más soluciones del homogéneo. Desarrollo previo en [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/08 Sistemas de ecuaciones lineales#Solución general como particular más homogénea|Solución general como particular más homogénea]]. La existencia y unicidad de la solución del espacio fila se deduce de su descomposición ortogonal. [Aula 10, diap. 4](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula10-Sistemas-impressao.pdf#page=4).
[^minima]: [Instituto Superior Técnico, *Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §7.35, proposición 7.40, p. 173, y argumento pitagórico para el mínimo de distancia, p. 174. La prueba incluida aplica la identidad pitagórica al conjunto de soluciones; se explicita su cálculo y no se atribuye a la fuente el ejemplo numérico.
[^gram]: Margalit y Rabinoff, [*Interactive Linear Algebra*, §6.5](https://textbooks.math.gatech.edu/ila/least-squares.html), equivalencia entre columnas independientes e invertibilidad de $A^TA$. La igualdad de núcleos se desarrolla aquí mediante positividad de $\|Ax\|^2$.
[^complejo]: IST, §7.1, definición del producto interno complejo y §7.35, complemento ortogonal y proyección; el adjunto conjugado adapta las identidades reales a ese producto. El contraejemplo con $(1,i)^T$ se calcula aquí.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Una pregunta cada vez y espera. Esta nota es una ampliación sobre matrices reales con producto euclídeo. Para una matriz $m\times n$ de rango $r$, fila y núcleo viven en $\mathbb R^n$, con dimensiones $r,n-r$; columna y núcleo izquierdo viven en $\mathbb R^m$, con dimensiones $r,m-r$. Recupera las pruebas $\ker A=\operatorname{Row}(A)^\perp$ y $\ker A^T=\operatorname{Col}(A)^\perp$. Usa sólo $A=((1,1),(2,2))$ y $b=(3,6)^T$: núcleo $\langle(-1,1)\rangle$, fila $\langle(1,1)\rangle$, columna $\langle(1,2)\rangle$, núcleo izquierdo $\langle(-2,1)\rangle$, solución de norma mínima $(3/2,3/2)^T$. Pide justificar existencia, unicidad y mínimo. Para $A^TA$, exige la positividad; en complejos usa $A^*A$. No generes ejercicios nuevos; da pistas graduadas antes de mostrar la prueba.
