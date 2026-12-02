---
schema: nabla-phi-note/v1
title: Combinaciones lineales y espacio generado
aliases:
  - Combinaciones lineales y span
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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|Subespacios vectoriales]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas|Independencia, bases y coordenadas]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
fsrs_goal: Expresa vectores como combinaciones lineales, caracteriza el generado como menor subespacio, compara y simplifica generadores y decide pertenencia resolviendo un sistema compatible.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---

# Combinaciones lineales y espacio generado

Hasta ahora hemos descrito los subespacios vectoriales a partir de las condiciones que deben satisfacer sus elementos. Podemos, sin embargo, abordar el problema desde la dirección opuesta: en lugar de preguntarnos qué propiedades debe cumplir un vector para pertenecer a un subespacio, podemos preguntarnos cómo construir todos los vectores que lo componen.

Consideremos el plano de $\mathbb{R}^3$ definido por la ecuación

$$
x+y-z=0.
$$

Despejando $z=x+y$, podemos escribir cualquiera de sus vectores como

$$
\begin{aligned}
(x,y,z)&=(x,y,x+y)\\
&=x(1,0,1)+y(0,1,1).
\end{aligned}
$$

Al variar libremente los escalares $x,y\in\mathbb{R}$, recorremos la totalidad del plano a partir de dos vectores fijos. Cada elección de los escalares produce un vector del plano y, recíprocamente, cualquier vector del plano admite esta representación.

Tenemos así dos maneras de describir un mismo objeto matemático: mediante una condición que caracteriza a sus elementos o mediante los vectores a partir de los cuales podemos construirlos. Esta segunda descripción nos conduce a los conceptos de **combinación lineal** y **subespacio vectorial generado**.

### Sistema de vectores

Para construir nuevos vectores a partir de otros, nos interesa poder identificar la posición que ocupa cada uno de ellos.

> [!definicion] Sistema de vectores
> Sea $V$ un espacio vectorial sobre un cuerpo $K$. Un **sistema de vectores** de $V$ es una secuencia ordenada y finita de vectores de $V$:
>
> $$
> (v_1,v_2,\ldots,v_n).
> $$

A diferencia de un conjunto, un sistema conserva el *orden* y las posibles *repeticiones* de sus elementos. Esta distinción será necesaria cuando asociemos un coeficiente a cada posición del sistema.combinaciones

> [!ejemplo] Sistemas de vectores de $\mathbb{R}^3$
> Los siguientes sistemas son distintos entre sí, aunque contienen los mismos vectores si prescindimos del orden y las repeticiones:
>
> $$
> \begin{aligned}
> &\big((-2,5,0),(6,-1,-3)\big),\\
> &\big((6,-1,-3),(-2,5,0)\big),\\
> &\big((-2,5,0),(-2,5,0),(6,-1,-3)\big).
> \end{aligned}
> $$
>
> Un sistema también puede estar formado por un único vector, como $\big((-2,5,0)\big)$.

El concepto no está restringido a las tuplas de coordenadas. Las matrices y las funciones son también vectores cuando trabajamos en sus respectivos espacios vectoriales.

> [!ejemplo]- Sistema de vectores de $M_{2\times3}(\mathbb{R})$
> El sistema
>
> $$
> \left(
> \begin{bmatrix}
> 7 & -1 & 1\\
> 0 & 4 & 0
> \end{bmatrix},
> \begin{bmatrix}
> 1 & 3 & -2\\
> -3 & 4 & 1
> \end{bmatrix},
> \begin{bmatrix}
> -2 & 0 & 0\\
> 0 & -1 & 2
> \end{bmatrix}
> \right)
> $$
>
> está formado por tres vectores del espacio de matrices reales de tipo $2\times3$.

> [!ejemplo]- Sistema de vectores de $\mathcal{F}(\mathbb{R})$
> Sean $f,g,h:\mathbb{R}\longrightarrow\mathbb{R}$ las funciones
>
> $$
> \begin{aligned}
> f(x)&=x^4-x+1,\\
> g(x)&=\sqrt{x^2+1},\\
> h(x)&=\cos(x+5)-3x.
> \end{aligned}
> $$
>
> Entonces $(f,g,h)$ es un sistema de vectores de $\mathcal{F}(\mathbb{R})$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿En qué se diferencia un sistema de vectores de un conjunto de vectores?
===
> [!important] Respuesta
> Un sistema es una secuencia finita y ordenada de vectores que admite repeticiones. En un conjunto, el orden y las repeticiones no alteran sus elementos.
```

### Combinación lineal

La suma de vectores y la multiplicación por escalares son las dos operaciones que nos permiten construir nuevos vectores a partir de un sistema dado. Podemos multiplicar cada uno de sus vectores por un escalar distinto y sumar los resultados.

> [!definicion] Combinación lineal
> Sea $V$ un espacio vectorial sobre $K$ y sean $v,v_1,\ldots,v_n\in V$. Decimos que $v$ es una **combinación lineal** del sistema $(v_1,\ldots,v_n)$ si existen escalares $\alpha_1,\ldots,\alpha_n\in K$ tales que
>
> $$
> \boxed{v=\alpha_1v_1+\alpha_2v_2+\cdots+\alpha_nv_n.}
> $$
>
> Los escalares $\alpha_1,\ldots,\alpha_n$ reciben el nombre de **coeficientes** de la combinación lineal.

>[!danger] La sutil diferencia
>La definición exige que *exista* una elección de coeficientes que produzca $v$, pero ==no que esta elección sea única==. Incluso cuando trabajamos con un conjunto infinito de vectores, una combinación lineal utiliza únicamente un número finito de sumandos.


> [!ejemplo] Distintas combinaciones lineales de un mismo sistema
> En $\mathbb{R}^2$, el vector $(7,-14)$ es combinación lineal del sistema $\big((-1,2),(2,-4)\big)$, pues
>
> $$
> -3(-1,2)+2(2,-4)=(7,-14).
> $$
>
> Sin embargo, existen otras elecciones de coeficientes que producen el mismo vector:
>
> $$
> \begin{aligned}
> 5(-1,2)+6(2,-4)&=(7,-14),\\
> (-1,2)+4(2,-4)&=(7,-14),\\
> -8(-1,2)-\frac12(2,-4)&=(7,-14),\\
> -7(-1,2)+0(2,-4)&=(7,-14),\\
> 0(-1,2)+\frac72(2,-4)&=(7,-14).
> \end{aligned}
> $$
>
> En este caso, los dos vectores del sistema son proporcionales. Cambiar los coeficientes no implica necesariamente cambiar el vector obtenido.

#### Qué vectores podemos obtener de este sistema

Las distintas elecciones de coeficientes del ejemplo anterior se pueden describir mediante una ecuación. Llamemos $u=(-1,2)$ y $w=(2,-4)=-2u$. Para $a,b\in\mathbb R$,

$$
au+bw=(a-2b)u.
$$

Como $(7,-14)=-7u$, obtenemos ese vector exactamente cuando $a-2b=-7$. En cambio, $(1,0)$ no es combinación de $u,w$: todos los múltiplos de $u$ cumplen $y=-2x$, y $(1,0)$ no satisface esa ecuación.[^combinaciones]

#### El vector nulo y los vectores del sistema

Independientemente de los vectores elegidos, siempre podemos <mark style="background:#affad1">obtener el vector nulo anulando todos los coeficientes</mark>.

Del mismo modo, cada vector del sistema puede expresarse como combinación lineal del propio sistema <mark style="background:#affad1">tomando su coeficiente igual a $1_K$ y todos los demás iguales a $0_K$</mark>

> [!idea] Combinaciones lineales inmediatas
> El vector nulo y cada uno de los vectores $v_1,\ldots,v_n$ son combinaciones lineales del propio sistema.

> [!demostracion]- Elección de los coeficientes
> $$
> \begin{aligned}
> 0_V&=0_Kv_1+0_Kv_2+\cdots+0_Kv_n,\\
> v_1&=1_Kv_1+0_Kv_2+\cdots+0_Kv_n,\\
> v_2&=0_Kv_1+1_Kv_2+\cdots+0_Kv_n,\\
> &\ \vdots\\
> v_n&=0_Kv_1+0_Kv_2+\cdots+1_Kv_n.
> \end{aligned}
> $$

> [!ejemplo]- Aplicación en $\mathbb{R}^2$
> Para el sistema $\big((-1,2),(3,5)\big)$,
>
> $$
> \begin{aligned}
> (-1,2)&=1(-1,2)+0(3,5),\\
> (3,5)&=0(-1,2)+1(3,5),\\
> (0,0)&=0(-1,2)+0(3,5).
> \end{aligned}
> $$

Estos casos nos permiten identificar algunos de los vectores que podemos construir a partir de cualquier sistema, sin necesidad de conocer ninguna propiedad adicional de sus elementos.[^combinaciones]

#### Cómo determinar si un vector es combinación lineal de un sistema

Cuando conocemos tanto el vector $v$ como los vectores $v_1,\ldots,v_n$ del sistema, las incógnitas son los coeficientes de la combinación lineal. En $K^m$, la igualdad de las coordenadas de ambos miembros da lugar a un sistema de ecuaciones lineales.

> [!ejemplo] Una combinación lineal en $\mathbb{R}^3$
> ¿Es $(3,-4,-3)$ combinación lineal del sistema
>
> $$
> \big((1,-2,0),(0,1,-1),(1,-4,2),(2,-3,-1)\big)?
> $$

> [!resolucion]- Planteamiento y resolución
> Debemos determinar si existen $x_1,x_2,x_3,x_4\in\mathbb{R}$ tales que
>
> $$
> \begin{aligned}
> (3,-4,-3)={}&x_1(1,-2,0)+x_2(0,1,-1)\\
> &+x_3(1,-4,2)+x_4(2,-3,-1).
> \end{aligned}
> $$
>
> Desarrollando las operaciones en el miembro derecho, obtenemos
>
> $$
> \begin{aligned}
> (3,-4,-3)=\big(&x_1+x_3+2x_4,\\
> &-2x_1+x_2-4x_3-3x_4,\\
> &-x_2+2x_3-x_4\big).
> \end{aligned}
> $$
>
> La igualdad de vectores equivale al sistema
>
> $$
> \begin{cases}
> x_1+x_3+2x_4=3,\\
> -2x_1+x_2-4x_3-3x_4=-4,\\
> -x_2+2x_3-x_4=-3.
> \end{cases}
> $$
>
> Su matriz ampliada es
>
> $$
> \left[
> \begin{array}{rrrr|r}
> 1&0&1&2&3\\
> -2&1&-4&-3&-4\\
> 0&-1&2&-1&-3
> \end{array}
> \right].
> $$
>
> La resolución queda propuesta como TPC en la Aula 19. Aplicando operaciones elementales sobre las filas:
>
> $$
> \xrightarrow{L_2\leftarrow L_2+2L_1}
> \left[
> \begin{array}{rrrr|r}
> 1&0&1&2&3\\
> 0&1&-2&1&2\\
> 0&-1&2&-1&-3
> \end{array}
> \right]
> $$
>
> $$
> \xrightarrow{L_3\leftarrow L_3+L_2}
> \left[
> \begin{array}{rrrr|r}
> 1&0&1&2&3\\
> 0&1&-2&1&2\\
> 0&0&0&0&-1
> \end{array}
> \right].
> $$
>
> La última fila representa la ecuación imposible $0=-1$. El sistema es incompatible y, por tanto, $(3,-4,-3)$ **no es combinación lineal** del sistema dado.

> [!idea] Criterio de existencia
> En $K^m$, un vector $v$ es combinación lineal de $(v_1,\ldots,v_n)$ si y solo si el sistema de ecuaciones lineales cuya matriz ampliada es $[v_1\ \cdots\ v_n\mid v]$, con los vectores escritos como columnas, es compatible.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué significa que $v$ sea combinación lineal de $(v_1,\ldots,v_n)$ en un espacio vectorial sobre $K$?
===
> [!important] Respuesta
> Que existen $\alpha_1,\ldots,\alpha_n\in K$ tales que
>
> $$
> v=\alpha_1v_1+\cdots+\alpha_nv_n.
> $$
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Son necesariamente únicos los coeficientes de una combinación lineal?
===
> [!important] Respuesta
> No. Distintas elecciones de los coeficientes pueden producir el mismo vector.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cómo demostrar que $0_V$ y cada $v_j$ son combinaciones lineales de $(v_1,\ldots,v_n)$?
===
> [!important] Respuesta
> Para obtener $0_V$, se toman todos los coeficientes iguales a $0_K$. Para obtener $v_j$, se toma $\alpha_j=1_K$ y $\alpha_i=0_K$ para todo $i\neq j$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cómo comprobar si $v\in K^m$ es combinación lineal de un sistema $(v_1,\ldots,v_n)$?
===
> [!important] Respuesta
> Se plantea el sistema de ecuaciones con los coeficientes de la combinación como incógnitas y matriz ampliada $[v_1\ \cdots\ v_n\mid v]$. El vector es combinación lineal si y solo si el sistema es compatible.
```

### Subespacio vectorial generado

Hasta ahora hemos estudiado cómo obtener un vector concreto a partir de un sistema. Si permitimos que sus coeficientes recorran libremente el cuerpo $K$, dejamos de estudiar combinaciones individuales y pasamos a considerar el conjunto de todos los vectores que podemos obtener.

En este curso utilizaremos la notación $\langle v_1,\ldots,v_n\rangle$ para representar dicho conjunto:

$$
\boxed{
\langle v_1,\ldots,v_n\rangle
=
\left\{
\alpha_1v_1+\cdots+\alpha_nv_n:
\alpha_1,\ldots,\alpha_n\in K
\right\}.
}
$$

Lo interesante de este conjunto es que las operaciones que utilizamos para construir sus elementos no nos permiten salir de él. Si sumamos dos combinaciones lineales del mismo sistema, obtenemos otra combinación del sistema; lo mismo sucede cuando multiplicamos una de ellas por un escalar.

> [!teorema] Propiedades del subespacio vectorial generado
> Sea $V$ un espacio vectorial sobre $K$ y sean $v_1,\ldots,v_n\in V$. Entonces:
>
> 1. $\langle v_1,\ldots,v_n\rangle$ es un subespacio vectorial de $V$.
> 2. $v_1,\ldots,v_n\in\langle v_1,\ldots,v_n\rangle$.
> 3. Si $F$ es un subespacio vectorial de $V$ tal que $v_1,\ldots,v_n\in F$, entonces
>
>    $$
>    \langle v_1,\ldots,v_n\rangle\subseteq F.
>    $$

> [!demostracion]- 1. El conjunto de combinaciones lineales es un subespacio vectorial
> Por definición,
>
> $$
> \langle v_1,\ldots,v_n\rangle\subseteq V.
> $$
>
> Además, sabemos que
>
> $$
> 0_V=0_Kv_1+\cdots+0_Kv_n
> \in\langle v_1,\ldots,v_n\rangle.
> $$
>
> Sean $u,v\in\langle v_1,\ldots,v_n\rangle$ y $\lambda\in K$. Existen escalares $\alpha_1,\ldots,\alpha_n,\beta_1,\ldots,\beta_n\in K$ tales que
>
> $$
> \begin{aligned}
> u&=\alpha_1v_1+\cdots+\alpha_nv_n,\\
> v&=\beta_1v_1+\cdots+\beta_nv_n.
> \end{aligned}
> $$
>
> **Cierre respecto de la suma.** Por la asociatividad y conmutatividad de la suma y la distributividad de la multiplicación por escalares,
>
> $$
> \begin{aligned}
> u+v
> &=(\alpha_1v_1+\cdots+\alpha_nv_n)\\
> &\quad+(\beta_1v_1+\cdots+\beta_nv_n)\\
> &=(\alpha_1+\beta_1)v_1+\cdots+
> (\alpha_n+\beta_n)v_n.
> \end{aligned}
> $$
>
> Como $\alpha_i+\beta_i\in K$, tenemos que $u+v\in\langle v_1,\ldots,v_n\rangle$.
>
> **Cierre respecto de la multiplicación por escalares.** Aplicando las propiedades distributiva y asociativa de la multiplicación por escalares,
>
> $$
> \begin{aligned}
> \lambda u
> &=\lambda(\alpha_1v_1+\cdots+\alpha_nv_n)\\
> &=(\lambda\alpha_1)v_1+\cdots+
> (\lambda\alpha_n)v_n.
> \end{aligned}
> $$
>
> Como $\lambda\alpha_i\in K$, tenemos que $\lambda u\in\langle v_1,\ldots,v_n\rangle$.
>
> Se cumplen las tres condiciones de subespacio vectorial, por lo que $\langle v_1,\ldots,v_n\rangle$ es un subespacio vectorial de $V$.

> [!demostracion]- 2. El subespacio contiene a todos los vectores del sistema
> Para cualquier $j\in\{1,\ldots,n\}$, basta elegir el coeficiente $j$ igual a $1_K$ y los demás iguales a $0_K$:
>
> $$
> v_j=0_Kv_1+\cdots+1_Kv_j+\cdots+0_Kv_n.
> $$
>
> Por definición, $v_j\in\langle v_1,\ldots,v_n\rangle$.

> [!demostracion]- 3. El subespacio generado está contenido en cualquier subespacio que contenga al sistema
> Sea $F$ un subespacio vectorial de $V$ tal que $v_1,\ldots,v_n\in F$. Consideremos un vector cualquiera $v\in\langle v_1,\ldots,v_n\rangle$. Por definición, existen $\alpha_1,\ldots,\alpha_n\in K$ tales que
>
> $$
> v=\alpha_1v_1+\cdots+\alpha_nv_n.
> $$
>
> Como $F$ es cerrado respecto de la multiplicación por escalares,
>
> $$
> \alpha_1v_1,\ldots,\alpha_nv_n\in F.
> $$
>
> Y como también es cerrado respecto de la suma,
>
> $$
> v=\alpha_1v_1+\cdots+\alpha_nv_n\in F.
> $$
>
> Por tanto,
>
> $$
> \langle v_1,\ldots,v_n\rangle\subseteq F.
> $$

La tercera propiedad nos revela algo más que el cierre de las operaciones. Cualquier subespacio que contenga los vectores del sistema está obligado a contener todos los que podemos construir mediante combinaciones lineales de ellos. No podemos prescindir de ninguno sin dejar de cumplir las condiciones de subespacio.

Por eso, ==el conjunto de combinaciones lineales es el menor subespacio vectorial de $V$ que contiene a todos los vectores del sistema==. Aquí *menor* se entiende respecto de la inclusión.

> [!definicion] Subespacio vectorial generado
> Sea $V$ un espacio vectorial sobre $K$ y sean $v_1,\ldots,v_n\in V$. Se denomina **subespacio vectorial generado** por el sistema $(v_1,\ldots,v_n)$ al subespacio
>
> $$
> \langle v_1,\ldots,v_n\rangle.
> $$

Podemos regresar ahora al plano con el que comenzamos este apartado. Si llamamos $F$ al subespacio definido por $x+y-z=0$, la expresión que habíamos obtenido nos permite escribirlo como

$$
\begin{aligned}
F&=\{(x,y,z)\in\mathbb{R}^3:x+y-z=0\}\\
&=\{x(1,0,1)+y(0,1,1):x,y\in\mathbb{R}\}\\
&=\langle(1,0,1),(0,1,1)\rangle.
\end{aligned}
$$

Los dos vectores generan exactamente el plano: todas sus combinaciones lineales satisfacen la ecuación que lo define y todos los vectores que satisfacen esa ecuación pueden expresarse como una combinación lineal de ambos.

![Plano z=x+y, generadores (1,0,1) y (0,1,1), y su suma (1,1,2).](assets/03-plano-generado.svg)

*Representación oblicua, sin escala espacial: los dos generadores y su suma cumplen $z=x+y$.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/03-plano-generado.excalidraw|Dibujo editable]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué representa $\langle v_1,\ldots,v_n\rangle$?
===
> [!important] Respuesta
> El subespacio vectorial formado por todas las combinaciones lineales de $(v_1,\ldots,v_n)$:
>
> $$
> \{\alpha_1v_1+\cdots+\alpha_nv_n:\alpha_1,\ldots,\alpha_n\in K\}.
> $$
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cómo demostrar que $\langle v_1,\ldots,v_n\rangle$ es un subespacio vectorial de $V$?
===
> [!important] Respuesta
> Está contenido en $V$, contiene a $0_V$ y es cerrado respecto de la suma y la multiplicación por escalares. Si $u=\sum_i\alpha_iv_i$ y $v=\sum_i\beta_iv_i$, entonces
>
> $$
> u+v=\sum_i(\alpha_i+\beta_i)v_i,
> \qquad
> \lambda u=\sum_i(\lambda\alpha_i)v_i.
> $$
>
> Ambos resultados son combinaciones lineales del mismo sistema.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué $\langle v_1,\ldots,v_n\rangle$ es el menor subespacio de $V$ que contiene a $v_1,\ldots,v_n$?
===
> [!important] Respuesta
> Porque es un subespacio que contiene a todos esos vectores, y cualquier otro subespacio $F$ que los contenga debe contener también todas sus combinaciones lineales, por el cierre de sus operaciones. Por tanto, $\langle v_1,\ldots,v_n\rangle\subseteq F$.
```

La clave de esa apartado está en la frase: **«menor respecto de la inclusión»**.
No estamos hablando del número de vectores que contiene un subespacio, sino de qué conjuntos están contenidos dentro de otros.

Supongamos que tenemos dos vectores \(u,v\in V\). Buscamos un subespacio que contenga a ambos.

Para que sea un subespacio, necesariamente debe contener:

- Los vectores \(u\) y \(v\).
- Todos sus múltiplos escalares, por S3.
- Todas las sumas de esos múltiplos, por S2.

Por tanto, cualquier subespacio que contenga a \(u\) y \(v\) está obligado a contener todas sus combinaciones lineales:

$$
\alpha u+\beta v,\qquad \alpha,\beta\in K.
$$

>[!danger] No puede contener menos y seguir siendo un subespacio que contenga a ambos vectores.

## **Un ejemplo geométrico**

Tomemos $(V=\mathbb R^2)$ y un único vector $(v=(1,1))$.

El subespacio generado por \(v\) es:

$$
\langle v\rangle=\{(\alpha,\alpha):\alpha\in\mathbb R\}
$$

![[comb-lin-menor-sub-vec-r2.svg]]

Tanto la recta verde como $(\mathbb R^2)$ son subespacios que contienen a $(v)$. Sin embargo:

$$
\langle v\rangle\subsetneq\mathbb R^2
$$

>[!conclusion]
>La recta es el menor de ellos: contiene exactamente los vectores que estamos obligados a incluir para satisfacer las condiciones de subespacio

## **Formalización**

Esto es precisamente el tercer apartado de la proposición de la diapositiva 8 del Aula 19:

$$
\left. \begin{aligned} F&\leq V\\ v_1,\ldots,v_n&\in F \end{aligned} \right\} \implies \boxed{\langle v_1,\ldots,v_n\rangle\subseteq F}
$$

Es decir, el subespacio generado está contenido en cualquier otro subespacio que contenga a los vectores del sistema.[^combinaciones]

>[!idea]
>**Generar un subespacio consiste en incorporar todos los vectores que las condiciones de cierre nos obligan a incorporar, y ninguno más.**

### Sistema de vectores generador

El plano anterior (F), es un subespacio de $\mathbb{R}^3$, pero si lo consideramos como un espacio vectorial por sí mismo, los dos vectores permiten generar la totalidad de ese espacio. Esta distinción entre el espacio ambiente y el espacio que queremos construir da lugar a la siguiente definición.

> [!definicion] Sistema de vectores generador
> Sea $V$ un espacio vectorial sobre $K$. Decimos que $(v_1,\ldots,v_n)$ es un **sistema de vectores generador de $V$** si
>
> $$
> \boxed{V=\langle v_1,\ldots,v_n\rangle.}
> $$

>[!idea]
>Generar un espacio significa poder expresar cualquiera de sus vectores como combinación lineal del sistema. 

>[!warning] Cuidado
>No exige que los coeficientes sean únicos ni que todos los vectores del sistema sean imprescindibles.

> [!ejemplo] Sistemas generadores de $\mathbb{R}^2$
> Cualquier vector de $\mathbb{R}^2$ admite la expresión
>
> $$
> (x,y)=x(1,0)+y(0,1).
> $$
>
> Por tanto,
>
> $$
> \begin{aligned}
> \mathbb{R}^2
> &=\{(x,y):x,y\in\mathbb{R}\}\\
> &=\{x(1,0)+y(0,1):x,y\in\mathbb{R}\}\\
> &=\langle(1,0),(0,1)\rangle.
> \end{aligned}
> $$
>
> Más generalmente, dos vectores no colineales $(a,b)$ y $(c,d)$ generan el plano:
>
> $$
> \mathbb{R}^2=\langle(a,b),(c,d)\rangle.
> $$
>
> También podemos añadir cualquier vector $(a,b)$ al primer sistema sin modificar el espacio que genera:
>
> $$
> (x,y)=x(1,0)+y(0,1)+0(a,b).
> $$
>
> Por consiguiente,
>
> $$
> \mathbb{R}^2=\langle(1,0),(0,1),(a,b)\rangle.
> $$

En el extremo opuesto, si partimos de un único vector no nulo de $\mathbb{R}^2$, solo podemos recorrer la recta que pasa por el origen y tiene la dirección de dicho vector.

> [!ejemplo] Subespacio generado por un único vector
> Sea $(a,b)\neq(0,0)$. La recta que pasa por el origen con dirección $(a,b)$ es
>
> $$
> \langle(a,b)\rangle
> =\{\alpha(a,b):\alpha\in\mathbb{R}\}.
> $$
>
> Si el vector es nulo, el subespacio generado es únicamente $\{(0,0)\}$.

#### Sistemas generadores de $K^n$

La construcción que hemos realizado en $\mathbb{R}^2$ puede extenderse a $\mathbb{R}^3$:

$$
\mathbb{R}^3=
\langle(1,0,0),(0,1,0),(0,0,1)\rangle.
$$

Supongamos que tenemos el vector $(3,5,7)\in\mathbb{R}^3$. Podemos descomponerlo como:

$$
\begin{aligned}
(3,5,7) &=(3,0,0)+(0,5,0)+(0,0,7)\\
&=3(1,0,0)+5(0,1,0)+7(0,0,1).
\end{aligned}
$$
![[vect-decomp.svg|Cada vector del sistema aporta una única coordenada del vector que queremos construir.|500]]

>[!idea]
>Cualquier vector de $K^n$ puede expresarse como combinación lineal de los vectores de este sistema, utilizando sus propias coordenadas como coeficientes

$$
\begin{aligned}
(x_1,\ldots,x_n)
={}&x_1(1,0,\ldots,0)\\
&+x_2(0,1,\ldots,0)\\
&+\cdots\\
&+x_n(0,0,\ldots,1).
\end{aligned}
$$

Cada sumando aporta una de las coordenadas del vector, mientras que las restantes permanecen nulas. Al sumarlos, obtenemos el vector completo. Por tanto, este sistema es capaz de generar todo $K^n$.


> [!consecuencia] Sistema generador de $K^n$
> Considerando $K^n$ como espacio vectorial sobre $K$,
>
> $$
> K^n=
> \left\langle
> \begin{aligned}
> &(1,0,\ldots,0),\\
> &(0,1,\ldots,0),\\
> &\vdots\\
> &(0,0,\ldots,1)
> \end{aligned}
> \right\rangle.
> $$

#### La importancia del cuerpo de escalares

Hasta ahora hemos prestado especial atención a los vectores que componen un sistema, pero el cuerpo $K$ también determina qué combinaciones lineales podemos construir. Un mismo conjunto de vectores puede generar espacios diferentes cuando cambia el cuerpo de escalares.

Consideremos $\mathbb{C}^2$, que podemos estudiar tanto como espacio vectorial complejo como real.

> [!ejemplo] $\mathbb{C}^2$ como espacio vectorial sobre $\mathbb{C}$
> Si podemos utilizar escalares complejos, cualquier vector $(x,y)\in\mathbb{C}^2$ se escribe como
>
> $$
> (x,y)=x(1,0)+y(0,1),
> \qquad x,y\in\mathbb{C}.
> $$
>
> Por tanto,
>
> $$
> \mathbb{C}^2=\langle(1,0),(0,1)\rangle.
> $$

> [!ejemplo] $\mathbb{C}^2$ como espacio vectorial sobre $\mathbb{R}$
> Si únicamente podemos utilizar escalares reales, expresamos cada coordenada compleja mediante su parte real e imaginaria:
>
> $$
> \begin{aligned}
> (a+bi,c+di)
> &=a(1,0)+b(i,0)\\
> &\quad+c(0,1)+d(0,i),
> \end{aligned}
> $$
>
> con $a,b,c,d\in\mathbb{R}$. De esta manera,
>
> $$
> \mathbb{C}^2=
> \langle(1,0),(i,0),(0,1),(0,i)\rangle.
> $$

La naturaleza de los vectores no ha cambiado; lo que ha cambiado son los escalares que podemos emplear para construirlos. Con coeficientes reales, $(1,0)$ y $(0,1)$ solo permiten obtener pares de números reales.

> [!advertencia] Cuerpo de escalares
> La notación $\langle v_1,\ldots,v_n\rangle$ presupone que hemos especificado el cuerpo $K$. Sin esta información no siempre podemos determinar qué subespacio genera un sistema.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cuándo es $(v_1,\ldots,v_n)$ un sistema generador de $V$?
===
> [!important] Respuesta
> Cuando todo vector de $V$ es combinación lineal de sus elementos, es decir, cuando $V=\langle v_1,\ldots,v_n\rangle$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> Si $(v_1,\ldots,v_n)$ genera $V$ y $w\in V$, ¿sigue generando $V$ el sistema $(v_1,\ldots,v_n,w)$? Justifica.
===
> [!important] Respuesta
> Sí. Toda combinación del sistema original sigue siendo posible asignando a $w$ el coeficiente cero, y todas las combinaciones del nuevo sistema pertenecen a $V$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué $(1,0)$ y $(0,1)$ generan $\mathbb{C}^2$ sobre $\mathbb{C}$, pero no sobre $\mathbb{R}$?
===
> [!important] Respuesta
> Con coeficientes complejos obtenemos cualquier par $(x,y)\in\mathbb{C}^2$. Con coeficientes reales solo obtenemos pares de números reales. Sobre $\mathbb{R}$, un sistema generador de $\mathbb{C}^2$ es $((1,0),(i,0),(0,1),(0,i))$.
```

### Generado de un conjunto cualquiera

> [!definicion] Espacio generado por un conjunto
> Para $S\subseteq V$, su **espacio generado** $\langle S\rangle=\operatorname{span}(S)$ es el conjunto de combinaciones lineales finitas de elementos de $S$. Se adopta $\langle\varnothing\rangle=\{0_V\}$.[^generado]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué generan el conjunto vacío y el conjunto que sólo contiene al cero?
===
> [!important] Respuesta
> Ambos generan $\{0_V\}$. La combinación vacía se interpreta como el vector cero.
```

### Espacios vectoriales finitamente generados

Los ejemplos anteriores muestran espacios con infinitos elementos que podemos construir a partir de una cantidad finita de vectores. Esta propiedad, sin embargo, no es común a todos los espacios vectoriales.

> [!definicion] Espacio vectorial finitamente generado
> Sea $V$ un espacio vectorial sobre $K$. Decimos que $V$ es **finitamente generado** si existen vectores $v_1,\ldots,v_n\in V$ tales que
>
> $$
> V=\langle v_1,\ldots,v_n\rangle.
> $$

El calificativo *finitamente* se refiere a la cantidad de vectores del sistema generador, no a la cantidad de elementos del espacio.

La diferencia se aprecia especialmente bien en los espacios de polinomios. Si fijamos un grado máximo $n$, todo polinomio real de grado a lo sumo $n$ puede construirse a partir de las potencias de $x$ hasta ese grado.

> [!ejemplo] El espacio $\mathbb{R}_n[x]$
> $$
> \begin{aligned}
> \mathbb{R}_n[x]
> &=\big\{a_nx^n+\cdots+a_1x+a_0:
> a_n,\ldots,a_0\in\mathbb{R}\big\}\\
> &=\langle x^n,x^{n-1},\ldots,x,1\rangle.
> \end{aligned}
> $$
>
> Por tanto, $\mathbb{R}_n[x]$ es un espacio vectorial finitamente generado.

Si eliminamos la restricción sobre el grado, obtenemos el espacio $\mathbb{R}[x]$ de todos los polinomios con coeficientes reales. Ningún sistema finito de polinomios puede generar este espacio.

> [!demostracion]- Por qué $\mathbb{R}[x]$ no es finitamente generado
> Esta justificación queda propuesta en la última diapositiva de la Aula 19.
>
> Supongamos que existe un sistema finito $(p_1,\ldots,p_r)$ que genera $\mathbb{R}[x]$. Al menos uno de estos polinomios es no nulo, pues de lo contrario solo generarían el polinomio nulo.
>
> Sea $d$ el mayor grado de los polinomios no nulos del sistema. Cualquier combinación lineal
>
> $$
> \alpha_1p_1+\cdots+\alpha_rp_r
> $$
>
> es el polinomio nulo o un polinomio de grado a lo sumo $d$: la suma y la multiplicación por escalares no pueden introducir potencias de $x$ de grado superior a las presentes en los polinomios originales.
>
> Sin embargo,
>
> $$
> x^{d+1}\in\mathbb{R}[x],
> \qquad
> x^{d+1}\notin\langle p_1,\ldots,p_r\rangle.
> $$
>
> Esto contradice la hipótesis de que el sistema genera $\mathbb{R}[x]$. Por tanto, $\mathbb{R}[x]$ no es finitamente generado.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué significa que un espacio vectorial sea finitamente generado?
===
> [!important] Respuesta
> Que existe un sistema finito de vectores cuyas combinaciones lineales producen todos los elementos del espacio. No significa que el espacio tenga un número finito de elementos.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué $\mathbb{R}_n[x]$ es finitamente generado, pero $\mathbb{R}[x]$ no lo es?
===
> [!important] Respuesta
> $\mathbb{R}_n[x]=\langle x^n,\ldots,x,1\rangle$. En cambio, cualquier sistema finito de polinomios tiene un grado máximo $d$ entre sus elementos no nulos, y sus combinaciones lineales no pueden generar $x^{d+1}$. Por tanto, ningún sistema finito genera $\mathbb{R}[x]$.
```

## Comparar y simplificar generadores

### Inclusión de espacios generados

#### Propiedad

> [!teorema] Inclusión de espacios generados
> Para listas $u_1,\ldots,u_s$ y $v_1,\ldots,v_p$,[^comparacion]
>
> $$
> \boxed{\langle u_1,\ldots,u_s\rangle\subseteq\langle v_1,\ldots,v_p\rangle
> \iff\forall i\in\{1,\ldots,s\},\ u_i\in\langle v_1,\ldots,v_p\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración del criterio de inclusión
> Si se cumple la inclusión, cada $u_i$ pertenece al primer generado y, por tanto, al segundo.
>
> Recíprocamente, supongamos que todos los $u_i$ pertenecen al segundo generado. Este último es un subespacio que contiene a los $u_i$; por la propiedad mínima, contiene a todo $\langle u_1,\ldots,u_s\rangle$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cómo se prueba que un espacio generado está contenido en otro?
===
> [!important] Respuesta
> Basta comprobar que cada generador del primero pertenece al segundo. La propiedad mínima extiende la inclusión a todas sus combinaciones.
```

### Igualdad de espacios generados

#### Propiedad

> [!teorema] Igualdad de espacios generados
> Para $S,T\subseteq V$,[^comparacion]
>
> $$
> \boxed{\langle S\rangle=\langle T\rangle\iff S\subseteq\langle T\rangle\ \text{y}\ T\subseteq\langle S\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración del criterio de igualdad
> La igualdad implica las dos pertenencias, porque cada conjunto está contenido en su propio generado. A la inversa, el criterio de inclusión da $\langle S\rangle\subseteq\langle T\rangle$ y $\langle T\rangle\subseteq\langle S\rangle$. La doble inclusión concluye la igualdad. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cómo se demuestra que dos listas generan el mismo subespacio?
===
> [!important] Respuesta
> Se expresa cada generador de la primera como combinación de la segunda y cada generador de la segunda como combinación de la primera.
```

### Eliminar un generador redundante

#### Propiedad

> [!teorema] Eliminar un generador redundante
> Si $v_i$ es combinación de los demás vectores de una lista, entonces[^comparacion]
>
> $$
> \boxed{\langle v_1,\ldots,v_p\rangle=\langle v_1,\ldots,v_{i-1},v_{i+1},\ldots,v_p\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Todo vector de la lista abreviada pertenece a la lista original, luego su generado está contenido en el original.
>
> Para la otra inclusión, todos los generadores originales salvo $v_i$ están en la lista abreviada. El propio $v_i$ pertenece a su generado por hipótesis. El [[#Inclusión de espacios generados|criterio de inclusión]] da la inclusión que faltaba. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Cuándo puede eliminarse un vector de una lista sin cambiar su generado?
===
> [!important] Respuesta
> Cuando ese vector es combinación lineal de los restantes.
```

### Transformaciones que conservan el generado

#### Propiedad

> [!teorema] Transformaciones que conservan el generado
> No cambia el generado al intercambiar dos vectores, multiplicar uno por un escalar no nulo o sustituir $v_i$ por $v_i+\lambda v_j$ con $i\ne j$.[^transformaciones]
>

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **Intercambio.** Sólo cambia la posición de dos vectores. Cada lista contiene los mismos generadores, así que cada una está incluida en el generado de la otra.
>
> **Escalado.** Si $v_i'=c v_i$, con $c\ne0_K$, el vector nuevo es combinación del antiguo. Recíprocamente, $v_i=c^{-1}v_i'$. Las listas generan lo mismo. La hipótesis $c\ne0_K$ permite usar $c^{-1}$.
>
> **Reemplazo.** Si $v_i'=v_i+\lambda v_j$ y $v_j$ se mantiene, el nuevo vector es combinación de los antiguos. Además,
>
> $$
> v_i=v_i'-\lambda v_j.
> $$
>
> Así recuperamos el antiguo usando la nueva lista. En los tres casos se cumple el criterio de igualdad de generados. Una sucesión finita de estas operaciones conserva la igualdad en cada paso. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué tres transformaciones elementales de generadores conservan su espacio generado?
===
> [!important] Respuesta
> Intercambiar dos; multiplicar uno por un escalar no nulo; sumar a uno un múltiplo de otro que se conserva.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué no se permite escalar un generador por cero al asegurar que el generado se conserva?
===
> [!important] Respuesta
> Porque no se puede recuperar el generador mediante un escalar inverso; por ejemplo, sustituir el único vector no nulo por cero reduce su recta a $\{0_V\}$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué intercambiar dos vectores de una lista conserva su generado?
===
> [!important] Respuesta
> Porque siguen estando los mismos generadores; sólo cambia su posición.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué escalar un generador por un escalar no nulo conserva el generado?
===
> [!important] Respuesta
> El nuevo es múltiplo del antiguo y el antiguo se recupera multiplicando por el escalar inverso.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Por qué sustituir $v_i$ por $v_i+\lambda v_j$, con $i\ne j$, conserva el generado?
===
> [!important] Respuesta
> Se conserva $v_j$ y se recupera $v_i=(v_i+\lambda v_j)-\lambda v_j$. Las dos listas se generan mutuamente.
```

### Simplificar los cuatro generadores

Partimos de

$$
a=(1,-2,0),\quad b=(0,1,-1),\quad c=(1,-4,2),\quad d=(2,-3,-1).
$$

Calculamos $c-a=(0,-2,2)=-2b$ y $d-2a=(0,1,-1)=b$. Podemos recuperar $c=a-2b$ y $d=2a+b$, por lo que

$$
\langle a,b,c,d\rangle=\langle a,b\rangle.
$$

Esta sustitución explica cada eliminación: los vectores retirados ya se construyen con los dos que conservamos.[^simplificacion]

## Pertenencia: convertir la pregunta en un sistema
### Combinación lineal y compatibilidad

#### Propiedad

> [!teorema] Combinación lineal y compatibilidad
> Sean $A=[v_1\ \cdots\ v_p]\in M_{n\times p}(K)$ y $b\in K^n$. Entonces
>
> $$
> \boxed{b\in\langle v_1,\ldots,v_p\rangle\iff Ax=b\text{ es compatible}\iff r(A)=r([A\mid b]).}
> $$
> [^pertenencia]

#### Demostración

> [!demostracion] Demostración
> Por definición del producto matricial,
>
> $$
> Ax=x_1v_1+\cdots+x_pv_p.
> $$
>
> Por tanto, encontrar coeficientes de una combinación que produzca $b$ es exactamente encontrar una solución de $Ax=b$. La equivalencia con la igualdad de rangos es el [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|criterio de compatibilidad de Rouché–Capelli]]. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - generadores
---
> [!note] Pregunta
> ¿Qué igualdad de rangos caracteriza que $b$ pertenezca al generado de las columnas de $A$?
===
> [!important] Respuesta
> $r(A)=r([A\mid b])$: añadir la columna $b$ no aumenta el rango.
```

# TODO

## Apartados a mejorar

## **1. Subespacio vectorial generado**

Dados los vectores \(v_1,\ldots,v_n\in V\), llamamos subespacio generado por ese sistema al conjunto de todas sus combinaciones lineales:

\[ \boxed{ \langle v_1,\ldots,v_n\rangle =\left\{\sum_{i=1}^{n}\alpha_i v_i: \alpha_i\in K\right\} } \]

Sabemos, por la proposición anterior, que:

\[ \langle v_1,\ldots,v_n\rangle\leq V \]

Pero **nada nos garantiza todavía que hayamos generado todo** \(V\). Podríamos haber generado únicamente una parte de él.

## **2. Sistema generador de** \(V\)

Decimos que un sistema de vectores es generador de \(V\) cuando sus combinaciones lineales permiten escribir absolutamente cualquier vector de \(V\).

Es decir, cuando:

\[ \boxed{\langle v_1,\ldots,v_n\rangle=V} \]

Veamos la diferencia en \(\mathbb R^2\):

**Generamos una recta**

\(\langle(1,1)\rangle\subsetneq\mathbb R^2\)

No es un sistema generador de ℝ².

**Generamos todo el plano**

\(\langle(1,0),(0,1)\rangle=\mathbb R^2\)

Sí es un sistema generador de ℝ².

En el segundo caso, cualquier vector del plano puede escribirse como:

\[ (x,y)=x(1,0)+y(0,1) \]

Por tanto, hemos generado todo el espacio.

## **3. Espacio vectorial finitamente generado**

Un espacio vectorial es finitamente generado si **existe al menos un sistema generador formado por un número finito de vectores**.

\[ \boxed{ \exists\,v_1,\ldots,v_n\in V: V=\langle v_1,\ldots,v_n\rangle } \]

Fíjate en la belleza de esto: \(\mathbb R^2\) contiene infinitos vectores, pero podemos generar todos ellos partiendo de tan solo dos.

La finitud se refiere al número de generadores, no al número de vectores generados.

## **Síntesis conceptual**

|Concepto|Qué expresa|
|---|---|
|Subespacio generado|El conjunto de vectores que podemos construir mediante combinaciones lineales.|
|Sistema generador de \(V\)|Un sistema de vectores capaz de generar todo \(V\).|
|Espacio finitamente generado|Un espacio que admite algún sistema generador finito.|

Observa también que cada concepto describe un objeto diferente: el primero describe un **subespacio**, el segundo un **sistema de vectores** y el tercero una **propiedad del espacio vectorial**.

Todavía no estamos exigiendo independencia lineal ni que el número de generadores sea mínimo. Esa distinción será fundamental cuando lleguemos al concepto de **base**.

## 📚 Fuentes

### Material base

[^base]: FCUL, *ALGA 2026/27*, aulas 19–20: combinaciones lineales, generado, simplificación de generadores y pertenencia. Se conserva la notación del curso.
[^combinaciones]: Aula 19, diapositivas 2–7: sistema ordenado, combinación lineal, coeficientes no únicos y pertenencia del cero y de los generadores. [Aula 19, diap. 2](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=2).
[^generado]: Aula 19, diapositivas 8 y 11: generado y generación finita. [Aula 19, diap. 8](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=8).
[^generadores]: Aula 19, diapositivas 12–14: coordenadas, cuerpos real y complejo, polinomios. [Aula 19, diap. 12](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=12).
[^minimalidad]: Aula 19, diapositivas 8–10: demostración incluida; se explicitan las leyes que la diapositiva 9 pide justificar. Adaptación del argumento publicado en IST, proposición 3.16, pp. 42–43. [Aula 19, diap. 8](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=8).
[^polinomios-tpc]: Aula 19, diapositiva 14: pide «justifique», sin rótulo TPC, que $\mathbb R[x]$ no es finitamente generado. Desarrollo por grado máximo, válido sobre $K$; adaptación de IST, ejemplo 3.20, p. 44.
[^comparacion]: Aula 20, diapositiva 2: inclusión e igualdad de espacios generados se presentan como consecuencias inmediatas de la proposición anterior. Sólo la proposición de eliminación de un generador redundante lleva «Dem.: TPC». Las pruebas de los dos criterios se desarrollan aquí sin atribuirles un encargo TPC; contraste con IST, proposición 3.16, pp. 42–43. [Aula 20, diap. 2](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=2).
[^transformaciones]: Aula 20, diapositiva 3: TPC de las tres transformaciones. Se desarrollan los dos sentidos y las operaciones inversas; contraste con IST, §3.18, pp. 43–44, y la reversibilidad de las operaciones elementales. Los tres casos se desarrollan aquí mediante sus inversas. [Aula 20, diap. 3](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=3).
[^simplificacion]: Aula 20, diapositiva 4. El orden de los dos últimos vectores difiere del de Aula 19, diapositiva 6; aquí se conserva el orden de Aula 19. [Aula 20, diap. 4](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=4).
[^pertenencia]: Aula 20, diapositiva 14: equivalencia entre combinación, compatibilidad e igualdad de rangos. [Aula 20, diap. 14](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=14).
[^tpc-sistema]: Aula 19, diapositiva 6, repetida en Aula 20, diapositiva 13: TPC de compatibilidad. Resolución calculada aquí; se comprueba también mediante reducción de la matriz ampliada. [Aula 19, diap. 6](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=6) · [Aula 20, diap. 13](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=13).

### Contraste académico

Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §§3.8–3.23 y soluciones de §3.51: generado, simplificación y pertenencia; los localizadores de cada prueba figuran en sus referencias próximas. Las pruebas TPC desarrollan los argumentos indicados; no se atribuyen a esta fuente los cálculos numéricos propios.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera la respuesta. Trabaja combinaciones finitas, sistemas generadores y la caracterización del generado como menor subespacio. Recupera las pruebas de inclusión, doble inclusión, eliminación de un generador y las tres transformaciones que conservan el generado. Usa los ejemplos ya incluidos y el TPC de $(3,-4,-3)$ frente a $(1,-2,0),(0,1,-1),(1,-4,2),(2,-3,-1)$: la reducción produce $0=-1$. Pide justificar cada transición y ofrece pistas graduadas; no generes ejercicios nuevos.
