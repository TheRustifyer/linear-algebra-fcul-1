---
schema: nabla-phi-note/v1
title: Independencia y dependencia lineal
aliases:
  - Independencia lineal
  - Dependencia lineal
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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas|Bases, dimensión y coordenadas]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal|Dependencia e independencia lineal]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|Bases y dimensión]]"
fsrs_goal: Decide si una lista de vectores es independiente mediante relaciones lineales, pivotes o el rango y explica qué ocurre al añadir, quitar o reordenar vectores.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---


# Independencia y dependencia lineal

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

El tercer vector no nos permite construir nada que no pudiéramos construir anteriormente. Su incorporación es *redundante*, dado que puede expresarse como combinación lineal de los otros dos.

> [!idea] Idea
> Esta observación nos lleva a distinguir dos propiedades fundamentales de un sistema de vectores: su capacidad para **generar un espacio vectorial** y la **independencia lineal** de sus elementos.
>
> La primera garantiza que todos los vectores del espacio puedan expresarse como combinación lineal del sistema; la segunda, que dicha expresión sea única, siempre que exista.

Un sistema que genera todo el espacio y es linealmente independiente forma una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Base|base]].


![Dos vectores del plano de ecuación z=x+y y un tercero que es su suma.](assets/03-plano-generado.svg)

*En este plano, la tercera flecha es $u+v$. Si se incorpora a la lista $(u,v)$, la relación $u+v-(u+v)=0_V$ da una dependencia. Proyección oblicua.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/03-plano-generado.excalidraw|Dibujo editable]].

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
> 
> Es decir:
> 
> $$
> \bigl(\forall i\in\{1,\ldots,n\},\ \alpha_i=0_K\bigr) \quad\Longrightarrow\quad \sum_{i=1}^{n}\alpha_i v_i=0_V.
> $$

#### La solución trivial

Tomando todos los coeficientes iguales a cero, cualquier combinación lineal da como resultado el vector nulo. Esta elección recibe el nombre de <mark style="background:#affad1">solución trivial</mark>.

>[!definicion] Solución NO trivial
> Una solución es _no trivial_ cuando al menos uno de sus coeficientes es distinto de cero.
> $$
> (\alpha_1,\ldots,\alpha_n)\text{ es una solución no trivial} \quad\Longleftrightarrow\quad \exists\,i\in\{1,\ldots,n\}\colon \alpha_i\ne 0_K.
> $$

La [[#independencia lineal]] exige que la solución trivial <u><mark style="background:#b1ffff">sea la única manera de obtener el vector nulo mediante una combinación lineal de los vectores del sistema</mark></u>. 

Es decir, un sistema de vectores es **linealmente independiente** cuando solo podemos obtener el vector nulo asignando el valor cero a todos los coeficientes de una combinación lineal. Cualquier otra elección de coeficientes dará lugar a un vector distinto del nulo.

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

### Un sistema de un solo vector

**TPC resuelto.**[^a21-un-vector]

#### La lista que contiene solo el vector nulo

> [!propiedad] Dependencia lineal de $(0_V)$
> Sea $V$ un espacio vectorial sobre $K$. El sistema de vectores $(0_V)$ es linealmente dependiente.

##### Demostración

> [!demostracion] Dependencia lineal del vector nulo
> Para que el sistema $(0_V)$ fuese linealmente independiente, la ecuación
>
> $$
> \alpha 0_V=0_V
> $$
>
> tendría que admitir únicamente la solución $\alpha=0_K$.
>
> Sin embargo, por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Multiplicar el vector cero|regla del vector cero]], esta igualdad se cumple para cualquier escalar $\alpha\in K$. En particular, podemos tomar $\alpha=1_K$:
>
> $$
> 1_K\,0_V=0_V,\qquad 1_K\neq0_K.
> $$
>
> El coeficiente $\alpha$ queda libre, pues su valor no afecta al resultado de la combinación lineal. Como existen soluciones distintas de la trivial, el sistema $(0_V)$ es linealmente dependiente.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Qué coeficiente basta para demostrar que $(0_V)$ es linealmente dependiente?
===
> [!important] Respuesta
> $1_K$. La combinación $1_K\,0_V$ vale $0_V$ y su coeficiente es distinto de cero.
```

#### La lista de un vector no nulo

##### Independencia lineal de un único vector

> [!propiedad]
> Sea $V$ un espacio vectorial sobre $K$.
> 
> Si $v\in V\setminus\{0_V\}$, el sistema de vectores $(v)$ es linealmente independiente.

##### Demostración

> [!demostracion] El único coeficiente posible es cero
> Para demostrar que $(v)$ es linealmente independiente, debemos comprobar que la ecuación
>
> $$
> \alpha v=0_V
> $$
>
> admite únicamente la solución $\alpha=0_K$.
>
> Por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Multiplicar el vector cero|propiedad del producto nulo]], que demostramos anteriormente, sabemos que:
>
> $$
> \alpha v=0_V\iff\alpha=0_K\lor v=0_V.
> $$
>
> Como por hipótesis $v\neq 0_V$, la segunda posibilidad queda descartada. Necesariamente,
>
> $$
> \boxed{\alpha=0_K}
> $$
>
> La única solución es la trivial y, por tanto, el sistema $(v)$ es linealmente independiente.


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - independencia
---
> [!note] Pregunta
> ¿Por qué la lista $(v)$ es independiente cuando $v\ne0_V$?
===
> [!important] Respuesta
> La condición de producto nulo dice que $\alpha v=0_V$ exige $\alpha=0_K$ o $v=0_V$. Como $v\ne0_V$, el único coeficiente posible es cero.
```

### Dependencia y generadores redundantes

#### Propiedad

> [!teorema] Dependencia y generadores redundantes
> Sean $v_1,\ldots,v_p\in V$, con $V$ un espacio vectorial sobre $K$ y $p\ge2$. La lista es linealmente dependiente si y solo si alguno de sus vectores es [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|combinación lineal]] de los demás.^[Aula 21, diap. 9 de 16, proposición y TPC.]
>
> $$
> \begin{gathered}
> (v_1,\ldots,v_p)\text{ es linealmente dependiente}\\
> \Longleftrightarrow\\
> \exists\,j\in\{1,\ldots,p\}\colon
> v_j\in\langle v_1,\ldots,v_{j-1},v_{j+1},\ldots,v_p\rangle.
> \end{gathered}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **De la dependencia a la redundancia.** Sea $\sum_{i=1}^{p}\alpha_i v_i=0_V$ una relación no trivial. Elegimos un índice $j$ con $\alpha_j\ne0_K$. Podemos dividir por $\alpha_j$ y despejar $v_j$.
>
> $$
> \alpha_j v_j=-\sum_{i\ne j}\alpha_i v_i
> \quad\Longrightarrow\quad
> v_j=-\sum_{i\ne j}\frac{\alpha_i}{\alpha_j}v_i.
> $$
>
> **De la redundancia a la dependencia.** Supongamos que $v_j=\sum_{i\ne j}\beta_i v_i$. Al restar la suma en ambos miembros queda
>
> $$
> 1_Kv_j-\sum_{i\ne j}\beta_i v_i=0_V.
> $$
>
> El coeficiente de $v_j$ es $1_K$, de modo que la relación es no trivial. Esto prueba la dependencia. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|criterio de eliminación]] permite quitar $v_j$ sin cambiar el generado.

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

## Independencia lineal al modificar una lista de vectores


> [!pregunta] 
> Qué ocurre al modificar una lista de vectores?
>
> Para listas de vectores de un mismo espacio vectorial $V$, se cumplen los cinco resultados siguientes.[^a21-tpc-listas]

### 1. Sistemas que contienen el vector nulo

#### La presencia del vector nulo implica dependencia lineal

> [!proposicion]
> Cualquier sistema de vectores que contenga al vector nulo es linealmente dependiente.[^a21-tpc-listas]
>
> Sea $V$ un espacio vectorial sobre $K$ y sean $u_1,\ldots,u_n\in V$. Se cumple:
>
> $$
> \boxed{\exists\,j\in\{1,\ldots,n\}:u_j=0_V\implies(u_1,\ldots,u_n)\text{ es LD}}
> $$

#### Demostración

> [!demostracion] Un coeficiente que queda libre
> Supongamos que $u_j=0_V$ para algún índice $j$. Para estudiar la independencia lineal del sistema, planteamos la ecuación
>
> $$
> \sum_{i=1}^{n}\alpha_i u_i=0_V.
> $$
>
> Como $u_j=0_V$, el término correspondiente a dicho vector es siempre nulo:
>
> $$
> \alpha_j u_j=\alpha_j0_V=0_V,\qquad\forall\alpha_j\in K.
> $$
>
> Podemos, por tanto, elegir los coeficientes
>
> $$
> \alpha_i=
> \begin{cases}
> 1_K,&i=j,\\
> 0_K,&i\neq j.
> \end{cases}
> $$
>
> Sustituyendo en la combinación lineal:
>
> $$
> \sum_{i=1}^{n}\alpha_i u_i=1_K0_V=0_V.
> $$
>
> Hemos encontrado una solución distinta de la trivial, pues $\alpha_j=1_K\neq0_K$. Por tanto, el sistema es linealmente dependiente.

El coeficiente del vector nulo queda libre. Si trabajásemos con los vectores como columnas de una matriz, encontraríamos una columna nula y, en consecuencia, una variable libre en el sistema homogéneo asociado.

### 2. El orden de los vectores no altera su independencia

#### Permutación de un sistema de vectores

> [!proposicion]
> Cambiar el orden de los vectores de un sistema no altera su independencia o dependencia lineal.
>
> Si $(w_1,\ldots,w_n)$ se obtiene de $(u_1,\ldots,u_n)$ mediante una permutación de sus vectores, entonces:
>
> $$
> \boxed{(u_1,\ldots,u_n)\text{ es LI}\iff(w_1,\ldots,w_n)\text{ es LI}}
> $$

#### Demostración

> [!demostracion] Permutación de los términos de una combinación lineal
> Supongamos que $(u_1,\ldots,u_n)$ es linealmente independiente y consideremos la combinación
>
> $$
> \beta_1w_1+\cdots+\beta_nw_n=0_V.
> $$
>
> Como los vectores $w_i$ son los mismos que los $u_i$, aunque dispuestos en otro orden, podemos reordenar los términos de la suma y escribir
>
> $$
> \sum_{i=1}^{n}\beta_iw_i=\sum_{i=1}^{n}\alpha_iu_i=0_V,
> $$
>
> donde los coeficientes $\alpha_i$ son una permutación de los coeficientes $\beta_i$.
>
> Por la independencia lineal del sistema original:
>
> $$
> \alpha_1=\cdots=\alpha_n=0_K.
> $$
>
> Como únicamente hemos cambiado el orden de los coeficientes, necesariamente
>
> $$
> \beta_1=\cdots=\beta_n=0_K.
> $$
>
> Por tanto, $(w_1,\ldots,w_n)$ es linealmente independiente.
>
> La implicación recíproca se demuestra del mismo modo, aplicando la permutación inversa.

Si disponemos los vectores como columnas de una matriz, esta propiedad nos permite entender por qué intercambiar dos columnas no altera la independencia lineal del sistema.

### 3. Añadir vectores a un sistema linealmente dependiente

#### La dependencia lineal se conserva al ampliar un sistema

> [!proposicion]
> Si un sistema de vectores es linealmente dependiente, seguirá siéndolo independientemente de los vectores que añadamos.
>
> Sean $u_1,\ldots,u_n,v_1,\ldots,v_p\in V$. Se cumple:
>
> $$
> \boxed{
> \begin{aligned}
> &(u_1,\ldots,u_n)\text{ es LD}\\
> &\qquad\implies(u_1,\ldots,u_n,v_1,\ldots,v_p)\text{ es LD}.
> \end{aligned}
> }
> $$

#### Demostración

> [!demostracion] Conservación de una relación de dependencia
> Como $(u_1,\ldots,u_n)$ es linealmente dependiente, existen escalares $\alpha_1,\ldots,\alpha_n\in K$, no todos nulos, tales que
>
> $$
> \sum_{i=1}^{n}\alpha_iu_i=0_V.
> $$
>
> Añadamos ahora los vectores $v_1,\ldots,v_p$ al sistema. Podemos conservar la relación anterior asignando el coeficiente $0_K$ a cada uno de los nuevos vectores:
>
> $$
> \begin{aligned}
> \sum_{i=1}^{n}\alpha_iu_i+\sum_{j=1}^{p}0_Kv_j
> &=\sum_{i=1}^{n}\alpha_iu_i+0_V\\
> &=0_V.
> \end{aligned}
> $$
>
> Al menos uno de los coeficientes $\alpha_i$ sigue siendo no nulo. Por tanto, hemos obtenido una relación de dependencia lineal en el sistema ampliado.

Añadir nuevos vectores puede ampliar el subespacio generado, pero no elimina las relaciones de dependencia que ya existían entre los vectores originales.

### 4. Eliminar vectores de un sistema linealmente independiente

#### La independencia lineal se conserva al reducir un sistema

> [!proposicion]
> Si un sistema de vectores es linealmente independiente, cualquier sistema obtenido al eliminar algunos de sus vectores también lo es.
>
> Sean $u_1,\ldots,u_n,v_1,\ldots,v_p\in V$. Se cumple:
>
> $$
> \boxed{
> \begin{aligned}
> &(u_1,\ldots,u_n,v_1,\ldots,v_p)\text{ es LI}\\
> &\qquad\implies(u_1,\ldots,u_n)\text{ es LI}.
> \end{aligned}
> }
> $$

#### Demostración

> [!demostracion] Independencia lineal de los vectores que conservamos
> Supongamos que $(u_1,\ldots,u_n,v_1,\ldots,v_p)$ es linealmente independiente.
>
> Para estudiar la independencia de los vectores que conservamos, planteamos
>
> $$
> \sum_{i=1}^{n}\alpha_iu_i=0_V.
> $$
>
> Podemos interpretar esta expresión como una combinación lineal del sistema original, asignando coeficientes nulos a los vectores que hemos retirado:
>
> $$
> \sum_{i=1}^{n}\alpha_iu_i+\sum_{j=1}^{p}0_Kv_j=0_V.
> $$
>
> Por hipótesis, el sistema original es linealmente independiente, por lo que todos los coeficientes de esta combinación deben ser nulos. En particular:
>
> $$
> \alpha_1=\cdots=\alpha_n=0_K.
> $$
>
> La única solución es la trivial y, por tanto, $(u_1,\ldots,u_n)$ es linealmente independiente.

Las propiedades tercera y cuarta expresan la misma relación lógica desde perspectivas opuestas. De hecho, la cuarta es la **contraposición** de la tercera.

### 5. Añadir un vector que introduce dependencia lineal

#### El nuevo vector es combinación lineal de los anteriores

> [!proposicion]
> Sean $u_1,\ldots,u_n,w\in V$ y supongamos que $(u_1,\ldots,u_n)$ es linealmente independiente. La lista ampliada es dependiente exactamente cuando $w$ es combinación lineal de los vectores anteriores.
>
> $$
> (u_1,\ldots,u_n,w)\text{ es LD}
> \quad\Longleftrightarrow\quad
> w\in\langle u_1,\ldots,u_n\rangle.
> $$
>
> Por tanto, para conservar la independencia hay que elegir $w$ fuera del generado.
>
> $$
> \boxed{(u_1,\ldots,u_n,w)\text{ es LI}
> \quad\Longleftrightarrow\quad
> w\notin\langle u_1,\ldots,u_n\rangle.}
> $$

#### Demostración

> [!demostracion] El coeficiente del nuevo vector no puede ser nulo
> Como el sistema ampliado $(u_1,\ldots,u_n,w)$ es linealmente dependiente, existen escalares $\alpha_1,\ldots,\alpha_n,\beta\in K$, no todos nulos, tales que
>
> $$
> \sum_{i=1}^{n}\alpha_iu_i+\beta w=0_V.
> $$
>
> **¿Puede ser $\beta=0_K$?**
>
> Si así fuese, la expresión anterior se reduciría a
>
> $$
> \sum_{i=1}^{n}\alpha_iu_i=0_V.
> $$
>
> Pero sabemos que $(u_1,\ldots,u_n)$ es linealmente independiente. Por tanto,
>
> $$
> \alpha_1=\cdots=\alpha_n=0_K.
> $$
>
> Esto significaría que todos los coeficientes, incluido $\beta$, son nulos, contradiciendo la existencia de una relación no trivial.
>
> Necesariamente, $\beta\neq0_K$. Podemos entonces aislar el término $\beta w$ y multiplicar ambos miembros por el inverso de $\beta$:
>
> $$
> \begin{aligned}
> \sum_{i=1}^{n}\alpha_iu_i+\beta w&=0_V\\[4pt]
> \beta w&=-\sum_{i=1}^{n}\alpha_iu_i\\[4pt]
> w&=-\beta^{-1}\sum_{i=1}^{n}\alpha_iu_i\\[4pt]
> &=\sum_{i=1}^{n}\left(-\frac{\alpha_i}{\beta}\right)u_i.
> \end{aligned}
> $$
>
> Hemos expresado $w$ como combinación lineal de los vectores originales, por lo que
>
> $$
> \boxed{w\in\langle u_1,\ldots,u_n\rangle}
> $$
>
> **Recíproco.** Si $w$ pertenece al generado, podemos escribir $w=\sum_{i=1}^{n}\alpha_i u_i$. Al pasar $w$ al otro miembro obtenemos
>
> $$
> \sum_{i=1}^{n}\alpha_i u_i-w=0_V.
> $$
>
> El coeficiente de $w$ es $-1_K\ne0_K$. La relación es no trivial y la lista ampliada es linealmente dependiente.

<mark style="background:#b1ffff">Esta última propiedad nos permite relacionar la independencia lineal con la eliminación de generadores redundantes.</mark> Si los vectores originales eran independientes y dejan de serlo al incorporar $w$, sabemos que el nuevo vector ya podía construirse a partir de los anteriores.

> [!idea] Independencia lineal y ampliación del subespacio generado
> Dado un sistema linealmente independiente $(u_1,\ldots,u_n)$, al añadir un vector $w$ pueden ocurrir dos cosas:
>
> - Si $w\in\langle u_1,\ldots,u_n\rangle$, el sistema ampliado es LD y el subespacio generado no cambia.
> - Si $w\notin\langle u_1,\ldots,u_n\rangle$, el sistema ampliado sigue siendo LI y genera un subespacio estrictamente mayor.
>
> En el primer caso, $w$ es un generador redundante. En el segundo, nos permite construir vectores que no podíamos obtener con el sistema original.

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

Dos vectores repetidos también dan una relación de dependencia. Si $v_i=v_j$ con $i\ne j$, basta tomar $1_Kv_i+(-1_K)v_j=0_V$ y poner a cero los demás coeficientes. En el [[#Independencia y dependencia lineal|ejemplo del inicio]], los tres vectores eran distintos y no nulos. Aun así, el tercero era suma de los otros dos.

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

## Decidir con una matriz

Para determinar si un sistema de vectores $(v_1,\ldots,v_p)$ es linealmente independiente, debemos averiguar si existen coeficientes no nulos cuya combinación lineal produzca el vector nulo.

Cuando los vectores pertenecen a $K^n$, podemos resolver este problema mediante eliminación de Gauss. Basta con disponer los vectores como columnas de una matriz $A$ y tomar los coeficientes de la combinación lineal como incógnitas del sistema homogéneo $AX=0_{K^n}$.

### Independencia lineal, solución única y rango

> [!propiedad] Independencia lineal, solución única y rango
> Sean $v_1,\ldots,v_p\in K^n$ y $A=[v_1\ \cdots\ v_p]\in M_{n\times p}(K)$. Las siguientes afirmaciones son equivalentes.^[Aula 21, diap. 6, proposición.]
>
> 1. El sistema de vectores $(v_1,\ldots,v_p)$ es linealmente independiente.
> 2. El sistema homogéneo $AX=0_{K^n}$ es compatible determinado.
> 3. $r(A)=p$.

Sabemos que todo sistema homogéneo admite la solución trivial $X=0_{K^p}$. Si esta es su única solución, los vectores son linealmente independientes. Si existen otras soluciones, podemos obtener el vector nulo mediante una combinación lineal no trivial, por lo que el sistema de vectores es linealmente dependiente.

> [!important] Criterio matricial de independencia lineal
> Una vez escalonada la matriz, basta con comparar su rango con el número de columnas $p$:
>
> $$
> \begin{aligned}
> r(A)=p &\iff (v_1,\ldots,v_p)\text{ es LI},\\[4pt]
> r(A)<p &\iff (v_1,\ldots,v_p)\text{ es LD}.
> \end{aligned}
> $$
>
> Si todas las columnas tienen pivote, no hay variables libres y la única solución es la trivial. Si alguna columna carece de pivote, existe al menos una variable libre y, por tanto, soluciones no triviales.

#### Demostración

> [!demostracion] Independencia lineal, solución única y rango
> Si escribimos los coeficientes de la combinación lineal como un vector columna,
>
> $$
> X=\begin{bmatrix}
> \alpha_1\\
> \vdots\\
> \alpha_p
> \end{bmatrix},
> $$
>
> podemos expresar la combinación lineal mediante el producto matricial
>
> $$
> AX=\sum_{i=1}^{p}\alpha_i v_i.
> $$
>
> Por definición de independencia lineal:
>
> $$
> \begin{aligned}
> \sum_{i=1}^{p}\alpha_i v_i=0_{K^n}
> &\implies\alpha_1=\cdots=\alpha_p=0_K.
> \end{aligned}
> $$
>
> En términos matriciales, esto equivale a exigir que
>
> $$
> AX=0_{K^n}\implies X=0_{K^p}.
> $$
>
> Como el sistema homogéneo siempre admite la solución trivial, será compatible determinado si y solo si esta es su única solución.
>
> Por el teorema de Rouché–Capelli, esto ocurre cuando el rango de la matriz coincide con el número de incógnitas, es decir, cuando $r(A)=p$.

### Aplicación mediante eliminación de Gauss

Una vez escalonada la matriz, podemos determinar la independencia lineal de los vectores originales sin necesidad de resolver por completo el sistema homogéneo. Basta con estudiar sus pivotes.

> [!important] Criterio matricial de independencia lineal
> $$
> \boxed{
> \begin{aligned}
> r(A)=p&\iff(v_1,\ldots,v_p)\text{ es LI},\\[4pt]
> r(A)<p&\iff(v_1,\ldots,v_p)\text{ es LD}.
> \end{aligned}
> }
> $$
>
> - **Un pivote por columna:** no hay variables libres y la única solución es la trivial.
> - **Alguna columna sin pivote:** existe al menos una variable libre, por lo que podemos encontrar soluciones no triviales.

Recordemos que las transformaciones elementales por filas conservan tanto el rango de la matriz como el conjunto de soluciones del sistema homogéneo. Por eso podemos estudiar la independencia lineal de las columnas originales trabajando con la matriz escalonada.

### Ejemplos — Un pivote en cada columna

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

### Límites de validez de los criterios matriciales

> [!danger] Advertencia
> Representación matricial de vectores abstractos
> Cuando trabajamos con otros espacios vectoriales, como los de matrices o polinomios, los elementos del sistema no son necesariamente columnas de escalares.

>[!opcional]
>Para aplicar los criterios matriciales anteriores, debemos representar primero cada vector mediante sus coordenadas respecto a una misma base del espacio vectorial, como en la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Columna de coordenadas|notación de coordenadas]].[^matriz]

## 📚 Fuentes

- **FCUL, Aula 21 · [Independência linear — Base](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf)**. [diap. 2](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=2) · [diap. 3](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=3) · [diap. 6](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=6) · [diap. 7](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=7) · [diap. 9](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=9) · [diap. 10](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=10).

[^a21-un-vector]: Aula 21, diapositiva 7 de 16. El rótulo «Dem.: TPC» corresponde a la proposición completa, incluidos los dos casos de una lista con un único vector. [Aula 21, diap. 7](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=7).
[^a21-tpc-listas]: Aula 21, diapositiva 10. Los cinco apartados de la proposición constituyen un solo TPC. [Aula 21, diap. 10](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=10).
[^independencia]: Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §3.21, definición 3.22 y ejemplos 3.23, pp. 44–46: independencia, dependencia y despeje de un vector redundante. Aula 21, diapositivas 2–3 y 8–9: definición y criterio del generador redundante. [Aula 21, diap. 2](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=2) · [Aula 21, diap. 9](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=9).
[^matriz]: [Margalit y Rabinoff, *Interactive Linear Algebra*, §2.7](https://textbooks.math.gatech.edu/ila/dimension.html), bases de espacios de columnas y relación con pivotes. La restricción a columnas de $K^m$ se explicita aquí.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa por turno y espera un intento. Trabaja independencia y dependencia mediante la ecuación $\sum_i\alpha_i v_i=0_V$. Pide distinguir la solución trivial de una relación con algún coeficiente no nulo, despejar un vector redundante y justificar por qué añadir un vector exterior al generado conserva la independencia. En $K^n$, usa el criterio de un pivote por columna en la matriz que reúne los vectores. Utiliza los ejemplos de la nota y del boletín.
