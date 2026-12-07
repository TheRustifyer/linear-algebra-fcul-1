---
schema: nabla-phi-note/v1
title: Sumas de subespacios y suma directa
aliases:
  - Suma directa y fórmula de Grassmann
asignatura: Álgebra Lineal y Geometría Analítica
rama:
  - Álgebra lineal
tipo:
  - lección
  - teorema
nivel: universitario-introductorio
estado: borrador
capa: curricular
requiere:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|Subespacios vectoriales]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas|Bases, dimensión y coordenadas]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz|Bases y rango de los espacios asociados a una matriz]]"
desbloquea: []
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|Suma, intersección y suma directa]]"
fsrs_goal: Calcula sumas e intersecciones, decide si una suma es directa mediante la unicidad o la intersección trivial y aplica la fórmula de Grassmann con sus hipótesis de dimensión finita.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---

# Sumas de subespacios y suma directa

Consideremos el plano $z=0$ de $\mathbb R^3$. Podemos sumar tantos vectores de ese plano como queramos, pero nunca obtendremos un vector cuya tercera componente sea distinta de cero. Para alcanzar esos vectores necesitamos incorporar otra dirección, por ejemplo, la del eje $z$.

Cualquier vector de $\mathbb R^3$ puede expresarse entonces como

$$
(x,y,z)=\underbrace{(x,y,0)}_{\text{plano }z=0}+\underbrace{(0,0,z)}_{\text{eje }z}.
$$

La [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|suma de subespacios]] nos permite estudiar qué espacio obtenemos cuando combinamos los vectores de dos subespacios. Pero hay otra cuestión igualmente importante: ¿podemos descomponer cada vector de ese espacio de una única manera? Para responderla tendremos que estudiar qué tienen en común los dos subespacios, es decir, [[#Intersección|su intersección]].[^suma]

## Suma e intersección

### Suma de subespacios

> [!definicion] Suma de subespacios
> Sea $V$ un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Definición de espacio vectorial|espacio vectorial]] sobre $K$ y sean $U,W\leq V$. Definimos la **[[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La suma repara el fallo|suma de los subespacios]]** $U$ y $W$ como el conjunto de todos los vectores que podemos obtener sumando un vector de $U$ con otro de $W$[^a24-def-suma]:
>
> $$
> \boxed{U+W=\{u+w:u\in U\land w\in W\}}
> $$

No estamos sumando dos conjuntos elemento a elemento siguiendo un orden. Elegimos libremente un vector de cada subespacio y los sumamos. Al considerar todas las elecciones posibles, obtenemos $U+W$.

> [!ejemplo] Sumar los dos ejes de $\mathbb R^2$
> Sean
>
> - $U=\langle(1,0)\rangle$, el eje de abscisas.
> - $W=\langle(0,1)\rangle$, el eje de ordenadas.
>
> Los vectores de $U$ son de la forma $(a,0)$ y los de $W$, de la forma $(0,b)$, con $a,b\in\mathbb R$.
>
> Por tanto,
>
> $$
> \begin{aligned}
> U+W&=\{(a,0)+(0,b):a,b\in\mathbb R\}\\
> &=\{(a,b):a,b\in\mathbb R\}\\
> &=\mathbb R^2.
> \end{aligned}
> $$

El vector $(1,1)$ pertenece a la suma. En la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Cuándo la unión de dos subespacios es subespacio|unión de los dos ejes]] sólo están los puntos de cada eje.[^a18-union]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Qué diferencia hay entre la suma $U+W$ y la unión $U\cup W$ de dos subespacios de $V$?
===
> [!important] Respuesta
> La unión contiene los vectores que pertenecen a $U$ o a $W$. La suma contiene todas las combinaciones $u+w$, con $u\in U$ y $w\in W$.
>
> Por ejemplo, si $U$ y $W$ son los dos ejes de $\mathbb R^2$, su unión contiene únicamente los ejes, mientras que su suma es todo $\mathbb R^2$.
```

### La suma de subespacios es un subespacio

#### Propiedad

> [!propiedad] La suma de dos subespacios es un subespacio
> Sea $V$ un espacio vectorial sobre $K$. Si $U,W\leq V$, entonces[^a24-tpc-suma]
>
> $$
> \boxed{U+W\leq V}
> $$

#### Demostración

> [!demostracion] TPC resuelto · Comprobación de las condiciones de subespacio
> Como $U$ y $W$ son subespacios de $V$, todos sus vectores pertenecen a $V$. La suma de dos de estos vectores también pertenece a $V$. Por tanto, $U+W\subseteq V$.
>
> Comprobemos ahora las tres condiciones del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|criterio de subespacio]].
>
> **1. Pertenencia del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#A3. Vector cero|vector nulo]].**
>
> Como $0_V\in U$ y $0_V\in W$,
>
> $$
> 0_V=0_V+0_V\in U+W.
> $$
>
> **2. Cierre bajo la suma.**
>
> Sean $x,y\in U+W$. Por definición, existen $u,u'\in U$ y $w,w'\in W$ tales que
>
> $$
> x=u+w,\qquad y=u'+w'.
> $$
>
> Si sumamos ambos vectores, podemos agrupar los términos que pertenecen a un mismo subespacio:
>
> $$
> \begin{aligned}
> x+y&=(u+w)+(u'+w')\\
> &=(u+u')+(w+w').
> \end{aligned}
> $$
>
> Como $U$ y $W$ son subespacios, $u+u'\in U$ y $w+w'\in W$. Por tanto,
>
> $$
> x+y\in U+W.
> $$
>
> **3. Cierre bajo el producto por escalares.**
>
> Sea $\alpha\in K$ y sea $x=u+w\in U+W$. Por [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#E2. Distributividad sobre la suma de vectores|distributividad]],
>
> $$
> \alpha x=\alpha(u+w)=\alpha u+\alpha w.
> $$
>
> Sabemos que $\alpha u\in U$ y $\alpha w\in W$. En consecuencia, $\alpha x\in U+W$.
>
> Se cumplen las tres condiciones, por lo que $U+W$ es un subespacio de $V$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Por qué la suma $U+W$ de dos subespacios de $V$ es también un subespacio de $V$?
===
> [!important] Respuesta
> Cumple las tres condiciones del criterio de subespacio:
>
> - Contiene el vector nulo, pues $0_V=0_V+0_V$.
> - Si $x=u+w$ e $y=u'+w'$, entonces $x+y=(u+u')+(w+w')$. Cada grupo pertenece a su subespacio, así que $x+y\in U+W$.
> - Si $\alpha\in K$, entonces $\alpha x=\alpha u+\alpha w$. Cada término sigue perteneciendo a su subespacio, así que $\alpha x\in U+W$.
>
> Por tanto, $U+W\leq V$.
```

### Propiedades de la suma

#### Propiedad

> [!propiedad] Propiedades de la suma de subespacios
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W,H\leq V$. Se cumplen las siguientes propiedades:[^a24-tpc-propiedades]
>
> 1. **Conmutatividad:** el orden en que sumamos los subespacios no afecta al resultado.
>    $$U+W=W+U.$$
> 2. **Asociatividad:** podemos agrupar los subespacios de una suma de distintas maneras.
>    $$(U+W)+H=U+(W+H).$$
> 3. **Inclusión:** la suma contiene cada uno de los subespacios que la forman.
>    $$U,W\leq U+W.$$
> 4. **Suma de subespacios contenidos:** sumar un subespacio con otro que ya lo contiene no modifica este último.
>    $$U\subseteq W\implies U+W=W.$$
> 5. **Suma consigo mismo:** $U+U=U$.
> 6. **Elemento neutro de la suma:** $\{0_V\}+U=U$.
> 7. **Suma con el espacio ambiente:** $V+U=V$.

#### Demostración

> [!demostracion] TPC resuelto · Propiedades derivadas de la definición de suma
> **(1) Conmutatividad.**
>
> La suma de vectores en $V$ es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#A1. Conmutatividad de la suma|conmutativa]]. Por tanto,
>
> $$
> \begin{aligned}
> U+W&=\{u+w:u\in U,w\in W\}\\
> &=\{w+u:w\in W,u\in U\}\\
> &=W+U.
> \end{aligned}
> $$
>
> **(2) Asociatividad.**
>
> Utilizando la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#A2. Asociatividad de la suma|asociatividad de la suma de vectores]],
>
> $$
> \begin{aligned}
> (U+W)+H&=\{(u+w)+h:u\in U,w\in W,h\in H\}\\
> &=\{u+(w+h):u\in U,w\in W,h\in H\}\\
> &=U+(W+H).
> \end{aligned}
> $$
>
> **(3) Inclusión de los sumandos en la suma.**
>
> Sea $u\in U$. Como $0_V\in W$, podemos escribir $u=u+0_V\in U+W$.
>
> Del mismo modo, si $w\in W$, entonces $w=0_V+w\in U+W$, puesto que $0_V\in U$.
>
> Así, $U\subseteq U+W$ y $W\subseteq U+W$. Como los tres conjuntos son subespacios, podemos escribir
>
> $$U,W\leq U+W.$$
>
> **(4) Suma de subespacios contenidos.**
>
> Supongamos que $U\subseteq W$. Para cualquier $x\in U+W$ existen $u\in U$ y $w\in W$ tales que $x=u+w$. Por hipótesis, $u\in W$. Como $W$ es cerrado bajo la suma, $x\in W$.
>
> Hemos demostrado que $U+W\subseteq W$. Por (3), también $W\subseteq U+W$. Las dos inclusiones nos dan
>
> $$\boxed{U+W=W}.$$
>
> **(5) Suma consigo mismo.**
>
> Como $U\subseteq U$, aplicando (4) obtenemos $U+U=U$.
>
> **(6) Suma con el subespacio nulo.**
>
> [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Criterio de subespacio|Todo subespacio contiene al vector nulo]], luego $\{0_V\}\subseteq U$. Por (4), $\{0_V\}+U=U$.
>
> **(7) Suma con el espacio ambiente.**
>
> Como $U\subseteq V$, por (4) tenemos $U+V=V$. Aplicando la conmutatividad, concluimos que $V+U=V$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Sean $U,W\leq V$ con $U\subseteq W$. ¿Por qué $U+W=W$?
===
> [!important] Respuesta
> Todo vector $u+w$ pertenece a $W$, porque tanto $u$ como $w$ pertenecen a $W$, que es cerrado bajo la suma.
>
> Recíprocamente, cualquier $w\in W$ pertenece a $U+W$, ya que $w=0_V+w$ y $0_V\in U$.
>
> Las dos inclusiones demuestran que $U+W=W$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Podemos cambiar el orden y la agrupación de los subespacios en una suma como $(U+W)+H$?
===
> [!important] Respuesta
> Sí. La suma de subespacios es conmutativa y asociativa porque lo es la suma de vectores.
>
> $$U+W=W+U$$
>
> $$(U+W)+H=U+(W+H).$$
```

### La suma es el generado de la unión

> [!ampliacion]- Ampliación opcional · El menor subespacio que contiene a los dos
> El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|subespacio generado]] por $U\cup W$ es el menor que contiene a $U$ y a $W$. Podemos obtenerlo tomando su suma.[^a24-suma-generado]
>
> $$
> \boxed{U+W=\langle U\cup W\rangle}
> $$
>
> > [!demostracion] Demostración por doble inclusión
> > Sabemos que $U+W$ [[#La suma de subespacios es un subespacio|es un subespacio]] y que contiene tanto a $U$ como a $W$. Por tanto, contiene a $U\cup W$ y, en consecuencia,
> >
> > $$\langle U\cup W\rangle\subseteq U+W.$$
> >
> > Recíprocamente, si $x\in U+W$, podemos escribir $x=u+w$ con $u\in U$ y $w\in W$. Ambos vectores pertenecen a $\langle U\cup W\rangle$, y este es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Criterio de subespacio|cerrado bajo la suma]]. Por tanto, $x\in\langle U\cup W\rangle$.
> >
> > Así, $U+W\subseteq\langle U\cup W\rangle$. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Igualdad de espacios generados|Las dos inclusiones]] demuestran la igualdad.
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^suma-como-generado-union]]

### Intersección

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#La intersección de subespacios es subespacio|intersección de dos subespacios]] $U,W\leq V$ reúne sus vectores comunes y es un subespacio de $V$.[^a18-interseccion] Si $U$ y $W$ están descritos por ecuaciones, los vectores de $U\cap W$ satisfacen todas esas ecuaciones a la vez. Este es el cálculo del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/04 Dimensión, intersección y suma — ejercicios 89–90#Ejercicio 90 · Describir primero cada subespacio 🤖|ejercicio 90]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Si dos subespacios de $K^n$ están definidos mediante sistemas de ecuaciones homogéneos, ¿cómo podemos determinar su intersección?
===
> [!important] Respuesta
> Resolvemos un único sistema que reúna todas las ecuaciones de ambos subespacios.
>
> Un vector pertenece a la intersección si y solo si satisface simultáneamente las condiciones de los dos sistemas.
```

### Calcular desde generadores

#### Sistema generador de una suma de subespacios

> [!proposicion]
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W\leq V$ tales que
>
> $$
> U=\langle u_1,\ldots,u_n\rangle,\qquad W=\langle w_1,\ldots,w_p\rangle.
> $$
>
> Podemos obtener un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|sistema generador]] de la suma reuniendo los generadores de ambos subespacios:^[Aula 24, diap. 4, proposición y demostración.]
>
> $$\boxed{U+W=\langle u_1,\ldots,u_n,w_1,\ldots,w_p\rangle}$$

#### Demostración

> [!demostracion] Combinaciones lineales de los generadores de ambos subespacios
> Cualquier vector $u\in U$ puede expresarse como $u=\sum_{i=1}^{n}\alpha_i u_i$, y cualquier vector $w\in W$ como $w=\sum_{j=1}^{p}\beta_j w_j$.
>
> Sustituyendo ambas expresiones en la definición de suma,
>
> $$
> \begin{aligned}
> U+W&=\{u+w:u\in U,w\in W\}\\[4pt]
> &=\left\{\sum_{i=1}^{n}\alpha_i u_i+\sum_{j=1}^{p}\beta_j w_j:\alpha_i,\beta_j\in K\right\}\\[4pt]
> &=\langle u_1,\ldots,u_n,w_1,\ldots,w_p\rangle.
> \end{aligned}
> $$

Tenemos así un procedimiento para calcular una base de la suma: reunimos los generadores de los dos subespacios y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Extraer una base de generadores|extraemos una base]] del sistema resultante. Incluso cuando los sistemas iniciales son bases, no podemos asegurar que el nuevo sistema sea linealmente independiente.

#### Ejemplo: suma de dos subespacios de $\mathbb R^4$

> [!ejemplo] Cuatro generadores que no forman una base
> Sean $F=\langle u_1,u_2\rangle$ y $G=\langle v_1,v_2\rangle$, donde^[Aula 24, diap. 5, ejemplo.]
>
> - $u_1=(1,0,-1,2)$.
> - $u_2=(3,-1,0,0)$.
> - $v_1=(1,1,0,1)$.
> - $v_2=(2,0,2,-3)$.
>
> Los vectores $u_1,u_2$ son [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|linealmente independientes]], puesto que ninguno es múltiplo del otro. Lo mismo ocurre con $v_1,v_2$. Por tanto,
>
> $$\dim_{\mathbb R}F=\dim_{\mathbb R}G=2.$$
>
> Reuniendo los generadores obtenemos
>
> $$F+G=\langle u_1,u_2,v_1,v_2\rangle.$$
>
> Sin embargo, existe la siguiente relación:
>
> $$
> \begin{aligned}
> -2u_1+u_2+v_1&=(-2,0,2,-4)+(3,-1,0,0)+(1,1,0,1)\\
> &=(2,0,2,-3)\\
> &=v_2.
> \end{aligned}
> $$
>
> Podemos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|eliminar]] $v_2$ sin modificar el subespacio generado. Nos queda
>
> $$F+G=\langle u_1,u_2,v_1\rangle.$$
>
> Para comprobar que los tres vectores restantes son linealmente independientes, planteamos
>
> $$\alpha u_1+\beta u_2+\gamma v_1=0_{\mathbb R^4}.$$
>
> Por [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Coordenadas sobre un cuerpo|igualdad de componentes]],
>
> $$
> \begin{cases}
> \alpha+3\beta+\gamma=0,\\
> -\beta+\gamma=0,\\
> -\alpha=0,\\
> 2\alpha+\gamma=0.
> \end{cases}
> $$
>
> La tercera ecuación nos da $\alpha=0$, la cuarta nos da $\gamma=0$ y la segunda nos da $\beta=0$. La única solución es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#La solución trivial|la trivial]].
>
> Por tanto, hemos obtenido una base de $F+G$:
>
> $$B_{F+G}=(u_1,u_2,v_1),\qquad\boxed{\dim_{\mathbb R}(F+G)=3}.$$

Cada uno de los subespacios tiene dimensión dos, pero su suma tiene dimensión tres, no cuatro. Los cuatro vectores originales contenían una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia y generadores redundantes|relación de dependencia]] que no aparecía al estudiar las dos bases por separado. Más adelante veremos que esa relación está estrechamente ligada a la [[#Aplicación al ejemplo de $\mathbb R^4$|intersección de los subespacios]].

#### Calcular la intersección desde generadores

> [!ampliacion]- Método opcional · Hallar la intersección mediante un sistema homogéneo
> Si $U=\langle u_1,\ldots,u_p\rangle$ y $W=\langle w_1,\ldots,w_q\rangle$, un vector de $U\cap W$ debe poder expresarse como [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinación lineal]] de los generadores de $U$ y también de los de $W$. Por ello buscamos los coeficientes que satisfacen
>
> $$
> \sum_{i=1}^{p}a_i u_i=\sum_{j=1}^{q}b_j w_j.
> $$
>
> Cuando los subespacios pertenecen a $K^n$, podemos resolver esta igualdad mediante el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#El conjunto solución de un sistema homogéneo|sistema homogéneo]] asociado a la matriz
>
> $$
> A=[\,u_1\ \cdots\ u_p\ -w_1\ \cdots\ -w_q\,].
> $$
>
> Las soluciones del sistema son vectores de $K^{p+q}$ formados por los coeficientes $(a_1,\ldots,a_p,b_1,\ldots,b_q)$. Para obtener los vectores de la intersección, debemos sustituir esos coeficientes en cualquiera de las dos combinaciones lineales originales.[^interseccion-matriz]
>
> > [!important] Los coeficientes no son los vectores de la intersección
> > El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo o espacio nulo|núcleo]] de $A$ contiene las soluciones del sistema de coeficientes, no directamente los vectores de $U\cap W$.
> >
> > Si calculamos una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz#Cómo obtener una base del núcleo|base del núcleo]], sustituimos cada uno de sus vectores en la combinación de los generadores de $U$ (o de $W$). Los vectores resultantes generan la intersección. Si contienen redundancias o vectores nulos, extraemos una base.[^interseccion-matriz]
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^interseccion-desde-generadores]]

## Fórmula de Grassmann

### Dimensión de una suma

En el [[#Ejemplo: suma de dos subespacios de $\mathbb R^4$|ejemplo]] de $F$ y $G$ en $\mathbb R^4$ hemos obtenido dos subespacios de dimensión dos cuya suma tiene dimensión tres. No podemos, por tanto, calcular la dimensión de una suma limitándonos a sumar las dimensiones de los dos subespacios.

El teorema de las dimensiones, también conocido como [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La fórmula de Grassmann|fórmula de Grassmann]], nos dice exactamente qué debemos descontar: la dimensión de la parte que ambos subespacios tienen en común.

#### Propiedad

> [!teorema] Teorema de las dimensiones (fórmula de Grassmann)
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W\leq V$ de dimensión finita. Entonces:^[Aula 24, diap. 6, enunciado del teorema de las dimensiones.]
>
> $$\boxed{\dim_K(U+W)=\dim_K U+\dim_K W-\dim_K(U\cap W)}$$

#### Demostración opcional de la fórmula de Grassmann

> [!demostracion]- Ampliación opcional · Demostración por extensión de bases
> Sea $C=(c_1,\ldots,c_r)$ una base de $U\cap W$. Como la intersección está contenida en $U$ y en $W$, podemos utilizar el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Completar un sistema linealmente independiente|teorema de completamiento]] para ampliar $C$ hasta obtener una base de cada subespacio.[^grassmann][^axler-dimension]
>
> $$
> \begin{aligned}
> B_U&=(c_1,\ldots,c_r,u_1,\ldots,u_p),\\
> B_W&=(c_1,\ldots,c_r,w_1,\ldots,w_q).
> \end{aligned}
> $$
>
> Ambas bases contienen los mismos $r$ vectores de la base de la intersección. Consideremos el sistema que obtenemos reuniendo sus vectores sin repetir ese bloque común:
>
> $$B=(c_1,\ldots,c_r,u_1,\ldots,u_p,w_1,\ldots,w_q).$$
>
> Demostraremos que $B$ es una base de $U+W$.
>
> **1. Generación.**
>
> Todo vector $x\in U+W$ puede expresarse como $x=u+w$, con $u\in U$ y $w\in W$. Escribiendo cada sumando en su respectiva base,
>
> $$
> \begin{aligned}
> u&=\sum_{i=1}^{r}\alpha_i c_i+\sum_{j=1}^{p}\beta_j u_j,\\
> w&=\sum_{i=1}^{r}\gamma_i c_i+\sum_{k=1}^{q}\delta_k w_k.
> \end{aligned}
> $$
>
> Al sumar ambas expresiones,
>
> $$x=\sum_{i=1}^{r}(\alpha_i+\gamma_i)c_i+\sum_{j=1}^{p}\beta_j u_j+\sum_{k=1}^{q}\delta_k w_k.$$
>
> Por tanto, $B$ genera $U+W$. No necesitamos repetir los vectores $c_i$: basta con sumar sus coeficientes.
>
> **2. Independencia lineal.**
>
> Supongamos que una combinación de los vectores de $B$ produce el vector nulo:
>
> $$\sum_{i=1}^{r}a_i c_i+\sum_{j=1}^{p}b_j u_j+\sum_{k=1}^{q}d_k w_k=0_V.$$
>
> Aislando los términos que contienen a los vectores $w_k$,
>
> $$\underbrace{\sum_{k=1}^{q}d_k w_k}_{\in W}=\underbrace{-\sum_{i=1}^{r}a_i c_i-\sum_{j=1}^{p}b_j u_j}_{\in U}.$$
>
> Los dos miembros representan un mismo vector, que pertenece simultáneamente a $U$ y a $W$. Por tanto, pertenece a $U\cap W$ y puede expresarse como combinación de los vectores $c_i$:
>
> $$\sum_{k=1}^{q}d_k w_k=\sum_{i=1}^{r}e_i c_i.$$
>
> Restando ambas expresiones,
>
> $$\sum_{k=1}^{q}d_k w_k-\sum_{i=1}^{r}e_i c_i=0_V.$$
>
> Esta combinación contiene exclusivamente vectores de la base $B_W$. Su [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|independencia lineal]] obliga a que todos los coeficientes $d_k$ y $e_i$ sean nulos.
>
> La relación inicial se reduce entonces a
>
> $$\sum_{i=1}^{r}a_i c_i+\sum_{j=1}^{p}b_j u_j=0_V.$$
>
> Como $B_U$ también es una base, todos los coeficientes $a_i$ y $b_j$ deben ser cero. Hemos demostrado que la única combinación de los vectores de $B$ que produce $0_V$ es la trivial.
>
> Por tanto, $B$ es linealmente independiente y constituye una base de $U+W$.
>
> **3. Cálculo de las dimensiones.**
>
> Contando los vectores de cada una de las bases,
>
> $$
> \begin{aligned}
> \dim_K(U\cap W)&=r,\\
> \dim_K U&=r+p,\\
> \dim_K W&=r+q,\\
> \dim_K(U+W)&=r+p+q.
> \end{aligned}
> $$
>
> Podemos expresar esta última cantidad como
>
> $$
> \begin{aligned}
> \dim_K(U+W)&=r+p+q\\
> &=(r+p)+(r+q)-r\\
> &=\dim_K U+\dim_K W-\dim_K(U\cap W).
> \end{aligned}
> $$
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^grassmann-base-interseccion]]

> [!idea] ¿Por qué restamos la dimensión de la intersección?
> Al construir las bases de $U$ y $W$ a partir de una base común de su intersección, los vectores de esta última aparecen en las dos bases.
>
> Si sumamos las dimensiones de $U$ y $W$, estamos contando dos veces ese bloque común. En la base de $U+W$ sólo aparece una vez. Por eso debemos restar $\dim_K(U\cap W)$.

#### Aplicación al ejemplo de $\mathbb R^4$

Retomemos los subespacios $F$ y $G$ [[#Ejemplo: suma de dos subespacios de $\mathbb R^4$|del ejemplo anterior]]. Ya hemos obtenido

$$\dim_{\mathbb R}F=2,\qquad\dim_{\mathbb R}G=2,\qquad\dim_{\mathbb R}(F+G)=3.$$

Aplicando el [[#Dimensión de una suma|teorema de las dimensiones]],

$$\dim_{\mathbb R}(F\cap G)=2+2-3=1.$$

Sabemos, además, que $v_2=-2u_1+u_2+v_1$. Al agrupar los vectores de cada subespacio en miembros distintos,

$$
\underbrace{-2u_1+u_2}_{\in F}=\underbrace{v_2-v_1}_{\in G}=(1,-1,2,-4).
$$

Hemos encontrado un vector no nulo que pertenece a la intersección. Como ésta tiene [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Definición de dimensión|dimensión uno]], dicho vector constituye por sí solo una base[^a24-interseccion-ejemplo]:

$$\boxed{F\cap G=\langle(1,-1,2,-4)\rangle}.$$

> [!advertencia] Condiciones de validez: Grassmann
> La fórmula con una resta de dimensiones se utiliza aquí para subespacios de dimensión finita. No necesitamos que todo $V$ tenga dimensión finita, basta con que $U$ y $W$ la tengan.
>
> En particular, no tiene sentido aplicar esta resta a expresiones como $\infty-\infty$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> Dos subespacios $U,W$ tienen dimensión 3 y 4, respectivamente, y su intersección tiene dimensión 2. ¿Qué dimensión tiene $U+W$?
===
> [!important] Respuesta
> Por el teorema de las dimensiones (Grassmann),
>
> $$\dim(U+W)=\dim U+\dim W-\dim(U\cap W).$$
>
> Por tanto, $\dim(U+W)=3+4-2=5$.
>
> La fórmula se aplica aquí a subespacios de dimensión finita de un mismo espacio vectorial.
```

## Suma directa

Volvamos al [[#Ejemplo: suma de dos subespacios de $\mathbb R^4$|ejemplo de los subespacios]] $F$ y $G$ de $\mathbb R^4$. El vector $v_2=(2,0,2,-3)$ admite al menos dos descomposiciones como suma de un vector de $F$ y otro de $G$:

$$
\begin{aligned}
(2,0,2,-3)&=\underbrace{(1,-1,2,-4)}_{\in F}+\underbrace{(1,1,0,1)}_{\in G}\\[4pt]
&=\underbrace{(0,0,0,0)}_{\in F}+\underbrace{(2,0,2,-3)}_{\in G}.
\end{aligned}
$$

Las dos expresiones producen el mismo vector, pero los sumandos son distintos. Sabemos que todo vector de $F+G$ admite una descomposición de este tipo; lo que no podemos asegurar es que esa descomposición sea única.^[Aula 24, diap. 7, ejemplo.]

### Definición de suma directa

> [!definicion] Suma directa
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W\leq V$.
>
> Decimos que la suma $U+W$ es **directa** si cada uno de sus vectores puede expresarse de [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#Suma directa y unicidad de la descomposición|una única manera]] como suma de un vector de $U$ y otro de $W$.[^directa][^a24-def-directa]
>
> Formalmente, para cualesquiera $u,u'\in U$ y $w,w'\in W$,
>
> $$\boxed{u+w=u'+w'\implies u=u'\land w=w'}$$
>
> Cuando la suma es directa, la denotamos por $U\oplus W$.

La existencia de una descomposición ya está garantizada por la propia [[#Suma de subespacios|definición de]] $U+W$. Lo que distingue una suma directa de una suma cualquiera es su unicidad.

> [!ejemplo] Una descomposición única y otra que no lo es
> Si $U=\langle(1,0)\rangle$ y $W=\langle(0,1)\rangle$, cualquier vector $(x,y)$ se expresa como
>
> $$(x,y)=(x,0)+(0,y).$$
>
> No podemos cambiar ninguno de los dos sumandos sin modificar alguna componente del resultado. Por tanto, esta suma es directa.
>
> En cambio, si $U=W$ es una recta y $v\in U$ es un vector no nulo, tenemos dos descomposiciones diferentes:
>
> $$v=v+0_V=0_V+v.$$
>
> La suma $U+U$ no es directa, salvo en el caso $U=\{0_V\}$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Qué distingue una suma directa $U\oplus W$ de una suma cualquiera $U+W$?
===
> [!important] Respuesta
> En ambas, todo vector de la suma puede escribirse como $u+w$, con $u\in U$ y $w\in W$.
>
> En una suma directa, además, los dos sumandos quedan determinados de manera única:
>
> $$u+w=u'+w'\implies u=u'\land w=w'.$$
```

### Intersección trivial y unicidad

#### Propiedad

> [!teorema] Intersección trivial y unicidad
> Sean $U,W\leq V$. La suma $U+W$ es directa si y solo si el único vector que comparten los dos subespacios es el vector nulo.[^directa][^axler-directa]
>
> $$\boxed{U+W\text{ es directa}\iff U\cap W=\{0_V\}}$$

#### Demostración

> [!demostracion] Primer paso del TPC · Unicidad e intersección trivial
> **Si la suma es directa**, sea $z\in U\cap W$. Podemos escribirlo de dos maneras:
>
> $$
> z=\underbrace{z}_{\in U}+\underbrace{0_V}_{\in W}
> =\underbrace{0_V}_{\in U}+\underbrace{z}_{\in W}.
> $$
>
> La unicidad obliga a que $z=0_V$. Por tanto, $U\cap W=\{0_V\}$.
>
> **Si $U\cap W=\{0_V\}$**, sean $u+w=u'+w'$ dos descomposiciones de un mismo vector, con $u,u'\in U$ y $w,w'\in W$. Al reagrupar,
>
> $$
> \underbrace{u-u'}_{\in U}=\underbrace{w'-w}_{\in W}\in U\cap W.
> $$
>
> Este vector es $0_V$, así que $u=u'$ y $w=w'$. La descomposición es única.[^a24-tpc-equivalencias]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Si $U$ y $W$ comparten un vector no nulo $z$, ¿por qué su suma no puede ser directa?
===
> [!important] Respuesta
> Porque podemos descomponer $z$ de dos maneras diferentes:
>
> $$z=z+0_V=0_V+z.$$
>
> En ambas expresiones el primer sumando pertenece a $U$ y el segundo a $W$. Como $z\neq0_V$, las descomposiciones son distintas.
>
> Una suma es directa si y solo si $U\cap W=\{0_V\}$.
```

### Bases y dimensión de una suma directa

#### Propiedad

> [!propiedad] Cinco caracterizaciones de la suma directa
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W\leq V$ de [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Definición de dimensión|dimensión finita]], con bases
>
> $$B_U=(u_1,\ldots,u_n),\qquad B_W=(w_1,\ldots,w_p).$$
>
> Las siguientes afirmaciones son equivalentes:[^a24-tpc-equivalencias]
>
> 1. La suma $U+W$ es directa.
> 2. $U\cap W=\{0_V\}$.
> 3. El sistema $(u_1,\ldots,u_n,w_1,\ldots,w_p)$ es una base de $U+W$.
> 4. $\dim_K(U\cap W)=0$.
> 5. $\dim_K(U+W)=\dim_K U+\dim_K W$.

#### Demostración

> [!demostracion] TPC resuelto · Los cinco criterios
> **$(1)\Longleftrightarrow(2)$.** Es el [[#Intersección trivial y unicidad|criterio de intersección trivial]].
>
> **$(2)\Longrightarrow(3)$.** Las dos bases, reunidas, forman un [[#Sistema generador de una suma de subespacios|sistema generador de $U+W$]]. Si una combinación de esos vectores vale $0_V$, podemos agrupar sus términos así:
>
> $$
> \underbrace{\sum_{i=1}^{n}\alpha_i u_i}_{\in U}
> =
> \underbrace{-\sum_{j=1}^{p}\beta_j w_j}_{\in W}.
> $$
>
> El vector común pertenece a $U\cap W=\{0_V\}$. Cada suma vale, pues, $0_V$. Como $(u_1,\ldots,u_n)$ y $(w_1,\ldots,w_p)$ son bases de sus respectivos subespacios, todos los coeficientes son cero. El sistema reunido es independiente y genera $U+W$.
>
> **$(3)\Longrightarrow(5)$.** La base reunida contiene $n+p$ vectores. Luego $\dim_K(U+W)=n+p=\dim_K U+\dim_K W$.
>
> **$(5)\Longrightarrow(4)$.** Por la [[#Dimensión de una suma|fórmula de Grassmann]],
>
> $$
> \dim_K(U\cap W)=\dim_K U+\dim_K W-\dim_K(U+W)=0.
> $$
>
> **$(4)\Longrightarrow(2)$.** El único subespacio de [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Definición de dimensión|dimensión cero]] es $\{0_V\}$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Tenemos una base de $U$ y otra de $W$. ¿Cuándo podemos reunir sus vectores y asegurar que forman una base de $U+W$?
===
> [!important] Respuesta
> Cuando $U\cap W=\{0_V\}$, es decir, cuando la suma es directa.
>
> Reunir ambas bases siempre proporciona un sistema generador de la suma. La intersección trivial garantiza que ese sistema también es linealmente independiente.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Dos subespacios $U,W$ tienen dimensión 2 y 3, respectivamente. Sabemos que su suma tiene dimensión 5. ¿Es directa? ¿Por qué?
===
> [!important] Respuesta
> Sí. Por Grassmann,
>
> $$\dim(U\cap W)=2+3-5=0.$$
>
> Su intersección es el subespacio nulo y, por tanto, su suma es directa.
>
> En dimensión finita, $U+W$ es directa si y solo si $\dim(U+W)=\dim U+\dim W$.
```

## Suplementarios de un subespacio

### Subespacios suplementarios

> [!definicion] Subespacios suplementarios
> Sea $V$ un espacio vectorial sobre $K$ y sean $U,W\leq V$.
>
> Si $V=U\oplus W$, decimos que $U$ es un **[[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#Todo subespacio finito-dimensional tiene un suplementario|suplementario]]** de $W$ en $V$, y que $W$ es un suplementario de $U$ en $V$.[^directa][^a24-suplementarios]
>
> Es decir, cualquier vector de $V$ puede expresarse de una única manera como suma de un vector de $U$ y otro de $W$.

#### Propiedad

> [!propiedad] Caracterizaciones de los subespacios suplementarios
> Sean $U,W\leq V$. Si $V$ tiene dimensión finita, las siguientes afirmaciones son equivalentes.[^a24-suplementarios]
>
> 1. $V=U\oplus W$.
> 2. $V=U+W$ y $U\cap W=\{0_V\}$.
> 3. $V=U+W$ y $\dim_K V=\dim_K U+\dim_K W$.

Una vez que $V=U+W$, basta comprobar que la suma es directa. Por la [[#Bases y dimensión de una suma directa|proposición anterior]], podemos hacerlo calculando $U\cap W$ o comparando $\dim_K V$ con $\dim_K U+\dim_K W$.

> [!important] Dimensión de un suplementario
> Si $V=U\oplus W$ y $V$ tiene dimensión finita,
>
> $$\boxed{\dim_K W=\dim_K V-\dim_K U}$$
>
> Todos los suplementarios de un mismo subespacio tienen, por tanto, la [[#Bases y dimensión de una suma directa|misma dimensión]]. Sin embargo, no tienen por qué ser el mismo subespacio.[^a24-suplementarios]

#### Un plano y una recta suplementarios

> [!ejemplo]- Ejemplo opcional · El plano $z=0$ y el eje $z$
> En el [[#Sumas de subespacios y suma directa|ejemplo inicial]], cada $(x,y,z)$ se descompone en $(x,y,0)+(0,0,z)$. El plano $z=0$ y el eje $z$ sólo tienen en común el origen, así que son suplementarios en $\mathbb R^3$.
>
> Los ejes $x$ e $y$ también forman una suma directa, pero su suma sólo llena el plano $z=0$. Son suplementarios en ese plano.
>
> ![Plano z=0 y eje z, con el vector (2,1,2) descompuesto en (2,1,0)+(0,0,2).](assets/05-sumas-e-intersecciones.svg)
>
> *Proyección oblicua de una suma directa: los dos subespacios sólo comparten el origen.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/05-sumas-e-intersecciones.excalidraw|Dibujo editable]].

#### Ejemplo: distintos suplementarios de una recta

> [!ejemplo] Dos suplementarios del eje de abscisas
> Consideremos los siguientes subespacios de $\mathbb R^2$:^[Aula 24, diap. 10, ejemplo 1.]
>
> - $F=\{(x,y)\in\mathbb R^2:y=0\}=\langle(1,0)\rangle$.
> - $G=\{(x,y)\in\mathbb R^2:x=0\}=\langle(0,1)\rangle$.
> - $H=\{(x,y)\in\mathbb R^2:x=y\}=\langle(1,1)\rangle$.
>
> El eje de ordenadas $G$ es un suplementario de $F$, puesto que
>
> $$(x,y)=(x,0)+(0,y).$$
>
> Pero también podemos utilizar la bisectriz $H$:
>
> $$(x,y)=\underbrace{(x-y,0)}_{\in F}+\underbrace{(y,y)}_{\in H}.$$
>
> Esta igualdad demuestra que $F+H=\mathbb R^2$. Para calcular su intersección, observemos que un vector común debe satisfacer simultáneamente $y=0$ y $x=y$. Por tanto, $x=y=0$.
>
> Así,
>
> $$\boxed{\mathbb R^2=F\oplus G=F\oplus H}$$
>
> Aunque $G\neq H$, ambos son suplementarios de $F$ en $\mathbb R^2$.

#### Ejemplo: un suplementario en el espacio de matrices

> [!ejemplo] Suplementario de un subespacio de $M_3(\mathbb R)$
> Consideremos el siguiente subespacio de $M_3(\mathbb R)$:^[Aula 24, diap. 11, ejemplo 2.]
>
> $$F=\left\{\begin{pmatrix}x&0&y\\0&z&0\\0&0&w\end{pmatrix}:x,y,z,w\in\mathbb R\right\}\leq M_3(\mathbb R).$$
>
> Recordemos que las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Dimensión del espacio de matrices $M_{m\times n}(K)$|matrices]] $E_{ij}$ de la base canónica tienen un uno en la posición $(i,j)$ y ceros en las demás entradas. Podemos escribir
>
> $$F=\langle E_{11},E_{13},E_{22},E_{33}\rangle.$$
>
> Estas cuatro matrices forman una base de $F$, de modo que $\dim_{\mathbb R}F=4$.
>
> Para completar las nueve posiciones de una matriz de $M_3(\mathbb R)$, podemos utilizar las cinco matrices de la base canónica que aún no hemos empleado:
>
> $$G=\langle E_{12},E_{21},E_{23},E_{31},E_{32}\rangle.$$
>
> En otras palabras,
>
> $$G=\left\{\begin{pmatrix}0&a&0\\b&0&c\\d&e&0\end{pmatrix}:a,b,c,d,e\in\mathbb R\right\}.$$
>
> Cualquier matriz $A=[a_{ij}]\in M_3(\mathbb R)$ se descompone como
>
> $$
> A=\underbrace{\begin{pmatrix}a_{11}&0&a_{13}\\0&a_{22}&0\\0&0&a_{33}\end{pmatrix}}_{\in F}+\underbrace{\begin{pmatrix}0&a_{12}&0\\a_{21}&0&a_{23}\\a_{31}&a_{32}&0\end{pmatrix}}_{\in G}.
> $$
>
> Por tanto, $F+G=M_3(\mathbb R)$. Además, si una matriz pertenece a $F$ y a $G$, las posiciones que cada uno obliga a anular comprenden todas sus entradas. La única matriz común es la matriz nula.
>
> Concluimos que
>
> $$\boxed{M_3(\mathbb R)=F\oplus G}$$
>
> También podemos comprobar el resultado contando las dimensiones: $4+5=9$.

#### Otro suplementario del mismo subespacio

No es obligatorio utilizar exclusivamente las matrices que ocupan las posiciones vacías de $F$. Por ejemplo, partiendo de la base canónica de $M_3(\mathbb R)$, [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Sustituir un generador|podemos sustituir]] $E_{12}$ por $E_{12}+E_{11}$ sin alterar la independencia ni el espacio generado por la base completa.

Así obtenemos otro suplementario de $F$:

$$
\begin{aligned}
G'&=\langle E_{12}+E_{11},E_{21},E_{23},E_{31},E_{32}\rangle\\[4pt]
&=\left\{\begin{pmatrix}a&a&0\\b&0&c\\d&e&0\end{pmatrix}:a,b,c,d,e\in\mathbb R\right\}.
\end{aligned}
$$

La base de $F$ junto a los cinco generadores de $G'$ sigue siendo una base de $M_3(\mathbb R)$. Por el [[#Bases y dimensión de una suma directa|criterio de la base conjunta]], $M_3(\mathbb R)=F\oplus G'$. Además, $G'\neq G$, porque $E_{12}+E_{11}\in G'$ pero no pertenece a $G$.[^a24-variante-matrices]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Si $U\cap W=\{0_V\}$, ¿podemos asegurar que $U$ y $W$ son suplementarios en $V$?
===
> [!important] Respuesta
> No necesariamente. La intersección trivial garantiza que la suma es directa, pero para que sean suplementarios también debemos comprobar que $U+W=V$.
>
> Por ejemplo, dos ejes coordenados de $\mathbb R^3$ forman una suma directa, pero sólo generan un plano.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
  - sumas
---
> [!note] Pregunta
> Sea $F$ un subespacio de dimensión 4 de un espacio $V$ de dimensión 9. ¿Qué dimensión tiene cualquier suplementario de $F$ en $V$? ¿Es necesariamente único?
===
> [!important] Respuesta
> Si $V=F\oplus G$, entonces $\dim V=\dim F+\dim G$.
>
> Por tanto, $\dim G=9-4=5$.
>
> Todos los suplementarios tienen esa dimensión, pero puede haber varios subespacios distintos que sean suplementarios de $F$.
```

### Construir un suplementario

En un espacio de dimensión finita siempre podemos encontrar un suplementario de un subespacio. Para ello, basta con aplicar el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Completar un sistema linealmente independiente|teorema de completamiento de bases]]: empezamos con una base del subespacio y conservamos los vectores que hemos necesitado añadir para completar la base del espacio ambiente.

#### Propiedad

> [!propiedad] Suplementario a partir de una base ampliada
> Sea $V$ un espacio vectorial sobre $K$ y sea $U\leq V$. Supongamos que
>
> $$B_U=(u_1,\ldots,u_n)$$
>
> es una base de $U$, y que
>
> $$B_V=(u_1,\ldots,u_n,w_1,\ldots,w_p)$$
>
> es una base de $V$ obtenida al completarla. Entonces el subespacio $W=\langle w_1,\ldots,w_p\rangle$ es un suplementario de $U$ en $V$.[^a24-tpc-suplementario]
>
> $$\boxed{V=U\oplus\langle w_1,\ldots,w_p\rangle}$$

#### Demostración

> [!demostracion] TPC resuelto · Los vectores añadidos generan un suplementario
> Denotemos por $W$ el subespacio generado por los vectores que hemos añadido a la base de $U$:
>
> $$W=\langle w_1,\ldots,w_p\rangle.$$
>
> El sistema $(w_1,\ldots,w_p)$ es linealmente independiente porque [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#4. Eliminar vectores de un sistema linealmente independiente|es parte de una base]] de $V$. Como, por definición, genera $W$, constituye una base de ese subespacio.
>
> Al reunir las bases de $U$ y de $W$, obtenemos la base original de $V$:
>
> $$B_V=(u_1,\ldots,u_n,w_1,\ldots,w_p).$$
>
> Por tanto, $U+W=V$. Además, como el sistema conjunto es una base, el [[#Bases y dimensión de una suma directa|criterio de la base conjunta]] nos garantiza que la suma es directa.
>
> Así, $V=U\oplus W$ y $W$ es un suplementario de $U$ en $V$.

> [!idea] Construir un suplementario es completar una base
> Los vectores de la base de $U$ ya permiten construir todos los vectores de ese subespacio. Al completar la base, los nuevos vectores aportan las direcciones que faltan para generar $V$.
>
> El subespacio generado por estos nuevos vectores es un suplementario de $U$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cómo se construye un suplementario de $U\leq V$ cuando conocemos una base de $U$ y $V$ tiene dimensión finita?
===
> [!important] Respuesta
> Completamos la base $(u_1,\ldots,u_n)$ de $U$ hasta una base de $V$:
>
> $$(u_1,\ldots,u_n,w_1,\ldots,w_p).$$
>
> Los vectores añadidos generan $W=\langle w_1,\ldots,w_p\rangle$.
>
> Como las bases de $U$ y $W$ juntas forman una base de $V$, su suma es directa y genera todo $V$: $V=U\oplus W$.
```

### Dos métodos para construir un suplementario de $F$ en $\mathbb R^5$

> [!ejemplo] Planteamiento
> Sea $F$ el subespacio de $\mathbb R^5$ generado por los vectores^[Aula 24, diap. 13, ejemplo.]
>
> - $v_1=(1,2,-2,1,3)$.
> - $v_2=(-3,1,6,1,1)$.
> - $v_3=(-2,3,4,0,-1)$.
>
> Sabemos que $(v_1,v_2,v_3)$ es linealmente independiente, de modo que constituye una base de $F$ y $\dim_{\mathbb R}F=3$.
>
> Buscamos un suplementario $G$ de $F$ en $\mathbb R^5$. Para ello, necesitamos completar una base de $F$ hasta una base de $\mathbb R^5$.
>
> Como $\dim_{\mathbb R}\mathbb R^5=5$, el suplementario debe tener dimensión
>
> $$\dim_{\mathbb R}G=5-3=2.$$
>
> Debemos encontrar dos vectores que, junto con una base de $F$, formen una base de $\mathbb R^5$.

#### Método 1. Sustituir vectores de la base canónica

Partimos de la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Dimensión de $K^n$|base canónica]] $(e_1,e_2,e_3,e_4,e_5)$ de $\mathbb R^5$. Queremos incorporar $v_1,v_2,v_3$ mediante sustituciones sucesivas de vectores canónicos, conservando el espacio generado y el número total de vectores. Al final, los dos vectores canónicos que no hayamos sustituido generarán un suplementario.

**Primera sustitución: incorporar $v_1$.**

$$v_1=e_1+2e_2-2e_3+e_4+3e_5.$$

El coeficiente de $e_1$ es distinto de cero, de modo que podemos sustituir $e_1$ por $v_1$ aplicando la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Sustituir un generador|propiedad de sustitución de generadores]]:

$$\mathbb R^5=\langle v_1,e_2,e_3,e_4,e_5\rangle.$$

Despejamos el vector que hemos retirado para poder utilizarlo en la siguiente sustitución:

$$\boxed{e_1=v_1-2e_2+2e_3-e_4-3e_5}$$

**Segunda sustitución: incorporar $v_2$.**

Expresamos $v_2$ en función de la base que tenemos ahora. No queremos retirar $v_1$, sino otro de los vectores de la base canónica.

$$
\begin{aligned}
v_2&=-3e_1+e_2+6e_3+e_4+e_5\\[4pt]
&=-3(v_1-2e_2+2e_3-e_4-3e_5)+e_2+6e_3+e_4+e_5\\[4pt]
&=-3v_1+7e_2+4e_4+10e_5.
\end{aligned}
$$

El coeficiente de $e_4$ es $4\neq0$, por lo que podemos elegir ese vector para sustituirlo por $v_2$:

$$\mathbb R^5=\langle v_1,e_2,e_3,v_2,e_5\rangle.$$

Despejando $e_4$,

$$\boxed{e_4=\frac34v_1-\frac74e_2+\frac14v_2-\frac52e_5}$$

Hasta aquí hemos incorporado los dos primeros vectores de $F$.^[Aula 24, diap. 14, primera y segunda sustituciones.]

**Tercera sustitución: incorporar $v_3$.**

Debemos expresar $v_3$ utilizando los vectores de nuestra base actual. Partimos de su expresión en la base canónica y sustituimos primero $e_1$ y después $e_4$ por las expresiones anteriores:

$$
\begin{aligned}
v_3&=-2e_1+3e_2+4e_3-e_5\\[4pt]
&=-2(v_1-2e_2+2e_3-e_4-3e_5)+3e_2+4e_3-e_5\\[4pt]
&=-2v_1+7e_2+2e_4+5e_5\\[4pt]
&=-2v_1+7e_2+2\left(\frac34v_1-\frac74e_2+\frac14v_2-\frac52e_5\right)+5e_5\\[4pt]
&=-\frac12v_1+\frac72e_2+\frac12v_2.
\end{aligned}
$$

El coeficiente de $e_2$ es $\frac72\neq0$. Sustituimos $e_2$ por $v_3$ y conservamos $v_1$ y $v_2$:

$$\mathbb R^5=\langle v_1,v_3,e_3,v_2,e_5\rangle.$$

Este sistema contiene cinco vectores y [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|genera un espacio de dimensión cinco]]. Por tanto, es una base de $\mathbb R^5$.

Si reordenamos sus vectores para distinguir los que pertenecen a la base original de $F$ de aquellos que hemos conservado de la base canónica,

$$B=(v_1,v_2,v_3,e_3,e_5).$$

Los dos vectores adicionales generan el suplementario buscado:

$$\boxed{G=\langle e_3,e_5\rangle}$$

$$\boxed{\mathbb R^5=F\oplus G}$$

> [!advertencia] Corrección de la última sustitución
> El vector $v_3$ del enunciado tiene última componente $-1$. Si se utiliza $+1$ en su lugar, el cálculo cambia y aparece un coeficiente no nulo de $e_5$. Con el vector original, ese coeficiente es cero y la tercera sustitución debe hacerse sobre $e_2$, no sobre $e_5$.
>
> De hecho, de la expresión correcta de $v_3$ se deduce
>
> $$e_2=\frac{2v_3+v_1-v_2}{7}\in F.$$
>
> Por eso $\langle e_2,e_3\rangle$ [[#Subespacios suplementarios|no puede ser un suplementario]] de $F$: contiene el vector no nulo $e_2$ que ya pertenece a $F$.^[Aula 24, diaps. 13–16. Se corrige el cambio de signo de la quinta componente de $v_3$ en la diap. 15 y su efecto en el resultado.]

#### Método 2. Escalonar una matriz de filas

La segunda manera utiliza directamente lo aprendido sobre las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz#Cálculo de bases mediante eliminación de Gauss|bases del espacio fila de una matriz]]. En lugar de conservar necesariamente los tres vectores originales, podemos trabajar con cualquier base de $F$.

Disponemos los tres generadores como filas de una matriz $A$, de modo que $L(A)=F$:

$$A=\begin{pmatrix}1&2&-2&1&3\\-3&1&6&1&1\\-2&3&4&0&-1\end{pmatrix}.$$

Aplicamos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Operaciones elementales por filas|transformaciones elementales por filas]]:

$$
\begin{aligned}
A&=\begin{pmatrix}1&2&-2&1&3\\-3&1&6&1&1\\-2&3&4&0&-1\end{pmatrix}\\[6pt]
&\xrightarrow{L_2\leftarrow L_2+3L_1}
\begin{pmatrix}1&2&-2&1&3\\0&7&0&4&10\\-2&3&4&0&-1\end{pmatrix}\\[6pt]
&\xrightarrow{L_3\leftarrow L_3+2L_1}
\begin{pmatrix}1&2&-2&1&3\\0&7&0&4&10\\0&7&0&2&5\end{pmatrix}\\[6pt]
&\xrightarrow{L_3\leftarrow L_3-L_2}
\begin{pmatrix}1&2&-2&1&3\\0&7&0&4&10\\0&0&0&-2&-5\end{pmatrix}=M.
\end{aligned}
$$

La matriz $M$ está en forma escalonada y sus filas no nulas forman una base de $L(M)=L(A)=F$.^[Aula 24, diap. 16, segundo método. Se corrige la entrada final de la tercera fila, que debe ser $-5$ en lugar de $-3$ para el enunciado dado.]

$$B_F=(f_1,f_2,f_3)=((1,2,-2,1,3),(0,7,0,4,10),(0,0,0,-2,-5)).$$

La matriz escalonada tiene [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Pivote|pivotes]] en las columnas $1$, $2$ y $4$. Para completar una base de $\mathbb R^5$, podemos introducir filas que aporten pivotes en las columnas restantes, $3$ y $5$. Los vectores de la base canónica que tienen un uno en esas posiciones son[^a24-pivotes-suplementario]

$$e_3=(0,0,1,0,0),\qquad e_5=(0,0,0,0,1).$$

Colocamos los cinco vectores como filas de una matriz, intercalando los nuevos vectores en las posiciones adecuadas para que siga estando escalonada:

$$
\begin{pmatrix}
\color{red}{1}&2&-2&1&3\\
0&\color{red}{7}&0&4&10\\
0&0&\color{red}{1}&0&0\\
0&0&0&\color{red}{-2}&-5\\
0&0&0&0&\color{red}{1}
\end{pmatrix}.
$$

La matriz tiene cinco pivotes. Sus cinco filas son linealmente independientes y, como pertenecen a $\mathbb R^5$, constituyen una base de dicho espacio.

Por tanto, hemos completado una base de $F$ añadiendo $e_3$ y $e_5$:

$$\boxed{\mathbb R^5=F\oplus\langle e_3,e_5\rangle}$$

> [!idea] Completar una base a partir de las columnas sin pivote
> Sea $F\leq K^n$ y dispongamos una base o un sistema generador de $F$ como filas de una matriz. Al escalonarla, sus filas no nulas constituyen una base de $F$.
>
> Si la columna $j$ no contiene un pivote, podemos introducir el vector canónico $e_j$ como nueva fila, en el orden que corresponda a su posición pivote.
>
> Repitiendo este procedimiento para todas las columnas sin pivote, obtenemos una matriz escalonada de $n$ filas no nulas. Sus filas forman una base de $K^n$. Por tanto, los vectores canónicos añadidos generan un suplementario de $F$.

Los dos métodos nos han permitido obtener el mismo suplementario para los datos correctos del ejemplo. En el primero hemos conservado los vectores originales de la base de $F$; en el segundo hemos utilizado otra base del mismo subespacio, obtenida por eliminación de Gauss.

> [!ejemplo]- Variante opcional · Otro suplementario en $\mathbb R^5$
> Como $e_1=v_1-2e_2+2e_3-e_4-3e_5$, y $e_2\in F$ y $e_4\in F+\langle e_5\rangle$, el coeficiente de $e_3$ en esta expresión es $2\neq0$. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Sustituir un generador|Podemos sustituir]] $e_3$ por $e_1$ en una base de $\mathbb R^5$ que contenga una base de $F$ y $e_5$. Así obtenemos otro suplementario, $\langle e_1,e_5\rangle$.[^a24-variante-suplementario]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
  - rango
---
> [!note] Pregunta
> Disponemos los generadores de un subespacio $F\leq\mathbb R^5$ como filas y, tras escalonar la matriz, aparecen pivotes en las columnas 1, 2 y 4. ¿Cómo podemos construir un suplementario mediante vectores de la base canónica?
===
> [!important] Respuesta
> Añadimos los vectores canónicos $e_3$ y $e_5$, correspondientes a las columnas sin pivote.
>
> Al intercalarlos entre las filas no nulas de la matriz escalonada, obtenemos una matriz con cinco pivotes. Sus filas forman una base de $\mathbb R^5$.
>
> Por tanto, $G=\langle e_3,e_5\rangle$ es un suplementario y $\mathbb R^5=F\oplus G$.
```

## Síntesis

Las operaciones que acabamos de estudiar permiten describir cómo se relacionan dos subespacios de un mismo espacio vectorial. Su suma contiene todas las combinaciones de vectores de ambos; su intersección contiene los vectores comunes. La suma directa exige que esa intersección sea trivial, mientras que los suplementarios exigen, además, que la suma genere todo el espacio ambiente.

| Concepto | Condición o resultado |
| --- | --- |
| Suma | $U+W=\{u+w:u\in U,w\in W\}$ |
| Intersección | $U\cap W=\{v\in V:v\in U\land v\in W\}$ |
| Dimensión de la suma | $\dim_K(U+W)=\dim_K U+\dim_K W-\dim_K(U\cap W)$ |
| Suma directa | $U\cap W=\{0_V\}$ |
| Suplementarios en $V$ | $V=U+W$ y $U\cap W=\{0_V\}$ |
| Dimensión de un suplementario | $\dim_K W=\dim_K V-\dim_K U$ |

Las fórmulas que incluyen restas de dimensiones se entienden en dimensión finita.

> [!important] Qué comprobar en los ejercicios
> Para calcular una suma, reunimos los generadores de los dos subespacios y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Extraer una base de generadores|extraemos una base]]. Para calcular la intersección, buscamos los vectores que admiten una expresión en ambos sistemas de generadores.
>
> Si queremos decidir si una suma es directa, basta con demostrar que [[#Intersección trivial y unicidad|la intersección es trivial]]. Si, además, queremos demostrar que dos subespacios son suplementarios, debemos comprobar que la suma es todo el espacio ambiente.
>
> Si ya sabemos que $U+W$ es directa y $V$ es de dimensión finita, podemos comprobar esta última condición contando las dimensiones: $\dim_K U+\dim_K W=\dim_K V$ implica $U+W=V$.

## 📚 Fuentes

### Material base

Mário Branco, FCUL, *Álgebra Linear e Geometria Analítica*, 2026/27. Aula 18, «Subespaços vetoriais», archivo «Aula 18 - Subespaços vetoriais.pdf». Aula 24, «Soma de subespaços», archivo «Aula 24 - Soma de subespaços.pdf».

[^a24-tpc-suma]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 2. El TPC es demostrar que la suma de dos subespacios es un subespacio.
[^a24-tpc-propiedades]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 3. Los siete apartados de las propiedades de la suma forman un solo TPC.
[^a24-tpc-equivalencias]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 8. El TPC pide demostrar la equivalencia de los cinco criterios de suma directa.
[^a24-tpc-suplementario]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 12. El TPC es demostrar la construcción de un suplementario por ampliación de una base.

### Contraste académico

[^suma]: Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §3.38 y solución del ejercicio 3.51.21(a), pp. 238–239: suma como subespacio. La descripción por generadores se obtiene de la definición y la propiedad mínima. Aula 24, diapositivas 2–4: definición y cálculo por generadores.
[^directa]: Misma fuente, definición 3.39 y proposición 3.40, pp. 53–54: suma directa y equivalencia con intersección trivial. Adaptación de la demostración completa. Aula 24, diapositivas 7–9: unicidad, criterio y definición de suplementarios.
[^grassmann]: Misma fuente, solución del ejercicio 3.51.21(c), p. 239: demostración por extensión de una base de la intersección. Se adapta la notación y se explicita cómo se anulan los coeficientes. El Aula 24, diapositiva 6, enuncia el teorema. La demostración por extensión de bases es una ampliación.

[^a24-def-suma]: Aula 24, diapositiva 2, definición de la suma.
[^a18-union]: Aula 18, diapositiva 15, ejemplo y criterio para la unión. El ejemplo de los ejes usa la misma comprobación del cierre.
[^a24-suma-generado]: Aula 24, diapositivas 3–4. La inclusión de ambos sumandos y la descripción por generadores justifican la propiedad de mínimo. El argumento de doble inclusión desarrolla esa consecuencia.
[^a18-interseccion]: Aula 18, diapositivas 14–15. Proposición de cierre de la intersección y ejemplo de cálculo. El Aula 24 la recuerda en la diapositiva 2.
[^interseccion-matriz]: FCUL, Aula 20, diapositiva 14, traducción de una combinación lineal a una ecuación matricial. Aula 23, segunda parte, diapositivas 3–4, construcción de una base del núcleo. El método para hallar la intersección es una aplicación opcional de ambos resultados.
[^axler-dimension]: Sheldon Axler, [*Linear Algebra Done Right*, 4.ª ed., teorema 2.43](https://linear.axler.net/LADR4e.pdf#page=61). Demostración por extensión de una base de la intersección.
[^a24-interseccion-ejemplo]: Aula 24, diapositivas 5–7. Los generadores y su relación proceden de la diapositiva 5. El cálculo de la base de la intersección combina la fórmula de la diapositiva 6 con el vector común que se reconoce en la 7.
[^a24-def-directa]: Aula 24, diapositiva 7, definición de suma directa y notación.
[^axler-directa]: Sheldon Axler, [*Linear Algebra Done Right*, 4.ª ed., proposición 1.46](https://linear.axler.net/LADR4e.pdf#page=37). Demostración del criterio de intersección trivial.
[^a24-suplementarios]: Aula 24, diapositiva 9, definición y criterios de suplementariedad. La proposición se presenta como consecuencia inmediata de la diapositiva 8. La diapositiva 10 muestra dos suplementarios distintos y la 13 usa la diferencia de dimensiones para calcular la de un suplementario.
[^a24-variante-matrices]: Aula 24, diapositiva 11, subespacio de partida, primer suplementario y petición de encontrar otro. La variante con $E_{12}+E_{11}$ es una aplicación de la sustitución de un generador y del criterio de base conjunta.
[^a24-pivotes-suplementario]: Aula 24, diapositiva 16. Las columnas sin pivote indican qué vectores canónicos añadir. En el enunciado de la diapositiva 13, la última componente de $v_3$ vale $-1$: con ese valor, la última entrada de la tercera fila escalonada es $-5$.
[^a24-variante-suplementario]: Variante del ejemplo del Aula 24, diapositivas 13–16. Se obtiene aplicando la sustitución de un generador a una base ya construida, con el signo de $v_3$ que figura en el enunciado de la diapositiva 13.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera. Trabaja la suma $U+W=\{u+w:u\in U,w\in W\}$, la intersección y la unicidad de la descomposición que caracteriza la suma directa. Pide justificar la equivalencia con $U\cap W=\{0_V\}$ y distinguir suma directa de subespacios suplementarios. Para dimensión finita, plantea un cálculo con la fórmula de Grassmann. Si el estudiante pide su demostración, recupera la ampliación por extensión de bases. Usa únicamente los ejemplos incluidos: los ejes, una recta sumada consigo misma y el plano $z=0$ con el eje $z$. Ofrece pistas graduadas y no generes ejercicios nuevos.
