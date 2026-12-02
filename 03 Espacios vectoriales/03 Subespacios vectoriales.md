---
schema: nabla-phi-note/v1
title: Subespacios vectoriales
aliases:
  - Subespacio vectorial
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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas|Espacios vectoriales y axiomas]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas|Propiedades derivadas de los axiomas]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|Espacios vectoriales: definición y axiomas]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales|Subespacios vectoriales]]"
fsrs_goal: Comprueba el criterio de subespacio mediante el cero y los cierres, identifica un contraejemplo cuando falla y demuestra por qué una intersección es subespacio y cuándo una unión también lo es.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---


# Subespacios vectoriales

En $\mathbb R^3$ podemos sumar dos vectores y multiplicarlos por números reales. Si nos limitamos a los vectores del plano

$$
W=\{(x,y,z)\in\mathbb R^3:x+y-z=0\},
$$

las cuentas se siguen haciendo del mismo modo. Por ejemplo, $(1,0,1)$ y $(0,1,1)$ pertenecen al plano y su suma, $(1,1,2)$, también. Para que $W$ sea por sí mismo un [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|espacio vectorial]], necesitamos que sus operaciones cumplan los ocho axiomas. La dificultad está en comprobar que, al sumar o multiplicar por un escalar, nunca salimos de $W$; las identidades entre esas operaciones ya se cumplen en $\mathbb R^3$.[^base]

## Subespacios: operaciones heredadas

### Subespacio vectorial

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales|subespacio]] es un subconjunto que, con las operaciones del espacio al que pertenece, también es un espacio vectorial.

> [!definicion] Subespacio vectorial
> Sea $V$ un espacio vectorial sobre $K$. Un subconjunto $W\subseteq V$ es un **subespacio vectorial**, escrito $W\le V$, si con las operaciones heredadas de $V$ también es un espacio vectorial sobre $K$.

Al pasar de $V$ a $W$ se mantiene el cuerpo de escalares. Por ejemplo, para $n\ge1$, $\mathbb R^n$ es subespacio de $\mathbb C^n$ cuando ambos se consideran sobre $\mathbb R$: sumar tuplas reales o multiplicarlas por reales produce otra tupla real. Sobre $\mathbb C$ falla esta última condición. El vector $e_1=(1,0,\ldots,0)$ pertenece a $\mathbb R^n$, pero $ie_1=(i,0,\ldots,0)$ no.[^ejemplos]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Qué significa que $W$ sea subespacio de $V$?
===
> [!important] Respuesta
> Que $W$ usa las operaciones heredadas de $V$ y, con ellas, también es un espacio vectorial sobre el mismo cuerpo.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> Para $n\ge1$, ¿cuándo es $\mathbb R^n$ subespacio de $\mathbb C^n$ con las operaciones habituales?
===
> [!important] Respuesta
> Cuando el cuerpo es $\mathbb R$. Sobre $\mathbb C$ falla el cierre: $ie_1\notin\mathbb R^n$.
```

### Criterio de subespacio

#### Propiedad

> [!teorema] Criterio de subespacio
> Para $W\subseteq V$, son equivalentes:[^criterio]
>
> 1. $W\le V$.
> 2. Se cumplen las tres condiciones
>
> $$
> \begin{aligned}
> (\mathrm S1)\quad &W\ne\varnothing,\\
> (\mathrm S2)\quad &u+v\in W &&\forall u,v\in W,\\
> (\mathrm S3)\quad &\alpha u\in W &&\forall\alpha\in K,\ \forall u\in W.
> \end{aligned}
> $$
>
> 3. $W\ne\varnothing$ y $\alpha u+\beta v\in W$ para todos $u,v\in W$ y $\alpha,\beta\in K$.

S2 y S3 exigen que $W$ sea [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#2. Cerradura y operaciones externas|cerrado bajo suma y producto por escalares]]. La tercera formulación reúne ambos cierres en una sola expresión.

#### Demostración

> [!demostracion] Demostración
> **De 1 a 2.** Si $W$ es subespacio, es un espacio vectorial: no es vacío y sus operaciones tienen resultados en $W$. Se cumplen S1, S2 y S3.
>
> **De 2 a 1.** S1 permite elegir algún $w\in W$. Aplicando S3 al escalar $0_K$ obtenemos
>
> $$
> 0_Kw\in W.
> $$
>
> Por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Multiplicar por el escalar cero|propiedad del producto por cero]], $0_Kw=0_V$. Por tanto,
>
> $$
> \boxed{0_V\in W.}
> $$
>
> S3 también proporciona los opuestos, al tomar el escalar $-1_K$:
>
> $$
> (-1_K)u=-u\in W\qquad\forall u\in W.
> $$
>
> Ya tenemos en $W$ el vector cero y el opuesto de cada uno de sus elementos. La asociatividad, la conmutatividad y las cuatro leyes escalares siguen siendo las mismas igualdades que en $V$, pues no hemos cambiado las operaciones. Por tanto, $W$ cumple los ocho axiomas y es subespacio de $V$.
>
> **De 2 a 3.** Para $u,v\in W$ y $\alpha,\beta\in K$, S3 da $\alpha u,\beta v\in W$; S2 permite sumarlos. Así, $\alpha u+\beta v\in W$.
>
> **De 3 a 2.** La no vaciedad ya está supuesta. Para obtener los dos cierres basta elegir los coeficientes:
>
> $$
> \begin{aligned}
> \alpha=\beta=1_K&\quad\Longrightarrow\quad u+v\in W,\\
> \beta=0_K&\quad\Longrightarrow\quad \alpha u+0_Kv=\alpha u\in W.
> \end{aligned}
> $$
>
> Se recuperan S1, S2 y S3, con lo que quedan probadas las equivalencias. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Cuál es el criterio de combinación lineal para que $W\subseteq V$ sea subespacio?
===
> [!important] Respuesta
> $W$ debe ser no vacío y cumplir $\alpha u+\beta v\in W$ para todo $u,v\in W$ y $\alpha,\beta\in K$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Cuáles son las dos versiones habituales del criterio de subespacio?
===
> [!important] Respuesta
> No vacío y cerrado bajo suma y escalares; o contiene $0_V$ y cumple esos mismos cierres. La primera implica que contiene $0_V$ al multiplicar un elemento por $0_K$.
```

> [!warning] La condición de no vaciedad no se puede suprimir
> En el conjunto vacío, S2 y S3 no tienen contraejemplos, porque no hay vectores a los que aplicarlas. Por eso se exige S1 por separado. Para comprobarla basta encontrar **un elemento** de $W$; suele elegirse $0_V$ porque sus coordenadas simplifican las cuentas. Que $0_V\in W$ no sustituye la comprobación de los dos cierres.

### Subespacios nulo y total

> [!definicion] Subespacios triviales
> Para cualquier $V$, los subespacios **nulo** y **total** son, respectivamente, $\{0_V\}$ y $V$.

En $\{0_V\}$, la única suma posible es $0_V+0_V=0_V$ y cualquier múltiplo vuelve a ser $0_V$. En el otro extremo, $V$ entero ya es un espacio vectorial. Si $V=\{0_V\}$, los dos subespacios coinciden.[^criterio]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Qué subespacios existen siempre en cualquier espacio vectorial $V$?
===
> [!important] Respuesta
> El nulo $\{0_V\}$ y el total $V$. Si $V=\{0_V\}$, ambos coinciden.
```

## Comprobar condiciones y encontrar un fallo

### Ejemplo trabajado — un plano por el origen

Volvamos al plano $W=\{(x,y,z)\in\mathbb R^3:x+y-z=0\}$. El origen cumple la ecuación, así que $W$ no es vacío. Sean $u=(x_1,y_1,z_1)$ y $v=(x_2,y_2,z_2)$ elementos arbitrarios de $W$, y $\alpha,\beta\in\mathbb R$. Por pertenecer a $W$,

$$
x_1+y_1-z_1=0,\qquad x_2+y_2-z_2=0.
$$

> [!demostracion] Demostración
> Sustituimos las componentes de $\alpha u+\beta v$ en la ecuación:
>
> $$
> \begin{aligned}
> &(\alpha x_1+\beta x_2)+(\alpha y_1+\beta y_2)-(\alpha z_1+\beta z_2)\\
> &\qquad=\alpha(x_1+y_1-z_1)+\beta(x_2+y_2-z_2)=0.
> \end{aligned}
> $$
>
> Cada paréntesis es cero porque $u$ y $v$ satisfacen la ecuación del plano. Por tanto, $\alpha u+\beta v\in W$ para cualesquiera $\alpha,\beta\in\mathbb R$. Se cumple la tercera versión del criterio y
>
> $$
> \boxed{W\le\mathbb R^3.}\qquad\blacksquare
> $$

### Un sistema homogéneo

> [!ejemplo] Soluciones de un sistema homogéneo
> Consideremos el conjunto
>
> $$
> F=\{(x,y,z)\in\mathbb R^3:x+y=0,\ y+2z=0\}.
> $$

> [!demostracion] Demostración
> **S1. No vaciedad.** Para demostrar que $F\ne\varnothing$ basta encontrar una solución de sus dos ecuaciones. Tomando $x=y=z=0$,
>
> $$
> \begin{aligned}
> 0+0&=0,\\
> 0+2\cdot0&=0.
> \end{aligned}
> $$
>
> Así, $(0,0,0)\in F$ y $F\ne\varnothing$. No necesitamos hallar todas las soluciones para comprobar S1.
>
> **S2. Cierre bajo suma.** Sean $u=(x,y,z)$ y $v=(a,b,c)$ dos elementos cualesquiera de $F$. Esto significa que
>
> $$
> \begin{aligned}
> x+y&=0, & a+b&=0,\\
> y+2z&=0, & b+2c&=0.
> \end{aligned}
> $$
>
> Su suma es $u+v=(x+a,y+b,z+c)$. Comprobamos que satisface las dos ecuaciones:
>
> $$
> \begin{aligned}
> (x+a)+(y+b)&=(x+y)+(a+b)=0+0=0,\\
> (y+b)+2(z+c)&=(y+2z)+(b+2c)=0+0=0.
> \end{aligned}
> $$
>
> Por tanto, $u+v\in F$.
>
> **S3. Cierre bajo multiplicación por escalares.** Para $u=(x,y,z)\in F$ y $\lambda\in\mathbb R$, tenemos $\lambda u=(\lambda x,\lambda y,\lambda z)$. Al sustituir,
>
> $$
> \begin{aligned}
> \lambda x+\lambda y&=\lambda(x+y)=\lambda\cdot0=0,\\
> \lambda y+2\lambda z&=\lambda(y+2z)=\lambda\cdot0=0.
> \end{aligned}
> $$
>
> Luego $\lambda u\in F$. Las tres condiciones del criterio se cumplen, de modo que $F\le\mathbb R^3$. $\blacksquare$[^sistemas]

### Cambiar el término independiente

Para

$$
G=\{(x,y,z)\in\mathbb R^3:x+y=0,\ y+2z=1\},
$$

podemos encontrar soluciones: $(0,0,\tfrac12)$ satisface ambas ecuaciones y, por tanto, $G$ no es vacío. Sin embargo, el origen falla en la segunda:

$$
0+2\cdot0=0\ne1.
$$

> [!consecuencia] No vaciedad y vector cero
> $G$ tiene algún elemento, pero no contiene el **vector cero** y, por tanto, no es subespacio. ==Ser no vacío no obliga a contener el vector cero.==[^sistemas]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Por qué un sistema $Ax=b$ con $b\ne0$ no tiene un subespacio como conjunto de soluciones?
===
> [!important] Respuesta
> El vector cero no es solución, pues $A0=0\ne b$. Incluso si el conjunto es vacío, no puede ser subespacio.
```

### Una condición no lineal que contiene al cero

El conjunto

$$
H=\{(x,y,z)\in\mathbb R^3:xy-y=0\}
$$

contiene al origen, pues $0\cdot0-0=0$. Para comprobar si conserva los múltiplos, tomemos $u=(1,1,1)$. Este vector pertenece a $H$, pero su doble no:

$$
\begin{aligned}
u=(1,1,1)&:\quad 1\cdot1-1=0,\\
2u=(2,2,2)&:\quad 2\cdot2-2=2\ne0.
\end{aligned}
$$

Se cumple S1 y, aun así, falla S3. Por tanto, $H$ no es subespacio.[^sistemas]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Por qué contener al origen no basta para ser subespacio?
===
> [!important] Respuesta
> Todavía pueden fallar los cierres. Por ejemplo, $xy-y=0$ contiene $(0,0,0)$ y $(1,1,1)$, pero no el doble de este último.
```

### Polinomios y funciones

La suma de dos polinomios de grado a lo sumo $n$ no puede introducir potencias superiores a $x^n$, y multiplicar por un real tampoco. Como el polinomio nulo está incluido, $P_n(\mathbb R)$ es subespacio de $\mathbb R[x]$. Además, para $n\ge1$, un polinomio de grado a lo sumo $n-1$ pertenece también a $P_n(\mathbb R)$:

$$
P_{n-1}(\mathbb R)\le P_n(\mathbb R)\le\mathbb R[x].
$$

Por ejemplo, la operación $2(1+x)-(3-x)=-1+3x$ produce otro polinomio de grado a lo sumo uno.

En $C(\mathbb R)$ se comprueban las mismas condiciones. La función cero es continua, la suma de dos funciones continuas es continua y un múltiplo real de una función continua sigue siendo continuo. Así, $C(\mathbb R)\le F(\mathbb R)$. Por ejemplo, $x^2-2\cos x$ pertenece a $C(\mathbb R)$.[^ejemplos]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Por qué $P_n(\mathbb R)$ es subespacio de $\mathbb R[x]$?
===
> [!important] Respuesta
> Contiene al polinomio nulo y la suma y el producto por escalares no superan la cota de grado $n$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Qué permite considerar $C(\mathbb R)$ subespacio de $F(\mathbb R)$?
===
> [!important] Respuesta
> La función cero pertenece a $C(\mathbb R)$ y las operaciones punto a punto preservan la continuidad.
```

### Matrices con ceros prescritos

Las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/01 Matrices#Matriz triangular superior|matrices triangulares superiores]] tienen ceros por debajo de la diagonal. Si sumamos dos de ellas, en esas posiciones sumamos $0+0$; si multiplicamos por un escalar, obtenemos $\lambda\cdot0=0$. La matriz nula también es triangular superior, por lo que se cumplen las tres condiciones del criterio.

En las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/01 Matrices#Matriz diagonal|diagonales]] el mismo argumento se aplica a todas las posiciones fuera de la diagonal. Denotando por $D_n(K)$ el conjunto de matrices diagonales de orden $n$ y por $TS_n(K)$ el de triangulares superiores, para $n\ge1$ tenemos

$$
D_n(K)\le TS_n(K)\le M_n(K).
$$

Por ejemplo, sean

$$
A=\begin{pmatrix}1&2&0\\0&-1&3\\0&0&2\end{pmatrix},
$$

$$
B=\begin{pmatrix}0&1&4\\0&2&0\\0&0&-1\end{pmatrix}.
$$

Entonces

$$
A+2B
=\begin{pmatrix}1&4&8\\0&3&3\\0&0&0\end{pmatrix}
$$

conserva los ceros por debajo de la diagonal y sigue siendo triangular superior.[^ejemplos]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Por qué las matrices triangulares superiores y las diagonales forman subespacios?
===
> [!important] Respuesta
> Los ceros exigidos por cada clase se conservan bajo suma y multiplicación por escalares; la matriz nula pertenece a ambas.
```

## Intersecciones y uniones
### La intersección de subespacios es subespacio

#### Propiedad

> [!teorema] La intersección de subespacios es subespacio
> Si $W_1,W_2\le V$, entonces $W_1\cap W_2\le V$.[^interseccion]
>

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> El vector cero pertenece a los dos subespacios:
>
> $$
> 0_V\in W_1,\quad0_V\in W_2
> \quad\Longrightarrow\quad0_V\in W_1\cap W_2.
> $$
>
> Por tanto, la intersección no es vacía. Sean ahora $u,v\in W_1\cap W_2$ y $\alpha,\beta\in K$. Por definición de intersección, $u$ y $v$ pertenecen a cada uno de los dos subespacios. Aplicando el cierre en cada uno,
>
> $$
> \begin{aligned}
> \alpha u+\beta v&\in W_1 &&\text{porque }W_1\le V,\\
> \alpha u+\beta v&\in W_2 &&\text{porque }W_2\le V.
> \end{aligned}
> $$
>
> La combinación pertenece a ambos y, por tanto, a su intersección. El criterio de subespacio da
>
> $$
> \boxed{W_1\cap W_2\le V.}\qquad\blacksquare
> $$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Por qué la intersección de dos subespacios es subespacio?
===
> [!important] Respuesta
> Contiene al cero; una combinación de vectores de la intersección pertenece a cada subespacio y, por tanto, a ambos.
```

Para una familia no vacía de subespacios el argumento es el mismo: todos contienen $0_V$, y una combinación de dos vectores que pertenecen a todos ellos sigue perteneciendo a cada uno. Por tanto, también su intersección es subespacio.

### La unión de dos planos puede perder el cierre

Consideremos los planos $W_1=\{(x,y,z)\in\mathbb R^3:y=0\}$ y $W_2=\{(x,y,z)\in\mathbb R^3:z=0\}$. Un vector de su intersección debe cumplir ambas ecuaciones, de modo que tiene forma $(x,0,0)$: la intersección es el eje $x$.

Para pertenecer a la unión basta estar en uno de los dos planos. Tomemos $u=(1,0,1)\in W_1$ y $v=(1,1,0)\in W_2$. Su suma es

$$
u+v=(1,0,1)+(1,1,0)=(2,1,1).
$$

Este vector tiene $y=1$ y $z=1$, así que no pertenece a ninguno de los planos. Tenemos dos vectores de $W_1\cup W_2$ cuya suma queda fuera: la unión no es subespacio.[^interseccion]

![Dos planos y=0 y z=0 se cortan en el eje x; dos vectores de la unión suman un vector fuera de ambos.](assets/03-union-interseccion.svg)

*Proyección oblicua: la intersección conserva ambas ecuaciones; la unión no contiene necesariamente las sumas.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/03-union-interseccion.excalidraw|Dibujo editable]].

### Cuándo la unión de dos subespacios es subespacio

#### Propiedad

> [!teorema] Cuándo la unión de dos subespacios es subespacio
> Para $W_1,W_2\le V$,[^union]
>
> $$
> \boxed{W_1\cup W_2\le V\iff W_1\subseteq W_2\ \text{o}\ W_2\subseteq W_1.}
> $$

#### Demostración

> [!demostracion] Demostración
> Si $W_1\subseteq W_2$, entonces $W_1\cup W_2=W_2$, que es subespacio. Si $W_2\subseteq W_1$, la unión es $W_1$ y también lo es.
>
> Para probar el recíproco, supongamos que ninguno contiene al otro. Podemos elegir
>
> $$
> u\in W_1\setminus W_2,\qquad v\in W_2\setminus W_1.
> $$
>
> Ambos están en la unión. Si ésta fuese subespacio, también contendría $u+v$, que tendría que pertenecer al menos a uno de los dos subespacios. Pero cada posibilidad contradice la elección de $u$ o de $v$:
>
> $$
> \begin{aligned}
> u+v\in W_1
> &\quad\Longrightarrow\quad v=(u+v)-u\in W_1,\\
> u+v\in W_2
> &\quad\Longrightarrow\quad u=(u+v)-v\in W_2.
> \end{aligned}
> $$
>
> En cada línea hemos restado dos vectores del mismo subespacio, por lo que la diferencia pertenece a él. La primera conclusión contradice $v\notin W_1$; la segunda, $u\notin W_2$. Así, cuando ninguno contiene al otro, la unión falla en el *cierre bajo suma*. Queda probado el recíproco. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - subespacios
---
> [!note] Pregunta
> ¿Cuándo es subespacio la unión de dos subespacios?
===
> [!important] Respuesta
> Exactamente cuando uno está contenido en el otro. Si ninguno contiene al otro, falla el cierre bajo suma.
```

## Práctica graduada

1. Decide si $\mathbb R^n$ es subespacio de $\mathbb C^n$ cuando el cuerpo es $\mathbb R$ y cuando es $\mathbb C$.
2. Comprueba si $G=\{(x,y,z):x+y=0,\ y+2z=1\}$ es subespacio de $\mathbb R^3$.
3. Para los planos $W_1=\{y=0\}$ y $W_2=\{z=0\}$ de $\mathbb R^3$, explica por qué su intersección es subespacio pero su unión no.

## Soluciones razonadas

1. Sobre $\mathbb R$, ambas operaciones de $\mathbb C^n$ conservan la realidad de las coordenadas de $\mathbb R^n$, así que sí es subespacio. Sobre $\mathbb C$, $e_1\in\mathbb R^n$ pero $ie_1\notin\mathbb R^n$; falla el cierre escalar.
2. No. El origen no satisface $y+2z=1$, de modo que $0\notin G$. Esto basta para descartar el criterio de subespacio.
3. La intersección es $\{(x,0,0):x\in\mathbb R\}$, que conserva suma y escalares. Para la unión, $(1,0,1)\in W_1$ y $(1,1,0)\in W_2$, pero su suma $(2,1,1)$ no está en ninguno de los planos; falla el cierre bajo suma.

## 📚 Fuentes

### Material base

[^base]: FCUL, *ALGA 2026/27*, Aula 18: subespacios, criterio, ejemplos, intersección y unión.
[^criterio]: Aula 18, diapositivas 6–8: definición, criterio y subespacios triviales; prueba adaptada de la diapositiva 7 y de IST, proposición 3.11, p. 40. [Aula 18, diap. 6](../course-docs/Aula%2018%20-%20Subespa%C3%A7os%20vetoriais.pdf#page=6).
[^ejemplos]: Aula 18, diapositivas 9–10: cuerpos real y complejo, polinomios, funciones continuas, matrices y rectas y planos por el origen. [Aula 18, diap. 9](../course-docs/Aula%2018%20-%20Subespa%C3%A7os%20vetoriais.pdf#page=9).
[^sistemas]: Aula 18, diapositivas 11–13: conjuntos $F,G,H$. Se desarrollan los cierres y los contraejemplos conservando sus ecuaciones. [Aula 18, diap. 11](../course-docs/Aula%2018%20-%20Subespa%C3%A7os%20vetoriais.pdf#page=11).
[^interseccion]: Aula 18, diapositivas 14–15: intersección propuesta como TPC y contraejemplo de unión. [Aula 18, diap. 14](../course-docs/Aula%2018%20-%20Subespa%C3%A7os%20vetoriais.pdf#page=14).

### Contraste académico

Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §§3.8–3.11, p. 40: definición y criterio de subespacio.

[^union]: University of Lethbridge, [*Math 3410: New subspaces from old*](https://opentext.uleth.ca/Math3410/sec-subspace-combine.html), teorema 1.8.2 y demostración completa. Adaptación al español con notación $W_1,W_2$; se conserva el argumento por dos casos. El teorema 1.8.3 de la misma sección publica la prueba de intersección utilizada en el TPC.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera la respuesta. Comprueba el criterio de subespacio: no vaciedad, cierre bajo suma y cierre bajo multiplicación por escalares. Usa los ejemplos ya incluidos: el plano $x+y-z=0$, $F=\{x+y=0,y+2z=0\}$, $G$ con segunda ecuación igual a uno y $H=\{xy-y=0\}$. Pide justificar por qué una intersección es subespacio y cuándo la unión lo es. Ofrece pistas antes de completar el razonamiento; no generes ejercicios nuevos.
