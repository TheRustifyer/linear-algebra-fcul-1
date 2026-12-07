---
schema: nabla-phi-note/v1
title: Bases, dimensión y coordenadas
aliases:
  - Bases y coordenadas
asignatura: Álgebra Lineal y Geometría Analítica
rama:
  - Álgebra lineal
tipo:
  - lección
  - definición
nivel: universitario-introductorio
estado: borrador
capa: curricular
requiere:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal|Independencia y dependencia lineal]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz|Bases y rango de los espacios asociados a una matriz]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|Suma, intersección y suma directa]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal|Dependencia e independencia lineal]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|Bases y dimensión]]"
fsrs_goal: Extrae y completa bases, demuestra el criterio de escritura única, calcula las coordenadas de un vector en una base ordenada y determina la dimensión de un espacio a partir de una base.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---


# Bases, dimensión y coordenadas

## Bases

### Base

> [!definicion] Base y base ordenada
> Sea $V$ un [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|espacio vectorial]] sobre un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Cuerpo de escalares|cuerpo]] $K$. Un conjunto de vectores $\mathcal{B}$ de $V$ es una **[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|base]]** de $V$ si cumple estas dos condiciones.^[Aula 21, diap. 11, definición.]
>
> - Sus vectores son [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|linealmente independientes]].
> - Sus vectores [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|generan todo el espacio]] $V$.
>
> Si fijamos un orden en los elementos de una base finita, obtenemos una **base ordenada**, que denotamos por
>
> $$
> \mathcal{B}=(b_1,\ldots,b_n).
> $$

> [!ejemplo] Base canónica de $\mathbb R^2$
> Los vectores $(1,0)$ y $(0,1)$ generan el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Coordenadas sobre un cuerpo|plano]] porque $(x,y)=x(1,0)+y(0,1)$. Si ese resultado es $(0,0)$, los coeficientes $x$ e $y$ son cero, así que los dos vectores también son independientes.^[Aula 21, diap. 14, caso $n=2$.]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Qué dos propiedades debe reunir una base de un espacio vectorial y qué garantiza cada una de ellas?
===
> [!important] Respuesta
> - **Generación:** cualquier vector del espacio puede expresarse como combinación lineal de los vectores de la base.
> - **Independencia lineal:** los coeficientes de dicha combinación son únicos.
```

Cualquier reordenación de una base sigue siendo una base. Reordenar deja el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|mismo generado]] y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal al modificar una lista de vectores|conserva la independencia]].^[Aula 21, diap. 16, observación.]

### La base del espacio nulo

La lista vacía $\varnothing$ es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|linealmente independiente]]. Una relación de dependencia requeriría al menos un coeficiente distinto de cero, y en esa lista no hay coeficientes.

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Qué genera el conjunto vacío|subespacio generado por la lista vacía]] es $\{0_V\}$. Como la lista vacía es independiente, es una base del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Subespacios nulo y total|espacio nulo]].^[Aula 21, diap. 16, convenios del sistema vacío.]

>[!recuerda]
>La lista $(0_V)$ genera el mismo espacio, pero es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Un sistema de un solo vector|linealmente dependiente]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Por qué la lista vacía es una base de $\{0_V\}$, mientras que $(0_V)$ no lo es?
===
> [!important] Respuesta
> Las dos listas generan $\{0_V\}$. La vacía es independiente porque no hay ningún coeficiente que pueda ser no nulo. La lista $(0_V)$ es dependiente, pues $1_K\,0_V=0_V$.
```

## Coordenadas en una base

Las [[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base#La aplicación de coordenadas|coordenadas]] se definen respecto a una [[#Base|base ordenada]] fija.[^coordenadas]

### Existencia y unicidad de las coordenadas

#### Criterio de base por escritura única

> [!proposicion] Existencia y unicidad de la combinación lineal respecto de una base
> Sea $V$ un espacio vectorial sobre $K$ y sean $v_1,\ldots,v_n\in V$. El sistema $(v_1,\ldots,v_n)$ es una base de $V$ si y solo si **cada vector de $V$ puede expresarse de una única manera como [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinación lineal]] de los vectores del sistema**.^[Aula 22, diap. 2, proposición.]
>
> $$
> \boxed{
> \begin{aligned}
> &(v_1,\ldots,v_n)\text{ es una base de }V\\[4pt]
> &\iff\forall v\in V,\ \exists!(\alpha_1,\ldots,\alpha_n)\in K^n:\\[4pt]
> &\qquad\qquad v=\sum_{i=1}^{n}\alpha_iv_i.
> \end{aligned}
> }
> $$

#### Demostración

> [!demostracion] Existencia y unicidad de la combinación lineal
> **Implicación directa $(\Rightarrow)$.**
>
> Supongamos que $B=(b_1,\ldots,b_n)$ es una base de $V$. Como $B$ [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|genera todo el espacio]], sabemos que cualquier vector $v\in V$ puede expresarse como combinación lineal de sus elementos. Nos queda demostrar que dicha expresión es única.^[Aula 22, diaps. 2–3, demostración.]
>
> Supongamos que podemos expresar un mismo vector $v$ mediante dos combinaciones lineales:
>
> $$
> v=\sum_{i=1}^{n}\alpha_ib_i
> =\sum_{i=1}^{n}\beta_ib_i.
> $$
>
> Restando ambas expresiones:
>
> $$
> \begin{aligned}
> \sum_{i=1}^{n}\alpha_ib_i-\sum_{i=1}^{n}\beta_ib_i&=0_V\\[4pt]
> \sum_{i=1}^{n}(\alpha_i-\beta_i)b_i&=0_V.
> \end{aligned}
> $$
>
> Como los vectores de $B$ son linealmente independientes, la única combinación lineal que produce el vector nulo es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#La solución trivial|la trivial]]. Por tanto,
>
> $$
> \begin{aligned}
> \alpha_i-\beta_i&=0_K\\
> \alpha_i&=\beta_i
> \end{aligned}
> \qquad\forall i\in\{1,\ldots,n\}.
> $$
>
> Los coeficientes de ambas combinaciones coinciden en cada posición. Por tanto, las dos expresiones que habíamos supuesto distintas son, en realidad, la misma.
>
> **Implicación recíproca $(\Leftarrow)$.**
>
> Supongamos ahora que cada vector de $V$ puede expresarse de una única manera como combinación lineal de $(v_1,\ldots,v_n)$.
>
> La existencia de dicha combinación para todo $v\in V$ nos garantiza que el sistema genera el espacio:
>
> $$
> V=\langle v_1,\ldots,v_n\rangle.
> $$
>
> Para demostrar la independencia lineal, basta con estudiar qué ocurre con el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#A3. Vector cero|vector nulo]]. Sabemos que siempre podemos obtenerlo mediante la combinación lineal trivial:
>
> $$
> 0_V=\sum_{i=1}^{n}0_Kv_i.
> $$
>
> Si existiese otra combinación lineal que produjese $0_V$, tendríamos dos expresiones distintas para un mismo vector, contradiciendo la hipótesis de unicidad.
>
> Por tanto,
>
> $$
> \sum_{i=1}^{n}\alpha_iv_i=0_V
> \implies
> \alpha_i=0_K,\quad\forall i\in\{1,\ldots,n\}.
> $$
>
> El sistema es linealmente independiente y, como además genera $V$, concluimos que $(v_1,\ldots,v_n)$ es una base de $V$.

> [!idea] Existencia y unicidad
> Cada una de las dos condiciones que definen una base cumple una función distinta:
>
> - **Generación:** garantiza la existencia de una combinación lineal para cada vector del espacio.
> - **Independencia lineal:** garantiza que los coeficientes de esa combinación sean únicos.
>
> $$
> \boxed{
> \underbrace{\text{Generación}}_{\text{Existencia}}
> +
> \underbrace{\text{Independencia lineal}}_{\text{Unicidad}}
> =
> \text{Base}
> }
> $$

Una vez fijada una base ordenada, basta con conocer los coeficientes de la [[#Existencia y unicidad de las coordenadas|combinación lineal]] para identificar el vector al que corresponden. Estos coeficientes son precisamente sus **coordenadas respecto de la base**.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - coordenadas
---
> [!note] Pregunta
> ¿Por qué todo vector $v\in V$ tiene unas coordenadas únicas respecto de una base $B=(b_1,\ldots,b_n)$?
===
> [!important] Respuesta
> Porque una base cumple dos condiciones:
>
> - **Genera $V$:** garantiza que existen coeficientes $\alpha_1,\ldots,\alpha_n$ tales que
> $$v=\sum_{i=1}^{n}\alpha_i b_i.$$
> - **Es linealmente independiente:** garantiza que no existe otra elección de coeficientes que produzca ese mismo vector.
>
> La generación garantiza la **existencia** de las coordenadas y la independencia lineal garantiza su **unicidad**.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Si cada vector de $V$ puede expresarse de una única manera como combinación lineal de $(v_1,\ldots,v_n)$, ¿por qué este sistema es una base de $V$?
===
> [!important] Respuesta
> Debemos comprobar las dos condiciones que definen una base:
>
> **1. Generación.** Si cualquier vector de $V$ puede expresarse como combinación lineal del sistema, entonces
> $$V=\langle v_1,\ldots,v_n\rangle.$$
>
> **2. Independencia lineal.** Sabemos que el vector nulo puede obtenerse mediante
> $$0_V=\sum_{i=1}^{n}0_Kv_i.$$
> Como por hipótesis cada vector admite una única combinación lineal, no puede existir otra elección de coeficientes que produzca $0_V$.
>
> La única solución es la trivial, por lo que el sistema es linealmente independiente.
>
> Como genera $V$ y es linealmente independiente, constituye una base.
```

### Columna de coordenadas

> [!definicion] Coordenadas en una base ordenada
> Si $v=\alpha_1b_1+\cdots+\alpha_nb_n$, los escalares $\alpha_i$ son las **coordenadas de $v$ en $B$**. Escritos en el orden de los vectores de la base, forman su **[[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base#La aplicación de coordenadas|columna de coordenadas]]**.^[Aula 22, diap. 4, definición.]
>
> $$
> [v]_B=\begin{pmatrix}\alpha_1\\\vdots\\\alpha_n\end{pmatrix}\in K^n.
> $$

#### El mismo vector en tres bases

> [!ejemplo] Coordenadas de $(5,-7)$
> Sean las siguientes bases ordenadas de $\mathbb R^2$:
>
> - $B_1=((1,0),(0,1))$.
> - $B_2=((0,1),(1,0))$.
> - $B_3=((1,0),(1,1))$.
>
> Vamos a expresar el vector $v=(5,-7)$ como combinación lineal de los vectores de cada base.^[Aula 22, diap. 5, ejemplo.]
>
> $$
> \begin{aligned}
> v&=5(1,0)-7(0,1)
> & [v]_{B_1}&=\begin{pmatrix}5\\-7\end{pmatrix},\\[8pt]
> v&=-7(0,1)+5(1,0)
> & [v]_{B_2}&=\begin{pmatrix}-7\\5\end{pmatrix},\\[8pt]
> v&=12(1,0)-7(1,1)
> & [v]_{B_3}&=\begin{pmatrix}12\\-7\end{pmatrix}.
> \end{aligned}
> $$

Las bases $B_1$ y $B_2$ están formadas por los mismos vectores, pero en [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#2. El orden de los vectores no altera su independencia|distinto orden]]. Por eso, al intercambiar los vectores de la base, se intercambia también el orden de las coordenadas.

En $B_3$ hemos cambiado uno de los vectores de la base, por lo que debemos calcular de nuevo los coeficientes de la combinación lineal:

$$
\begin{aligned}
(5,-7)&=\alpha(1,0)+\beta(1,1)\\
&=(\alpha+\beta,\beta).
\end{aligned}
$$

Por [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Coordenadas sobre un cuerpo|igualdad de componentes]],

$$
\begin{cases}
\alpha+\beta=5,\\
\beta=-7,
\end{cases}
\qquad\Longrightarrow\qquad
\begin{cases}
\alpha=12,\\
\beta=-7.
\end{cases}
$$

> [!idea] Un mismo vector, distintas coordenadas
> Las coordenadas de un vector dependen de la base que utilizamos para expresarlo. En los tres casos estamos representando el mismo vector $v=(5,-7)$, aunque sus coordenadas sean distintas:
>
> $$
> [v]_{B_1}=\begin{pmatrix}5\\-7\end{pmatrix},
> \quad
> [v]_{B_2}=\begin{pmatrix}-7\\5\end{pmatrix},
> \quad
> [v]_{B_3}=\begin{pmatrix}12\\-7\end{pmatrix}.
> $$
>
> Cambiar de base no modifica el vector, sino la forma de representarlo.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Por qué es importante fijar el orden de los vectores de una base al trabajar con coordenadas?
===
> [!important] Respuesta
> Porque cada coordenada es el coeficiente asociado al vector que ocupa la posición correspondiente en la base. Al modificar su orden, cambia el orden de las coordenadas, pero no el vector representado.
```

#### Coordenadas en una base no canónica

> [!ejemplo] Coordenadas respecto de la base $C$
> Sea $v=(3,1)\in\mathbb R^2$ y consideremos la base ordenada
>
> $$
> C=((1,1),(1,-1)).
> $$
>
> Para obtener las coordenadas de $v$ respecto de $C$, buscamos los escalares $a,b\in\mathbb R$ que satisfacen
>
> $$
> \begin{aligned}
> (3,1)&=a(1,1)+b(1,-1)\\
> &=(a+b,a-b).
> \end{aligned}
> $$
>
> Por igualdad de componentes, obtenemos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal y compatibilidad|el sistema]]
>
> $$
> \begin{cases}
> a+b=3,\\
> a-b=1.
> \end{cases}
> $$
>
> Sumando ambas ecuaciones:
>
> $$
> 2a=4\implies a=2.
> $$
>
> Sustituyendo en la primera ecuación, obtenemos $b=1$. Por tanto, las coordenadas de $v$ respecto de $C$ son
>
> $$
> \boxed{[v]_C=\begin{pmatrix}2\\1\end{pmatrix}}
> $$
>
> Podemos comprobar el resultado:
>
> $$
> 2(1,1)+(1,-1)=(3,1).
> $$

Si utilizamos la [[#Base|base canónica]] $E=((1,0),(0,1))$, las coordenadas de $v$ coinciden con sus componentes habituales.

$$
\begin{aligned}
[v]_E&=\begin{pmatrix}3\\1\end{pmatrix},&
[v]_C&=\begin{pmatrix}2\\1\end{pmatrix}.
\end{aligned}
$$

Para interpretar correctamente una columna de coordenadas necesitamos conocer la base a la que se refiere. El coeficiente $2$ en la base $C$, por ejemplo, multiplica al vector $(1,1)$, no al vector $(1,0)$ de la base canónica.[^coordenadas]

![Vector (3,1) como 2(1,1)+(1,-1), con sumandos y paralelogramo.](assets/04-bases-y-coordenadas.svg)

*Las coordenadas $(2,1)$ en $C$ son los coeficientes de los dos vectores oblicuos; el extremo sigue siendo $(3,1)$ en los ejes canónicos.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/04-bases-y-coordenadas.excalidraw|Dibujo editable]].


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - coordenadas
---
> [!note] Pregunta
> ¿Qué son las coordenadas de un vector en una base ordenada?
===
> [!important] Respuesta
> Los coeficientes únicos de su combinación en esa base, colocados en una columna y en el mismo orden.
```

## Construcción de bases

### Extraer una base de generadores

#### Una lista generadora finita contiene una base

> [!proposicion]
> Sea $V\ne\{0_V\}$. Si $(v_1,\ldots,v_n)$ [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|genera]] $V$, alguna sublista es una base de $V$.^[Aula 22, diap. 6, proposición.]

#### Demostración

> [!demostracion] Retirar los vectores redundantes
> Si la lista es independiente, ya es una base. Cuando es dependiente, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia y generadores redundantes|criterio de redundancia]] permite quitar un vector sin cambiar lo que genera.^[Aula 22, diap. 6, demostración constructiva.]
>
> Repetimos mientras quede alguna dependencia. Como la lista se acorta a cada paso, el proceso termina con una lista independiente que sigue generando $V$. Si $V=\{0_V\}$, la [[#La base del espacio nulo|base vacía]] resuelve ese caso.

#### Ejemplo trabajado — retirar dos generadores redundantes

En $\mathbb R^3$, tomemos $a=(1,1,0)$, $b=(-5,-3,2)$, $c=(0,1,1)$ y $d=(-2,-2,0)$.^[Aula 22, diap. 7, ejemplo.]

$$
b=-5a+2c,\qquad d=-2a.
$$

Podemos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|retirar]] $b$ y $d$ porque ambos se obtienen a partir de $a$ y $c$. Los vectores que quedan son independientes: de $\alpha a+\beta c=0_{\mathbb R^3}$, la primera componente da $\alpha=0$ y la tercera da $\beta=0$.

$$
\langle a,b,c,d\rangle=\langle a,c\rangle,\qquad
\mathcal B=\big((1,1,0),(0,1,1)\big).
$$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Cómo se extrae una base de una lista generadora finita?
===
> [!important] Respuesta
> Se eliminan vectores que sean combinación de los restantes hasta obtener una lista independiente con el mismo generado.
```

### Existencia de una base finita

> [!corolario] Existencia de una base finita
> Todo espacio vectorial [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Espacios vectoriales finitamente generados|finitamente generado]] admite una base formada por un número finito de vectores.^[Aula 22, diap. 8, corolario.]

Si un espacio vectorial $V$ es finitamente generado, existe un sistema de vectores $(v_1,\ldots,v_n)$ tal que

$$
V=\langle v_1,\ldots,v_n\rangle.
$$

Este sistema ya cumple una de las dos condiciones necesarias para ser una base: <u>genera todo el espacio</u>. Sin embargo, sus vectores no tienen por qué ser linealmente independientes.

Si el sistema es linealmente dependiente, <mark style="background:rgba(205, 244, 105, 0.55)">[[#Extraer una base de generadores|podemos eliminar aquellos vectores que sean combinación lineal de los restantes sin alterar el subespacio generado]]</mark>. Como partimos de un número finito de vectores, este proceso termina tras un número finito de eliminaciones.

El sistema resultante sigue generando $V$ y es linealmente independiente. Por tanto, constituye una base finita de $V$.

>[!warning] Cuidado
>En el caso particular del espacio vectorial nulo $V=\{0_V\}$, su base es el [[#La base del espacio nulo|sistema vacío]].


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Cómo podemos construir una base de un espacio vectorial $V$ a partir de un sistema generador finito $(v_1,\ldots,v_n)$?
===
> [!important] Respuesta
> Si el sistema generador es linealmente independiente, ya es una base.
>
> Si es linealmente dependiente, eliminamos un vector que sea combinación lineal de los restantes. Esta eliminación no modifica el espacio generado.
>
> Repetimos el proceso hasta obtener un sistema linealmente independiente que siga generando $V$.
>
> Como el sistema inicial contiene un número finito de vectores, el proceso necesariamente termina y obtenemos una **base finita**.
```
### Sustituir un generador

Supongamos que tenemos un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores|sistema de vectores]] $(v_1,\ldots,v_n)$ y construimos un nuevo vector $w$ mediante una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinación lineal]] de ellos.

Sabemos que añadir $w$ al sistema [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|no modifica el subespacio generado]], puesto que $w$ ya pertenece a él. Pero podemos ir un paso más allá: **podemos sustituir uno de los vectores originales por $w$ sin alterar el subespacio generado**.

Para poder despejar el vector que queremos sustituir, basta con que tenga un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia y generadores redundantes|coeficiente no nulo]] en la combinación lineal que define a $w$.

#### Propiedad

> [!propiedad] Sustitución de un generador
> Sea $V$ un espacio vectorial sobre $K$ y sean $w,v_1,\ldots,v_n\in V$. Supongamos que existen escalares $\alpha_1,\ldots,\alpha_n\in K$ tales que
>
> $$
> w=\alpha_1v_1+\cdots+
> \underbrace{\alpha_iv_i}_{\alpha_i\neq0_K}
> +\cdots+\alpha_nv_n.
> $$
>
> Si $\alpha_i\neq0_K$ para algún índice $i\in\{1,\ldots,n\}$, podemos sustituir el vector $v_i$ por $w$ sin modificar el subespacio generado.^[Aula 22, diap. 8, proposición y TPC.]
>
> $$
> \boxed{
> \begin{aligned}
> &\langle v_1,\ldots,v_{i-1},v_i,v_{i+1},\ldots,v_n\rangle\\[4pt]
> &=\langle v_1,\ldots,v_{i-1},w,v_{i+1},\ldots,v_n\rangle.
> \end{aligned}
> }
> $$

#### Demostración

> [!demostracion] Los dos sistemas generan el mismo subespacio
> Denotemos por $F$ el subespacio generado por el sistema original y por $G$ el subespacio generado después de sustituir $v_i$ por $w$:
>
> $$
> \begin{aligned}
> F&=\langle v_1,\ldots,v_i,\ldots,v_n\rangle,\\
> G&=\langle v_1,\ldots,w,\ldots,v_n\rangle.
> \end{aligned}
> $$
>
> Para demostrar que $F=G$, debemos comprobar [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Igualdad de espacios generados|ambas inclusiones]].
>
> **Primera inclusión: $G\subseteq F$.**
>
> Todos los generadores de $G$, excepto posiblemente $w$, pertenecen al sistema original. Pero, por hipótesis, $w$ es una combinación lineal de los vectores originales:
>
> $$
> w=\sum_{j=1}^{n}\alpha_jv_j.
> $$
>
> Por tanto, $w\in F$. Como todos los generadores de $G$ pertenecen a $F$, tenemos
>
> $$
> G\subseteq F.
> $$
>
> **Segunda inclusión: $F\subseteq G$.**
>
> Al realizar la sustitución, el único vector del sistema original que hemos retirado es $v_i$. Debemos demostrar que todavía podemos expresarlo como combinación lineal de los vectores del nuevo sistema.
>
> Partimos de la expresión de $w$ y aislamos el término $\alpha_iv_i$:
>
> $$
> \begin{aligned}
> w&=\sum_{j=1}^{n}\alpha_jv_j\\[4pt]
> w&=\alpha_iv_i+\sum_{j\neq i}\alpha_jv_j\\[4pt]
> \alpha_iv_i&=w-\sum_{j\neq i}\alpha_jv_j.
> \end{aligned}
> $$
>
> Como $\alpha_i\neq0_K$, podemos multiplicar ambos miembros por su [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Inverso|inverso]]:
>
> $$
> \boxed{
> v_i=\frac{1}{\alpha_i}w-
> \sum_{j\neq i}\frac{\alpha_j}{\alpha_i}v_j
> }
> $$
>
> Acabamos de expresar $v_i$ como combinación lineal de $w$ y de los vectores que conservamos. Por tanto, $v_i\in G$.
>
> Todos los generadores de $F$ pertenecen a $G$, de modo que
>
> $$
> F\subseteq G.
> $$
>
> Demostradas ambas inclusiones, concluimos que
>
> $$
> \boxed{F=G}.
> $$

#### Ejemplo

> [!ejemplo] Sustitución de un generador en $\mathbb R^2$
> Consideremos los vectores
>
> - $v_1=(1,0)$.
> - $v_2=(0,1)$.
>
> Construimos un nuevo vector $w$ mediante la combinación lineal
>
> $$
> w=2v_1+3v_2=(2,3).
> $$
>
> Como ambos coeficientes son distintos de cero, podemos elegir cuál de los dos vectores queremos sustituir.
>
> Si sustituimos $v_1$ por $w$, obtenemos el sistema $(w,v_2)$. Aunque hemos retirado $v_1$, todavía podemos obtenerlo a partir de los nuevos generadores:
>
> $$
> \begin{aligned}
> w&=2v_1+3v_2\\
> 2v_1&=w-3v_2\\
> v_1&=\frac{1}{2}w-\frac{3}{2}v_2.
> \end{aligned}
> $$
>
> Podemos hacer lo mismo si decidimos sustituir $v_2$:
>
> $$
> v_2=\frac{1}{3}w-\frac{2}{3}v_1.
> $$
>
> En consecuencia, los tres sistemas generan exactamente el mismo subespacio:
>
> $$
> \boxed{
> \langle v_1,v_2\rangle
> =\langle w,v_2\rangle
> =\langle v_1,w\rangle
> =\mathbb R^2
> }
> $$

> [!important] ¿Por qué importa que el coeficiente sea no nulo?
> Para sustituir un vector necesitamos poder despejarlo de la combinación lineal que define a $w$. Si su coeficiente es cero, no podemos realizar ese despeje.
>
> Por ejemplo, si $w=2v_1+0_Kv_2$, podemos sustituir $v_1$ por $w$. Sin embargo, si sustituimos $v_2$, obtenemos el sistema $(v_1,2v_1)$, que únicamente [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|genera una recta]] en lugar de todo $\mathbb R^2$.
>
> La condición $\alpha_i\neq0_K$ garantiza que, después de la sustitución, todavía podemos obtener el vector que hemos retirado.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Si $w=\alpha_1v_1+\cdots+\alpha_nv_n$, ¿qué condición permite sustituir $v_i$ por $w$ sin modificar el subespacio generado?
===
> [!important] Respuesta
> Que el coeficiente $\alpha_i$ sea distinto de cero.
>
> Esta condición permite expresar el vector que retiramos mediante los nuevos generadores:
>
> $$
> v_i=\frac{1}{\alpha_i}
> \left(w-\sum_{j\neq i}\alpha_jv_j\right).
> $$
>
> Por tanto, podemos obtener $w$ a partir del sistema original y $v_i$ a partir del nuevo sistema. Ambos generan el mismo subespacio.
```

## Dimensión

### Teorema de Steinitz

La [[#Sustituir un generador|regla de sustitución]] permite cambiar un generador aprovechando un coeficiente no nulo. El [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#El teorema de intercambio de Steinitz|intercambio de Steinitz]] aplica esa regla varias veces para incorporar una lista de vectores independientes.

#### Teorema

> [!teorema] Teorema de Steinitz
> Sea $V$ un espacio vectorial sobre $K$ y sean
>
> - $(u_1,\ldots,u_n)$ un sistema de vectores de $V$.
> - $(v_1,\ldots,v_p)$ un sistema linealmente independiente de vectores de $V$.
>
> Si todos los vectores del segundo sistema pertenecen al [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|subespacio generado]] por el primero,
>
> $$
> v_1,\ldots,v_p\in\langle u_1,\ldots,u_n\rangle,
> $$
>
> entonces se cumplen las siguientes propiedades:^[Aula 22, diap. 9, teorema de Steinitz.]
>
> **1. Cota entre independencia y generación.**
>
> El número de vectores linealmente independientes no puede superar al número de generadores del subespacio al que pertenecen.
>
> $$
> \boxed{p\leq n}
> $$
>
> **2. Intercambio de generadores.**
>
> Es posible sustituir $p$ vectores del sistema $(u_1,\ldots,u_n)$ por los vectores $(v_1,\ldots,v_p)$ sin modificar el subespacio generado.
>
> Denotando por $u_{i_1},\ldots,u_{i_{n-p}}$ los generadores originales que conservamos:
>
> $$
> \boxed{
> \langle u_1,\ldots,u_n\rangle
> =
> \langle v_1,\ldots,v_p,u_{i_1},\ldots,u_{i_{n-p}}\rangle
> }
> $$

#### Demostración

> [!demostracion] Sustitución sucesiva de generadores
> Denotemos por $F$ el subespacio generado por los vectores originales.^[Aula 22, diap. 10, demostración constructiva. El argumento de agotamiento explicita por qué la lista independiente no puede ser más larga.]
>
> $$
> F=\langle u_1,\ldots,u_n\rangle.
> $$
>
> Queremos incorporar los vectores $v_1,\ldots,v_p$ al sistema generador de $F$, sustituyendo en cada paso uno de los generadores originales.
>
> **1. Incorporación del primer vector.**
>
> Como $v_1\in F$, podemos expresarlo como combinación lineal de los generadores originales:
>
> $$
> v_1=\alpha_1u_1+\cdots+\alpha_nu_n.
> $$
>
> Sabemos que $v_1\neq0_V$, pues pertenece a un sistema linealmente independiente. Por tanto, al menos uno de los coeficientes $\alpha_i$ es distinto de cero.
>
> Aplicando la [[#Sustituir un generador|regla de sustitución]], podemos reemplazar el vector $u_i$ correspondiente a dicho coeficiente por $v_1$, conservando el subespacio generado.
>
> Tenemos ahora un sistema generador formado por $v_1$ y $n-1$ generadores originales.
>
> **2. Incorporación de los vectores restantes.**
>
> Supongamos que ya hemos incorporado los vectores $v_1,\ldots,v_j$. El sistema generador está formado ahora por:
>
> - Los $j$ vectores independientes que hemos incorporado.
> - Los $n-j$ generadores originales que todavía conservamos.
>
> Denotemos estos últimos por $u'_1,\ldots,u'_{n-j}$. Se cumple:
>
> $$
> F=\langle v_1,\ldots,v_j,u'_1,\ldots,u'_{n-j}\rangle.
> $$
>
> Para incorporar el siguiente vector $v_{j+1}$, lo expresamos como combinación lineal del sistema generador actual:
>
> $$
> v_{j+1}
> =
> \sum_{i=1}^{j}\alpha_iv_i
> +
> \sum_{\ell=1}^{n-j}\beta_\ell u'_\ell.
> $$
>
> Necesitamos que al menos uno de los coeficientes $\beta_\ell$ sea distinto de cero, pues queremos sustituir un generador original, no uno de los vectores independientes que ya hemos incorporado.
>
> **¿Qué ocurriría si todos los coeficientes $\beta_\ell$ fuesen nulos?**
>
> En ese caso,
>
> $$
> v_{j+1}=\sum_{i=1}^{j}\alpha_iv_i,
> $$
>
> Así, $v_{j+1}$ sería combinación lineal de $v_1,\ldots,v_j$. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia y generadores redundantes|criterio de redundancia]] haría dependiente la sublista $(v_1,\ldots,v_{j+1})$ y por tanto también $(v_1,\ldots,v_p)$.
>
> Por tanto, existe necesariamente algún coeficiente $\beta_\ell\neq0_K$. Podemos aplicar de nuevo la propiedad de sustitución y reemplazar el generador $u'_\ell$ por $v_{j+1}$.
>
> **3. Límite del número de sustituciones.**
>
> Cada sustitución incorpora un vector independiente y elimina un generador original, pero el número total de vectores del sistema permanece constante.
>
> Como inicialmente disponemos de $n$ generadores, podemos realizar como máximo $n$ sustituciones de este tipo.
>
> Supongamos que $p>n$. Después de incorporar los primeros $n$ vectores independientes, tendríamos
>
> $$
> F=\langle v_1,\ldots,v_n\rangle.
> $$
>
> Como $v_{n+1}\in F$, necesariamente sería combinación lineal de $v_1,\ldots,v_n$, contradiciendo una vez más la independencia lineal del sistema.
>
> En consecuencia,
>
> $$
> \boxed{p\leq n}.
> $$
>
> Podemos, por tanto, incorporar los $p$ vectores independientes mediante $p$ sustituciones sucesivas, conservando en cada paso el subespacio generado. Quedan demostradas ambas afirmaciones del teorema.

#### Ejemplo

> [!ejemplo] Intercambio de generadores en $\mathbb R^3$
> Consideremos el sistema generador de $\mathbb R^3$ formado por los vectores de la base canónica:
>
> - $u_1=(1,0,0)$.
> - $u_2=(0,1,0)$.
> - $u_3=(0,0,1)$.
>
> Consideremos también dos vectores linealmente independientes:^[Ejemplo desarrollado en la nota a partir del método de las diaps. 9–10 del Aula 22.]
>
> - $v_1=(1,1,0)$.
> - $v_2=(0,1,1)$.
>
> Por el teorema de Steinitz, podemos sustituir dos de los tres generadores originales por $v_1$ y $v_2$ sin dejar de generar $\mathbb R^3$.
>
> **Primera sustitución.**
>
> Como
>
> $$
> v_1=u_1+u_2,
> $$
>
> podemos sustituir $u_1$ por $v_1$:
>
> $$
> \langle u_1,u_2,u_3\rangle
> =
> \langle v_1,u_2,u_3\rangle.
> $$
>
> **Segunda sustitución.**
>
> Como
>
> $$
> v_2=u_2+u_3,
> $$
>
> podemos sustituir $u_2$ por $v_2$:
>
> $$
> \langle v_1,u_2,u_3\rangle
> =
> \langle v_1,v_2,u_3\rangle.
> $$
>
> Hemos incorporado los dos vectores independientes y conservado uno de los generadores originales. El sistema resultante sigue generando todo $\mathbb R^3$:
>
> $$
> \boxed{
> \mathbb R^3=
> \langle(1,1,0),(0,1,1),(0,0,1)\rangle
> }
> $$

> [!idea] La cota se puede leer en los dos sentidos
> Si $F$ contiene $p$ vectores independientes, cualquier lista que genere $F$ tiene al menos $p$ vectores. Si ya tenemos $n$ generadores, una lista de más de $n$ vectores en $F$ es dependiente.^[Aula 22, diap. 11, observación.]
>
> En $\mathbb R^3$, la [[#Base|base canónica]] da las dos cotas. Sus tres vectores independientes obligan a tener al menos tres generadores. Como esos tres vectores ya generan el espacio, toda lista de cuatro vectores en $\mathbb R^3$ es dependiente.^[Aula 22, diap. 11, ejemplo.]

#### Dos sustituciones sucesivas en la base canónica de $\mathbb R^4$

> [!ejemplo] Incorporar los dos vectores
> En la [[#Dimensión de $K^n$|base canónica]] $(e_1,e_2,e_3,e_4)$, tomamos $a=(1,1,0,0)=e_1+e_2$ y $b=(2,2,4,1)=2a+4e_3+e_4$. Primero sustituimos $e_1$ por $a$. En la lista resultante, el coeficiente $4$ permite sustituir $e_3$ por $b$.^[Aula 22, diap. 12, ejemplo.]
>
> $$
> \mathbb R^4=\langle e_1,e_2,e_3,e_4\rangle
> =\langle a,e_2,e_3,e_4\rangle
> =\langle a,e_2,b,e_4\rangle.
> $$

> [!advertencia] Cada sustitución se decide con la lista actual
> Si cambiáramos $e_1$ y $e_2$ en bloque por $a$ y $b$, los cuatro vectores $a,b,e_3,e_4$ tendrían sus dos primeras componentes iguales. Todas sus combinaciones cumplirían $x_1=x_2$, así que no generarían $\mathbb R^4$.^[Aula 22, diap. 13, advertencia.]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
  - steinitz
---
> [!note] Pregunta
> Si un espacio vectorial $V$ está generado por 5 vectores, ¿puede contener un sistema de 6 vectores linealmente independientes? ¿Por qué?
===
> [!important] Respuesta
> No. Por el teorema de Steinitz, si un sistema de $n$ vectores genera $V$ y otro sistema de $p$ vectores de $V$ es linealmente independiente, necesariamente
>
> $$p\leq n.$$
>
> Como $6>5$, cualquier sistema de 6 vectores de $V$ será linealmente dependiente.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
  - steinitz
---
> [!note] Pregunta
> Tenemos un sistema de $n$ vectores que genera $V$ y otro sistema de $p$ vectores linealmente independientes de $V$.
>
> ¿Qué dos afirmaciones garantiza el teorema de Steinitz?
===
> [!important] Respuesta
> 1. **Cota:** el número de vectores independientes no supera al número de generadores:
>
> $$p\leq n.$$
>
> 2. **Intercambio:** podemos sustituir $p$ de los generadores originales por los $p$ vectores independientes y seguir generando todo $V$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
  - steinitz
---
> [!note] Pregunta
> En la demostración del teorema de Steinitz, ¿por qué podemos incorporar un nuevo vector independiente sustituyendo siempre uno de los generadores originales, sin retirar los vectores independientes que ya hemos incorporado?
===
> [!important] Respuesta
> Porque el nuevo vector no puede ser combinación lineal únicamente de los vectores independientes que ya hemos incorporado.
>
> Si lo fuese, el sistema de vectores independientes sería linealmente dependiente.
>
> Por tanto, al expresarlo como combinación lineal del sistema generador actual, al menos uno de los generadores originales debe tener un coeficiente no nulo.
>
> Podemos sustituir ese generador aplicando la propiedad de sustitución, sin modificar el subespacio generado.
```

### Todas las bases tienen el mismo número de vectores

#### Corolario

> [!corolario] Igual número de vectores en todas las bases
> Si $V$ es un espacio vectorial [[#Existencia de una base finita|finitamente generado]], cualesquiera dos bases de $V$ tienen el mismo número de vectores.^[Aula 22, diap. 14, corolario.]

#### Demostración

> [!demostracion] Comparar las dos bases con la cota de Steinitz
> 1. Si $V=\{0_V\}$, su única base es la [[#La base del espacio nulo|lista vacía]].
> 2. Supongamos ahora que $V\ne\{0_V\}$. Si $V$ admite $r$ generadores, toda lista independiente tiene a lo sumo $r$ vectores por [[#Teorema de Steinitz|Steinitz]]. Una base con más de $r$ elementos contendría una lista independiente de $r+1$ vectores. Por eso toda base es finita.^[Aula 22, diap. 14, demostración. La finitud se explicita mediante la observación de la diap. 11.]
>
> Sean $B=(u_1,\ldots,u_n)$ y $C=(v_1,\ldots,v_p)$ dos bases. Aplicamos la cota a cada una usando la otra como lista generadora.
>
> $$
> \begin{aligned}
> C\text{ independiente},\quad V=\langle B\rangle &\Longrightarrow p\le n,\\
> B\text{ independiente},\quad V=\langle C\rangle &\Longrightarrow n\le p.
> \end{aligned}
> $$
>
> Por tanto, $n=p$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Por qué dos bases finitas del mismo espacio tienen igual número de vectores?
===
> [!important] Respuesta
> La cota entre independencia y generación da $|B|\le|C|$ y, al intercambiar ambas bases, $|C|\le|B|$.
```

### Definición de dimensión

> [!definicion] Dimensión
> Sea $V$ un espacio vectorial [[#Existencia de una base finita|finitamente generado]] sobre $K$. Su **dimensión sobre $K$**, escrita $\dim_K V$, es el número de vectores de cualquiera de sus bases.^[Aula 22, diap. 15, definición.]
>
> $$
> \boxed{\dim_K V=n\qquad\text{si }(v_1,\ldots,v_n)\text{ es una base de }V.}
> $$

La [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|dimensión]] se calcula sobre el cuerpo $K$. El [[#Todas las bases tienen el mismo número de vectores|corolario anterior]] garantiza que el número es el mismo al elegir otra base sobre ese cuerpo. La [[#La base del espacio nulo|base del espacio nulo]] tiene cero vectores, así que $\dim_K\{0_V\}=0$.^[Aula 22, diap. 15, primer ejemplo.]

Si el espacio no admite ninguna base finita, se dice que tiene **dimensión infinita**. Es lo que sucede con [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Generar espacios de polinomios|el espacio de todos los polinomios]] $K[x]$, porque ninguna lista finita lo genera.^[Aula 19, diap. 14, caso real. El argumento por grado máximo se aplica sobre cualquier [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#La importancia del cuerpo de escalares|cuerpo]].]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Qué es la dimensión de un espacio vectorial finito-dimensional?
===
> [!important] Respuesta
> El número de vectores de cualquiera de sus bases. El teorema de igualdad de longitudes garantiza que está bien definida.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Qué dimensión tiene el espacio nulo $\{0_V\}$?
===
> [!important] Respuesta
> Dimensión cero, porque su base es la lista vacía y contiene cero vectores.
```

### Dimensiones de los espacios habituales

Para calcular la dimensión de un espacio vectorial basta con encontrar una base y contar los vectores que la forman. En los espacios que hemos estudiado hasta ahora, podemos utilizar sus [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Dimensiones que se calculan describiendo la forma general|bases canónicas]].^[Aula 22, diap. 15, ejemplos.]

| Espacio vectorial sobre $K$ | Base canónica | Dimensión |
| --- | --- | --- |
| $K^n$ | $(e_1,\ldots,e_n)$ | $n$ |
| $P_d(K)$ | $(1,x,\ldots,x^d)$ | $d+1$ |
| $M_{m\times n}(K)$ | $(E_{11},E_{12},\ldots,E_{mn})$ | $mn$ |

Veamos por qué estos sistemas constituyen una base de sus respectivos espacios y, por tanto, nos permiten determinar su dimensión.

#### Dimensión de $K^n$

Los [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistemas generadores de $K^n$|vectores de la base canónica]] de $K^n$ son

$$
\begin{aligned}
e_1&=(1,0,\ldots,0),\\
e_2&=(0,1,\ldots,0),\\
&\ \vdots\\
e_n&=(0,0,\ldots,1).
\end{aligned}
$$

Cualquier vector $v=(a_1,\ldots,a_n)\in K^n$ puede expresarse como

$$
v=a_1e_1+\cdots+a_ne_n.
$$

Además, para que esta combinación lineal produzca el vector nulo, necesariamente todos sus coeficientes deben ser cero:

$$
\sum_{i=1}^{n}a_ie_i=0_{K^n}
\iff
a_1=\cdots=a_n=0_K.
$$

El sistema genera $K^n$ y es linealmente independiente. Como está formado por $n$ vectores,

$$
\boxed{\dim_K K^n=n}.
$$

#### Dimensión del espacio de polinomios $P_d(K)$

Consideremos el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Polinomios de grado acotado|espacio de polinomios]] con coeficientes en $K$ de grado menor o igual que $d$, incluido el polinomio cero:

$$
P_d(K)=\langle 1,x,x^2,\ldots,x^d\rangle.
$$

Cuando $K=\mathbb R$, también podemos denotar este espacio por $\mathbb R_d[x]$.

Cualquier polinomio $p(x)\in P_d(K)$ puede expresarse como

$$
p(x)=a_0+a_1x+\cdots+a_dx^d.
$$

Por igualdad de polinomios, para que esta expresión sea igual al polinomio nulo deben anularse todos sus coeficientes:

$$
\sum_{j=0}^{d}a_jx^j=0
\iff
a_0=a_1=\cdots=a_d=0_K.
$$

Por tanto, el sistema $(1,x,x^2,\ldots,x^d)$ es una base de $P_d(K)$.

Como contiene $d+1$ elementos,

$$
\boxed{\dim_K P_d(K)=d+1}.
$$

> [!important] El grado y la dimensión no coinciden
> Un polinomio de grado menor o igual que $d$ tiene $d+1$ posiciones para sus coeficientes, desde el término constante $a_0$ hasta el término de grado $d$.
>
> Por ejemplo,
>
> $$
> \mathbb R_3[x]=\langle1,x,x^2,x^3\rangle.
> $$
>
> Aunque el grado máximo de sus polinomios es tres, la dimensión del espacio es cuatro.

#### Dimensión del espacio de matrices $M_{m\times n}(K)$

Denotamos por $E_{ij}$ la matriz de tamaño $m\times n$ cuya entrada en la posición $(i,j)$ es $1_K$ y cuyas restantes entradas son cero.

Estas matrices desempeñan en $M_{m\times n}(K)$ el mismo papel que los [[#Dimensión de $K^n$|vectores de la base canónica]] en $K^n$: cada una permite representar una posición concreta de la matriz.^[Aula 21, diap. 15, ejemplo con matrices de tamaño 3\times2; aquí se generaliza a m\times n.]

Cualquier matriz $A=[a_{ij}]\in M_{m\times n}(K)$ puede expresarse como

$$
A=\sum_{i=1}^{m}\sum_{j=1}^{n}a_{ij}E_{ij}.
$$

Por [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/00 Prefacio#2. Criterio de igualdad de matrices|igualdad de matrices]], esta combinación lineal solo puede producir la [[Matemáticas/Álgebra lineal/Matriz nula#Definición y notación|matriz nula]] si todos sus coeficientes son cero:

$$
\sum_{i=1}^{m}\sum_{j=1}^{n}a_{ij}E_{ij}=0_{m\times n}
\iff
a_{ij}=0_K,\quad\forall i,j.
$$

Las matrices $E_{ij}$ forman, por tanto, una base de $M_{m\times n}(K)$. Como tenemos una matriz de la base por cada una de las $mn$ entradas,

$$
\boxed{\dim_K M_{m\times n}(K)=mn}.
$$

> [!ejemplo] Base canónica de $M_{2\times2}(\mathbb R)$
> Consideremos las matrices
>
> $$
> \begin{aligned}
> E_{11}&=\begin{pmatrix}1&0\\0&0\end{pmatrix},&
> E_{12}&=\begin{pmatrix}0&1\\0&0\end{pmatrix},\\[8pt]
> E_{21}&=\begin{pmatrix}0&0\\1&0\end{pmatrix},&
> E_{22}&=\begin{pmatrix}0&0\\0&1\end{pmatrix}.
> \end{aligned}
> $$
>
> Cualquier matriz de este espacio puede escribirse como
>
> $$
> \begin{pmatrix}
> a&b\\
> c&d
> \end{pmatrix}
> =aE_{11}+bE_{12}+cE_{21}+dE_{22}.
> $$
>
> Necesitamos cuatro matrices en la base, una por cada entrada de la matriz.
>
> $$
> \boxed{\dim_{\mathbb R}M_{2\times2}(\mathbb R)=4}.
> $$

#### Dimensión de los espacios complejos sobre $\mathbb R$ y $\mathbb C$

Ya hemos visto que la dimensión de un espacio vectorial [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#El cuerpo forma parte de la estructura|depende del cuerpo de escalares]] sobre el que se define. Podemos observar esta diferencia al considerar $\mathbb C^n$ como espacio vectorial sobre $\mathbb C$ y sobre $\mathbb R$.^[Aula 19, diap. 13, ejemplos sobre \mathbb C^2. El recuento se extiende aquí a \mathbb C^n.]

**Considerando $\mathbb C^n$ sobre $\mathbb C$.**

Cualquier vector $z=(z_1,\ldots,z_n)\in\mathbb C^n$ puede expresarse mediante los vectores de la base canónica:

$$
z=z_1e_1+\cdots+z_ne_n,
\qquad z_i\in\mathbb C.
$$

Como podemos utilizar números complejos como escalares, la base canónica contiene $n$ vectores.

$$
\boxed{\dim_{\mathbb C}\mathbb C^n=n}.
$$

**Considerando $\mathbb C^n$ sobre $\mathbb R$.**

Ahora solo podemos utilizar números reales como escalares. Para expresar cada componente compleja $z_j$, necesitamos separar [[Matemáticas/Sistemas numéricos/Números complejos#🧱 Definición axiomática mediante pares|su parte real de su parte imaginaria]]:

$$
z_j=a_j+ib_j,\qquad a_j,b_j\in\mathbb R.
$$

Por tanto,

$$
\begin{aligned}
z
&=\sum_{j=1}^{n}(a_j+ib_j)e_j\\[4pt]
&=\sum_{j=1}^{n}\big(a_je_j+b_j(ie_j)\big).
\end{aligned}
$$

De esta forma obtenemos la base real

$$
B=(e_1,ie_1,e_2,ie_2,\ldots,e_n,ie_n).
$$

La independencia lineal de este sistema se deduce de que un número complejo es cero si y solo si tanto su parte real como su parte imaginaria son cero.

Tenemos ahora dos vectores de la base por cada componente compleja, de modo que

$$
\boxed{\dim_{\mathbb R}\mathbb C^n=2n}.
$$

> [!idea] Un mismo conjunto, distintas dimensiones
> Los elementos de $\mathbb C^n$ son los mismos en ambos casos. Lo que cambia es el cuerpo de escalares y, con ello, los coeficientes que podemos utilizar para formar combinaciones lineales.
>
> $$
> \boxed{
> \begin{aligned}
> \dim_{\mathbb C}\mathbb C^n&=n,\\
> \dim_{\mathbb R}\mathbb C^n&=2n.
> \end{aligned}
> }
> $$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Cuáles son las dimensiones de $K^n$, $P_d(K)$ y $M_{m\times n}(K)$ sobre $K$?
===
> [!important] Respuesta
> $n$, $d+1$ y $mn$, respectivamente, contando sus bases canónicas.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Cómo se obtiene la dimensión real de $\mathbb C^n$?
===
> [!important] Respuesta
> Con la base real $(e_1,ie_1,\ldots,e_n,ie_n)$: cada componente compleja aporta dos coeficientes reales únicos, luego la dimensión es $2n$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Cuál es una base de $P_d(K)$ y cuántos vectores tiene?
===
> [!important] Respuesta
> $(1,x,\ldots,x^d)$, de longitud $d+1$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Por qué $M_{m\times n}(K)$ tiene dimensión $mn$?
===
> [!important] Respuesta
> Las matrices $E_{ij}$, con un uno en una posición y ceros en el resto, forman una base de $mn$ elementos.
```

### Calcular la dimensión de un subespacio generado

> [!ejemplo] Tres generadores para un subespacio de dimensión dos
> Sea $F$ el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Subespacio vectorial|subespacio]] de $\mathbb R^4$ generado por los vectores:^[Aula 22, diap. 16, ejemplo.]
>
> - $u=(1,1,0,0)$.
> - $w=(1,3,0,2)$.
> - $v=(1,0,0,-1)$.
>
> $$
> F=\langle u,w,v\rangle.
> $$
>
> Para calcular la dimensión de $F$, necesitamos [[#Extraer una base de generadores|encontrar una base]]. Ya disponemos de un sistema generador, por lo que debemos estudiar la independencia lineal de sus vectores.
>
> **1. Eliminación de generadores redundantes.**
>
> Observamos que $w$ puede expresarse como combinación lineal de $u$ y $v$:
>
> $$
> \begin{aligned}
> 3u-2v
> &=3(1,1,0,0)-2(1,0,0,-1)\\
> &=(3,3,0,0)+(-2,0,0,2)\\
> &=(1,3,0,2)\\
> &=w.
> \end{aligned}
> $$
>
> Podemos, por tanto, [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|retirar]] $w$ sin modificar el subespacio generado:
>
> $$
> F=\langle u,v\rangle.
> $$
>
> **2. Comprobación de la independencia lineal.**
>
> Para determinar si $(u,v)$ es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|linealmente independiente]], planteamos
>
> $$
> \alpha u+\beta v=0_{\mathbb R^4}.
> $$
>
> Sustituyendo los vectores:
>
> $$
> \begin{aligned}
> \alpha(1,1,0,0)+\beta(1,0,0,-1)
> &=(0,0,0,0)\\
> (\alpha+\beta,\alpha,0,-\beta)
> &=(0,0,0,0).
> \end{aligned}
> $$
>
> Por igualdad de componentes, obtenemos
>
> $$
> \begin{cases}
> \alpha+\beta=0,\\
> \alpha=0,\\
> -\beta=0.
> \end{cases}
> \qquad\Longrightarrow\qquad
> \boxed{\alpha=\beta=0}.
> $$
>
> Como la única [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#La solución trivial|solución es la trivial]], los vectores $u$ y $v$ son linealmente independientes.
>
> **3. Obtención de la dimensión.**
>
> El sistema $(u,v)$ genera $F$ y es linealmente independiente. Por tanto, hemos encontrado una base de $F$ formada por dos vectores:
>
> $$
> B_F=((1,1,0,0),(1,0,0,-1)).
> $$
>
> En consecuencia,
>
> $$
> \boxed{\dim_{\mathbb R}F=2}.
> $$

Aunque inicialmente teníamos tres generadores y todos ellos pertenecían a $\mathbb R^4$, la dimensión de $F$ es dos. La dimensión de un subespacio viene determinada por el número de vectores de su base, no por el número de generadores con los que lo hemos definido ni por la dimensión del espacio que lo contiene.

### Cuántos vectores hacen falta

Una vez conocida la dimensión de un espacio vectorial, podemos descartar determinados sistemas como independientes o como generadores sin necesidad de realizar ningún cálculo. Estos resultados son consecuencias directas del [[#Teorema de Steinitz|teorema de Steinitz]].

#### Propiedad

> [!proposicion] Independencia y generación en espacios de dimensión finita
> Sea $V$ un espacio vectorial sobre $K$, con $\dim_K V=n$, y sea $(v_1,\ldots,v_p)$ un sistema de vectores de $V$. Se cumplen las siguientes propiedades:^[Aula 22, diap. 17, proposición.]
>
> **1. Un sistema linealmente independiente contiene, como máximo, $n$ vectores.**
>
> $$
> (v_1,\ldots,v_p)\text{ es LI}
> \implies p\leq n.
> $$
>
> **2. Cualquier sistema con más de $n$ vectores es linealmente dependiente.**
>
> $$
> p>n
> \implies(v_1,\ldots,v_p)\text{ es LD}.
> $$
>
> **3. Un sistema generador de $V$ contiene, como mínimo, $n$ vectores.**
>
> $$
> V=\langle v_1,\ldots,v_p\rangle
> \implies p\geq n.
> $$
>
> **4. Un sistema con menos de $n$ vectores no puede generar todo $V$.**
>
> El subespacio que genera estará estrictamente contenido en $V$:
>
> $$
> p<n
> \implies\langle v_1,\ldots,v_p\rangle\subsetneq V.
> $$

#### Demostración

> [!demostracion] Aplicación del teorema de Steinitz
> Como $\dim_K V=n$, sabemos que existe una base
>
> $$
> B=(b_1,\ldots,b_n).
> $$
>
> Utilizaremos esta base para comparar el número de vectores de cualquier sistema de $V$ con su dimensión.^[Aula 22, diap. 17, demostración.]
>
> **Demostración de (1).**
>
> Supongamos que $(v_1,\ldots,v_p)$ es linealmente independiente.
>
> Tenemos entonces:
>
> - Un sistema de $p$ vectores linealmente independientes: $(v_1,\ldots,v_p)$.
> - Un sistema de $n$ vectores que genera $V$: la base $B$.
>
> Por el teorema de Steinitz, el número de vectores independientes no puede superar al número de generadores:
>
> $$
> \boxed{p\leq n}.
> $$
>
> **Demostración de (2).**
>
> Basta con aplicar la contraposición lógica de la primera propiedad:
>
> $$
> \begin{aligned}
> (v_1,\ldots,v_p)\text{ es LI}
> &\implies p\leq n,\\[6pt]
> p>n
> &\implies(v_1,\ldots,v_p)\text{ es LD}.
> \end{aligned}
> $$
>
> **Demostración de (3).**
>
> Supongamos ahora que $(v_1,\ldots,v_p)$ genera todo $V$.
>
> En esta ocasión tenemos:
>
> - Un sistema de $n$ vectores linealmente independientes: la base $B$.
> - Un sistema de $p$ vectores que genera $V$: $(v_1,\ldots,v_p)$.
>
> Aplicando nuevamente el teorema de Steinitz,
>
> $$
> \boxed{n\leq p}.
> $$
>
> **Demostración de (4).**
>
> Aplicamos la contraposición lógica de la tercera propiedad:
>
> $$
> \begin{aligned}
> V=\langle v_1,\ldots,v_p\rangle
> &\implies p\geq n,\\[6pt]
> p<n
> &\implies V\neq\langle v_1,\ldots,v_p\rangle.
> \end{aligned}
> $$
>
> Como todos los vectores del sistema pertenecen a $V$, el subespacio que generan está contenido en $V$. Al haber descartado la igualdad, concluimos que
>
> $$
> \boxed{\langle v_1,\ldots,v_p\rangle\subsetneq V}.
> $$

#### Qué podemos deducir contando vectores

Si conocemos la [[#Definición de dimensión|dimensión]] $n$ de un espacio vectorial $V$, podemos obtener las siguientes conclusiones sobre un sistema de $p$ vectores:

| Número de vectores | Independencia lineal | Generación de $V$ |
| --- | --- | --- |
| $p<n$ | Puede ser LI o LD | Imposible |
| $p=n$ | Puede ser LI o LD | Posible |
| $p>n$ | Necesariamente LD | Posible |

> [!advertencia] El número de vectores no es suficiente para garantizar independencia o generación
> Que un sistema contenga menos de $n$ vectores no significa que sea linealmente independiente. Del mismo modo, que contenga más de $n$ vectores no significa que genere todo el espacio.
>
> Estas propiedades nos permiten descartar posibilidades, pero no garantizan por sí solas la independencia lineal ni la generación.

#### Ejemplos

> [!ejemplo] Cuatro vectores en $\mathbb R^3$
> Consideremos el sistema formado por los siguientes vectores:^[Aula 22, diap. 18, ejemplos.]
>
> - $v_1=(2,-3,8)$.
> - $v_2=(7,5,-9)$.
> - $v_3=(11,2,1)$.
> - $v_4=(5,-5,-4)$.
>
> Sabemos que
>
> $$
> \dim_{\mathbb R}\mathbb R^3=3.
> $$
>
> Como tenemos cuatro vectores en un espacio de dimensión tres,
>
> $$
> 4>3\implies(v_1,v_2,v_3,v_4)\text{ es LD}.
> $$
>
> No necesitamos construir una matriz ni resolver un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Un sistema homogéneo|sistema homogéneo]]. La dimensión de $\mathbb R^3$ es suficiente para concluir que los cuatro vectores son linealmente dependientes.

> [!ejemplo] Dos generadores en $\mathbb R^3$
> Consideremos ahora el subespacio
>
> $$
> F=\langle(3,-10,5),(7,9,-3)\rangle.
> $$
>
> Tenemos un sistema formado por dos vectores en un espacio de dimensión tres. Como
>
> $$
> 2<3,
> $$
>
> estos vectores [[#Cuántos vectores hacen falta|no pueden generar todo]] $\mathbb R^3$. Por tanto,
>
> $$
> \boxed{F\subsetneq\mathbb R^3}.
> $$
>
> Para llegar a esta conclusión tampoco necesitamos estudiar la independencia lineal de los dos generadores.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Si conocemos un sistema generador de un subespacio $F$, ¿cómo podemos calcular su dimensión?
===
> [!important] Respuesta
> 1. Eliminamos los generadores redundantes, es decir, aquellos que pueden expresarse como combinación lineal de los restantes.
> 2. Comprobamos que el sistema resultante es linealmente independiente.
> 3. Contamos los vectores de la base obtenida.
>
> Si la base contiene $r$ vectores, entonces
>
> $$\dim_K F=r.$$
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Pueden existir cinco vectores linealmente independientes en un espacio vectorial de dimensión cuatro? ¿Por qué?
===
> [!important] Respuesta
> No. Una base del espacio contiene cuatro vectores y genera todo el espacio.
>
> Por el teorema de Steinitz, ningún sistema linealmente independiente puede contener más vectores que un sistema generador.
>
> Como $5>4$, los cinco vectores son necesariamente linealmente dependientes.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Pueden tres vectores generar todo un espacio vectorial de dimensión cinco? ¿Por qué?
===
> [!important] Respuesta
> No. Una base del espacio contiene cinco vectores linealmente independientes.
>
> Por el teorema de Steinitz, cualquier sistema que genere todo el espacio debe contener, como mínimo, cinco vectores.
>
> Tres vectores solo pueden generar un subespacio propio de dicho espacio.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> En un espacio vectorial de dimensión $n$, ¿qué podemos deducir de un sistema de $p$ vectores únicamente contando sus elementos?
===
> [!important] Respuesta
> - Si $p<n$, el sistema no puede generar todo el espacio.
> - Si $p>n$, el sistema es necesariamente linealmente dependiente.
> - Si $p=n$, el número de vectores por sí solo no garantiza que el sistema sea una base.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Es necesariamente linealmente independiente un sistema de dos vectores de $\mathbb R^3$?
===
> [!important] Respuesta
> No. Tener menos vectores que la dimensión del espacio permite que sean independientes, pero no lo garantiza.
>
> Por ejemplo,
>
> $$v_1=(1,0,0),\qquad v_2=(2,0,0).$$
>
> Son linealmente dependientes porque $v_2=2v_1$.
>
> Lo único que podemos asegurar contando los vectores es que no generan todo $\mathbb R^3$.
```

#### Una base de $\mathbb R^3$ mediante eliminación de Gauss

> [!ejemplo] Tres vectores y tres pivotes
> Consideremos los siguientes vectores de $\mathbb R^3$:^[Aula 23, 1.ª parte, diap. 2, ejemplo.]
>
> - $v_1=(1,2,-3)$.
> - $v_2=(2,2,2)$.
> - $v_3=(-2,-3,9)$.
>
> Sabemos que $\dim_{\mathbb R}\mathbb R^3=3$. Como disponemos de exactamente tres vectores, [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|basta con demostrar que son linealmente independientes]] para concluir que forman una base de $\mathbb R^3$.
>
> Disponemos los vectores como columnas de una matriz $A$ y aplicamos la [[Matemáticas/Álgebra lineal/Eliminación de Gauss#Algoritmo y equivalencia|eliminación de Gauss]]:
>
> $$
> \begin{aligned}
> A&=\begin{pmatrix}
> 1&2&-2\\
> 2&2&-3\\
> -3&2&9
> \end{pmatrix}\\[8pt]
> &\xrightarrow{L_2\leftarrow L_2-2L_1}
> \begin{pmatrix}
> 1&2&-2\\
> 0&-2&1\\
> -3&2&9
> \end{pmatrix}\\[8pt]
> &\xrightarrow{L_3\leftarrow L_3+3L_1}
> \begin{pmatrix}
> 1&2&-2\\
> 0&-2&1\\
> 0&8&3
> \end{pmatrix}\\[8pt]
> &\xrightarrow{L_3\leftarrow L_3+4L_2}
> \begin{pmatrix}
> 1&2&-2\\
> 0&-2&1\\
> 0&0&7
> \end{pmatrix}.
> \end{aligned}
> $$
>
> La [[Matemáticas/Álgebra lineal/Forma escalonada#Definición por pivotes|matriz escalonada]] tiene tres pivotes, por lo que
>
> $$
> r(A)=3.
> $$
>
> Como el [[Matemáticas/Álgebra lineal/Rango de una matriz#Definición operativa y significado|rango]] coincide con el número de columnas, [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Decidir con una matriz|los vectores son linealmente independientes]].
>
> Tenemos, por tanto, un sistema de tres vectores linealmente independientes en un espacio de dimensión tres:
>
> $$
> \boxed{B=(v_1,v_2,v_3)\text{ es una base de }\mathbb R^3}.
> $$

Observa que no hemos necesitado comprobar explícitamente que cualquier vector de $\mathbb R^3$ puede expresarse como combinación lineal de $v_1$, $v_2$ y $v_3$. Una vez conocida la dimensión del espacio, la independencia lineal de tres vectores es suficiente para garantizar que generan todo $\mathbb R^3$.

### Independencia al transformar un sistema de vectores

Anteriormente vimos que podemos realizar [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|tres transformaciones elementales]] sobre un sistema de generadores sin modificar el subespacio generado:

- Intercambiar dos vectores.
- Multiplicar un vector por un escalar distinto de cero.
- Sustituir un vector por su suma con un múltiplo de otro.

Estas transformaciones no solo conservan el subespacio generado, sino también la independencia o dependencia lineal de sus vectores.

#### Propiedad

> [!proposicion] Conservación de la independencia lineal mediante transformaciones elementales
> Sea $V$ un espacio vectorial sobre $K$ y sean
>
> $$
> S=(v_1,\ldots,v_p),\qquad S'=(w_1,\ldots,w_p)
> $$
>
> dos sistemas de vectores de $V$, donde $S'$ se obtiene de $S$ mediante transformaciones elementales.
>
> Entonces, el sistema transformado es linealmente independiente si y solo si el sistema original también lo es.^[Aula 23, 1.ª parte, diap. 3, observación y proposición.]
>
> $$
> \boxed{S\text{ es LI}\iff S'\text{ es LI}}
> $$

#### Demostración

> [!demostracion] Conservación del subespacio generado y de la independencia lineal
> Supongamos que el sistema original
>
> $$
> S=(v_1,\ldots,v_p)
> $$
>
> es linealmente independiente y consideremos el subespacio que genera:
>
> $$
> F=\langle v_1,\ldots,v_p\rangle.
> $$
>
> Por definición, $S$ genera $F$. Como además es linealmente independiente, [[#Base|constituye una base]] de $F$. Por tanto,
>
> $$
> \dim_K F=p.
> $$
>
> Aplicamos ahora una transformación elemental sobre los vectores de $S$ y obtenemos un nuevo sistema
>
> $$
> S'=(w_1,\ldots,w_p).
> $$
>
> Sabemos que las transformaciones elementales conservan el subespacio generado:
>
> $$
> F=\langle v_1,\ldots,v_p\rangle
> =\langle w_1,\ldots,w_p\rangle.
> $$
>
> Además, ninguna de estas transformaciones añade ni elimina vectores. El sistema $S'$ sigue estando formado por $p$ vectores.
>
> Tenemos, por tanto, un sistema de $p$ generadores de un espacio de dimensión $p$. Por el [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|criterio de bases en dimensión finita]], $S'$ es una base de $F$ y, en particular, es linealmente independiente.
>
> La implicación recíproca se demuestra del mismo modo, aplicando las transformaciones elementales inversas.

> [!idea] Qué conservan las transformaciones elementales
> Al transformar elementalmente un sistema de vectores, podemos modificar los vectores que lo componen, pero conservamos:
>
> - El subespacio generado.
> - El número de vectores del sistema.
> - Su independencia o dependencia lineal.
>
> En consecuencia, toda transformación elemental de una base da lugar a otra base del mismo espacio vectorial.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Tenemos un sistema linealmente independiente $(v_1,v_2,v_3)$. Si sustituimos $v_2$ por $v_2+3v_1$, ¿por qué el nuevo sistema sigue siendo linealmente independiente?
===
> [!important] Respuesta
> El sistema original es una base del subespacio que genera:
>
> $$F=\langle v_1,v_2,v_3\rangle.$$
>
> Por tanto, $\dim_K F=3$.
>
> La transformación elemental conserva tanto el subespacio generado como el número de vectores:
>
> $$F=\langle v_1,v_2+3v_1,v_3\rangle.$$
>
> El nuevo sistema contiene tres vectores que generan un espacio de dimensión tres. Por tanto, también es una base de $F$ y sus vectores son linealmente independientes.
```

### Completar un sistema linealmente independiente

Hasta ahora hemos aprendido a [[#Extraer una base de generadores|construir una base]] partiendo de un sistema generador y eliminando los vectores redundantes hasta conseguir que sea linealmente independiente.

Podemos proceder también en sentido contrario: partir de un sistema que ya es linealmente independiente, pero que todavía no genera todo el espacio, e incorporar los vectores necesarios para convertirlo en una base.

#### Teorema de completamiento

> [!teorema] Completamiento de un sistema linealmente independiente
> Sea $V$ un espacio vectorial finitamente generado sobre $K$. Todo sistema linealmente independiente de vectores de $V$ puede completarse hasta formar una base de $V$.^[Primera parte del Aula 23, diap. 4, teorema. Allí se demuestra mediante el intercambio de Steinitz.]
>
> Si $(v_1,\ldots,v_p)$ es linealmente independiente y $\dim_K V=n$, existen $n-p$ vectores adicionales de $V$ tales que
>
> $$
> \boxed{
> B=(v_1,\ldots,v_p,w_1,\ldots,w_{n-p})
> }
> $$
>
> es una base de $V$.

#### Demostración

> [!demostracion] Aplicación del teorema de Steinitz
> Como $V$ es finitamente generado, [[#Existencia de una base finita|admite una base finita]]
>
> $$
> C=(u_1,\ldots,u_n).
> $$
>
> Consideremos ahora un sistema linealmente independiente de $V$:
>
> $$
> S=(v_1,\ldots,v_p).
> $$
>
> Tenemos:
>
> - Un sistema de $n$ vectores que genera todo $V$: la base $C$.
> - Un sistema de $p$ vectores linealmente independientes: $S$.
>
> Podemos aplicar el [[#Teorema de Steinitz|teorema de Steinitz]], que nos garantiza que
>
> $$
> p\leq n.
> $$
>
> Además, podemos sustituir $p$ vectores de la base $C$ por los vectores $v_1,\ldots,v_p$ sin modificar el espacio generado.
>
> Denotemos por $w_1,\ldots,w_{n-p}$ los vectores de la base original que conservamos. El sistema resultante es
>
> $$
> B=(v_1,\ldots,v_p,w_1,\ldots,w_{n-p}).
> $$
>
> Por el teorema de Steinitz, este sistema sigue generando todo $V$:
>
> $$
> V=\langle v_1,\ldots,v_p,w_1,\ldots,w_{n-p}\rangle.
> $$
>
> Además, contiene exactamente
>
> $$
> p+(n-p)=n
> $$
>
> vectores.
>
> Como tenemos un sistema de $n$ generadores de un espacio de dimensión $n$, [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|necesariamente constituye una base]] de $V$.
>
> Hemos construido una base que contiene todos los vectores del sistema linealmente independiente original.

#### Cómo completar una base en la práctica

Para completar un sistema linealmente independiente, debemos incorporar vectores que [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#5. Añadir un vector que introduce dependencia lineal|no puedan expresarse como combinación lineal]] de los que ya tenemos.

Si $(v_1,\ldots,v_p)$ es linealmente independiente, sabemos que

$$
(v_1,\ldots,v_p,w)\text{ es LI}
\iff
w\notin\langle v_1,\ldots,v_p\rangle.
$$

Podemos partir de un sistema generador finito de $V$ y examinar sus vectores uno a uno:

1. Si el vector pertenece al subespacio que ya generamos, lo descartamos.
2. Si no pertenece a dicho subespacio, lo incorporamos al sistema.

Cada incorporación conserva la independencia lineal y amplía el subespacio generado. Cuando todos los generadores de $V$ pertenecen al subespacio construido, hemos obtenido una base.[^construccion]

Si conocemos previamente la dimensión $n$ de $V$, podemos detenernos en cuanto hayamos obtenido $n$ vectores linealmente independientes.

#### Ejemplo

> [!ejemplo] Completar un vector hasta formar una base de $\mathbb R^3$
> Partimos del vector
>
> $$
> u_1=(1,1,0).
> $$
>
> Como $u_1\neq0_{\mathbb R^3}$, el sistema $(u_1)$ es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#La lista de un vector no nulo|linealmente independiente]].
>
> Sabemos que $\dim_{\mathbb R}\mathbb R^3=3$, por lo que necesitamos incorporar otros dos vectores sin introducir relaciones de dependencia lineal.
>
> **1. Incorporación del segundo vector.**
>
> Elegimos
>
> $$
> u_2=(0,1,1).
> $$
>
> Para comprobar si podemos incorporarlo, estudiamos si existe algún escalar $\alpha\in\mathbb R$ tal que
>
> $$
> \begin{aligned}
> u_2&=\alpha u_1\\
> (0,1,1)&=(\alpha,\alpha,0).
> \end{aligned}
> $$
>
> La igualdad es imposible, pues las terceras componentes son distintas. Por tanto,
>
> $$
> u_2\notin\langle u_1\rangle.
> $$
>
> El sistema $(u_1,u_2)$ sigue siendo linealmente independiente.
>
> **2. Incorporación del tercer vector.**
>
> Elegimos ahora
>
> $$
> u_3=(1,0,0).
> $$
>
> Debemos comprobar que $u_3$ no puede expresarse como combinación lineal de $u_1$ y $u_2$.
>
> Planteamos
>
> $$
> \begin{aligned}
> u_3&=\alpha u_1+\beta u_2\\
> (1,0,0)&=\alpha(1,1,0)+\beta(0,1,1)\\
> &=(\alpha,\alpha+\beta,\beta).
> \end{aligned}
> $$
>
> Por igualdad de componentes,
>
> $$
> \begin{cases}
> \alpha=1,\\
> \alpha+\beta=0,\\
> \beta=0.
> \end{cases}
> $$
>
> La primera y la tercera ecuación nos obligan a tomar $\alpha=1$ y $\beta=0$, pero estos valores no satisfacen la segunda ecuación:
>
> $$
> 1+0\neq0.
> $$
>
> El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/06 Compatibilidad y clasificación de sistemas#Sistema incompatible|sistema es incompatible]]. En consecuencia,
>
> $$
> u_3\notin\langle u_1,u_2\rangle.
> $$
>
> Podemos incorporar $u_3$ sin perder la independencia lineal.
>
> **3. Obtención de la base.**
>
> Hemos obtenido tres vectores linealmente independientes en un espacio de dimensión tres. No necesitamos añadir ningún vector más:
>
> $$
> \boxed{
> B=((1,1,0),(0,1,1),(1,0,0))
> }
> $$
>
> es una base de $\mathbb R^3$.

#### Verificación del resultado

Aunque ya hemos demostrado que el sistema anterior es una base, podemos comprobar explícitamente que genera todo $\mathbb R^3$.

Sea $(x,y,z)\in\mathbb R^3$ un vector arbitrario. Buscamos [[#Columna de coordenadas|sus coordenadas]] respecto de la base construida:

$$
\begin{aligned}
(x,y,z)&=\alpha u_1+\beta u_2+\gamma u_3\\
&=\alpha(1,1,0)+\beta(0,1,1)+\gamma(1,0,0)\\
&=(\alpha+\gamma,\alpha+\beta,\beta).
\end{aligned}
$$

Por igualdad de componentes,

$$
\begin{cases}
\alpha+\gamma=x,\\
\alpha+\beta=y,\\
\beta=z.
\end{cases}
\qquad\Longrightarrow\qquad
\begin{cases}
\alpha=y-z,\\
\beta=z,\\
\gamma=x-y+z.
\end{cases}
$$

Por tanto, cualquier vector de $\mathbb R^3$ admite la expresión

$$
\boxed{
(x,y,z)=(y-z)u_1+zu_2+(x-y+z)u_3
}
$$

También podemos verificar la independencia lineal calculando el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Criterio determinantal|determinante de la matriz]] que tiene estos vectores como columnas:

$$
\det\begin{pmatrix}
1&0&1\\
1&1&0\\
0&1&0
\end{pmatrix}=1\neq0.
$$

### Extracción y completamiento de bases

Los procedimientos de [[#Extraer una base de generadores|extracción]] y [[#Completar un sistema linealmente independiente|completamiento]] parten de situaciones distintas, pero ambos tienen como objetivo construir una base del espacio vectorial.^[Aula 23, 1.ª parte, diap. 5, observación.]

| | Extracción | Completamiento |
| --- | --- | --- |
| Sistema inicial | Sistema generador | Sistema linealmente independiente |
| Propiedad que conservamos | Generación | Independencia lineal |
| Propiedad que buscamos | Independencia lineal | Generación |
| Operación | Eliminar vectores redundantes | Añadir vectores independientes de los anteriores |
| Resultado | Una base de $V$ | Una base de $V$ |

> [!idea] Dos maneras de construir una base
> Si nuestro sistema ya genera todo el espacio, eliminamos los vectores que sobran.
>
> Si nuestro sistema ya es linealmente independiente, añadimos los vectores que faltan.
>
> En ambos casos terminamos con un sistema que genera todo el espacio y es linealmente independiente.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Tenemos dos vectores linealmente independientes de $\mathbb R^5$. ¿Podemos construir una base de $\mathbb R^5$ que contenga ambos? ¿Cuántos vectores debemos añadir?
===
> [!important] Respuesta
> Sí. El teorema de completamiento garantiza que todo sistema linealmente independiente de un espacio vectorial finitamente generado puede ampliarse hasta formar una base.
>
> Como $\dim_{\mathbb R}\mathbb R^5=5$, debemos añadir
>
> $$5-2=3$$
>
> vectores, conservando la independencia lineal en cada incorporación.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Tenemos un sistema linealmente independiente $(v_1,\ldots,v_p)$. ¿Qué condición debe satisfacer un nuevo vector $w$ para que podamos incorporarlo sin perder la independencia lineal?
===
> [!important] Respuesta
> El vector $w$ no debe poder expresarse como combinación lineal de los vectores que ya tenemos:
>
> $$w\notin\langle v_1,\ldots,v_p\rangle.$$
>
> Si perteneciese al subespacio generado, introduciría una relación de dependencia lineal.
>
> Si no pertenece a él, el sistema ampliado $(v_1,\ldots,v_p,w)$ sigue siendo linealmente independiente.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Cómo se demuestra el teorema de completamiento utilizando el teorema de Steinitz?
===
> [!important] Respuesta
> Sea $V$ un espacio de dimensión $n$ y sea $(v_1,\ldots,v_p)$ un sistema linealmente independiente.
>
> Elegimos una base de $V$ formada por $n$ vectores.
>
> Por Steinitz, podemos sustituir $p$ vectores de esa base por $v_1,\ldots,v_p$ sin modificar el espacio generado.
>
> El sistema resultante contiene exactamente $n$ vectores y genera todo $V$. Por tanto, es una base que contiene los $p$ vectores independientes originales.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Cuál es la diferencia entre extraer una base y completar un sistema hasta formar una base?
===
> [!important] Respuesta
> **Extracción:** partimos de un sistema que genera todo el espacio y eliminamos vectores redundantes hasta conseguir que sea linealmente independiente.
>
> **Completamiento:** partimos de un sistema linealmente independiente y añadimos vectores hasta conseguir que genere todo el espacio, sin perder la independencia.
>
> La extracción conserva la generación; el completamiento conserva la independencia lineal.
```

### Dimensión de un subespacio

Sabemos que todo espacio vectorial finitamente generado [[#Existencia de una base finita|admite una base finita]]. Ahora bien, si un espacio vectorial tiene dimensión finita, ¿podemos asegurar que todos sus subespacios también la tienen?

> [!teorema] Dimensión finita de los subespacios
> Sea $V$ un espacio vectorial de dimensión finita sobre $K$. Todo [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Subespacio vectorial|subespacio vectorial]] $F\leq V$ tiene también dimensión finita.^[Aula 23, 1.ª parte, diap. 6, teorema y demostración.]

#### Demostración

> [!demostracion] Construcción de una base finita de $F$
> Sea $\dim_K V=n$. Vamos a construir una base de $F$ incorporando sucesivamente vectores linealmente independientes.
>
> Partimos del [[#La base del espacio nulo|sistema vacío]], que es linealmente independiente y genera el subespacio nulo:
>
> $$
> \langle\varnothing\rangle=\{0_V\}.
> $$
>
> Si este subespacio coincide con $F$, ya hemos encontrado su base. En caso contrario, existe algún vector $u_1\in F$ que no pertenece al subespacio generado por el sistema vacío. Lo incorporamos y obtenemos un sistema linealmente independiente $(u_1)$.
>
> Supongamos que, tras varias incorporaciones, disponemos de un sistema linealmente independiente $(u_1,\ldots,u_k)$ de vectores de $F$.
>
> Si todavía no genera todo $F$, es decir, si
>
> $$
> \langle u_1,\ldots,u_k\rangle\subsetneq F,
> $$
>
> existe necesariamente algún vector
>
> $$
> u_{k+1}\in F\setminus\langle u_1,\ldots,u_k\rangle.
> $$
>
> Podemos incorporarlo [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#5. Añadir un vector que introduce dependencia lineal|sin perder la independencia lineal]].
>
> Como todos los vectores que estamos incorporando pertenecen también a $V$, el [[#Cuántos vectores hacen falta|teorema de Steinitz]] garantiza que nunca podremos tener más de $n$ vectores linealmente independientes:
>
> $$
> k\leq n.
> $$
>
> Por tanto, el proceso debe terminar después de, como máximo, $n$ incorporaciones. Si el sistema resultante no generase todo $F$, todavía podríamos añadir otro vector linealmente independiente, contradiciendo esa cota una vez alcanzados los $n$ vectores.
>
> Obtenemos así un sistema finito que genera $F$ y es linealmente independiente. Es decir, una base finita de $F$.

### Relación entre dimensión e inclusión

#### Propiedad

> [!proposicion] Dimensión de un subespacio vectorial
> Sea $V$ un espacio vectorial de dimensión finita sobre $K$ y sea $F\leq V$. Se cumplen las siguientes propiedades:^[Aula 23, 1.ª parte, diap. 7, proposición y TPC.]
>
> **1. La dimensión de un subespacio no puede superar a la del espacio que lo contiene.**
>
> $$
> \boxed{\dim_K F\leq\dim_K V}
> $$
>
> **2. Si un subespacio tiene la misma dimensión que el espacio que lo contiene, ambos espacios coinciden.**
>
> $$
> \boxed{\dim_K F=\dim_K V\implies F=V}
> $$

#### Demostración

> [!demostracion] Dimensión e inclusión de espacios vectoriales
> Sean
>
> $$
> \dim_K V=n,\qquad \dim_K F=k.
> $$
>
> Consideremos una base de $F$:
>
> $$
> B_F=(u_1,\ldots,u_k).
> $$
>
> **Demostración de (1).**
>
> Los vectores de $B_F$ son linealmente independientes en $F$. Como $F\leq V$, estos mismos vectores pertenecen a $V$ y siguen siendo linealmente independientes en él.
>
> Tenemos, por tanto, un sistema de $k$ vectores linealmente independientes en un espacio de dimensión $n$. Por el [[#Cuántos vectores hacen falta|teorema de Steinitz]],
>
> $$
> k\leq n.
> $$
>
> Es decir,
>
> $$
> \boxed{\dim_K F\leq\dim_K V}.
> $$
>
> **Demostración de (2).**
>
> Supongamos ahora que ambos espacios tienen la misma dimensión:
>
> $$
> \dim_K F=\dim_K V=n.
> $$
>
> La base de $F$ está formada entonces por $n$ vectores linealmente independientes:
>
> $$
> B_F=(u_1,\ldots,u_n).
> $$
>
> Pero sabemos que cualquier sistema de $n$ vectores linealmente independientes de un espacio de dimensión $n$ [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|constituye una base de dicho espacio]].
>
> Por tanto, $B_F$ es también una base de $V$. Como una misma base genera ambos espacios,
>
> $$
> F=\langle u_1,\ldots,u_n\rangle=V.
> $$

> [!idea] Dimensión de un subespacio propio
> Como consecuencia de las dos propiedades anteriores, si $F$ es un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Subespacios nulo y total|subespacio propio]] de un espacio vectorial $V$ de dimensión finita, su dimensión es necesariamente menor:
>
> $$
> \boxed{F\subsetneq V\implies\dim_K F<\dim_K V}
> $$
>
> Dentro de $\mathbb R^3$, por ejemplo, podemos encontrar planos de dimensión dos, rectas de dimensión uno y el subespacio nulo de dimensión cero. El único subespacio de dimensión tres es el propio $\mathbb R^3$.

> [!advertencia] La igualdad de dimensiones no implica por sí sola la igualdad de espacios
> Es fundamental que exista una relación de inclusión entre los espacios que estamos comparando.
>
> Consideremos, por ejemplo, los subespacios de $\mathbb R^2$:
>
> $$
> \begin{aligned}
> F&=\langle(1,0)\rangle,\\
> G&=\langle(0,1)\rangle.
> \end{aligned}
> $$
>
> Ambos tienen dimensión uno, pero son espacios distintos: $F$ es el eje de abscisas y $G$ es el eje de ordenadas.
>
> Por tanto,
>
> $$
> \dim_{\mathbb R}F=\dim_{\mathbb R}G
> \quad\text{pero}\quad F\neq G.
> $$
>
> Si los espacios tienen dimensión finita, necesitamos tanto la inclusión como la igualdad de dimensiones para garantizar que coinciden:
>
> $$
> \boxed{
> F\leq V\ \land\ \dim_K F=\dim_K V
> \implies F=V
> }
> $$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Puede un espacio vectorial de dimensión cuatro contener un subespacio de dimensión cinco? ¿Por qué?
===
> [!important] Respuesta
> No. Una base del supuesto subespacio estaría formada por cinco vectores linealmente independientes que pertenecerían también al espacio original.
>
> Esto contradice el teorema de Steinitz, pues un espacio de dimensión cuatro no puede contener más de cuatro vectores linealmente independientes.
>
> En general, si $F\leq V$ y $V$ tiene dimensión finita,
>
> $$\dim_K F\leq\dim_K V.$$
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Sea $F$ un subespacio de un espacio vectorial $V$ de dimensión cinco. Si $\dim_K F=5$, ¿por qué podemos asegurar que $F=V$?
===
> [!important] Respuesta
> Una base de $F$ contiene cinco vectores linealmente independientes.
>
> Como $F$ está contenido en $V$, esos cinco vectores también son linealmente independientes en $V$.
>
> Un sistema de cinco vectores independientes en un espacio de dimensión cinco es necesariamente una base de dicho espacio.
>
> Por tanto, la misma base genera tanto $F$ como $V$, de modo que $F=V$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Si dos espacios vectoriales tienen la misma dimensión finita, ¿podemos concluir que son iguales?
===
> [!important] Respuesta
> No. Necesitamos además que uno esté contenido en el otro.
>
> Por ejemplo, los subespacios
>
> $$F=\langle(1,0)\rangle,\qquad G=\langle(0,1)\rangle$$
>
> tienen ambos dimensión uno, pero representan rectas diferentes de $\mathbb R^2$.
>
> La igualdad está garantizada cuando se cumplen simultáneamente la inclusión y la igualdad de dimensiones:
>
> $$F\leq V\land\dim_K F=\dim_K V\implies F=V.$$
```

> [!recuerda] Condiciones de validez
> Los recuentos de vectores de una base se formulan en dimensión finita. Una base tiene que generar **el espacio declarado**, no sólo el generado de sus propios vectores. Para aplicar el [[Matemáticas/Álgebra lineal/Determinantes|criterio del determinante]], la matriz debe ser cuadrada.

## 📚 Fuentes

### Material base

- **Aula 19 · Combinações lineares.** [diap. 13](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=13) · [diap. 14](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=14).
- **Aula 21 · Independência linear — Base.** [diap. 11](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=11) · [diap. 12](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=12) · [diap. 13](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=13) · [diap. 14](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=14) · [diap. 15](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=15) · [diap. 16](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=16).
- **Aula 22 · Base e dimensão.** [diap. 2](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=2) · [diap. 3](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=3) · [diap. 4](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=4) · [diap. 5](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=5) · [diap. 6](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=6) · [diap. 7](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=7) · [diap. 8](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=8) · [diap. 9](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=9) · [diap. 10](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=10) · [diap. 11](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=11) · [diap. 12](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=12) · [diap. 13](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=13) · [diap. 14](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=14) · [diap. 15](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=15) · [diap. 16](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=16) · [diap. 17](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=17) · [diap. 18](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=18).
- **Continuación de Base e dimensão.** Archivo de la primera parte del Aula 23, con pie «Aula 22» en el PDF. [diap. 2](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=2) · [diap. 3](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=3) · [diap. 4](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=4) · [diap. 5](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=5) · [diap. 6](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=6) · [diap. 7](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=7).

[^construccion]: IST, proposiciones 3.25–3.26 y corolarios 3.27 y 3.29, pp. 47–49: pruebas de incorporación, extracción y extensión. El completamiento se presenta mediante un recorrido de una lista generadora. Aula 22, diapositivas 6–8, y Aula 23, primera parte, diapositiva 4: extracción y completamiento. [Aula 22, diap. 6](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=6) · [Aula 23 (1.ª parte), diap. 4](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=4).

### Contraste académico

- Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §§3.21–3.31 y 3.42–3.44. Bases, dimensión y coordenadas en una base.
- Margalit y Rabinoff, [*Interactive Linear Algebra*, §2.7](https://textbooks.math.gatech.edu/ila/dimension.html). Selección de una base a partir de generadores y cálculo de la dimensión.

[^coordenadas]: IST, argumento de unicidad tras el ejemplo 3.23, p. 46, y definición 3.44, p. 55. Adaptación de notación; ejemplo oblicuo calculado aquí. Aula 22, diapositivas 2–5: representación única y coordenadas. [Aula 22, diap. 2](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=2) · [Aula 22, diap. 4](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=4).

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Trabaja una pregunta cada vez y espera la respuesta. Una base es independiente y generadora; la dimensión finita cuenta sus vectores. Recupera el despeje de un generador redundante, la ampliación por un vector externo al generado y el argumento de intercambio que limita las listas independientes. Para coordenadas usa $C=((1,1),(1,-1))$ y $v=(3,1)$: $[v]_C=(2,1)^T$. Pide demostrar las dos implicaciones del criterio de escritura única, y distinguir extracción y completamiento. Usa los ejemplos desarrollados y el boletín existente; no generes ejercicios nuevos. Si hay error, ofrece una pista y deja que el estudiante continúe.
