---
schema: nabla-phi-note/v1
title: Independencia, bases y coordenadas
aliases:
  - Independencia lineal
  - Bases, dimensión y cambio de base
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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
desbloquea:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|Suma, intersección y suma directa]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base|Coordenadas y cambio de base]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal|Dependencia e independencia lineal]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|Bases y dimensión]]"
fsrs_goal: Decide si una lista es linealmente independiente, construye o extrae una base, determina la dimensión, justifica la unicidad de coordenadas y transforma coordenadas con una matriz de cambio de base según una convención explícita de columnas.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---


# Independencia, bases y coordenadas

Al estudiar las combinaciones lineales hemos descubierto que, en determinados espacios vectoriales, basta con conocer unos pocos vectores para poder construir todos los demás. Sin embargo, todavía queda una cuestión por resolver: ¿existe una única manera de expresar cada vector a partir de los generadores de su espacio?

Consideremos el sistema de vectores $( (1,0),(0,1) )$. Cualquier vector de $\mathbb{R}^2$ puede expresarse como

$$
(x,y)=x(1,0)+y(0,1).
$$

Si incorporamos un tercer vector, $(1,1)$, el nuevo sistema sigue generando todo el plano. No obstante, ahora podemos expresar un mismo vector mediante distintas combinaciones lineales:

$$
\begin{aligned}
(1,1)&=1(1,0)+1(0,1)+0(1,1),\\
(1,1)&=0(1,0)+0(0,1)+1(1,1).
\end{aligned}
$$

El tercer vector no nos permite construir nada que no pudiéramos construir anteriormente. Su incorporación es *redundante*, pues puede expresarse como combinación lineal de los otros dos.

>[!idea]
>Esta observación nos lleva a distinguir dos propiedades fundamentales de un sistema de vectores: su capacidad para **generar un espacio vectorial** y la **independencia lineal** de sus elementos.

La primera garantiza que todos los vectores del espacio puedan expresarse como combinación lineal del sistema; la segunda, que dicha expresión sea única, siempre que exista.

> [!nota] Existencia y unicidad
> La unión de estas dos propiedades da lugar al concepto de **base** de un espacio vectorial. Respecto a una base, cada vector queda determinado de manera única por los coeficientes de su combinación lineal.

> [!recuerda] Los coeficientes son precisamente, sus **coordenadas**.

De este modo, las coordenadas dejan de ser una característica exclusiva de los vectores de $K^n$ y pasan a constituir una herramienta con la que representar elementos de espacios vectoriales de naturaleza muy diversa, como matrices, polinomios o funciones.[^bases]

## Dependencia e independencia lineal

### Independencia lineal

> [!definicion] Sistema linealmente independiente
> Una lista $(v_1,\ldots,v_p)$ de un espacio $V$ sobre $K$ es **linealmente independiente** si
>
> $$
> \alpha_1v_1+\cdots+\alpha_pv_p=0_V
> \quad\Longrightarrow\quad
> \alpha_1=\cdots=\alpha_p=0_K.
> $$

#### La solución trivial

Tomando todos los coeficientes iguales a cero, cualquier combinación lineal da como resultado el vector nulo. Esta elección recibe el nombre de <mark style="background:#affad1">solución trivial</mark>.

>[!consecuencia]
>Una solución es *no trivial* cuando al menos uno de sus coeficientes es distinto de cero.

La independencia lineal exige que la solución trivial sea la única manera de obtener el vector nulo mediante una combinación lineal de los vectores del sistema. Es decir, un sistema de vectores es **linealmente independiente** cuando solo podemos obtener el vector nulo asignando el valor cero a todos los coeficientes de una combinación lineal. Cualquier otra elección de coeficientes dará lugar a un vector distinto del nulo.

> [!ejemplo] Independencia lineal en $\mathbb{R}^2$
> Consideremos el sistema $((1,0),(0,1))$. Si queremos obtener el vector nulo mediante una combinación lineal de estos vectores, debemos encontrar escalares $\alpha,\beta\in\mathbb{R}$ tales que
>
> $$
> \alpha(1,0)+\beta(0,1)=(0,0).
> $$
>
> Desarrollando la combinación lineal, obtenemos
>
> $$
> (\alpha,\beta)=(0,0).
> $$
>
> La igualdad obliga a que $\alpha=\beta=0$. Como no existe ninguna otra elección de coeficientes que permita obtener el vector nulo, el sistema es **linealmente independiente**.[^independencia]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué condición sobre las soluciones de $\alpha_1v_1+\cdots+\alpha_pv_p=0_V$ expresa independencia lineal?
===
> [!important] Respuesta
> La única solución debe ser la trivial: todos los coeficientes $\alpha_i$ son cero.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué es la solución trivial de una ecuación de combinación lineal igual a cero?
===
> [!important] Respuesta
> La que asigna cero a todos los coeficientes. Siempre existe; la independencia exige que sea la única.
```

### Dependencia lineal

> [!definicion] Sistema linealmente dependiente
> Una lista es **linealmente dependiente** si existe una combinación igual a $0_V$ con al menos un coeficiente no nulo.

Consideremos los vectores $v_1=(1,2)$ y $v_2=(3,6)$. Observemos que podemos multiplicar el primero por $3$ y restarle el segundo para obtener el vector nulo:

$$
3v_1-v_2=(3,6)-(3,6)=(0,0).
$$

>[!consecuencia]
>Hemos encontrado una combinación lineal que da como resultado el vector nulo sin necesidad de anular todos sus coeficientes. Esto basta para afirmar que el sistema es **linealmente dependiente**.

>[!note]
>En cambio, la combinación $0v_1+0v_2=0_V$ no nos proporciona ninguna información sobre la dependencia o independencia del sistema, puesto que la solución trivial existe para cualquier sistema de vectores.[^independencia]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué hay que exhibir para probar dependencia lineal?
===
> [!important] Respuesta
> Una combinación igual a cero cuyos coeficientes no sean todos nulos.
```

### Dependencia y generadores redundantes

#### Propiedad

> [!teorema] Dependencia y generadores redundantes
> Una lista $(v_1,\ldots,v_p)$ con $p\ge2$ es dependiente si y solo si alguno de sus vectores es [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|combinación lineal]] de los demás.[^a21-tpc-redundancia]

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Sea $\sum_i\alpha_iv_i=0_V$ una relación no trivial. Elegimos $j$ con $\alpha_j\ne0_K$ y despejamos usando su inverso:
>
> $$
> v_j=-\sum_{i\ne j}\frac{\alpha_i}{\alpha_j}v_i.
> $$
>
> Recíprocamente, si $v_j=\sum_{i\ne j}\beta_iv_i$, pasar todo al mismo miembro da una relación igual a cero con coeficiente $1_K\ne0_K$ en $v_j$. Por tanto la lista es dependiente. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|criterio de eliminación]] permite retirarlo sin cambiar el generado.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué permite despejar una relación lineal no trivial?
===
> [!important] Respuesta
> Un vector cuyo coeficiente sea no nulo queda como combinación de los restantes; puede eliminarse sin cambiar el generado.
```

### Un sistema de un solo vector

#### Propiedad

> [!teorema] Independencia de una lista de un solo vector
> Sea $V$ un espacio vectorial sobre $K$. La lista $(0_V)$ es linealmente dependiente. Para $v\in V\setminus\{0_V\}$, la lista $(v)$ es linealmente independiente.[^a21-un-vector]

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **Si el vector es $0_V$.** Buscamos un coeficiente $\alpha$ que cumpla $\alpha 0_V=0_V$. Cualquier escalar sirve por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Multiplicar el vector cero|regla del vector cero]]. Basta tomar uno que no sea cero:
>
> $$
> 1_K\,0_V=0_V,\qquad 1_K\ne0_K.
> $$
>
> Esa elección da una relación no trivial, así que $(0_V)$ es dependiente.
>
> **Si $v\ne0_V$.** Por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Condición de producto nulo|condición de producto nulo]],
>
> $$
> \alpha v=0_V\iff\alpha=0_K\ \lor\ v=0_V.
> $$
>
> Como $v\ne0_V$, solo queda $\alpha=0_K$. Por tanto, $(v)$ es independiente.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Cuándo es independiente una lista que consta de un solo vector $v$?
===
> [!important] Respuesta
> Si y solo si $v\ne0_V$. En ese caso $\alpha v=0_V$ obliga a que $\alpha=0_K$. Para $v=0_V$, el coeficiente $1_K$ ya da una relación no trivial.
```

### Ceros, repeticiones y sublistas

#### Propiedad

> [!propiedad] Qué ocurre al modificar una lista de vectores
> Para listas de vectores de un mismo espacio vectorial $V$ vale lo siguiente.[^a21-tpc-listas]
>
> 1. Una lista que contiene $0_V$ es dependiente.
> 2. Reordenar la lista conserva su independencia o su dependencia.
> 3. Añadir vectores a una lista dependiente da otra lista dependiente.
> 4. Toda sublista de una lista independiente es independiente.
> 5. Si la lista es independiente y se vuelve dependiente al añadir $w$, entonces $w$ es combinación lineal de los vectores de la lista original.

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **1. Un vector nulo.** Ponemos $1_K$ en el coeficiente de $0_V$ y $0_K$ en los demás. Esa combinación vale $0_V$ y tiene un coeficiente no nulo.
>
> **2. Un cambio de orden.** Si $w_i=v_{\sigma(i)}$ para una permutación $\sigma$, la relación toma la forma
>
> $$
> \sum_{i=1}^{p}\alpha_{\sigma(i)}w_i=\sum_{i=1}^{p}\alpha_i v_i.
> $$
>
> Los coeficientes también quedan reordenados. Alguno es no nulo antes de la permutación si y solo si lo es después.
>
> **3 y 4. Añadir o retirar vectores.** Una relación de dependencia en la lista corta también vale en la larga si ponemos cero en los coeficientes de los vectores añadidos. Por la misma razón, una lista independiente no puede contener una sublista dependiente.
>
> **5. Cuando la lista ampliada es dependiente.** En una relación no trivial
>
> $$
> \alpha_1v_1+\cdots+\alpha_pv_p+\beta w=0_V,
> $$
>
> el coeficiente $\beta$ tiene que ser distinto de cero. Con $\beta=0_K$, la independencia de los $v_i$ obligaría a que todos los $\alpha_i$ fueran cero. Al despejar $w$ queda
>
> $$
> w=-\beta^{-1}\sum_{i=1}^{p}\alpha_i v_i.
> $$

Dos vectores repetidos también dan una relación de dependencia. Si $v_i=v_j$ con $i\ne j$, basta tomar $1_Kv_i+(-1_K)v_j=0_V$ y poner a cero los demás coeficientes. En el [[#Independencia, bases y coordenadas|ejemplo del inicio]], los tres vectores eran distintos y no nulos. Aun así, el tercero era suma de los otros dos.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Puede una lista independiente contener el vector cero o dos vectores repetidos?
===
> [!important] Respuesta
> No: cualquiera de esos casos proporciona una relación lineal no trivial. Evitar ambos casos no garantiza independencia.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué ocurre con la independencia al tomar una sublista?
===
> [!important] Respuesta
> Una sublista de una lista independiente sigue siendo independiente. Una lista que contiene una sublista dependiente es dependiente.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué ocurre con la independencia lineal al reordenar una lista de vectores?
===
> [!important] Respuesta
> Se conserva. Cada relación entre los vectores de una lista da una relación con los mismos coeficientes reordenados en la otra.
```

### Decidir con una matriz

Para decidir si $(v_1,\ldots,v_p)$ es independiente, buscamos **qué coeficientes** hacen que la combinación dé cero. Cuando los vectores están en $K^n$, podemos hacer esa búsqueda por [[Matemáticas/Álgebra lineal/Eliminación de Gauss|eliminación de Gauss]]: ponemos los vectores como columnas y dejamos sus coeficientes como incógnitas.

#### Propiedad

> [!teorema] Independencia, solución única y rango
> Sean $v_1,\ldots,v_p\in K^n$ y $A=[v_1\ \cdots\ v_p]\in M_{n\times p}(K)$. Son equivalentes:[^a21-independencia-matricial]
>
> 1. La lista $(v_1,\ldots,v_p)$ es linealmente independiente.
> 2. El sistema homogéneo $AX=0_{K^n}$ es determinado.
> 3. $r(A)=p$.

Aquí **determinado** significa que hay una sola solución. El sistema es homogéneo y $X=0_{K^p}$ siempre lo resuelve, así que ésa debe ser la única.

#### Demostración

> [!demostracion] Demostración
> Si $X=(x_1,\ldots,x_p)^T$, el [[Matemáticas/Álgebra lineal/Producto matricial#Lectura por columnas y propiedades|producto por columnas]] da
>
> $$
> \underbrace{\begin{bmatrix}v_1&\cdots&v_p\end{bmatrix}}_{A}
> \underbrace{\begin{bmatrix}x_1\\\vdots\\x_p\end{bmatrix}}_{X}
> =x_1v_1+\cdots+x_pv_p.
> $$
>
> Por tanto, la ecuación de la combinación nula y el sistema $AX=0_{K^n}$ tienen exactamente las mismas soluciones. La lista es <mark style="background:#affad1">independiente</mark> si todos los coeficientes tienen que ser cero, y <mark style="background:#ff4d4f">dependiente</mark> si alguna elección no nula resuelve el sistema.
>
> En la forma escalonada de $A$, cada columna sin pivote deja una [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales#7. Sistemas compatibles e interpretación de las variables libres|variable libre]]. Si queda alguna, podemos darle un valor no nulo y obtener una solución distinta de cero. Si hay un pivote en cada columna, la sustitución hacia atrás da cero para todas las incógnitas.
>
> Hay $p$ incógnitas y el [[Matemáticas/Álgebra lineal/Rango de una matriz|rango]] cuenta los pivotes. Así, la solución es única exactamente cuando $r(A)=p$.

#### Ejemplos — Un pivote en cada columna

> [!ejemplo]- Comparar dos reducciones
> Partimos en ambos casos de $v_1=(1,2)$ y aplicamos la misma operación de fila.
>
> **Con $v_2=(2,3)$.**
>
> $$
> \begin{bmatrix}1&2\\2&3\end{bmatrix}
> \xrightarrow{L_2\gets L_2-2L_1}
> \begin{bmatrix}1&2\\0&-1\end{bmatrix}.
> $$
>
> La segunda ecuación da $x_2=0$ y la primera da $x_1=0$. Los dos pivotes dan rango $2$, así que la lista es independiente.
>
> **Con $v_2=(2,4)$.**
>
> $$
> \begin{bmatrix}1&2\\2&4\end{bmatrix}
> \xrightarrow{L_2\gets L_2-2L_1}
> \begin{bmatrix}1&2\\0&0\end{bmatrix}.
> $$
>
> Solo queda $x_1+2x_2=0$. Si $x_2=1$, entonces $x_1=-2$. Estamos leyendo en la matriz la relación $-2v_1+v_2=0$. Hay un solo pivote, el rango es $1$ y la lista es dependiente.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué revela la reducción de una matriz sobre la independencia de sus columnas?
===
> [!important] Respuesta
> Son independientes si cada columna es pivote, es decir, si el sistema homogéneo no tiene variables libres y $r(A)$ coincide con el número de columnas.
```

### Mediante el determinante
Cuando el número de vectores coincide con el número de componentes de cada uno de ellos ($p=n$), la matriz es cuadrada. En este caso, también podemos recurrir al determinante.

> [!consecuencia] Criterio de independencia mediante el determinante
> Un sistema de $n$ vectores de $K^n$ es linealmente independiente si y solo si
>
> $$
> \boxed{\det(A)\neq 0.}
> $$

Por el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Criterio determinantal|criterio determinantal]], $\det A\ne0_K$ equivale a que $A$ sea invertible. En una matriz cuadrada, esto exige un pivote por columna.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> Si $A$ tiene como columnas $n$ vectores de $K^n$, ¿cómo se comprueba su independencia con un determinante?
===
> [!important] Respuesta
> Los vectores son independientes si y solo si $\det A\ne0_K$.
```

### Conclusiones

> [!danger] Advertencia
> Representación matricial de vectores abstractos
> Cuando trabajamos con otros espacios vectoriales, como los de matrices o polinomios, los elementos del sistema no son necesariamente columnas de escalares.

>[!opcional]
>Para aplicar los criterios matriciales anteriores, debemos representar primero cada vector mediante sus coordenadas respecto a una misma base del espacio vectorial, concepto que desarrollaremos más adelante.[^matriz]

## Bases y construcción

### Base

Al estudiar los sistemas generadores hemos visto que podemos construir todos los vectores de un espacio a partir de otros, aunque algunos de los generadores puedan resultar redundantes. Nos interesa ahora encontrar sistemas que conserven esa capacidad generadora sin presentar relaciones de dependencia lineal entre sus vectores.

Esta idea da lugar a uno de los conceptos fundamentales del álgebra lineal: la *base de un espacio vectorial*.

> [!definicion] Base y base ordenada
> Sea $V$ un espacio vectorial sobre un cuerpo $K$. Un conjunto de vectores $\mathcal{B}$ de $V$ es una **base** de $V$ si cumple dos condiciones:
>
> - Sus vectores son linealmente independientes.
> - Sus vectores generan todo el espacio vectorial $V$.
>
> Si fijamos un orden en los elementos de una base finita, obtenemos una **base ordenada**, que denotamos por
>
> $$
> \mathcal{B}=(b_1,\ldots,b_n).
> $$

La importancia de reunir ambas propiedades reside en que la generación garantiza que cualquier vector del espacio pueda expresarse como combinación lineal de los vectores de la base, mientras que la independencia lineal garantiza que los coeficientes de dicha combinación sean únicos.

> [!idea] Existencia y unicidad
> Una base nos permite expresar cualquier vector del espacio mediante una **única combinación lineal** de sus elementos.
>
> - Generación $\longrightarrow$ existencia.
> - Independencia lineal $\longrightarrow$ unicidad.

Si reordenamos los vectores de una base, obtenemos otra base del mismo espacio. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|generado]] sigue siendo el mismo y la [[#Ceros, repeticiones y sublistas|independencia se conserva al permutar los vectores]]. El orden sí determina dónde se escribe cada coeficiente en la [[#Columna de coordenadas|columna de coordenadas]].[^a21-cierre]

> [!ejemplo] Importancia del orden de una base
> Consideremos dos bases ordenadas de $\mathbb{R}^2$ formadas por los mismos vectores:
>
> $$
> \begin{aligned}
> \mathcal{B}_1&=((1,0),(0,1)),\\
> \mathcal{B}_2&=((0,1),(1,0)).
> \end{aligned}
> $$
>
> Podemos expresar un vector $v=(a,b)$ respecto a cualquiera de ellas:
>
> $$
> \begin{aligned}
> v&=a(1,0)+b(0,1),\\
> v&=b(0,1)+a(1,0).
> \end{aligned}
> $$
>
> Sus coordenadas respecto a cada base son, respectivamente,
>
> $$
> [v]_{\mathcal{B}_1}=
> \begin{bmatrix}
> a\\b
> \end{bmatrix},
> \qquad
> [v]_{\mathcal{B}_2}=
> \begin{bmatrix}
> b\\a
> \end{bmatrix}.
> $$
>
> Al intercambiar los dos vectores de la base, se intercambian las dos coordenadas de $v$.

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

### La base del espacio nulo

La lista vacía $\varnothing$ es independiente. Una relación de dependencia requeriría al menos un coeficiente distinto de cero, y en esa lista no hay coeficientes. Como además [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Qué genera el conjunto vacío|genera]] $\{0_V\}$, la lista vacía es una base del espacio nulo.[^a21-cierre]

La lista $(0_V)$ genera el mismo espacio, pero es [[#Un sistema de un solo vector|linealmente dependiente]]. Quitar su único vector conserva el generado y deja una base.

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

### Añadir un vector conservando la independencia

#### Propiedad

> [!teorema] Cuándo se puede ampliar una lista independiente
> Si $(v_1,\ldots,v_p)$ es independiente, la lista $(v_1,\ldots,v_p,w)$ es independiente si y solo si
>
> $$
> \boxed{w\notin\langle v_1,\ldots,v_p\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración
> Si la lista ampliada es dependiente, el [[#Ceros, repeticiones y sublistas|criterio anterior]] da $w\in\langle v_1,\ldots,v_p\rangle$.
>
> Si $w$ pertenece al generado, escribimos $w=\sum_{i=1}^{p}\alpha_i v_i$. Entonces
>
> $$
> \sum_{i=1}^{p}\alpha_i v_i-w=0_V.
> $$
>
> El coeficiente $-1_K$ de $w$ hace que la relación sea no trivial. Así, la lista ampliada es dependiente exactamente cuando $w$ pertenece al generado.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Dado un sistema linealmente independiente $(v_1,\ldots,v_p)$, ¿qué condición debe satisfacer un nuevo vector $w$ para que el sistema ampliado siga siendo independiente?
===
> [!important] Respuesta
> Debe cumplirse que
>
> $$
> w\notin\langle v_1,\ldots,v_p\rangle.
> $$
>
> Es decir, $w$ no puede expresarse como combinación lineal de los vectores del sistema original.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Por qué añadir un vector exterior al subespacio generado por un sistema independiente conserva su independencia lineal?
===
> [!important] Respuesta
> Partimos de
>
> $$
> \sum_{i=1}^{p}\alpha_iv_i+\beta w=0_V.
> $$
>
> Si $\beta\neq0_K$, podemos despejar $w$ y expresarlo como combinación lineal de los vectores originales, contradiciendo la hipótesis.
>
> Por tanto, $\beta=0_K$ y, por la independencia del sistema original, todos los $\alpha_i$ son también nulos.
>
> La solución trivial es la única posible.
```

### Extraer una base de generadores

Si una lista generadora finita es dependiente, el [[#Dependencia y generadores redundantes|criterio de redundancia]] permite quitar un vector sin cambiar lo que genera. Se repite mientras quede alguna dependencia. Si solo queda $0_V$, se retira también, porque $\langle\varnothing\rangle=\{0_V\}$. Como la lista se acorta en cada paso, el proceso termina con una lista independiente que aún genera el espacio.[^construccion]

> [!corolario] Existencia de una base finita
> Todo espacio vectorial finitamente generado admite una base finita. Para $V=\{0_V\}$, el proceso deja la lista vacía.[^a22-existencia]


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Por qué un espacio vectorial finitamente generado admite una base finita?
===
> [!important] Respuesta
> De una lista generadora finita se pueden retirar los vectores redundantes hasta obtener una lista independiente que todavía genera el espacio.
```

#### Ejemplo trabajado — retirar dos generadores redundantes

Consideremos el sistema formado por los vectores de $\mathbb{R}^3$

$$
\begin{aligned}
v_1&=(1,0,1),\\
v_2&=(2,0,2),\\
v_3&=(0,1,1),\\
v_4&=(1,1,2).
\end{aligned}
$$

Observamos que existen dos relaciones de dependencia lineal:

$$
\begin{aligned}
v_2&=2v_1,\\
v_4&=v_1+v_3.
\end{aligned}
$$

Los vectores $v_2$ y $v_4$ pueden construirse a partir de $v_1$ y $v_3$, por lo que podemos eliminarlos sin alterar el subespacio generado:

$$
\langle v_1,v_2,v_3,v_4\rangle
=\langle v_1,v_3\rangle.
$$

Solo nos queda comprobar la independencia lineal del sistema $(v_1,v_3)$. Para ello, planteamos

$$
av_1+bv_3=0_{\mathbb{R}^3}.
$$

Desarrollando la combinación lineal,

$$
a(1,0,1)+b(0,1,1)=(a,b,a+b)=(0,0,0).
$$

Las dos primeras componentes nos permiten concluir directamente que $a=b=0$. Por tanto, el sistema es linealmente independiente.

Además, cualquier vector del subespacio generado tiene la forma

$$
(a,b,a+b),
$$

que corresponde al plano de ecuación $z=x+y$. Hemos obtenido, por tanto, una base de dicho plano:

$$
\boxed{\mathcal{B}=\big((1,0,1),(0,1,1)\big).}
$$

Si ponemos los generadores como columnas de una matriz, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz#Bases por reducción|criterio de las columnas pivote]] permite localizar de una vez los vectores que forman una base.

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
> Se eliminan vectores que sean combinación de los restantes hasta obtener una lista independiente con el mismo generado. Mediante Gauss, se toman las columnas pivote de la matriz original.
```

### Completar una lista independiente

Si $V$ está generado por una lista finita, podemos recorrer sus generadores y añadir sólo los que no pertenezcan al generado de la lista independiente actual. Cada incorporación preserva la independencia por la propiedad anterior. Al terminar, todos los generadores de $V$ pertenecen al generado de la lista construida, que por tanto es una base de $V$.[^construccion]

En $\mathbb R^3$, partimos de $u_1=(1,1,0)$. El vector $u_2=(0,1,1)$ no es múltiplo de $u_1$. Tampoco $u_3=(1,0,0)$ está en su generado: la ecuación $a(1,1,0)+b(0,1,1)=(1,0,0)$ exigiría $a=1$, $b=0$ y $a+b=0$, incompatible. Los tres son independientes y generan $\mathbb R^3$: para cualquier $(x,y,z)$ podemos tomar

$$
(x,y,z)=(y-z)u_1+zu_2+(x-y+z)u_3.
$$

Además, el determinante de la matriz con estas columnas es $1$; esto confirma el cálculo sin sustituir la construcción.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> ¿Cómo se completa una lista independiente a una base en un espacio finitamente generado?
===
> [!important] Respuesta
> Se añaden generadores externos al generado actual. Se conserva la independencia y el proceso finito acaba generando todo el espacio.
```

## Dimensión

### Sustituir un generador

#### Propiedad

> [!propiedad] Sustituir un vector sin cambiar el generado
> Sean $v_1,\ldots,v_p$ vectores de $V$ y $w=\sum_{i=1}^{p}\alpha_i v_i$, con $\alpha_j\ne0_K$ para algún $j$. Entonces[^a22-tpc-sustitucion]
>
> $$
> \boxed{\langle v_1,\ldots,v_j,\ldots,v_p\rangle
> =\langle v_1,\ldots,w,\ldots,v_p\rangle},
> $$
>
> donde $w$ ocupa el lugar de $v_j$.

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Cada vector de la nueva lista pertenece al generado de la antigua, incluido $w$, por hipótesis. Para ver la inclusión en sentido contrario, basta recuperar el único vector retirado.
>
> $$
> v_j=\alpha_j^{-1}\left(w-\sum_{i\ne j}\alpha_i v_i\right).
> $$
>
> Es una combinación de los vectores de la nueva lista. Cada lista genera a la otra y, por tanto, los dos subespacios coinciden.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Si $w$ es combinación de $v_1,\ldots,v_p$, ¿cuándo permite la fórmula sustituir $v_j$ por $w$ sin alterar el generado?
===
> [!important] Respuesta
> Cuando el coeficiente de $v_j$ es no nulo. Así se puede despejar $v_j$ como combinación de $w$ y de los vectores conservados.
```

### Cota entre independencia y generación

#### Propiedad

> [!teorema] Cota entre independencia y generación
> Si $s_1,\ldots,s_m$ generan $V$ y $t_1,\ldots,t_k$ son independientes, entonces $k\le m$.[^dimension]
>

#### Demostración

> [!demostracion] Demostración
> Sustituiremos generadores por los $t_i$ sin perder la generación. Al principio la lista $(s_1,\ldots,s_m)$ genera $V$.
>
> Supongamos que ya hemos incorporado $t_1,\ldots,t_j$ y conservado $m-j$ generadores antiguos, manteniendo una lista generadora de longitud $m$. Para incorporar $t_{j+1}$, lo expresamos en esa lista:
>
> $$
> t_{j+1}=\sum_{i=1}^{j}a_it_i+\sum_{\ell=1}^{m-j}b_\ell s_\ell'.
> $$
>
> Algún $b_\ell$ es no nulo. Si todos fueran cero, $t_{j+1}$ sería combinación de $t_1,\ldots,t_j$, en contra de su independencia. El [[#Sustituir un generador|criterio de sustitución]] permite cambiar ese $s_\ell'$ por $t_{j+1}$ y conservar el generado.
>
> Tras $m$ sustituciones no queda ningún generador antiguo. Si hubiera un $t_{m+1}$, tendría que ser combinación de $t_1,\ldots,t_m$, de nuevo en contradicción con la independencia. Por tanto $k\le m$.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Qué cota relaciona una lista independiente con una lista generadora del mismo espacio?
===
> [!important] Respuesta
> La lista independiente no puede tener más vectores que la generadora. El lema de intercambio permite sustituir generadores por los independientes sin perder generación.
```

### Todas las bases finitas tienen la misma longitud

#### Propiedad

> [!corolario] Todas las bases finitas tienen la misma longitud
> Si $B$ y $C$ son bases finitas de $V$, entonces $|B|=|C|$.[^dimension]
>

#### Demostración

> [!demostracion] Demostración
> Como $B$ es independiente y $C$ genera, la cota anterior da $|B|\le|C|$. Intercambiamos los papeles: $C$ es independiente y $B$ genera, luego $|C|\le|B|$. Las dos desigualdades obligan a $|B|=|C|$.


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
> Si $V$ admite una base finita, su [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#La dimensión está bien definida|dimensión sobre $K$]], $\dim_K V$, es el número de vectores de cualquiera de sus bases. Si no admite una base finita, se dice que tiene dimensión infinita.

El resultado anterior garantiza que el número no depende de la base elegida. La [[#La base del espacio nulo|base del espacio nulo]] tiene cero vectores, así que $\dim_K\{0_V\}=0$. El espacio $K[x]$ tiene dimensión infinita porque no admite generadores finitos.[^dimension]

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

Las bases canónicas permiten contar:

| Espacio sobre $K$ | Base | Dimensión |
|---|---|---|
| $K^n$ | $e_1,\ldots,e_n$ | $n$ |
| $P_d(K)$ | $1,x,\ldots,x^d$ | $d+1$ |
| $M_{m\times n}(K)$ | $E_{ij}$, con un $1_K$ en $(i,j)$ y ceros en el resto | $mn$ |

En cada caso, los coeficientes de un objeto dan su escritura en la base: componentes, coeficientes del polinomio o entradas matriciales. Si una combinación es cero, todos esos coeficientes son cero; así se comprueban generación e independencia.[^dimension]

Sobre $\mathbb C$, $(1)$ es base de $\mathbb C$. Sobre $\mathbb R$, la escritura única $a+bi$ da la base $(1,i)$. En $\mathbb C^n$ se obtiene, del mismo modo, la base real $(e_1,ie_1,\ldots,e_n,ie_n)$, de longitud $2n$.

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

### Criterios en dimensión $n$

La [[#Cota entre independencia y generación|cota de intercambio]] da dos límites si $\dim_K V=n$. Una lista independiente tiene a lo sumo $n$ vectores y una lista generadora tiene al menos $n$.[^dimension]

#### Propiedad

> [!propiedad] Tres criterios para una lista de $n$ vectores
> Sea $\dim_K V=n$. Para una lista $(v_1,\ldots,v_n)$ de vectores de $V$ son equivalentes las afirmaciones siguientes.[^a23a-criterio]
>
> 1. La lista es una base de $V$.
> 2. La lista es linealmente independiente.
> 3. La lista genera $V$.

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **$1\Rightarrow2$.** Toda base es independiente por definición.
>
> **$2\Rightarrow3$.** Si la lista no generase $V$, podríamos añadirle un vector de $V$ exterior a su generado. Por el [[#Añadir un vector conservando la independencia|criterio de ampliación]], tendríamos $n+1$ vectores independientes, por encima de la cota $n$.
>
> **$3\Rightarrow1$.** De la lista generadora se puede [[#Extraer una base de generadores|extraer una base]]. Esa base tiene $n$ vectores. Como la lista inicial ya tenía $n$, no hizo falta retirar ninguno.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Cuándo basta una sola de las condiciones de base: generar o ser independiente?
===
> [!important] Respuesta
> Cuando la lista tiene exactamente $n$ vectores en un espacio de dimensión $n$. Entonces cualquiera de las dos condiciones implica que es base.
```

### Dimensión de un subespacio

Sea $F$ un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|subespacio]] de $V$ y sea $\dim_K V=n$. Para construir una base de $F$, partimos de la lista vacía y añadimos vectores de $F$ exteriores al generado actual. La lista permanece independiente en $V$, así que no puede pasar de $n$ vectores. El proceso termina cuando la lista genera $F$. En particular, $F$ también tiene dimensión finita.[^a23a-subespacio-finito]

#### Propiedad

> [!propiedad] Dimensión e inclusión
> Si $F$ es un subespacio de $V$ y $V$ tiene dimensión finita, entonces[^a23a-tpc-dimension]
>
> $$
> \boxed{\dim_K F\le\dim_K V,\qquad
> \dim_K F=\dim_K V\ \Longrightarrow\ F=V.}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Sea $(u_1,\ldots,u_k)$ una base de $F$. La lista es independiente también en $V$, de modo que $k\le n$.
>
> Si $k=n$, los [[#Criterios en dimensión $n$|criterios para una lista de $n$ vectores]] dicen que la lista también es base de $V$. Así,
>
> $$
> F=\langle u_1,\ldots,u_n\rangle=V.
> $$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Si $F$ es un subespacio de un espacio finito-dimensional $V$ y ambos tienen la misma dimensión, ¿qué se puede concluir?
===
> [!important] Respuesta
> Que $F=V$. Una base de $F$ es independiente en $V$ y tiene tantos vectores como la dimensión de $V$, así que también lo genera.
```

## Coordenadas en una base

Las [[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base|coordenadas]] se definen respecto a una base ordenada fija.

### Existencia y unicidad de las coordenadas

#### Propiedad

> [!teorema] Existencia y unicidad de las coordenadas
> En una base ordenada $B=(b_1,\ldots,b_n)$, cada $v\in V$ se escribe de forma única como $v=\sum_{i=1}^n\alpha_ib_i$.[^coordenadas]
>

#### Demostración

> [!demostracion] Demostración
> La existencia se debe a que $B$ genera $V$. Para la unicidad, supongamos dos escrituras:
>
> $$
> v=\sum_{i=1}^n\alpha_ib_i=\sum_{i=1}^n\beta_ib_i.
> $$
>
> Al restarlas,
>
> $$
> \sum_{i=1}^n(\alpha_i-\beta_i)b_i=0_V.
> $$
>
> La independencia de $B$ obliga a $\alpha_i-\beta_i=0_K$ para todo $i\in\{1,\ldots,n\}$. Por tanto $\alpha_i=\beta_i$ en cada posición.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - coordenadas
---
> [!note] Pregunta
> ¿Por qué una base da coordenadas únicas?
===
> [!important] Respuesta
> La generación asegura existencia. Restar dos escrituras daría una relación igual a cero; la independencia obliga a que todos los coeficientes correspondientes coincidan.
```


### Columna de coordenadas

> [!definicion] Coordenadas en una base ordenada
> Si $v=\alpha_1b_1+\cdots+\alpha_nb_n$, su **columna de coordenadas** en $B$ es
>
> $$
> [v]_B=\begin{pmatrix}\alpha_1\\\vdots\\\alpha_n\end{pmatrix}\in K^n.
> $$

Para $C=((1,1),(1,-1))$ y $v=(3,1)$, buscamos $v=a(1,1)+b(1,-1)$. Comparar componentes da $a+b=3$ y $a-b=1$. Sumando obtenemos $2a=4$ y después $b=1$. Así,

$$
[v]_C=\begin{pmatrix}2\\1\end{pmatrix},\qquad
2(1,1)+(1,-1)=(3,1).
$$

En la base canónica $E$, la columna es $(3,1)^T$. Ambas columnas reconstruyen el mismo vector en sus respectivas bases.[^coordenadas]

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
>
> ![Coordenadas en una base oblicua](assets/04-bases-y-coordenadas-anki.png)
```

## Matrices de cambio de base

> [!ampliacion] Ampliación · Cambio de coordenadas
> Las coordenadas de un mismo vector dependen de la base. Si conocemos su columna en una base, una matriz de cambio permite obtener la columna en otra.[^cambio]

### Convención de partida y llegada

> [!definicion] Matriz de cambio de coordenadas
> Para bases ordenadas $B,C$ de un mismo espacio de dimensión $n$, $P_{C\leftarrow B}$ es la matriz que satisface
>
> $$
> \boxed{[v]_C=P_{C\leftarrow B}[v]_B\quad(\forall v\in V).}
> $$

El subíndice indica el recorrido $B\to C$. La matriz multiplica **columnas de coordenadas**; no cambia el vector $v$.[^cambio]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cambio-de-base
---
> [!note] Pregunta
> ¿En qué sentido transforma coordenadas la matriz $P_{C\leftarrow B}$?
===
> [!important] Respuesta
> De la base $B$ a la base $C$: $[v]_C=P_{C\leftarrow B}[v]_B$.
```

### Columnas de la matriz de cambio

#### Propiedad

> [!teorema] Columnas de la matriz de cambio
> La columna $j$ de $P_{C\leftarrow B}$ es $[b_j]_C$:[^cambio]
>
> $$
> \boxed{P_{C\leftarrow B}=\bigl[[b_1]_C\ \cdots\ [b_n]_C\bigr].}
> $$

#### Demostración

> [!demostracion] Demostración
> Escribimos $v=\sum_j\alpha_jb_j$. Al expresar cada $b_j$ en $C$ y distribuir, la columna de coeficientes resultante es
>
> $$
> [v]_C=\sum_j\alpha_j[b_j]_C.
> $$
>
> Por la regla de columnas del producto matricial, esto es $P_{C\leftarrow B}[v]_B$ para la matriz indicada. Además, cualquier matriz que cumpla la definición debe enviar $[b_j]_B=e_j$ a $[b_j]_C$. Como multiplicar por $e_j$ selecciona la columna $j$, todas sus columnas quedan determinadas.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cambio-de-base
---
> [!note] Pregunta
> En $[v]_C=P_{C\leftarrow B}[v]_B$, ¿qué representa la columna $j$ de $P_{C\leftarrow B}$?
===
> [!important] Respuesta
> Las coordenadas en la base de llegada $C$ del vector $b_j$, el $j$-ésimo vector de la base de partida $B$.
```

### De la base canónica a la base oblicua

Para $E=((1,0),(0,1))$ y $C=((1,1),(1,-1))$, resolver $(x,y)=a(1,1)+b(1,-1)$ da $a=(x+y)/2$ y $b=(x-y)/2$. Por tanto,

$$
P_{C\leftarrow E}=\begin{pmatrix}\frac12&\frac12\\[2pt]\frac12&-\frac12\end{pmatrix}.
$$

En particular,

$$
P_{C\leftarrow E}\begin{pmatrix}3\\1\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix},
$$

coherente con el cálculo anterior. La matriz inversa se construye directamente colocando los vectores de $C$ en columnas:

$$
P_{E\leftarrow C}=\begin{pmatrix}1&1\\1&-1\end{pmatrix}.
$$

Su producto en ambos órdenes con $P_{C\leftarrow E}$ es $I_2$.
### Componer cambios de base

#### Propiedad

> [!teorema] Componer cambios de base
> Para bases $B,D,C$ de $V$,[^composicion]
>
> $$
> \boxed{P_{C\leftarrow B}=P_{C\leftarrow D}P_{D\leftarrow B}.}
> $$

#### Demostración

> [!demostracion] Demostración
> Aplicamos primero el cambio $B\to D$ y después $D\to C$:
>
> $$
> [v]_C=P_{C\leftarrow D}[v]_D
> =P_{C\leftarrow D}P_{D\leftarrow B}[v]_B.
> $$
>
> Esto vale para todo $v\in V$. Por la unicidad de la [[#Convención de partida y llegada|matriz de cambio]], el producto es $P_{C\leftarrow B}$.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cambio-de-base
---
> [!note] Pregunta
> ¿Cómo se compone un cambio de base $B\to D$ con otro $D\to C$?
===
> [!important] Respuesta
> $P_{C\leftarrow B}=P_{C\leftarrow D}P_{D\leftarrow B}$; actúa primero la matriz de la derecha.
```

### Invertir el cambio de base

#### Propiedad

> [!teorema] Invertir el cambio de base
> Para bases $B,C$,[^composicion]
>
> $$
> \boxed{P_{B\leftarrow C}=P_{C\leftarrow B}^{-1}.}
> $$

#### Demostración

> [!demostracion] Demostración
> Cambiar de $B$ a $C$ y volver a $B$ deja todas las coordenadas iguales. La fórmula de composición da
>
> $$
> P_{B\leftarrow C}P_{C\leftarrow B}=P_{B\leftarrow B}=I_n.
> $$
>
> Hacer el recorrido en el otro orden da $P_{C\leftarrow B}P_{B\leftarrow C}=I_n$. Ambas matrices son inversas.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cambio-de-base
---
> [!note] Pregunta
> ¿Cómo se obtiene la matriz del cambio de coordenadas inverso?
===
> [!important] Respuesta
> Invirtiendo la matriz del cambio original: $P_{B\leftarrow C}=(P_{C\leftarrow B})^{-1}$.
```

> [!recuerda] Condiciones de validez
> Los recuentos y matrices de esta nota se formulan en dimensión finita. Una base tiene que generar **el espacio declarado**, no sólo el generado de sus propios vectores. Para aplicar el [[Matemáticas/Álgebra lineal/Determinantes|criterio del determinante]], la matriz debe ser cuadrada.

## 📚 Fuentes

### Alcance curricular

Las aulas 21–23 desarrollan independencia, bases, coordenadas y dimensión. La sección de matrices de cambio de base sigue los apuntes del IST.[^cambio]

[^a21-independencia-matricial]: Mário Branco, FCUL, *ALGA 2026/27*, Aula 21, «Independência linear — Base», 04/11/2026, diapositiva 6 de 16. Allí se enuncian las tres condiciones equivalentes. La demostración desarrolla el producto por columnas y el recuento de pivotes. Los dos cálculos comparativos son ejemplos añadidos. [Aula 21, diap. 6](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=6).
[^a21-un-vector]: Misma fuente, diapositiva 7 de 16. El rótulo «Dem.: TPC» corresponde a la proposición completa, incluidos los dos casos de una lista con un único vector. [Aula 21, diap. 7](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=7).

[^a21-cierre]: Mário Branco, FCUL, *ALGA 2026/27*, «Independência linear — Base», Aula 21, diapositiva 16. Archivo «Aula 21 - Independencia Linear y Bases.pdf». Permutación de una base, independencia del sistema vacío y base del espacio nulo.

[^a21-tpc-redundancia]: Aula 21, diapositiva 9. El criterio de dependencia por redundancia se deja como TPC. [Aula 21, diap. 9](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=9).
[^a21-tpc-listas]: Aula 21, diapositiva 10. Los cinco apartados de la proposición constituyen un solo TPC. [Aula 21, diap. 10](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=10).
[^a22-existencia]: Aula 22, «Base e dimensão», diapositiva 8. Corolario de existencia de una base para un espacio finitamente generado. [Aula 22, diap. 8](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=8).
[^a22-tpc-sustitucion]: Aula 22, diapositiva 8. La proposición sobre sustitución de un generador se deja como TPC. [Aula 22, diap. 8](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=8).
[^a23a-criterio]: Continuación de «Base e dimensão», archivo de la primera parte del Aula 23, diapositiva 2. El TPC pide probar $1\Rightarrow2$, $2\Rightarrow3$ y $3\Rightarrow1$. [Aula 23 (1.ª parte), diap. 2](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=2).
[^a23a-subespacio-finito]: Mismo archivo, diapositiva 6. Existencia de una lista generadora finita para un subespacio de un espacio finitamente generado. [Aula 23 (1.ª parte), diap. 6](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=6).
[^a23a-tpc-dimension]: Mismo archivo, diapositiva 7. La desigualdad de dimensiones y el caso de igualdad forman un solo TPC. [Aula 23 (1.ª parte), diap. 7](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=7).

### Fuentes académicas

[^independencia]: Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §3.21, definición 3.22 y ejemplos 3.23, pp. 44–46: independencia, dependencia y despeje de un vector redundante. Aula 21, diapositivas 2–3 y 8–9: definición y criterio del generador redundante. [Aula 21, diap. 2](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=2) · [Aula 21, diap. 9](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=9).
[^bases]: Misma fuente, §3.21 y §3.42, definición 3.43, p. 55: base y base ordenada. Aula 21, diapositivas 11–16: definición y bases canónicas. [Aula 21, diap. 11](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=11).
[^matriz]: [Margalit y Rabinoff, *Interactive Linear Algebra*, §2.7](https://textbooks.math.gatech.edu/ila/dimension.html), bases de espacios de columnas y relación con pivotes. La restricción a columnas de $K^m$ se explicita aquí.
[^construccion]: IST, proposiciones 3.25–3.26 y corolarios 3.27 y 3.29, pp. 47–49: pruebas de incorporación, extracción y extensión. Adaptación a listas finitas, con ejemplos calculados aquí. Aula 22, diapositivas 6–8, y Aula 23, primera parte, diapositiva 4: extracción y completamiento. [Aula 22, diap. 6](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=6) · [Aula 23 (1.ª parte), diap. 4](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=4).
[^dimension]: IST, lema 3.28 y teorema 3.30, pp. 48–49; definición 3.31 y ejemplos 3.32–3.33, pp. 49–50. La prueba de la cota adapta el intercambio por sustituciones sucesivas; se conservan el coeficiente no nulo, su despeje y el argumento de finitud. Aula 22, diapositivas 9–11 y 14–17: Steinitz, longitud de las bases y dimensión. [Aula 22, diap. 9](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=9) · [Aula 22, diap. 14](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=14).
[^coordenadas]: IST, argumento de unicidad tras el ejemplo 3.23, p. 46, y definición 3.44, p. 55. Adaptación de notación; ejemplo oblicuo calculado aquí. Aula 22, diapositivas 2–5: representación única y coordenadas. [Aula 22, diap. 2](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=2) · [Aula 22, diap. 4](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=4).
[^cambio]: IST, desarrollo y proposición 3.46, pp. 56–57: existencia, columnas y unicidad de la matriz de cambio.
[^composicion]: IST, proposición 3.48 y prueba completa, pp. 57–58: composición e inversa; se adapta $S_{B\to C}$ a $P_{C\leftarrow B}$.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Trabaja una pregunta cada vez y espera la respuesta. Una base es independiente y generadora; la dimensión finita cuenta sus vectores. Recupera el despeje de un generador redundante, la ampliación por un vector externo al generado y el argumento de intercambio que limita las listas independientes. Para coordenadas usa $C=((1,1),(1,-1))$ y $v=(3,1)$: $[v]_C=(2,1)^T$. Fija siempre $[v]_C=P_{C\leftarrow B}[v]_B$ y la columna $j$ igual a $[b_j]_C$. Pide reconstruir existencia, unicidad y sentido de las matrices antes de calcular. Usa los ejemplos desarrollados y el boletín existente; no generes ejercicios nuevos. Si hay error, ofrece una pista y deja que el estudiante continúe.
