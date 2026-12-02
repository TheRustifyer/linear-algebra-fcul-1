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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas|Independencia, bases y coordenadas]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz|Bases y rango de los espacios asociados a una matriz]]"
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

En $\mathbb R^3$, una dirección del plano $z=0$ no permite llegar a un punto con tercera coordenada no nula. Si añadimos múltiplos de $(0,0,1)$, cualquier vector se descompone como

$$
(x,y,z)=(x,y,0)+(0,0,z).
$$

La [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|suma de subespacios]] describe todas esas descomposiciones. Para saber si son únicas tendremos que estudiar la intersección.[^suma]

## Suma e intersección

### Suma de subespacios

> [!definicion] Suma de subespacios
> Para $U,W\le V$ sobre el mismo cuerpo $K$,
>
> $$
> U+W=\{u+w:u\in U,\ w\in W\}.
> $$

Si $U=\langle(1,0)\rangle$ y $W=\langle(0,1)\rangle$, cualquier $(x,y)$ se obtiene como $(x,0)+(0,y)$, luego $U+W=\mathbb R^2$. La unión sólo contiene los dos ejes y no contiene, por ejemplo, $(1,1)$.[^suma]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Qué vectores forman la suma $U+W$ de dos subespacios?
===
> [!important] Respuesta
> Los que se escriben como $u+w$ con $u\in U$ y $w\in W$. La suma puede contener vectores que no están en ninguno de los dos subespacios.
```

### La suma de subespacios es un subespacio

#### Propiedad

> [!propiedad] Cierre de la suma
> Si $U,W$ son subespacios de $V$, entonces $U+W$ es un subespacio de $V$.[^a24-tpc-suma]

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> El vector $0_V=0_V+0_V$ pertenece a $U+W$. Tomamos $x=u+w$ e $y=u'+w'$ de la suma, con $u,u'\in U$ y $w,w'\in W$. Para cualesquiera $\alpha,\beta\in K$,
>
> $$
> \alpha x+\beta y
> =\underbrace{(\alpha u+\beta u')}_{\in U}
> +\underbrace{(\alpha w+\beta w')}_{\in W}
> \in U+W.
> $$
>
> Por el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|criterio de subespacio]], $U+W\le V$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Por qué la suma de dos subespacios es también un subespacio?
===
> [!important] Respuesta
> Contiene a $0_V$. Al combinar $u+w$ y $u^\prime+w^\prime$, podemos agrupar los términos de cada subespacio, y cada grupo permanece en el suyo.
```

### La suma es el generado de la unión

#### Propiedad

> [!teorema] La suma es el generado de la unión
> Para $U,W\le V$,[^suma]
>
> $$
> \boxed{U+W=\langle U\cup W\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración
> La suma [[#La suma de subespacios es un subespacio|es un subespacio]] y contiene a $U$ y $W$, ya que $u=u+0_V$ y $w=0_V+w$. Si un subespacio contiene a ambos, su cierre bajo la suma le obliga a contener cada $u+w$. Así, $U+W$ es el menor subespacio que contiene $U\cup W$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cuál es el menor subespacio que contiene a dos subespacios $U,W$?
===
> [!important] Respuesta
> Su suma $U+W=\langle U\cup W\rangle$. Para calcular generadores de la suma se reúnen los generadores de ambos.
```

### Propiedades de la suma

#### Propiedad

> [!propiedad] Reordenar, agrupar y sumar subespacios contenidos
> Para $U,W,H\le V$ se cumplen estas siete propiedades.[^a24-tpc-propiedades]
>
> $$
> \begin{aligned}
> (1)\quad &\boxed{U+W=W+U}, &
> (2)\quad &\boxed{(U+W)+H=U+(W+H)},\\
> (3)\quad &\boxed{U,W\le U+W}, &
> (4)\quad &\boxed{U\subseteq W\ \Longrightarrow\ U+W=W},\\
> (5)\quad &\boxed{U+U=U}, &
> (6)\quad &\boxed{\{0_V\}+U=U},\\
> (7)\quad &\boxed{V+U=V}.
> \end{aligned}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> **(1) y (2).** Para $u\in U$, $w\in W$ y $h\in H$ tenemos $u+w=w+u$ y $(u+w)+h=u+(w+h)$. Al recorrer todos los valores de los sumandos obtenemos los mismos vectores en ambos miembros de cada igualdad.
>
> **(3).** Al probar que [[#La suma es el generado de la unión|la suma contiene a ambos sumandos]] ya vimos que $u=u+0_V$ y $w=0_V+w$.
>
> **(4).** Si $U\subseteq W$, al sumar $u\in U$ y $w\in W$ seguimos en $W$, de modo que $U+W\subseteq W$. La inclusión inversa es (3).
>
> **(5), (6) y (7).** Aplicamos (4) a las inclusiones $U\subseteq U$, $\{0_V\}\subseteq U$ y $U\subseteq V$. Para (7), usamos también (1) para escribir $V+U=U+V$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Si $U\subseteq W$ son subespacios, ¿cuánto vale $U+W$?
===
> [!important] Respuesta
> $U+W=W$. Cada suma pertenece a $W$ y todo $w\in W$ se puede escribir como $0_V+w$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cómo se pueden reordenar y agrupar los sumandos en una suma de subespacios?
===
> [!important] Respuesta
> En cualquier orden y agrupación. La conmutatividad y la asociatividad de la suma de vectores dan ambas reglas.
```

### Intersección

> [!definicion] Intersección de subespacios
> La intersección reúne los vectores que pertenecen a ambos:
>
> $$
> U\cap W=\{v\in V:v\in U\text{ y }v\in W\}.
> $$

Es un subespacio por el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#La intersección de subespacios es subespacio|criterio ya demostrado]]. Por ejemplo, los dos ejes de $\mathbb R^2$ sólo comparten $(0,0)$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cómo se calcula una intersección cuando ambos subespacios están dados por ecuaciones?
===
> [!important] Respuesta
> Se imponen simultáneamente las ecuaciones de ambos y se resuelve el sistema resultante. Sus soluciones pertenecen a los dos.
```

### Calcular desde generadores

Si $U=\langle u_1,\ldots,u_p\rangle$ y $W=\langle w_1,\ldots,w_q\rangle$, para la suma reunimos ambas listas y extraemos una base. Para la intersección buscamos un vector con las dos escrituras:

$$
\sum_{i=1}^{p}a_iu_i=\sum_{j=1}^{q}b_jw_j.
$$

Resolvemos el sistema homogéneo con matriz $[\,u_1\ \cdots\ u_p\ -w_1\ \cdots\ -w_q\,]$. Cada solución proporciona un vector de la intersección **al sustituir sus coeficientes en cualquiera de las dos escrituras**. Los pares de coeficientes son elementos de $K^{p+q}$; no son todavía los vectores de $V$ que buscamos.[^suma]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cómo se calcula la intersección de dos subespacios dados por generadores?
===
> [!important] Respuesta
> Se igualan sus combinaciones lineales y se resuelve el sistema homogéneo de coeficientes. Después se reconstruyen los vectores comunes y se extrae una base.
```

## Suma directa

### Definición de suma directa

> [!definicion] Suma directa
> La suma $U+W$ es **directa**, escrita $U\oplus W$, si cada vector de la suma admite una única descomposición $u+w$, con $u\in U$ y $w\in W$.

En los dos ejes, $(x,y)=(x,0)+(0,y)$ determina cada sumando. Si en cambio $U=W$ es una recta no nula, un vector $v\in U$ tiene las descomposiciones $v+0_V$ y $0_V+v$; la suma no es directa.[^directa]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Qué añade la palabra directa a una suma de subespacios?
===
> [!important] Respuesta
> La unicidad de la descomposición de cada vector de $U+W$ como suma de un vector de $U$ y otro de $W$.
```

### Intersección trivial y unicidad

#### Propiedad

> [!teorema] Intersección trivial y unicidad
> Para $U,W\le V$,[^directa][^a24-tpc-equivalencias]
>
> $$
> \boxed{U+W=U\oplus W\iff U\cap W=\{0_V\}.}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto (1 ⇔ 2)
> Supongamos $U\cap W=\{0_V\}$ y dos descomposiciones $u_1+w_1=u_2+w_2$. Reordenando,
>
> $$
> u_1-u_2=w_2-w_1.
> $$
>
> El miembro izquierdo pertenece a $U$ y el derecho a $W$. Como son el mismo vector, pertenecen a la intersección y deben ser cero. Así $u_1=u_2$ y $w_1=w_2$.
>
> Recíprocamente, si las descomposiciones son únicas y $z\in U\cap W$, entonces $z=z+0_V=0_V+z$ son dos descomposiciones admisibles. La unicidad obliga a $z=0_V$, de modo que la intersección es trivial. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Qué condición permite decidir si la suma de dos subespacios es directa?
===
> [!important] Respuesta
> $U\cap W=\{0_V\}$, equivalente a la unicidad de la descomposición en $U+W$.
```

### Bases y dimensión de una suma directa

#### Propiedad

> [!propiedad] Cinco criterios de suma directa
> Sean $(u_1,\ldots,u_n)$ y $(w_1,\ldots,w_p)$ bases finitas de $U$ y $W$, respectivamente. Son equivalentes las afirmaciones siguientes.[^a24-tpc-equivalencias]
>
> 1. La suma $U+W$ es directa.
> 2. $U\cap W=\{0_V\}$.
> 3. $(u_1,\ldots,u_n,w_1,\ldots,w_p)$ es una base de $U+W$.
> 4. $\dim_K(U\cap W)=0$.
> 5. $\dim_K(U+W)=\dim_K U+\dim_K W$.

#### Demostración

> [!demostracion] Demostración · TPC resuelto (continuación)
> **$1\Longleftrightarrow2$.** Véase [[#Intersección trivial y unicidad]].
>
> **$2\Rightarrow3$.** Las dos bases juntas [[#La suma es el generado de la unión|generan $U+W$]]. Si una combinación de sus vectores vale cero, entonces
>
> $$
> \underbrace{\sum_{i=1}^{n}a_i u_i}_{\in U}
> =\underbrace{-\sum_{j=1}^{p}b_j w_j}_{\in W}.
> $$
>
> Este vector pertenece a $U\cap W$. Como la intersección es trivial, ambas sumas valen cero. La independencia de cada base obliga a que todos los coeficientes sean cero.
>
> **$3\Rightarrow2$.** Si $z\in U\cap W$, escribimos $z$ en la base de $U$ y en la de $W$. Al restar ambas expresiones obtenemos una relación igual a cero en la lista conjunta. Por independencia, todos los coeficientes son cero y $z=0_V$.
>
> **$2\Longleftrightarrow4$.** El único subespacio de dimensión cero es $\{0_V\}$.
>
> **$3\Longleftrightarrow5$.** La lista conjunta genera $U+W$ y tiene $n+p$ vectores. Si es base, ésa es la dimensión de la suma. Si la dimensión ya es $n+p$, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas#Criterios en dimensión $n$|criterio para una lista generadora de longitud igual a la dimensión]] garantiza que es base. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿En qué caso se pueden juntar las bases de $U$ y $W$ para obtener una base de $U+W$?
===
> [!important] Respuesta
> Cuando la suma es directa. Las bases juntas siempre generan la suma. La intersección trivial asegura su independencia.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cómo se reconoce una suma directa mediante las dimensiones?
===
> [!important] Respuesta
> Para subespacios de dimensión finita, la suma es directa si y solo si $\dim_K(U+W)=\dim_K U+\dim_K W$.
```

### Un plano y una recta suplementarios

Para $U=\langle(1,0,0),(0,1,0)\rangle$ y $W=\langle(0,0,1)\rangle$, un vector común tendría sus tres coordenadas cero. Su intersección es trivial y

$$
\mathbb R^3=U\oplus W,\qquad (x,y,z)=(x,y,0)+(0,0,z).
$$

### Subespacios suplementarios

> [!definicion] Subespacios suplementarios
> $U,W\le V$ son **suplementarios en $V$** si $V=U\oplus W$.

Por ejemplo, el plano y el eje anteriores son suplementarios en $\mathbb R^3$. Que una suma sea directa no exige por sí solo que llene el espacio ambiente.[^directa]

![Plano z=0 y eje z, con el vector (2,1,2) descompuesto en (2,1,0)+(0,0,2).](assets/05-sumas-e-intersecciones.svg)

*Proyección oblicua de una suma directa: los dos subespacios sólo comparten el origen.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/05-sumas-e-intersecciones.excalidraw|Dibujo editable]].


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> ¿Cuándo son suplementarios dos subespacios de $V$?
===
> [!important] Respuesta
> Cuando $V=U\oplus W$: su suma llena $V$ y su intersección es trivial. No se exige perpendicularidad.
```

### Construir un suplementario

#### Propiedad

> [!propiedad] Suplementario a partir de una base ampliada
> Sea $(u_1,\ldots,u_n)$ una base de $U\le V$. Si al añadir $(w_1,\ldots,w_p)$ obtenemos una base de $V$, entonces[^a24-tpc-suplementario]
>
> $$
> \boxed{V=U\oplus\langle w_1,\ldots,w_p\rangle.}
> $$

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Sea $W=\langle w_1,\ldots,w_p\rangle$. Los $w_j$ son independientes por ser una sublista de una base de $V$, así que forman una base de $W$.
>
> Al reunir las dos bases recuperamos la base de $V$. Su generado es $U+W=V$. Por el [[#Bases y dimensión de una suma directa|criterio de la base conjunta]], esa suma también es directa. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - sumas
---
> [!note] Pregunta
> Dada una base de $U$, ¿cómo se obtiene un suplementario en un espacio finito-dimensional $V$?
===
> [!important] Respuesta
> Se completa la base de $U$ a una base de $V$. Los vectores añadidos generan un suplementario de $U$.
```

## Fórmula de Grassmann

### Dimensión de una suma

#### Propiedad

> [!teorema] Dimensión de una suma
> Si $U,W\le V$ tienen dimensión finita, entonces[^grassmann]
>
> $$
> \boxed{\dim(U+W)=\dim U+\dim W-\dim(U\cap W).}
> $$

#### Demostración

> [!demostracion] Demostración
> Sea $(c_1,\ldots,c_r)$ una base de la intersección. La completamos a bases
>
> $$
> (c_1,\ldots,c_r,u_1,\ldots,u_p)\quad\text{de }U,
> $$
>
> $$
> (c_1,\ldots,c_r,w_1,\ldots,w_q)\quad\text{de }W.
> $$
>
> Probamos que la lista $(c_1,\ldots,c_r,u_1,\ldots,u_p,w_1,\ldots,w_q)$ es base de la suma.
>
> **Generación.** Todo $u+w$ se expande en las dos bases anteriores. Al reunir los coeficientes de los $c_i$, queda una combinación de la lista propuesta.
>
> **Independencia.** Supongamos una relación
>
> $$
> \sum_i a_ic_i+\sum_j b_ju_j+\sum_k d_kw_k=0_V.
> $$
>
> El vector $s=\sum_k d_kw_k=-\sum_i a_ic_i-\sum_j b_ju_j$ pertenece tanto a $W$ como a $U$. Por ello está en la intersección y se escribe $s=\sum_i e_ic_i$. Resulta
>
> $$
> \sum_k d_kw_k-\sum_i e_ic_i=0_V.
> $$
>
> Esta relación está escrita en una base de $W$, por lo que todos los $d_k$ y $e_i$ son cero. En la relación inicial queda $\sum_i a_ic_i+\sum_j b_ju_j=0_V$; la independencia de la base de $U$ obliga a que también todos los $a_i,b_j$ sean cero.
>
> La base de la suma tiene $r+p+q$ vectores, mientras $\dim U=r+p$, $\dim W=r+q$ y $\dim(U\cap W)=r$. Por tanto,
>
> $$
> \dim(U+W)=r+p+q=(r+p)+(r+q)-r.\qquad\blacksquare
> $$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Qué afirma la fórmula de Grassmann y bajo qué hipótesis se usa aquí?
===
> [!important] Respuesta
> Para subespacios finito-dimensionales del mismo espacio, $\dim(U+W)=\dim U+\dim W-\dim(U\cap W)$.
```


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
---
> [!note] Pregunta
> ¿Por qué se resta la dimensión de la intersección en Grassmann?
===
> [!important] Respuesta
> Al completar una base de la intersección a bases de ambos subespacios, sus vectores se cuentan dos veces. En la base de la suma aparecen una sola vez.
```

### Dos comprobaciones de dimensión

Para los dos ejes de $\mathbb R^2$, Grassmann da $1+1-0=2$. Si $W=U$ es una recta, da $1+1-1=1$, pues $U+U=U$.

En una suma directa, el término de la intersección es cero: $\dim(U\oplus W)=\dim U+\dim W$.
> [!advertencia] Condiciones de validez: Grassmann
> La definición y el criterio de suma directa siguen teniendo sentido sin finitud; la cuenta escrita con restas de dimensiones se usa aquí sólo en dimensión finita.
## 📚 Fuentes

### Desarrollo académico del programa

[^a24-tpc-suma]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 2. El TPC es demostrar que la suma de dos subespacios es un subespacio. [Aula 24, diap. 2](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=2).
[^a24-tpc-propiedades]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 3. Los siete apartados de las propiedades de la suma forman un solo TPC. [Aula 24, diap. 3](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=3).
[^a24-tpc-equivalencias]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 8. El TPC pide demostrar la equivalencia de los cinco criterios de suma directa. [Aula 24, diap. 8](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=8).
[^a24-tpc-suplementario]: FCUL, *ALGA 2026/27*, Aula 24, diapositiva 12. El TPC es demostrar la construcción de un suplementario por ampliación de una base. [Aula 24, diap. 12](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=12).

[^suma]: Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §3.38 y solución del ejercicio 3.51.21(a), pp. 238–239: suma como subespacio. La descripción por generadores se obtiene de la definición y la propiedad mínima. Aula 24, diapositivas 2–4: definición y cálculo por generadores. [Aula 24, diap. 2](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=2) · [Aula 24, diap. 4](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=4).
[^directa]: Misma fuente, definición 3.39 y proposición 3.40, pp. 53–54: suma directa y equivalencia con intersección trivial. Adaptación de la demostración completa. Aula 24, diapositivas 7–9: unicidad, criterio y definición de suplementarios. [Aula 24, diap. 7](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=7) · [Aula 24, diap. 9](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=9).
[^grassmann]: Misma fuente, solución del ejercicio 3.51.21(c), p. 239: demostración por extensión de una base de la intersección. Se adapta la notación y se explicita cómo se anulan los coeficientes. Aula 24, diapositiva 6: enunciado del teorema de las dimensiones. [Aula 24, diap. 6](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=6).

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera. Trabaja la suma $U+W=\{u+w:u\in U,w\in W\}$, la intersección y la unicidad de la descomposición que caracteriza la suma directa. Pide justificar la equivalencia con $U\cap W=\{0_V\}$ y distinguir suma directa de subespacios suplementarios. Para dimensión finita, recupera la prueba de Grassmann completando una base de la intersección. Usa únicamente los ejemplos incluidos: los ejes, una recta sumada consigo misma y el plano $z=0$ con el eje $z$. Ofrece pistas graduadas y no generes ejercicios nuevos.
