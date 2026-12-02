---
schema: nabla-phi-note/v1
title: Espacios vectoriales y axiomas
aliases:
  - Espacio vectorial
  - Axiomas de espacio vectorial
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
  - "[[Matemáticas/Estructuras algebraicas/Cuerpos|Cuerpos]]"
  - "[[Matemáticas/Estructuras algebraicas/Operaciones algebraicas|Operaciones algebraicas]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas|Propiedades derivadas de los axiomas]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales|Subespacios vectoriales]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Matrices|Matrices]]"
fsrs_goal: Comprueba si un conjunto con operaciones dadas es un espacio vectorial sobre un cuerpo especificado, enumera los ocho axiomas y usa un ejemplo o contraejemplo para identificar la condición decisiva.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---


# Espacios vectoriales y axiomas

Con los [[Matemáticas/Álgebra/Polinomios/Polinomio#Definición y elementos|polinomios]] $1+x$ y $2-x$ podemos hacer estas cuentas:

$$
\begin{aligned}
(1+x)+(2-x)&=3,\\
2(1+x)&=2+2x.
\end{aligned}
$$

Sumamos coeficientes del mismo grado y multiplicamos cada coeficiente por $2$. En las matrices, la [[Matemáticas/Álgebra lineal/Suma de matrices|suma]] y el [[Matemáticas/Álgebra lineal/Producto de matriz por escalar|producto por un escalar]] se calculan sobre las entradas. Con ambas clases de objetos podemos reagrupar sumas, sumar un elemento nulo o distribuir un escalar sobre una suma.

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|espacio vectorial]] se define mediante esas operaciones y sus leyes. La palabra **vector** designará cualquier elemento del espacio: podrá ser una tupla, una matriz, un polinomio o una función.[^base]

## Conjunto, escalares y operaciones

### Cuerpo de escalares

> [!definicion] Cuerpo de escalares
> El **cuerpo de escalares** $K$ es el [[Matemáticas/Estructuras algebraicas/Cuerpos|cuerpo]] del que se toman los números que multiplican a los vectores. Trabajaremos con $K=\mathbb R$ o $K=\mathbb C$.

Por ejemplo, al considerar matrices reales multiplicamos por números reales. Las sumas y los productos entre esos escalares se efectúan en $\mathbb R$. En un cuerpo, cada escalar distinto de cero tiene [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Inverso|inverso multiplicativo]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Qué determina el cuerpo de escalares de un espacio vectorial?
===
> [!important] Respuesta
> Qué números pueden multiplicar a sus vectores. Todo escalar no nulo admite inverso en ese cuerpo.
```

### Suma interna

> [!definicion] Suma interna
> Una **suma interna** en $V$ es una función
>
> $$
> +:V\times V\longrightarrow V,\qquad (u,v)\longmapsto u+v.
> $$

El [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#2. Cerradura y operaciones externas|cierre]] exige que el resultado pertenezca a $V$, además de estar definido para cada pareja. Si $V$ es el conjunto de matrices reales $3\times3$, sumar dos de ellas debe producir otra matriz real $3\times3$.

Una [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#1. 🔗 Operaciones como funciones|operación binaria]] puede obedecer otras reglas. En $\mathbb R$, tanto $a\ast b=a+b+2ab$ como $a\ast b=5$ definen operaciones internas. Esto no las convierte en la suma habitual: para la operación constante ni siquiera existe un neutro, pues $a\ast e=5$ no puede ser igual a todo $a\in\mathbb R$.[^operaciones]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - operaciones
---
> [!note] Pregunta
> ¿Qué exige que una suma sea una operación interna en $V$?
===
> [!important] Respuesta
> Que asigne a cada $(u,v)\in V\times V$ un único resultado $u+v\in V$. Esto todavía no exige asociatividad ni conmutatividad.
```

### Multiplicación externa por escalares

> [!definicion] Multiplicación por escalares
> Una **multiplicación por escalares** de $K$ sobre $V$ es una función
>
> $$
> K\times V\longrightarrow V,\qquad (\lambda,v)\longmapsto\lambda v.
> $$

En $\mathbb R^2$, el cálculo $3(1,2)=(3,6)$ recibe dos objetos distintos: el número $3$ y el par $(1,2)$. El resultado es otro par real. La operación debe admitir ==todos los escalares del cuerpo elegido==; para $K=\mathbb R$, también $0$ y los números negativos.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - operaciones
---
> [!note] Pregunta
> ¿Cuáles son el dominio y el codominio de la multiplicación por escalares?
===
> [!important] Respuesta
> $K\times V\to V$: recibe un escalar de $K$ y un vector de $V$, y devuelve un vector de $V$.
```

### Definición de espacio vectorial

> [!definicion] Espacio vectorial sobre $K$
> Un **espacio vectorial sobre $K$** es un conjunto no vacío $V$ con una suma interna y una multiplicación por escalares de $K$ que satisfacen los ocho axiomas siguientes. Sus elementos se llaman **vectores**; los elementos de $K$, **escalares**.[^base]

En $M_{3\times3}(\mathbb R)$, por ejemplo, un vector es una matriz y un escalar es un número real. En $\mathbb R[x]$, los vectores son polinomios. Para decidir si un conjunto es un espacio vectorial, hay que conocer también qué suma y qué multiplicación por escalares se han definido en él.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Qué datos y condiciones definen un espacio vectorial sobre $K$?
===
> [!important] Respuesta
> Un conjunto no vacío $V$ con suma $V\times V\to V$ y multiplicación $K\times V\to V$. La suma es conmutativa y asociativa, tiene neutro y opuestos; la multiplicación cumple las dos distributividades, $(\alpha\beta)v=\alpha(\beta v)$ y $1_Kv=v$.
```

## Los ocho axiomas

Los axiomas se exigen para cualesquiera $u,v,w\in V$ y $\alpha,\beta\in K$. A1–A4 describen la suma; E1–E4 relacionan la multiplicación por escalares con la suma de vectores y las operaciones de $K$.[^axiomas]

### A1. Conmutatividad de la suma

> [!principio] Conmutatividad de la suma
> $$
> \boxed{u+v=v+u}
> $$

La [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Conmutatividad|conmutatividad]] permite cambiar el orden de los sumandos.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué afirma la conmutatividad de la suma vectorial?
===
> [!important] Respuesta
> $u+v=v+u$ para todos $u,v\in V$.
```

### A2. Asociatividad de la suma

> [!principio] Asociatividad de la suma
> $$
> \boxed{(u+v)+w=u+(v+w)}
> $$

En la [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Asociatividad|asociatividad]] cambian los paréntesis, pero se conserva el orden de los tres sumandos.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué permite la asociatividad de la suma vectorial?
===
> [!important] Respuesta
> Reagrupar: $(u+v)+w=u+(v+w)$ para todos $u,v,w\in V$.
```

### A3. Vector cero

> [!definicion] Vector cero
> $$
> \boxed{\exists\,0_V\in V:\quad\forall u\in V,\quad u+0_V=0_V+u=u}
> $$

El [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Elemento neutro|neutro]] debe pertenecer a $V$. En $\mathbb R^2$ es el par $(0,0)$; en un espacio de funciones es la función que vale cero en todos los puntos de su dominio. Escribimos $0_V$ para distinguirlo del escalar $0_K$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué caracteriza al vector cero de un espacio vectorial?
===
> [!important] Respuesta
> Es el neutro de la suma: $u+0_V=0_V+u=u$ para todo $u\in V$. Pertenece a $V$; $0_K$ pertenece al cuerpo de escalares.
```

### A4. Opuesto aditivo

> [!definicion] Opuesto aditivo
> $$
> \boxed{\forall u\in V,\quad\exists\,(-u)\in V:\quad u+(-u)=(-u)+u=0_V}
> $$

Por ejemplo, $(-2,3)$ es el [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Inverso|opuesto aditivo]] de $(2,-3)$ porque

$$
(2,-3)+(-2,3)=(2-2,-3+3)=(0,0).
$$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué caracteriza al opuesto aditivo de un vector $u$?
===
> [!important] Respuesta
> Un vector $-u\in V$ tal que $u+(-u)=(-u)+u=0_V$.
```

### E1. Compatibilidad con el producto de escalares

> [!principio] Compatibilidad con el producto de escalares
> $$
> \boxed{(\alpha\beta)u=\alpha(\beta u)}
> $$

En $(\alpha\beta)u$ calculamos primero el producto de dos números de $K$. En $\alpha(\beta u)$ multiplicamos el vector por $\beta$ y después por $\alpha$. El axioma exige que ambos cálculos den el mismo vector.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué ley relaciona dos multiplicaciones sucesivas por escalares?
===
> [!important] Respuesta
> $(\alpha\beta)u=\alpha(\beta u)$, con $\alpha,\beta\in K$ y $u\in V$.
```

### E2. Distributividad sobre la suma de vectores

> [!principio] Distributividad sobre la suma de vectores
> $$
> \boxed{\alpha(u+v)=\alpha u+\alpha v}
> $$

Aquí $u+v$ es una suma en $V$: se multiplica por $\alpha$ el vector obtenido al sumar $u$ y $v$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Cómo se distribuye un escalar sobre una suma de vectores?
===
> [!important] Respuesta
> $\alpha(u+v)=\alpha u+\alpha v$, con $\alpha\in K$ y $u,v\in V$.
```

### E3. Distributividad sobre la suma de escalares

> [!principio] Distributividad sobre la suma de escalares
> $$
> \boxed{(\alpha+\beta)u=\alpha u+\beta u}
> $$

En este caso, $\alpha+\beta$ es una suma de números de $K$, mientras que $\alpha u+\beta u$ es una suma de vectores de $V$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Cómo se distribuye una suma de escalares al multiplicar un vector?
===
> [!important] Respuesta
> $(\alpha+\beta)u=\alpha u+\beta u$, con $\alpha,\beta\in K$ y $u\in V$.
```

### E4. Acción de la unidad

> [!principio] Acción de la unidad
> $$
> \boxed{1_Ku=u}
> $$

En particular, para matrices reales se exige $1A=A$, y para polinomios, $1p=p$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - axiomas
---
> [!note] Pregunta
> ¿Qué exige el axioma de acción de la unidad en un espacio vectorial?
===
> [!important] Respuesta
> $1_Ku=u$ para todo $u\in V$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - operaciones
---
> [!note] Pregunta
> ¿Qué leyes debe cumplir la suma interna de un espacio vectorial?
===
> [!important] Respuesta
> Asociatividad, conmutatividad, existencia de neutro y existencia de opuesto para cada vector. La multiplicación por escalares tiene sus cuatro axiomas propios.
```

### Resta de vectores

> [!definicion] Resta vectorial
> Para $u,v\in V$, se define
>
> $$
> u-v=u+(-v).
> $$

Por ejemplo, $(3,1)-(1,4)=(3,1)+(-1,-4)=(2,-3)$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Cómo se define la resta de dos vectores?
===
> [!important] Respuesta
> $u-v=u+(-v)$: se suma a $u$ el opuesto aditivo de $v$.
```

## Espacios de coordenadas y matrices

### Coordenadas sobre un cuerpo

> [!definicion] Espacio coordenado $K^n$
> Para $n\in\mathbb N$, $n\ge1$, el conjunto $K^n$ está formado por las $n$-tuplas con entradas en $K$, con suma y multiplicación por escalares componente a componente.

En los [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Ejemplos y contraejemplos|espacios coordenados]], las entradas pueden ser reales o complejas, según el cuerpo elegido. Para $u=(u_1,\ldots,u_n)$, $v=(v_1,\ldots,v_n)$ y $\lambda\in K$,

$$
u+v=(u_1+v_1,\ldots,u_n+v_n),
$$

$$
\lambda u=(\lambda u_1,\ldots,\lambda u_n).
$$

Por ejemplo, en $\mathbb R^2$,

$$
(1,2)+(-3,4)=(-2,6),\qquad 2(1,2)=(2,4).
$$

En cada posición se suman o multiplican elementos de $K$. Para comprobar los axiomas podemos usar las leyes de ese cuerpo, como en la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/00 Prefacio|demostración por componentes]].[^base]

#### Demostración de la asociatividad en $K^n$

> [!demostracion] Demostración
> Sean $u,v,w\in K^n$. Ambas sumas, $(u+v)+w$ y $u+(v+w)$, pertenecen a $K^n$. Para una posición arbitraria $i\in\{1,\ldots,n\}$,
>
> $$
> \begin{aligned}
> ((u+v)+w)_i
> &=(u_i+v_i)+w_i
> &&\text{definición de la suma},\\
> &=u_i+(v_i+w_i)
> &&\text{asociatividad en }K,\\
> &=(u+(v+w))_i
> &&\text{definición de la suma}.
> \end{aligned}
> $$
>
> Como las componentes correspondientes coinciden para toda posición, el criterio de igualdad de tuplas da
>
> $$
> \boxed{(u+v)+w=u+(v+w).}\qquad\blacksquare
> $$

El vector cero de este espacio es $(0_K,\ldots,0_K)$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Cómo se suman y se multiplican por escalares los elementos de $K^n$?
===
> [!important] Respuesta
> Componente a componente: $(u+v)_i=u_i+v_i$ y $(\lambda u)_i=\lambda u_i$, para $i\in\{1,\ldots,n\}$.
```

### Matrices de tamaño fijo

> [!definicion] Espacio matricial
> Para $m,n\in\mathbb N$, $m,n\ge1$, $M_{m\times n}(K)$ es el conjunto de [[Matemáticas/Álgebra lineal/Matrices#Entradas y tamaño|matrices de tamaño]] $m\times n$ y entradas en $K$, con la suma y el producto por escalares habituales.

#### Ejemplo trabajado — sumar y escalar matrices

> [!ejemplo] Dos matrices reales de orden tres
> Sean las [[Matemáticas/Álgebra lineal/Matrices|matrices]]
>
> $$
> A=\begin{pmatrix}1&0&2\\-1&3&1\\2&1&0\end{pmatrix},
> $$
>
> $$
> B=\begin{pmatrix}0&2&-1\\4&1&0\\-2&3&5\end{pmatrix}.
> $$

Al sumarlas y al multiplicar $A$ por $2$, obtenemos

$$
A+B=\begin{pmatrix}1&2&1\\3&4&1\\0&4&5\end{pmatrix},
$$

$$
2A=\begin{pmatrix}2&0&4\\-2&6&2\\4&2&0\end{pmatrix}.
$$

Tanto $A+B$ como $2A$ son matrices reales $3\times3$. El vector cero de este espacio es la [[Matemáticas/Álgebra lineal/Matriz nula|matriz nula]], y el opuesto de $A$ es $-A$. Las leyes del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/02 Operaciones|cálculo matricial]] verifican los ocho axiomas.[^base]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Qué operaciones y qué vector cero tiene el espacio $M_{m\times n}(K)$?
===
> [!important] Respuesta
> Suma y producto por escalares entrada a entrada; su vector cero es la matriz nula $0_{m\times n}$.
```

## Polinomios y funciones

### Polinomios sin cota de grado

> [!definicion] Espacio de polinomios $K[x]$
> $K[x]$ es el conjunto de polinomios en $x$ con coeficientes en $K$, con las operaciones usuales.

En $K[x]$ caben $1+x$, $x^{10}$ y polinomios de cualquier grado finito. Al sumar dos de ellos o multiplicar uno por un escalar de $K$, el resultado sigue siendo un polinomio. Las leyes de $K$ aplicadas a los coeficientes verifican los axiomas. El vector cero es el polinomio cuyos coeficientes son todos nulos.[^polinomios]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - polinomios
---
> [!note] Pregunta
> ¿Se fija un grado máximo al definir el espacio $K[x]$?
===
> [!important] Respuesta
> No. Cada polinomio no nulo tiene grado finito, pero el conjunto contiene polinomios de grados arbitrariamente altos.
```

### Polinomios de grado acotado

> [!definicion] Polinomios de grado a lo sumo $d$
> Para $d\in\mathbb N\cup\{0\}$,
>
> $$
> P_d(K)=\{a_0+a_1x+\cdots+a_dx^d:a_0,\ldots,a_d\in K\}.
> $$

Esta expresión incluye el polinomio nulo sin tener que asignarle un grado. La notación $\mathbb R_d[x]$ representa el mismo conjunto cuando $K=\mathbb R$. Por ejemplo, en $P_2(\mathbb R)$,

$$
(x^2+2x+1)+(-x^2+3)=2x+4,
$$

$$
3(x^2+2x+1)=3x^2+6x+3.
$$

La suma ha perdido el término de grado $2$, mientras que el múltiplo lo conserva. En ambos casos el resultado pertenece a $P_2(\mathbb R)$: ninguna de estas operaciones puede introducir potencias superiores a $x^2$.[^polinomios]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - polinomios
---
> [!note] Pregunta
> ¿Qué polinomios forman $P_d(K)$?
===
> [!important] Respuesta
> Los de coeficientes en $K$ y grado a lo sumo $d$, incluido el polinomio nulo; se escribe $\sum_{j=0}^{d}a_jx^j$.
```

### Funciones con dominio fijo

> [!definicion] Espacio de funciones $F(X,K)$
> $F(X,K)$ es el conjunto de [[Matemáticas/Fundamentos/Funciones|funciones]] $f:X\to K$, con operaciones definidas punto a punto:
>
> $$
> \begin{aligned}
> (f+g)(x)&=f(x)+g(x),\\
> (\lambda f)(x)&=\lambda f(x),
> \end{aligned}
> \qquad\forall x\in X,\quad\lambda\in K.
> $$

Todas las funciones de $F(X,K)$ tienen el mismo dominio $X$ y toman valores en el mismo cuerpo $K$. Para sumarlas evaluamos ambas en un mismo punto y sumamos los valores obtenidos.

Con $X=\mathbb R$ y $K=\mathbb R$ escribiremos $F(\mathbb R)$. Tomando $f(x)=x^2$ y $g(x)=1-x$,

$$
\begin{aligned}
(f+g)(x)&=x^2+(1-x)=x^2-x+1,\\
(2f)(x)&=2x^2.
\end{aligned}
$$

El vector cero es la función $x\mapsto0$. Para comprobar un axioma, se evalúan sus dos miembros en un punto arbitrario $x\in X$ y se aplican las leyes de $K$ a los valores de las funciones.[^funciones]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - funciones
---
> [!note] Pregunta
> ¿Cómo se definen la suma y el producto por escalares en $F(X,K)$?
===
> [!important] Respuesta
> Punto a punto: $(f+g)(x)=f(x)+g(x)$ y $(\lambda f)(x)=\lambda f(x)$ para cada $x\in X$.
```

### Funciones continuas

> [!definicion] Espacio $C(\mathbb R)$
> $C(\mathbb R)$ es el conjunto de funciones continuas $\mathbb R\to\mathbb R$, con las operaciones punto a punto.

Las operaciones son las de $F(\mathbb R)$, restringidas a las funciones continuas. Hay que comprobar que sus resultados sigan siendo continuos: la suma de dos funciones continuas es continua, y también lo es el múltiplo real de una función continua. Por ejemplo, $x^2+\cos x$ y $-3\cos x$ pertenecen a $C(\mathbb R)$.

La función cero es continua, de modo que el conjunto no es vacío. Los ocho axiomas ya se cumplen en $F(\mathbb R)$ y siguen cumpliéndose al operar con estas funciones. Así, $C(\mathbb R)$ es un espacio vectorial con las mismas operaciones; se dice que es un [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#El criterio de subespacio|subespacio]] de $F(\mathbb R)$. El opuesto $-f$ de cada función continua también pertenece a él.[^funciones]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - funciones
---
> [!note] Pregunta
> ¿Por qué $C(\mathbb R)$ es un subespacio de $F(\mathbb R)$ con las operaciones habituales?
===
> [!important] Respuesta
> Contiene la función cero y los opuestos de sus elementos, y la suma y el producto por escalares preservan la continuidad. Las leyes se heredan de las operaciones punto a punto.
```

## El cuerpo forma parte de la estructura

El conjunto $\mathbb C$ admite tanto escalares complejos como reales. La suma habitual no cambia; lo que cambia es qué números están permitidos en la multiplicación por escalares. Por ejemplo, $i\cdot1=i$ es una multiplicación admitida sobre $\mathbb C$; sobre $\mathbb R$, $i$ no puede ocupar el lugar del escalar.

> [!opcional]- Anticipación: dimensión real y compleja
> Con escalares complejos, cualquier $z\in\mathbb C$ se escribe como $z\cdot1$. Con escalares reales, escribimos
>
> $$
> z=a+bi=a\,1+b\,i,\qquad a,b\in\mathbb R.
> $$
>
> La [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#La dimensión está bien definida|dimensión]] cuenta los vectores de una base. En estos dos casos,
>
> $$
> \dim_{\mathbb C}\mathbb C=1,\qquad
> \dim_{\mathbb R}\mathbb C=2.
> $$
>
> Análogamente, $\dim_{\mathbb C}\mathbb C^n=n$ y $\dim_{\mathbb R}\mathbb C^n=2n$. Las bases que justifican estas igualdades se estudian en [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas|Independencia, bases y coordenadas]].[^cuerpo]
>
> Al considerar ambos espacios sobre $\mathbb R$, $\mathbb R^n$ es un [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#El criterio de subespacio|subespacio]] de $\mathbb C^n$: contiene el vector cero, y sus sumas y múltiplos reales siguen teniendo todas las componentes reales.
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^espacios-dimension-cuerpo]]

En cambio, con las operaciones habituales, $\mathbb R^n$ no es un espacio vectorial **sobre $\mathbb C$**: para $e_1=(1,0,\ldots,0)$,

$$
ie_1=(i,0,\ldots,0)\notin\mathbb R^n.
$$

El resultado ya no es una tupla real: falla el [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#2. Cerradura y operaciones externas|cierre]] para los escalares de $\mathbb C$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Por qué $\mathbb R^n$ no es espacio vectorial sobre $\mathbb C$ con las operaciones habituales?
===
> [!important] Respuesta
> Porque falla el cierre para los escalares complejos. Por ejemplo, $e_1=(1,0,\ldots,0)$ pertenece a $\mathbb R^n$, pero $ie_1=(i,0,\ldots,0)$ no.
```

## Comprobar y descartar una estructura

### Espacio nulo

> [!definicion] Espacio vectorial nulo
> El espacio $\{0_V\}$ tiene un único elemento y operaciones $0_V+0_V=0_V$ y $\lambda0_V=0_V$ para todo $\lambda\in K$.

Todos los axiomas se verifican porque sus dos miembros son ese único elemento. No se exige que un espacio vectorial contenga un vector no nulo.[^casos]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿El conjunto que sólo contiene al vector cero es un espacio vectorial?
===
> [!important] Respuesta
> Sí: con $0_V+0_V=0_V$ y $\lambda0_V=0_V$ cumple todos los axiomas. No es el conjunto vacío.
```

### Una circunferencia que no conserva la suma

Para la circunferencia unidad

$$
S^1=\{(x,y)\in\mathbb R^2:x^2+y^2=1\},
$$

los puntos $(1,0)$ y $(0,1)$ pertenecen al conjunto, pero su suma es $(1,1)$ y $1^2+1^2=2\ne1$. Por tanto, la suma habitual ni siquiera define una operación interna en $S^1$.[^casos]

![Circunferencia unidad, vectores (1,0) y (0,1) y suma (1,1) fuera de ella.](assets/01-circunferencia-cierre.svg)

*Los dos sumandos están en la circunferencia; el extremo de su suma queda fuera.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/01-circunferencia-cierre.excalidraw|Dibujo editable]].


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Por qué la circunferencia unidad de $\mathbb R^2$ no es un espacio vectorial con las operaciones habituales?
===
> [!important] Respuesta
> No es cerrada bajo suma: $(1,0),(0,1)\in S^1$, pero $(1,1)\notin S^1$.
>
> ![Suma fuera de la circunferencia](assets/01-circunferencia-cierre-anki.png)
```

### Una multiplicación por escalares que incumple la unidad

Conservemos la suma habitual en $\mathbb R^2$ y definamos

$$
\lambda\odot(x,y)=(\lambda x,0).
$$

Los resultados son pares reales, pero $1\odot(1,2)=(1,0)\ne(1,2)$. Falla E4; estas operaciones no hacen de $\mathbb R^2$ un espacio vectorial.[^contraste]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Qué axioma falla para $\lambda\odot(x,y)=(\lambda x,0)$ en $\mathbb R^2$?
===
> [!important] Respuesta
> La acción de la unidad: $1\odot(1,2)=(1,0)\ne(1,2)$. Que la operación sea cerrada no basta.
```

En el ejemplo de la circunferencia ha fallado el cierre; en el de $\odot$, el cierre se cumple pero falla E4. Para demostrar que unas operaciones definen un espacio vectorial hay que comprobar todas las condiciones para vectores y escalares arbitrarios. Un cálculo que contradiga una de ellas basta para descartarlo.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
---
> [!note] Pregunta
> ¿Basta comprobar algunos vectores para demostrar que unas operaciones forman un espacio vectorial?
===
> [!important] Respuesta
> No. Los axiomas deben valer para vectores y escalares arbitrarios. En cambio, un solo contraejemplo basta para descartar la estructura.
```

## Práctica graduada

1. En $V=M_{2\times2}(\mathbb R)$ con las operaciones habituales, identifica el dominio y el codominio de la suma y del producto por escalares.
2. Decide si $\mathbb R^2$ es un espacio vectorial con la suma habitual y $\lambda\odot(x,y)=(\lambda x,0)$. Señala la condición que decide.
3. Explica por qué $C(\mathbb R)$ es subespacio de $F(\mathbb R)$.

## Soluciones razonadas

1. La suma es interna, $V\times V\to V$: suma dos matrices del mismo tamaño y devuelve otra matriz $2\times2$. El producto por escalares es externo, $\mathbb R\times V\to V$: combina un real y una matriz y devuelve otra matriz $2\times2$.
2. No. Para $v=(1,2)$, la operación propuesta da $1\odot v=(1,0)\ne v$. Falla el axioma de acción de la unidad, aunque el resultado sí pertenece a $\mathbb R^2$.
3. La función cero es continua, y la suma de dos funciones continuas y el múltiplo real de una función continua siguen siendo continuos. Así $C(\mathbb R)$ contiene el cero y es cerrado bajo ambas operaciones heredadas de $F(\mathbb R)$.

## 📚 Fuentes

### Material base

[^base]: FCUL, *ALGA 2026/27*, Aula 17, «Espaços vetoriais», 26/10/2026, diapositivas 2–5 y 14–18. Definición, operaciones y espacios coordenados y matriciales. [Aula 17, diap. 2](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=2).
[^operaciones]: Misma fuente, diapositivas 6–13: operaciones binarias y externas, ejemplos, neutro y opuesto.
[^axiomas]: Misma fuente, diapositiva 15; etiquetas A1–A4 y E1–E4. Los axiomas se asumen en la definición abstracta; su verificación en casos concretos requiere las operaciones especificadas. [Aula 17, diap. 15](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=15).
[^polinomios]: Misma fuente, diapositiva 19: $\mathbb R[x]$ y $\mathbb R_d[x]$. La notación $P_d(K)$ generaliza los coeficientes a un cuerpo. [Aula 17, diap. 19](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=19).
[^funciones]: Misma fuente, diapositivas 20–21: funciones reales y funciones continuas. Desarrollo de las operaciones con ejemplos calculados aquí. [Aula 17, diap. 20](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=20).
[^cuerpo]: Misma fuente, diapositiva 17; Aula 19, diapositiva 13, para generadores de $\mathbb C^2$ sobre ambos cuerpos. La dimensión se justifica mediante bases. [Aula 17, diap. 17](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=17) · [Aula 19, diap. 13](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=13).
[^casos]: Aula 17, diapositiva 21: espacio nulo y circunferencia unidad.

### Contraste académico

[^contraste]: Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), capítulo 3, definición 3.1 y ejemplos 3.4 y 3.7, pp. 37–40. [Nicholson, §6.1](https://math.libretexts.org/Bookshelves/Linear_Algebra/Linear_Algebra_with_Applications_(Nicholson)/06:_Vector_Spaces/6.01:_Examples_and_Basic_Properties), ejemplos de espacios de matrices, polinomios y funciones. El contraejemplo $\lambda\odot(x,y)=(\lambda x,0)$ se comprueba directamente mediante E4; no es una transcripción de esos ejemplos.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Trabajamos con una suma $V\times V\to V$ y un producto $K\times V\to V$. Los axiomas son A1 conmutatividad, A2 asociatividad, A3 neutro, A4 opuestos y E1 $(\alpha\beta)v=\alpha(\beta v)$, E2 $\alpha(u+v)=\alpha u+\alpha v$, E3 $(\alpha+\beta)v=\alpha v+\beta v$, E4 $1_Kv=v$. Pregunta una sola cosa cada vez y espera la respuesta. Usa los ejemplos ya desarrollados: polinomios de grado a lo sumo dos, matrices $3\times3$, funciones, circunferencia unidad y $\lambda\odot(x,y)=(\lambda x,0)$. Pide identificar el axioma o cierre decisivo, ofrece primero una pista y después el paso que falte. No generes ejercicios nuevos ni anticipes propiedades derivadas sin justificarlas.
