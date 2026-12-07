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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal|Independencia y dependencia lineal]]"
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
> Sea $V$ un espacio vectorial sobre un cuerpo $K$. Un **sistema de vectores** de $V$ es una secuencia ordenada y finita de vectores de $V$.^[Aula 19, diap. 2.]
>
> $$
> (v_1,v_2,\ldots,v_n).
> $$

A diferencia de un conjunto, un sistema conserva el *orden* y las posibles *repeticiones* de sus elementos. Cada posición podrá llevar su propio coeficiente, aunque el mismo vector aparezca dos veces.

> [!ejemplo] Sistemas de vectores de $\mathbb{R}^3$
> Los siguientes sistemas son distintos entre sí, aunque contienen los mismos vectores si prescindimos del orden y las repeticiones.^[Aula 19, diap. 2.]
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
> está formado por tres vectores del espacio de matrices reales de tipo $2\times3$.^[Aula 19, diap. 2.]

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
> Entonces $(f,g,h)$ es un sistema de vectores de $\mathcal{F}(\mathbb{R})$.^[Aula 19, diap. 3.]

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
> Sea $V$ un espacio vectorial sobre $K$ y sean $v,v_1,\ldots,v_n\in V$. Decimos que $v$ es una **combinación lineal** del sistema $(v_1,\ldots,v_n)$ si existen escalares $\alpha_1,\ldots,\alpha_n\in K$ que satisfacen esta igualdad.^[Aula 19, diap. 4.]
>
> $$
> \boxed{v=\alpha_1v_1+\alpha_2v_2+\cdots+\alpha_nv_n.}
> $$
>
> Los escalares $\alpha_1,\ldots,\alpha_n$ reciben el nombre de **coeficientes** de la combinación lineal.

>[!danger] La sutil diferencia
>La definición exige que *exista* una elección de coeficientes que produzca $v$, pero ==no que esta elección sea única==.^[Aula 19, diap. 4.] Incluso cuando trabajamos con un conjunto infinito de vectores, una combinación lineal utiliza únicamente un número finito de sumandos.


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
> En este caso, los dos vectores del sistema son proporcionales. Cambiar los coeficientes no implica necesariamente cambiar el vector obtenido.^[Aula 19, diap. 5. Las operaciones se han comprobado en el ejemplo.]

#### Qué vectores podemos obtener de este sistema

Las distintas elecciones de coeficientes del ejemplo anterior se pueden describir mediante una ecuación. Llamemos $u=(-1,2)$ y $w=(2,-4)=-2u$. Para $a,b\in\mathbb R$,

$$
au+bw=(a-2b)u.
$$

Como $(7,-14)=-7u$, obtenemos ese vector exactamente cuando $a-2b=-7$. En cambio, $(1,0)$ no es combinación de $u,w$: todos los múltiplos de $u$ cumplen $y=-2x$, y $(1,0)$ no satisface esa ecuación.^[Aula 19, diap. 5. La descripción de todos los coeficientes y el contraejemplo desarrollan el ejemplo de la diapositiva.]

#### El vector nulo y los vectores del sistema

Independientemente de los vectores elegidos, siempre podemos <mark style="background:#affad1">obtener el vector nulo anulando todos los coeficientes</mark>.

Del mismo modo, cada vector del sistema puede expresarse como combinación lineal del propio sistema <mark style="background:#affad1">tomando su coeficiente igual a $1_K$ y todos los demás iguales a $0_K$</mark>

> [!idea] Combinaciones lineales inmediatas
> El vector nulo y cada uno de los vectores $v_1,\ldots,v_n$ son combinaciones lineales del propio sistema.^[Aula 19, diap. 7.]

> [!demostracion] Elección de los coeficientes
> Las elecciones de coeficientes se ven en las siguientes igualdades.^[Aula 19, diap. 7, demostración.]
>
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
> Con el sistema $\big((-1,2),(3,5)\big)$ podemos obtener los dos vectores de la lista y el vector cero.^[Aula 19, diap. 5, segundo ejemplo.]
>
> $$
> \begin{aligned}
> (-1,2)&=1(-1,2)+0(3,5),\\
> (3,5)&=0(-1,2)+1(3,5),\\
> (0,0)&=0(-1,2)+0(3,5).
> \end{aligned}
> $$

#### Cómo determinar si un vector es combinación lineal de un sistema

Cuando conocemos tanto el vector $v$ como los vectores $v_1,\ldots,v_n$ del sistema, las incógnitas son los coeficientes de la combinación lineal. En $K^m$, la igualdad de las coordenadas de ambos miembros da lugar a un sistema de ecuaciones lineales.

> [!ejemplo] Una combinación lineal en $\mathbb{R}^3$
> ¿Podemos obtener $(3,-4,-3)$ como combinación lineal de los cuatro vectores siguientes?^[Aula 19, diap. 6. El ejemplo se retoma en el Aula 20, diap. 13.]
>
> $$
> \big((1,-2,0),(0,1,-1),(1,-4,2),(2,-3,-1)\big)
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
> **TPC resuelto.** Para decidir si el sistema es compatible, reducimos la matriz ampliada.^[Aula 19, diap. 6, y Aula 20, diap. 13. El TPC pide decidir la compatibilidad. La reducción se desarrolla aquí.]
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
> En $K^m$, un vector $v$ es combinación lineal de $(v_1,\ldots,v_n)$ si y solo si el sistema de ecuaciones lineales cuya matriz ampliada es $[v_1\ \cdots\ v_n\mid v]$, con los vectores escritos como columnas, es compatible.^[Aula 20, diap. 14, equivalencia entre los dos primeros puntos.]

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

> [!definicion] Subespacio vectorial generado
> Sean $v_1,\ldots,v_n$ vectores de un espacio $V$ sobre $K$. El **subespacio generado** por la lista $(v_1,\ldots,v_n)$ reúne todas sus [[#Combinación lineal|combinaciones lineales]].^[Aula 19, diap. 8 (notación) y diap. 11 (definición).]
>
> $$
> \boxed{
> \langle v_1,\ldots,v_n\rangle
> =
> \left\{
> \alpha_1v_1+\cdots+\alpha_nv_n:
> \alpha_1,\ldots,\alpha_n\in K
> \right\}.
> }
> $$
>
> Para un conjunto $S\subseteq V$ se escribe $\langle S\rangle=\operatorname{span}(S)$. Aunque $S$ sea infinito, cada combinación usa un número finito de sus elementos. Para $S=\varnothing$ se usa la [[#Qué genera el conjunto vacío|suma vacía]].

> [!note] El nombre *span*
> En los textos en inglés, *span* es el nombre habitual del subespacio generado por una lista de vectores. Por ejemplo, en $\mathbb R^2$, el *span* del vector $(1,0)$ es todo el eje horizontal.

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

> [!teorema] Propiedades del subespacio vectorial generado
> Sea $V$ un espacio vectorial sobre $K$ y sean $v_1,\ldots,v_n\in V$. Se cumplen estas tres propiedades.^[Aula 19, diap. 8, proposición.]
>
> 1. $\langle v_1,\ldots,v_n\rangle$ es un subespacio vectorial de $V$.
> 2. $v_1,\ldots,v_n\in\langle v_1,\ldots,v_n\rangle$.
> 3. Si $F$ es un subespacio vectorial de $V$ tal que $v_1,\ldots,v_n\in F$, entonces
>
>    $$
>    \langle v_1,\ldots,v_n\rangle\subseteq F.
>    $$

> [!demostracion]- 1. El conjunto de combinaciones lineales es un subespacio vectorial
> Comprobamos la pertenencia del cero y los dos cierres.^[Aula 19, diap. 9, demostración del primer apartado. Las cuentas desarrollan la justificación pedida.]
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
> Para cualquier $j\in\{1,\ldots,n\}$, basta elegir el coeficiente $j$ igual a $1_K$ y los demás iguales a $0_K$.^[Aula 19, diap. 9, segundo apartado. Remite a la observación probada en la diap. 7.]
>
> $$
> v_j=0_Kv_1+\cdots+1_Kv_j+\cdots+0_Kv_n.
> $$
>
> Por definición, $v_j\in\langle v_1,\ldots,v_n\rangle$.

> [!demostracion]- 3. El subespacio generado está contenido en cualquier subespacio que contenga al sistema
> Sea $F$ un subespacio vectorial de $V$ tal que $v_1,\ldots,v_n\in F$. Consideremos un vector cualquiera $v\in\langle v_1,\ldots,v_n\rangle$. Por definición, hay coeficientes $\alpha_1,\ldots,\alpha_n\in K$ que permiten escribirlo como sigue.^[Aula 19, diap. 10, demostración del tercer apartado.]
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

La tercera propiedad nos permite entender por qué el subespacio generado es el menor posible. Cualquier subespacio que contenga los vectores del sistema debe contener también todas sus combinaciones lineales. Excluir alguna de ellas supondría incumplir las condiciones de cierre.

Por eso, el conjunto de todas las combinaciones lineales del sistema es ==el menor subespacio vectorial de $V$ que contiene a sus vectores==. Decimos que es _menor_ en el sentido de la inclusión: está contenido en cualquier otro subespacio de $V$ que contenga a todos los vectores del sistema.^[Aula 19, diap. 11, reformulación de la proposición.]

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

Tenemos que:

$$
\left. \begin{aligned} F&\leq V\\ v_1,\ldots,v_n&\in F \end{aligned} \right\} \implies \boxed{\langle v_1,\ldots,v_n\rangle\subseteq F}
$$

Es decir, el subespacio generado está contenido en cualquier otro subespacio que contenga a los vectores del sistema.^[Aula 19, diaps. 8 y 10–11]

>[!idea]
>**Generar un subespacio consiste en incorporar todos los vectores que las condiciones de cierre nos obligan a incorporar, y ninguno más.**

### Sistema de vectores generador

El plano anterior (F), es un subespacio de $\mathbb{R}^3$, pero si lo consideramos como un espacio vectorial por sí mismo, los dos vectores permiten generar la totalidad de ese espacio. Esta distinción entre el espacio ambiente y el espacio que queremos construir da lugar a la siguiente definición.

> [!definicion] Sistema de vectores generador
> Sea $V$ un espacio vectorial sobre $K$. Decimos que $(v_1,\ldots,v_n)$ es un **sistema de vectores generador de $V$** si todo vector de $V$ se puede escribir como combinación lineal del sistema.^[Aula 19, diap. 11, definición.]
>
> $$
> \boxed{V=\langle v_1,\ldots,v_n\rangle.}
> $$

>[!idea]
>Generar un espacio significa poder expresar cualquiera de sus vectores como combinación lineal del sistema. 

>[!warning] Cuidado
>No exige que los coeficientes sean únicos ni que todos los vectores del sistema sean imprescindibles.

> [!ejemplo] Sistemas generadores de $\mathbb{R}^2$
> Cualquier vector de $\mathbb{R}^2$ se escribe como combinación de los dos vectores de los ejes.^[Aula 19, diap. 12, generadores del plano.]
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
> Sea $(a,b)\neq(0,0)$. La recta que pasa por el origen con dirección $(a,b)$ está formada por sus múltiplos.^[Aula 19, diap. 12, recta generada por un vector no nulo.]
>
> $$
> \langle(a,b)\rangle
> =\{\alpha(a,b):\alpha\in\mathbb{R}\}.
> $$
>
> Si el vector es nulo, el subespacio generado es únicamente $\{(0,0)\}$.

#### Sistemas generadores de $K^n$

En $\mathbb{R}^3$, los tres vectores de los ejes generan el espacio.^[Aula 19, diap. 12, último ejemplo.]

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
> Los $n$ vectores coordenados generan $K^n$ sobre $K$.^[Aula 19, diap. 13, observación.]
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
> Con escalares complejos, las coordenadas $x$ e $y$ sirven directamente como coeficientes.^[Aula 19, diap. 13, ejemplo sobre el cuerpo complejo.]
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
> Si únicamente podemos utilizar escalares reales, expresamos cada coordenada compleja mediante su parte real e imaginaria:^[Aula 19, diap. 13, ejemplo sobre el cuerpo real.]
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

### Qué genera el conjunto vacío

Cuando el conjunto de partida es vacío, no disponemos de ningún vector con el que construir combinaciones lineales. La única combinación posible es la suma vacía, cuyo valor es, por convenio, el elemento neutro de la adición: el vector nulo $0_V$.

Esto concuerda con la caracterización del espacio generado como el menor subespacio que contiene al conjunto de partida. El conjunto vacío está contenido en cualquier subespacio de $V$, y el menor de todos ellos es el subespacio nulo.[1]

$$
\boxed{\langle\varnothing\rangle=\{0_V\}}
$$

Si añadimos el vector nulo a un conjunto de generadores $S$, cualquier combinación lineal que lo incluya puede escribirse como

$$
u+\alpha 0_V=u+0_V=u,
$$

donde $u\in\langle S\rangle$ y $\alpha\in K$.

El resultado no depende del valor que asignemos a $\alpha$, y todas las combinaciones lineales de $S$ siguen siendo posibles.

> [!important] El vector nulo como generador
> Añadir el vector nulo a un conjunto de generadores no modifica el subespacio generado.
>
> $$
> \boxed{\langle S\cup\{0_V\}\rangle=\langle S\rangle}
> $$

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

> [!definicion] Espacio vectorial finitamente generado
> Un espacio vectorial $V$ sobre $K$ es **finitamente generado** si existe una lista finita de vectores $v_1,\ldots,v_r\in V$ tal que^[Aula 19, diap. 11, definición.]
>
> $$
> \boxed{V=\langle v_1,\ldots,v_r\rangle.}
> $$

Dos vectores bastan para generar $\mathbb R^2$, aunque en el plano haya infinitos puntos. En los [[#Generar espacios de polinomios|espacios de polinomios]], la generación finita depende de si hay una cota para el grado.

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

## Comparar y simplificar generadores

### Inclusión de espacios generados

#### Propiedad

> [!teorema] Inclusión de espacios generados
> Sean $u_1,\ldots,u_s$ y $v_1,\ldots,v_p$ dos listas de vectores de un mismo espacio. Se cumple la siguiente equivalencia.^[Aula 20, diap. 2, punto 1 de la primera proposición.]
>
> $$
> \boxed{\langle u_1,\ldots,u_s\rangle\subseteq\langle v_1,\ldots,v_p\rangle
> \iff\forall i\in\{1,\ldots,s\},\ u_i\in\langle v_1,\ldots,v_p\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración del criterio de inclusión
> Si se cumple la inclusión, cada $u_i$ pertenece al primer generado y, por tanto, al segundo.^[Aula 20, diap. 2, donde se enuncia el criterio. La prueba aplica la propiedad mínima del Aula 19, diaps. 8–11.]
>
> Recíprocamente, supongamos que todos los $u_i$ pertenecen al segundo generado. Este último es un subespacio que contiene a los $u_i$; por la propiedad mínima, contiene a todo $\langle u_1,\ldots,u_s\rangle$.

> [!ejemplo] Una recta contenida en el plano
> El vector $(2,2)$ es múltiplo de $(1,1)$, pues $(2,2)=2(1,1)$. Por tanto, cualquier combinación lineal del primero puede construirse también a partir del segundo.
>
> $$
> \langle(2,2)\rangle\subseteq\langle(1,1),(0,1)\rangle
> $$
>
> Sin embargo, el vector $(0,1)$ no pertenece a la recta generada por $(2,2)$. El segundo sistema nos permite generar vectores que quedan fuera de dicha recta, llegando a cubrir todo el plano $\mathbb{R}^2$.
>
> Se trata, por tanto, de una **inclusión estricta**:
>
> $$
> \boxed{\langle(2,2)\rangle\subsetneq\langle(1,1),(0,1)\rangle=\mathbb{R}^2}
> $$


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
> Sean $S$ y $T$ dos subconjuntos de $V$. Se cumple la siguiente equivalencia.^[Aula 20, diap. 2, punto 2 de la primera proposición. Aquí se formula para conjuntos cualesquiera.]
>
> $$
> \boxed{\langle S\rangle=\langle T\rangle\iff S\subseteq\langle T\rangle\ \text{y}\ T\subseteq\langle S\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración del criterio de igualdad
> **Implicación directa $(\Rightarrow)$.**
>
> Supongamos que $\langle S\rangle=\langle T\rangle$. Sabemos que cada conjunto está contenido en su propio espacio generado.^[Aula 20, diap. 2, donde se enuncia el criterio. La doble inclusión se desarrolla aquí.]
>
> Como ambos espacios generados son iguales, tenemos:
>
> $$
> \begin{aligned}
> S&\subseteq\langle S\rangle=\langle T\rangle,\\
> T&\subseteq\langle T\rangle=\langle S\rangle.
> \end{aligned}
> $$
>
> **Implicación recíproca $(\Leftarrow)$.**
>
> Supongamos ahora que $S\subseteq\langle T\rangle$ y $T\subseteq\langle S\rangle$. Aplicando el criterio de inclusión de espacios generados:
>
> $$
> \begin{aligned}
> S\subseteq\langle T\rangle
> &\implies\langle S\rangle\subseteq\langle T\rangle,\\
> T\subseteq\langle S\rangle
> &\implies\langle T\rangle\subseteq\langle S\rangle.
> \end{aligned}
> $$
>
> Por doble inclusión, concluimos que:
>
> $$
> \boxed{\langle S\rangle=\langle T\rangle}\qquad
> $$

La utilidad de este criterio está en que, <mark style="background:#b1ffff">para comprobar si dos conjuntos generan el mismo subespacio, no necesitamos comparar todas sus posibles combinaciones lineales</mark>. Basta con demostrar que <u>cada vector de un conjunto puede expresarse como combinación lineal de los elementos del otro</u>, y viceversa.

Así, dos conjuntos de generadores completamente distintos pueden generar exactamente el mismo subespacio.

> [!ejemplo] Dos generadores de la misma recta
> Si $u=(1,2)$ y $v=(-3,-6)$, entonces $v=-3u$ y $u=-\tfrac13v$. Cada vector pertenece al generado del otro, así que $\langle u\rangle=\langle v\rangle$.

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

> [!propiedad] Eliminar un generador redundante
> Si un vector $v_i$ de un sistema $(v_1,\ldots,v_p)$ es combinación lineal de los restantes, podemos eliminarlo sin alterar el subespacio generado por el sistema.^[Aula 20, diap. 2, segunda proposición.]
>
> $$
> \boxed{\langle v_1,\ldots,v_p\rangle=\langle v_1,\ldots,v_{i-1},v_{i+1},\ldots,v_p\rangle}
> $$

#### Demostración

> [!demostracion] Eliminación de un generador
> Sean
>
> $$
> \begin{aligned}
> S&=\{v_1,\ldots,v_p\},\\
> T&=\{v_1,\ldots,v_{i-1},v_{i+1},\ldots,v_p\}.
> \end{aligned}
> $$
>
> Demostraremos la igualdad mediante una doble inclusión.^[Aula 20, diap. 2, TPC de eliminación de un generador.]
>
> **Primera inclusión.** Todos los vectores de $T$ pertenecen a $S$. Por tanto, cualquier combinación lineal de los elementos de $T$ es también una combinación lineal de los elementos de $S$:
>
> $$
> T\subseteq S\implies\langle T\rangle\subseteq\langle S\rangle.
> $$
>
> **Segunda inclusión.** Todos los vectores de $S$, salvo posiblemente $v_i$, pertenecen a $T$. Sin embargo, por hipótesis, $v_i$ es combinación lineal de los restantes vectores, por lo que también pertenece a $\langle T\rangle$.
>
> Así, todos los vectores de $S$ pertenecen a $\langle T\rangle$. Aplicando el criterio de inclusión:
>
> $$
> S\subseteq\langle T\rangle\implies\langle S\rangle\subseteq\langle T\rangle.
> $$
>
> De ambas inclusiones se deduce que:
>
> $$
> \boxed{\langle S\rangle=\langle T\rangle}
> $$

La idea detrás de esta propiedad es que no necesitamos conservar un vector que podemos reconstruir a partir de los demás. Aunque su eliminación reduce el número de generadores, no reduce el conjunto de vectores que podemos generar. <mark style="background:#ff4d4f">Por eso decimos que dicho generador es redundante.</mark>

> [!ejemplo] Simplificar el Span
> Partimos de
>
>$$
>a=(1,-2,0),\quad b=(0,1,-1),\quad c=(1,-4,2),\quad d=(2,-3,-1).
>$$
>
>Calculamos $c-a=(0,-2,2)=-2b$ y $d-2a=(0,1,-1)=b$. Podemos recuperar $c=a-2b$ y $d=2a+b$, por lo que
>
>$$
\langle a,b,c,d\rangle=\langle a,b\rangle.
>$$
>
>Esta sustitución explica cada eliminación: los vectores retirados ya se construyen con los dos que conservamos.^[Aula 20, diap. 4, segundo ejemplo. Los dos últimos vectores se escriben en el orden del Aula 19, diap. 6.]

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

> [!propiedad] Transformaciones que conservan el Span
> El subespacio generado por un sistema de vectores $(v_1,\ldots,v_p)$ no cambia al aplicar cualquiera de las siguientes transformaciones:^[Aula 20, diap. 3, proposición.]
>
> 1. **Intercambio:** permutar dos vectores del sistema.
> 2. **Escalado:** multiplicar un vector por un escalar $c\neq 0_K$.
> 3. **Reemplazo:** sustituir un vector $v_i$ por $v_i+\lambda v_j$, con $\lambda\in K$ e $i\neq j$.

#### Demostración

> [!demostracion]- Transformaciones que conservan el Span
> Sean $S$ el sistema original y $T$ el sistema obtenido tras aplicar una de las transformaciones anteriores. Utilizaremos el criterio de igualdad de espacios generados para demostrar que $\langle S\rangle=\langle T\rangle$.^[Aula 20, diap. 3, TPC de las tres transformaciones.]
>
> **1. Intercambio**
>
> Al permutar dos vectores, únicamente cambia su posición dentro del sistema. Los vectores siguen siendo los mismos y, por tanto, también lo son sus posibles combinaciones lineales.
>
> $$
> \langle S\rangle=\langle T\rangle
> $$
>
> **2. Escalado**
>
> Sustituimos el vector $v_i$ por
>
> $$
> v_i'=cv_i,\qquad c\neq 0_K.
> $$
>
> El nuevo vector es combinación lineal del original, por lo que $v_i'\in\langle S\rangle$.
>
> Como $c\neq 0_K$, existe su inverso multiplicativo y podemos recuperar el vector original:
>
> $$
> v_i=c^{-1}v_i'.
> $$
>
> Por tanto, $v_i\in\langle T\rangle$. Como los demás vectores permanecen inalterados, tenemos:
>
> $$
> T\subseteq\langle S\rangle
> \quad\land\quad
> S\subseteq\langle T\rangle.
> $$
>
> Por el criterio de igualdad de espacios generados:
>
> $$
> \langle S\rangle=\langle T\rangle
> $$
>
> **3. Reemplazo**
>
> Sustituimos el vector $v_i$ por
>
> $$
> v_i'=v_i+\lambda v_j,\qquad i\neq j.
> $$
>
> El nuevo vector es combinación lineal de dos vectores originales, por lo que $v_i'\in\langle S\rangle$.
>
> Como $v_j$ permanece en el sistema, podemos recuperar $v_i$ mediante la combinación lineal
>
> $$
> v_i=v_i'-\lambda v_j.
> $$
>
> Por tanto, $v_i\in\langle T\rangle$. Al igual que en el caso anterior:
>
> $$
> T\subseteq\langle S\rangle
> \quad\land\quad
> S\subseteq\langle T\rangle.
> $$
>
> Aplicando nuevamente el criterio de igualdad:
>
> $$
> \langle S\rangle=\langle T\rangle
> $$

### Interpretación

Las tres transformaciones tienen algo en común, y es que ==🟢todas son **reversibles**==. Podemos construir los nuevos vectores a partir de los originales y, del mismo modo, recuperar los originales a partir de los nuevos.

Eso implica que, aunque modifiquemos los generadores, no perdemos ni ganamos la capacidad de generar ningún vector.

> [!important] Conservación del subespacio generado
> Como cada transformación conserva el subespacio generado, cualquier sucesión finita de estas transformaciones también lo conserva.
>
> $$
> \boxed{\langle S_0\rangle=\langle S_1\rangle=\cdots=\langle S_k\rangle}
> $$

¿Te resultan familiares estas operaciones? Son precisamente las transformaciones elementales que utilizamos al trabajar con matrices.

Ahora podemos entenderlas desde una <mark style="background:#b1ffff">perspectiva vectorial</mark>: si disponemos los vectores del sistema como filas de una matriz, las transformaciones elementales de <u>filas conservan el subespacio que generan</u>. Del mismo modo, si los disponemos como columnas, son las transformaciones elementales de <u>columnas</u> las que <u>conservan su subespacio generado</u>.

>[!consecuencia] Conclusión
>Podemos, por tanto, transformar los generadores de un subespacio en otros más sencillos de manejar sin alterar el propio subespacio.

>[!ejemplo] Transformaciones sucesivas de un sistema generador
> Partimos del sistema $((1,0),(0,1))$, que genera todo el plano $\mathbb R^2$. Vamos a aplicar sucesivamente las tres transformaciones estudiadas para obtener un sistema de generadores distinto.^[Aula 20, diap. 4, primer ejemplo.]
>
> $$
> \begin{aligned}
> \big((1,0),(0,1)\big)
> &\xrightarrow{v_2\leftarrow v_2+3v_1}
> \big((1,0),(3,1)\big)\\[6pt]
> &\xrightarrow{v_1\leftarrow -2v_1}
> \big((-2,0),(3,1)\big)\\[6pt]
> &\xrightarrow{v_1\leftarrow v_1+v_2}
> \big((1,1),(3,1)\big)\\[6pt]
> &\xrightarrow{v_1\leftrightarrow v_2}
> \big((3,1),(1,1)\big).
> \end{aligned}
> $$
>
> Como cada transformación conserva el subespacio generado, todos los sistemas intermedios generan también $\mathbb R^2$. En particular, el sistema inicial y el final satisfacen:
>
> $$
> \boxed{\langle(1,0),(0,1)\rangle=\langle(3,1),(1,1)\rangle=\mathbb R^2}
> $$

Observa que ninguno de los vectores originales permanece en el sistema final. Hemos cambiado por completo los generadores, pero seguimos siendo capaces de construir cualquier vector del plano mediante sus combinaciones lineales.

>[!idea]
>Un mismo subespacio puede, por tanto, admitir sistemas de generadores muy distintos. Podemos aprovechar esta libertad para elegir aquellos con los que resulte más sencillo trabajar.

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

## Pertenencia: convertir la pregunta en un sistema

### Combinación lineal y compatibilidad

> [!propiedad] Combinación lineal y compatibilidad
> Sean $v_1,\ldots,v_p\in K^n$, $A=[v_1\ \cdots\ v_p]\in M_{n\times p}(K)$ y $b\in K^n$. Las siguientes condiciones son equivalentes:^[Aula 20, diap. 14, proposición.]
>
> 1. $b$ es combinación lineal de los vectores $v_1,\ldots,v_p$.
> 2. El sistema de ecuaciones lineales $Ax=b$ es compatible.
> 3. La matriz de coeficientes y la matriz ampliada tienen el mismo rango.
>
> $$
> \boxed{b\in\langle v_1,\ldots,v_p\rangle\iff Ax=b\text{ es compatible}\iff r(A)=r([A\mid b])}
> $$

#### Demostración

> [!demostracion] Combinación lineal y compatibilidad
> Recordemos que el producto matricial $Ax$ puede escribirse como una combinación lineal de las columnas de $A$, cuyos coeficientes son las componentes del vector $x$.^[Aula 20, diap. 14, enunciado. La prueba se desarrolla aquí.]
>
> $$
> Ax=x_1v_1+\cdots+x_pv_p.
> $$
>
> Por tanto, preguntarnos si $b$ pertenece al subespacio generado por las columnas de $A$ equivale a preguntarnos si existen escalares $x_1,\ldots,x_p\in K$ tales que
>
> $$
> x_1v_1+\cdots+x_pv_p=b.
> $$
>
> Pero esta expresión no es más que el sistema de ecuaciones lineales $Ax=b$ escrito en forma vectorial:
>
> $$
> \begin{aligned}
> b\in\langle v_1,\ldots,v_p\rangle
> &\iff\exists x\in K^p:Ax=b\\
> &\iff Ax=b\text{ es compatible}\\
> &\iff r(A)=r([A\mid b]).
> \end{aligned}
> $$
>
> La última equivalencia se obtiene directamente del [[Teorema de Rouché-Capelli]].

Esta propiedad conecta dos formas de plantear un mismo problema. Hasta ahora, para determinar si un vector pertenecía a un subespacio generado, buscábamos una combinación lineal que nos permitiera construirlo. Ahora podemos convertir esa búsqueda en un sistema de ecuaciones y utilizar todas las herramientas matriciales que ya conocemos.

> [!ejemplo] Una columna añadida que conserva el rango
> Consideremos los vectores
>
> $$
> v_1=(1,1),\qquad v_2=(2,2),\qquad b=(3,3).
> $$
>
> Queremos determinar si $b\in\langle v_1,v_2\rangle$. Construimos la matriz de coeficientes y su ampliada:
>
> $$
> A=\begin{pmatrix}1&2\\1&2\end{pmatrix},
> \qquad
> [A\mid b]=\left(\begin{array}{cc|c}
> 1&2&3\\
> 1&2&3
> \end{array}\right).
> $$
>
> Aplicando eliminación de Gauss:
>
> $$
> \left(\begin{array}{cc|c}
> 1&2&3\\
> 1&2&3
> \end{array}\right)
> \xrightarrow{L_2\leftarrow L_2-L_1}
> \left(\begin{array}{cc|c}
> 1&2&3\\
> 0&0&0
> \end{array}\right).
> $$
>
> Obtenemos:
>
> $$
> r(A)=r([A\mid b])=1.
> $$
>
> El sistema es compatible y, por tanto, $b$ pertenece al subespacio generado por $v_1$ y $v_2$. Una posible solución es $x=(1,1)^T$, que corresponde a la combinación lineal
>
> $$
> b=v_1+v_2.
> $$
>
> $$
> \boxed{b\in\langle v_1,v_2\rangle}
> $$

Desde una perspectiva geométrica, añadir la columna $b$ no introduce una nueva dirección en el subespacio generado. El vector ya podía construirse a partir de las columnas originales, por lo que su incorporación no aumenta el rango de la matriz.

> [!important] Interpretación del rango
> El [[Rango de una matriz|rango]] nos permite determinar si un vector aporta algo nuevo al [[#Subespacio vectorial generado|subespacio generado]] por un sistema:
>
> - Si $r(A)=r([A\mid b])$, el vector $b$ pertenece al subespacio generado.
> - Si $r(A)<r([A\mid b])$, el vector $b$ queda fuera de dicho subespacio.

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

## Del subespacio generado al espacio entero

<mark style="background:#b1ffff">Un sistema de vectores determina un subespacio mediante sus combinaciones lineales</mark>. Dependiendo de los vectores que escojamos, podemos generar una parte del espacio original o llegar a cubrirlo por completo.

En $\mathbb R^2$, por ejemplo, el vector $(1,1)$ genera una recta que pasa por el origen, mientras que los vectores $(1,0)$ y $(0,1)$ generan todo el plano:

$$
\langle(1,1)\rangle\subsetneq\mathbb R^2
$$

$$
\langle(1,0),(0,1)\rangle=\mathbb R^2
$$

Cuando existe <u>un sistema formado por un número finito de vectores cuyas combinaciones lineales permiten construir cualquier vector del espacio, decimos que dicho espacio es</u> **finitamente generado**.^[Aula 19, diaps. 11–12.]

Sin embargo, que un sistema genere todo el espacio no significa que necesitemos todos sus vectores. Algunos pueden construirse a partir de los demás y, por tanto, resultar redundantes. Para distinguir qué generadores podemos eliminar y cuáles necesitamos conservar, introduciremos el concepto de [[06 Independencia y dependencia lineal|independencia lineal]].

## Generar espacios de polinomios

### Grado acotado: el espacio de grado a lo sumo dos

Hasta ahora hemos trabajado principalmente con vectores de $\mathbb R^n$, pero la construcción de espacios generados no depende de la naturaleza de sus vectores. Podemos aplicar exactamente el mismo razonamiento a los polinomios.

> [!ejemplo] Generar polinomios de grado a lo sumo dos
> Consideremos el polinomio $p(x)=4x^2-3x+2$. Podemos escribirlo como combinación lineal de los polinomios $x^2$, $x$ y $1$:
>
> $$
> p(x)=4(x^2)-3(x)+2(1).
> $$
>
> Si permitimos que estos tres coeficientes recorran todos los números reales, obtenemos cualquier polinomio de grado a lo sumo dos.^[Aula 19, diap. 14, aplicación a n=2.]
>
> $$
> \boxed{\mathbb R_2[x]=\langle x^2,x,1\rangle}
> $$

No estamos obligados a utilizar todas las potencias en cada combinación. Si el coeficiente de $x^2$ es nulo, obtenemos polinomios de grado uno, constantes o el polinomio nulo. Este último se obtiene cuando los tres coeficientes son cero.

Al igual que dos vectores nos permitían generar todo el plano $\mathbb R^2$, tres polinomios nos permiten generar todo $\mathbb R_2[x]$.

### Grado acotado: el caso general

Podemos extender este razonamiento a cualquier entero $n\geq 0$. Todo polinomio real de grado a lo sumo $n$, incluido el polinomio nulo, puede escribirse como combinación lineal de las primeras $n+1$ potencias de $x$, contando $x^0=1$.^[Aula 19, diap. 14.]

$$
\begin{aligned}
\mathbb R_n[x]
&=\left\{\sum_{i=0}^{n}a_ix^i:a_i\in\mathbb R\right\}\\[4pt]
&=\langle x^n,x^{n-1},\ldots,x,1\rangle.
\end{aligned}
$$

Cada coeficiente $a_i$ determina la contribución de la potencia $x^i$ al polinomio resultante.

> [!important] Generación finita de $\mathbb R_n[x]$
> Aunque $\mathbb R_n[x]$ contiene infinitos polinomios, basta un sistema de $n+1$ generadores para construirlos todos.
>
> $$
> \boxed{\mathbb R_n[x]=\langle x^n,x^{n-1},\ldots,x,1\rangle}
> $$

La finitud se refiere al número de generadores, no al número de vectores que podemos generar.

### Grado sin cota: todos los polinomios reales

¿Qué ocurre si dejamos de imponer una cota al grado de los polinomios? ¿Podemos encontrar también un sistema finito que genere todo $\mathbb R[x]$?

> [!propiedad] Generación de $\mathbb R[x]$
> El espacio vectorial $\mathbb R[x]$ de todos los polinomios con coeficientes reales **no es finitamente generado**.^[Aula 19, diap. 14.]

#### Demostración

> [!demostracion]- Demostración por reducción al absurdo
> Supongamos que existe un sistema finito de polinomios $(p_1,\ldots,p_k)$ que genera todo $\mathbb R[x]$:
>
> $$
> \mathbb R[x]=\langle p_1,\ldots,p_k\rangle.
> $$
>
> Al menos uno de estos polinomios debe ser no nulo, pues de lo contrario no podríamos generar siquiera el polinomio constante $1$.
>
> Como el sistema es finito, podemos tomar el mayor grado de sus polinomios no nulos:^[Aula 19, diap. 14, justificación pedida. Contraste: IST, ejemplo 3.20.]
>
> $$
> m=\max_{\substack{1\leq i\leq k\\p_i\neq 0_V}}\deg(p_i).
> $$
>
> **Una cota para todo lo que genera el sistema.**
>
> Ninguno de los polinomios $p_i$ contiene potencias de $x$ de grado superior a $m$. Al multiplicarlos por escalares y sumarlos, podemos modificar o incluso cancelar sus coeficientes, pero no introducir potencias de grado superior.
>
> Por tanto, todas sus combinaciones lineales pertenecen a $\mathbb R_m[x]$:
>
> $$
> \langle p_1,\ldots,p_k\rangle\subseteq\mathbb R_m[x].
> $$
>
> **Un polinomio que queda fuera.**
>
> Consideremos ahora el polinomio $x^{m+1}$. Su grado es superior al de cualquiera de los generadores, por lo que:
>
> $$
> x^{m+1}\notin\mathbb R_m[x]
> $$
>
> De la inclusión anterior se deduce que
>
> $$
> x^{m+1}\notin\langle p_1,\ldots,p_k\rangle.
> $$
>
> Sin embargo, $x^{m+1}\in\mathbb R[x]$, lo que contradice nuestra hipótesis de que el sistema genera todo el espacio.
>
> Concluimos que **no existe ningún sistema finito de polinomios capaz de generar $\mathbb R[x]$**.

> [!ejemplo] Una potencia fuera del espacio generado
> Consideremos el sistema $(1+x,x^2)$. Sus combinaciones lineales tienen la forma
>
> $$
> \begin{aligned}
> a(1+x)+b(x^2)
> &=a+ax+bx^2,
> \end{aligned}
> $$
>
> con $a,b\in\mathbb R$.
>
> Independientemente de los valores que asignemos a $a$ y $b$, el coeficiente de $x^3$ será siempre cero. No podemos, por tanto, construir el polinomio $x^3$ utilizando estos generadores:
>
> $$
> \boxed{x^3\notin\langle1+x,x^2\rangle}
> $$

### Una lista finita solo genera polinomios de grado acotado

Podemos visualizar la diferencia entre estos espacios observando cómo crecen sus sistemas de generadores a medida que aumentamos el grado permitido:

$$
\begin{aligned}
\mathbb R_1[x]&=\langle1,x\rangle,\\[4pt]
\mathbb R_2[x]&=\langle1,x,x^2\rangle,\\[4pt]
\mathbb R_3[x]&=\langle1,x,x^2,x^3\rangle,\\[4pt]
&\ \vdots\\[4pt]
\mathbb R[x]&=\langle1,x,x^2,x^3,x^4,\ldots\rangle.
\end{aligned}
$$

En cada paso incorporamos una potencia que no podía obtenerse mediante combinaciones lineales de las anteriores. Así construimos una cadena de subespacios cada vez más grandes:

$$
\mathbb R_0[x]\subsetneq
\mathbb R_1[x]\subsetneq
\mathbb R_2[x]\subsetneq
\mathbb R_3[x]\subsetneq\cdots
\subsetneq\mathbb R[x].
$$

Cada uno de estos subespacios es finitamente generado, pero ninguno de ellos abarca todos los polinomios reales.

> [!note] Un sistema infinito de generadores
> Aunque el sistema $(1,x,x^2,x^3,\ldots)$ es infinito, cada polinomio se construye mediante una combinación lineal de un número finito de sus elementos. No necesitamos recurrir a sumas infinitas para generar $\mathbb R[x]$.

La diferencia entre $\mathbb R_n[x]$ y $\mathbb R[x]$ no está en la cantidad de polinomios que contienen, pues ambos contienen infinitos. Está en la posibilidad de encontrar un número finito de generadores que permita construirlos todos.

En $\mathbb R[x]$, por alto que sea el mayor grado $m$ de los polinomios de un sistema finito, siempre podremos encontrar una potencia que quede fuera de su espacio generado: $x^{m+1}$.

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

## 📚 Fuentes

### Diapositivas de Mário Branco · FCUL, ALGA 2026/27

- **Aula 19 · [Combinações lineares](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf)** (30/10/2026). [diap. 2](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=2) · [diap. 3](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=3) · [diap. 4](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=4) · [diap. 5](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=5) · [diap. 6](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=6) · [diap. 7](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=7) · [diap. 8](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=8) · [diap. 9](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=9) · [diap. 10](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=10) · [diap. 11](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=11) · [diap. 12](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=12) · [diap. 13](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=13) · [diap. 14](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=14).
- **Aula 20 · [Subespaços de Kⁿ](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf)** (02/11/2026). [diap. 2](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=2) · [diap. 3](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=3) · [diap. 4](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=4) · [diap. 13](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=13) · [diap. 14](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=14).
- **Aula 21 · [Independência linear — Base](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf)** (04/11/2026). [diap. 16](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=16).

### Contraste académico

Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf). La proposición 3.16 (pp. 42–43) permite contrastar la propiedad mínima del generado y los criterios de inclusión e igualdad. Para la reducción de generadores se usa el §3.18 (pp. 43–44). El ejemplo 3.20 (p. 44) prueba que el espacio de todos los polinomios reales no es finitamente generado. Las resoluciones de los TPC y la extensión de los cálculos se desarrollan en la nota.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera la respuesta. Trabaja combinaciones finitas, sistemas generadores y la caracterización del generado como menor subespacio. Recupera las pruebas de inclusión, doble inclusión, eliminación de un generador y las tres transformaciones que conservan el generado. Usa los ejemplos ya incluidos y el TPC de $(3,-4,-3)$ frente a $(1,-2,0),(0,1,-1),(1,-4,2),(2,-3,-1)$: la reducción produce $0=-1$. Pide justificar cada transición y ofrece pistas graduadas; no generes ejercicios nuevos.
