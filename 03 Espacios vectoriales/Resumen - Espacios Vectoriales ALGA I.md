---
title: Espacios vectoriales — Resumen ALGA I
aliases:
  - Resumen espacios vectoriales
tipo:
  - resumen
  - preparatoria
nivel: universitario-introductorio
capa: curricular
fsrs_goal: Distingue subespacios, determina si una lista genera o es independiente, calcula bases y dimensiones y comprueba cuándo dos subespacios son suplementarios.
tags:
  - universidad/alga
  - algebra-lineal
  - espacios-vectoriales
---

# Espacios vectoriales — Resumen de ALGA I

Para saber si $(2,-1,1)$ está en el plano $z=x+y$, basta comprobar que $1=2-1$. Pero si queremos **escribir todos** los vectores del plano, conviene dejar libres $x$ e $y$ y escribir $(x,y,x+y)$. De ahí salen dos vectores a partir de los cuales podemos construir los demás. Esa misma cuenta reaparecerá al buscar una base, resolver un sistema homogéneo y completar el plano hasta obtener todo $\mathbb R^3$.

## Espacios y subespacios · Aulas 17–18

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Los ocho axiomas|Espacio vectorial y axiomas]]

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|espacio vectorial]] tiene una suma de vectores $V\times V\to V$ y un producto por escalares $K\times V\to V$. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Cuerpo de escalares|cuerpo]] $K$ dice qué escalares se pueden usar. En el curso, $K$ es $\mathbb R$ o $\mathbb C$.^[Aula 17, diaps. 13–17.]

| Suma en $V$ | Producto por escalares |
|---|---|
| $u+v=v+u$ | $(\alpha\beta)u=\alpha(\beta u)$ |
| $(u+v)+w=u+(v+w)$ | $\alpha(u+v)=\alpha u+\alpha v$ |
| Existe $0_V$ tal que $u+0_V=u$ para todo $u$ | $(\alpha+\beta)u=\alpha u+\beta u$ |
| Cada $u$ tiene un opuesto $-u$, con $u+(-u)=0_V$ | $1_Ku=u$ |

Estas leyes se aplican con las operaciones que se hayan definido. Si la suma se llama $\oplus$, el neutro se busca resolviendo $u\oplus e=u$ para todo $u$. Con las operaciones usuales, los vectores pueden ser [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Espacios de coordenadas y matrices|tuplas o matrices]], [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas#Polinomios y funciones|polinomios o funciones]], o sucesiones reales. En una matriz se opera entrada a entrada. En una función, la regla se aplica en cada punto de su dominio.^[Aula 17, diaps. 17–21. Para sucesiones, aplica la misma operación punto a punto.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#El escalar cero y el vector cero|Qué se deduce de los axiomas]]

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Cancelación aditiva|cancelación]] consiste en sumar el opuesto del término que aparece a ambos lados. Sirve también para demostrar las dos reglas del cero. Al distribuir $(0_K+0_K)u$ resulta $0_Ku=0_Ku+0_Ku$, de donde $0_Ku=0_V$. Al distribuir $\alpha(0_V+0_V)$ se obtiene de la misma manera $\alpha0_V=0_V$. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Unicidad del vector cero|neutro]] y el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Unicidad del opuesto|opuesto]] son únicos. Por eso, una vez comprobado que $u+(-1_K)u=0_V$, se puede identificar $(-1_K)u$ con $-u$.^[Aula 17, diaps. 9–12. Aula 18, diaps. 2–4.]

> [!recuerda] Cuándo se puede cancelar un escalar
> Si $\alpha u=0_V$ y $\alpha\ne0_K$, multiplicamos por $\alpha^{-1}$ y obtenemos $u=0_V$. Con las dos reglas anteriores queda el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Condición de producto nulo|criterio de producto nulo]].
>
> $$
> \alpha u=0_V\iff\alpha=0_K\ \text{o}\ u=0_V.
> $$
>
> Para cancelar en $\alpha u=\alpha v$ hace falta $\alpha\ne0_K$. Para deducir $\alpha=\beta$ de $\alpha u=\beta u$ hace falta $u\ne0_V$.^[Aula 18, diaps. 2–5.]

Con las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Opuestos y reglas de signo|reglas de signo]], $(-\alpha)u=-(\alpha u)=\alpha(-u)$. Al escribir una resta como suma con el opuesto se obtienen las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Distributividad sobre diferencias|dos distributividades sobre diferencias]].^[Aula 18, diaps. 2–4.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Criterio de subespacio|Qué hace que un subconjunto sea un subespacio]]

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales|subespacio]] $F$ usa el mismo cuerpo y las mismas operaciones que el espacio ambiente $V$. Para comprobar que $F\le V$, basta verificar que $0_V\in F$ y que toda combinación $\alpha u+\beta v$ de dos vectores de $F$ sigue en $F$. Si se comprueba por separado el cierre bajo suma y producto por escalares, se puede empezar con cualquier $u\in F$. Entonces $0_Ku=0_V\in F$.^[Aula 18, diaps. 6–8.]

En el plano $z=x+y$, una combinación de dos soluciones sigue cumpliendo $z-x-y=0$. En el plano $z=x+y+1$, el origen ya falla.

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#La intersección de subespacios es subespacio|intersección]] conserva el cierre porque sus vectores están en ambos subespacios. La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Cuándo la unión de dos subespacios es subespacio|unión]] solo es un subespacio si uno está contenido en el otro. Basta probarlo con los dos ejes de $\mathbb R^2$: $(1,0)$ y $(0,1)$ están en la unión, pero su suma queda fuera.^[Aula 18, diaps. 11–15.]

## Generadores, sistemas y matrices · Aulas 19–21

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|Qué se puede construir con unos vectores]]

En la lista $(v_1,\ldots,v_p)$ pueden repetirse vectores. Su [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#El generado es el menor subespacio que contiene al conjunto|subespacio generado]], también llamado *span*, reúne los resultados de todas las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinaciones lineales]] $\sum_{i=1}^p\alpha_iv_i$. Es el menor subespacio que contiene a los $v_i$: en cuanto un subespacio los contiene, el cierre lo obliga a contener sus combinaciones.^[Aula 19, diaps. 2–11.]

Para nuestro plano, dejamos $x$ e $y$ libres.

$$
\begin{aligned}
F&=\{(x,y,x+y):x,y\in\mathbb R\},\\
(x,y,x+y)&=x(1,0,1)+y(0,1,1),\\
F&=\langle(1,0,1),(0,1,1)\rangle.
\end{aligned}
$$

![Plano z=x+y, con los vectores (1,0,1), (0,1,1) y su suma.](assets/03-plano-generado.svg)

*Variando los dos coeficientes se recorre el plano. La suma de los dos generadores da $(1,1,2)$.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/03-plano-generado.excalidraw|Dibujo editable]].

Si solo se permite una lista finita de generadores, aparece una diferencia entre los [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Generar espacios de polinomios|espacios de polinomios]]. Los monomios $1,x,\ldots,x^d$ generan $\mathbb R_d[x]$. En cambio, dada cualquier lista finita de polinomios, hay un grado $d$ que acota todos sus términos. Las combinaciones de esa lista tampoco pueden producir $x^{d+1}$. Por eso $\mathbb R[x]$ no es finitamente generado.^[Aula 19, diap. 14.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Pertenencia: convertir la pregunta en un sistema|Pertenencia, igualdad y generadores redundantes]]

Para saber si $w$ está en el generado, ponemos los vectores como columnas de $A=[v_1\ \cdots\ v_p]$ y buscamos coeficientes $a$ que satisfagan $Aa=w$. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal y compatibilidad|criterio de compatibilidad]] da

$$
w\in\langle v_1,\ldots,v_p\rangle
\iff Aa=w\text{ tiene solución}
\iff r(A)=r([A\mid w]).
$$

Esta cuenta también permite pasar de una descripción paramétrica a una implícita. Al escalonar $[A\mid w]$ con $w$ simbólico, cada fila sin coeficientes exige que su término independiente sea cero. Esas son las ecuaciones que debe cumplir $w$. En sentido contrario, resolver las ecuaciones homogéneas y agrupar por variables libres devuelve los generadores.^[Aula 19, diaps. 5–6. Aula 20, diaps. 5–7 y 13–14.]

Para [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Igualdad de espacios generados|comparar dos generados]], se comprueba en ambos sentidos si los vectores de una lista se obtienen a partir de la otra. Si un vector es combinación de los restantes, [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|podemos retirarlo]]. También conservan el generado el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|intercambio, el escalado por un número no nulo y la suma de un múltiplo de otro vector]]. Las tres operaciones son reversibles.^[Aula 20, diaps. 2–4.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo, filas y columnas|Tres subespacios asociados a una matriz]]

Una vez fijada $A\in M_{m\times n}(K)$, se pueden hacer tres preguntas distintas.^[Aula 20, diaps. 5–11.]

| Pregunta | Subespacio |
|---|---|
| ¿Qué columnas $x$ resuelven $Ax=0$? | [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo o espacio nulo\|Núcleo]] $N(A)=\{x\in K^n:Ax=0_{K^m}\}$ |
| ¿Qué vectores se obtienen al combinar las filas? | [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio fila\|Espacio fila]] $L(A)\subseteq K^n$ |
| ¿Qué términos independientes $b$ hacen compatible $Ax=b$? | [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio columna\|Espacio columna]] $C(A)\subseteq K^m$ |

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#El conjunto solución de un sistema homogéneo|conjunto solución de un sistema homogéneo]] es un subespacio: contiene el cero y, si $Au=Av=0$, entonces $A(\alpha u+\beta v)=0$. Si $Ax=b$ es compatible y $x_p$ es una solución particular, todas las soluciones tienen la forma $x_p+z$ con $z\in N(A)$. En efecto, dos soluciones de la misma ecuación se restan y dan una solución de la homogénea. Si $b\ne0$, ese conjunto no contiene el origen.^[Aula 20, diaps. 5–10. La traslación se obtiene restando una solución particular.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia e independencia lineal|Cuándo sobra un vector]]

Para comprobar pertenencia igualábamos la combinación al vector que queríamos obtener. Para comprobar [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal|independencia lineal]], la igualamos a cero y preguntamos si hay más de una manera de obtenerlo.^[Aula 21, diaps. 2–10.]

$$
\boxed{(v_1,\ldots,v_p)\text{ independiente}
\iff\left(\sum_{i=1}^{p}\alpha_i v_i=0_V\ \Longrightarrow\ \alpha_1=\cdots=\alpha_p=0_K\right).}
$$

Si algún coeficiente de una relación nula es distinto de cero, se puede despejar su vector como combinación de los demás. En nuestro plano, $(1,1,2)=(1,0,1)+(0,1,1)$ da la relación que hace dependiente a la lista de tres. En una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal al modificar una lista de vectores|lista independiente]], añadir $w$ conserva la independencia exactamente cuando $w$ queda fuera de lo que ya se genera. Quitar vectores de una lista independiente también la conserva. Una lista que contiene el cero es dependiente, y un solo vector no nulo es independiente.

En $K^n$, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Decidir con una matriz|criterio matricial]] consiste en poner los $p$ vectores como columnas. Son independientes si y solo si $Ax=0$ tiene únicamente la solución nula, o, lo que es lo mismo, si hay $p$ pivotes y $r(A)=p$.^[Aula 21, diap. 6.]

## Bases, coordenadas y dimensión · Aulas 21–23

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Existencia y unicidad de las coordenadas|Qué aporta una base]]

Una [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|base]] reúne dos condiciones. Como genera el espacio, todo vector admite una combinación de sus elementos. Como es independiente, dos combinaciones para el mismo vector tienen los mismos coeficientes: al restarlas se obtiene una relación nula. Esa pareja de hechos responde a la pregunta de si unas [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Columna de coordenadas|coordenadas]] existen y si son únicas.^[Aula 21, diaps. 11–16. Aula 22, diaps. 2–5.]

Para $u=(1,0,1)$ y $v=(0,1,1)$, la primera y la segunda componente de $au+bv=0$ dan $a=b=0$. Ya sabemos que $u$ y $v$ generan $F$, así que $B=(u,v)$ es base del plano. El vector $(2,-1,1)$ tiene coordenadas $(2,-1)^T$ en $B$ y $(-1,2)^T$ si escribimos primero $v$.

![El vector (3,1) se escribe como dos veces (1,1) más una vez (1,-1).](assets/04-bases-y-coordenadas.svg)

*En otra base del plano, $C=((1,1),(1,-1))$, las coordenadas de $(3,1)$ son $(2,1)^T$.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/04-bases-y-coordenadas.excalidraw|Dibujo editable]].

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#La base del espacio nulo|base del espacio nulo]] es la lista vacía. Genera $\{0_V\}$ por convenio y, como no hay coeficientes, tampoco hay una relación no trivial. La lista $(0_V)$ genera el mismo espacio y es dependiente.^[Aula 21, diap. 16.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Teorema de Steinitz|Extraer, sustituir y completar]]

- Para [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Extraer una base de generadores|extraer una base]], partimos de una lista generadora finita y retiramos un vector redundante cada vez. Al acabar, los que quedan siguen generando y son independientes.^[Aula 22, diaps. 6–8.]
- Para [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Sustituir un generador|sustituir un generador]] $v_i$ por una combinación $w$ de la lista, el coeficiente de $v_i$ en esa combinación debe ser no nulo para poder despejarlo. Ese despeje conserva el generado.^[Aula 22, diap. 8, TPC.]
- Para [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Completar un sistema linealmente independiente|completar una lista independiente]], incorporamos vectores del espacio que queden fuera del generado actual. En dimensión finita se puede continuar hasta obtener una base.^[Aula 23, 1.ª parte, diaps. 4–5.]

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Teorema de Steinitz|intercambio de Steinitz]] explica por qué hay un límite: si un subespacio admite $q$ generadores, cualquier lista independiente de $p$ vectores en él cumple $p\le q$. Podemos sustituir $p$ de los generadores por los $p$ independientes conservando el generado. Al comparar dos bases, cada una actúa como lista independiente frente a la otra como generadora. Las dos desigualdades obligan a que tengan la misma longitud.^[Aula 22, diaps. 9–14.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Definición de dimensión|Qué se puede decidir contando]]

La [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#La dimensión está bien definida|dimensión]] es el número de vectores de una base. Sobre $K$, las dimensiones de $K^n$, de los polinomios de grado a lo sumo $d$ y de $M_{m\times n}(K)$ son $n$, $d+1$ y $mn$, respectivamente. Al mirar $\mathbb C$ sobre $\mathbb C$ basta la base $(1)$. Al mirarlo sobre $\mathbb R$, la escritura $a+bi$ requiere la base $(1,i)$.^[Aula 19, diap. 13. Aula 21, diaps. 14–15. Aula 22, diaps. 15–16.]

Si $\dim_K V=n$, las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Cuántos vectores hacen falta|cotas de independencia y generación]] dan tres lecturas.^[Aula 22, diaps. 17–18. Aula 23, 1.ª parte, diap. 2, TPC.]

| Número de vectores | Qué permite concluir |
|---|---|
| $p<n$ | La lista no genera todo $V$. |
| $p>n$ | La lista es dependiente. |
| $p=n$ | La lista es base si es independiente, o si genera $V$. Cualquiera de las dos condiciones basta. |

Las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Independencia al transformar un sistema de vectores|transformaciones elementales de una lista]] conservan su independencia: mantienen el generado y el número de vectores. Si la lista original era una base de su generado, la transformada sigue generándolo con el número justo de vectores. Aplicar las operaciones en sentido inverso da la otra implicación. Además, si $F\le V$ y $V$ tiene dimensión finita, una base de $F$ sigue siendo independiente en $V$. De ahí sale la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Relación entre dimensión e inclusión|desigualdad]] $\dim_K F\le\dim_K V$, con igualdad exactamente cuando $F=V$.^[Aula 23, 1.ª parte, diaps. 3 y 6–7. La prueba de dimensión e inclusión es TPC.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz#Cálculo de bases mediante eliminación de Gauss|Cómo sacar bases de una matriz]]

Sea $R$ una forma escalonada de $A$ obtenida por filas. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Operaciones elementales y conservación de espacios|La reducción por filas]] conserva el núcleo y el espacio fila. Puede mover el espacio columna, aunque conserva las relaciones de dependencia entre sus columnas. Para calcular una base, la matriz que hay que mirar depende del espacio.^[Aula 23, 2.ª parte, diaps. 3–10 y 14.]

| Espacio | Qué vectores tomar |
|---|---|
| $L(A)$ | [Filas no nulas](08%20Bases%20y%20rango%20de%20los%20espacios%20asociados%20a%20una%20matriz.md#Filas%20no%20nulas%20de%20una%20matriz%20escalonada) de $R$. |
| $C(A)$ | Columnas de **$A$** en las posiciones de los pivotes de $R$. |
| $N(A)$ | [Una solución por variable libre](08%20Bases%20y%20rango%20de%20los%20espacios%20asociados%20a%20una%20matriz.md#C%C3%B3mo%20obtener%20una%20base%20del%20n%C3%BAcleo): esa variable a $1$, las demás libres a $0$, y las pivote se calculan. |

> [!recuerda] Las dimensiones salen del mismo recuento
> Si $A$ tiene $n$ columnas y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz#Igualdad entre las dimensiones del espacio fila y columna|rango]] $r(A)$, entonces
>
> $$
> \dim L(A)=\dim C(A)=r(A)=r(A^T),
> \qquad
> \dim N(A)=n-r(A).
> $$
>
> El primer recuento es el de los pivotes. El segundo es el de las incógnitas libres.^[Aula 23, 2.ª parte, diaps. 3–4 y 14.]

En el plano del ejemplo, tomemos las columnas $u$, $v$ y $2u+v$. La tercera fila de $A$ es la suma de las dos primeras.

$$
A=\begin{pmatrix}
1&0&2\\
0&1&1\\
1&1&3
\end{pmatrix}
\longrightarrow
R=\begin{pmatrix}
1&0&2\\
0&1&1\\
0&0&0
\end{pmatrix}.
$$

En $R$ vemos dos pivotes, pero para obtener una base de $C(A)=F$ volvemos a las columnas $u,v$ de $A$. Las dos primeras filas de $R$ dan una base de $L(A)$. Si en $Rx=0$ damos el valor $1$ a la incógnita libre $x_3$, salen $x_1=-2$ y $x_2=-1$. Así obtenemos la base $((-2,-1,1))$ de $N(A)$.

Las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Bases y rango de los espacios asociados a una matriz#Multiplicación por una matriz elemental a la derecha|operaciones elementales por columnas]] actúan como $A\mapsto AE$, con $E$ elemental. Conservan $C(A)$ por el mismo motivo por el que las operaciones por filas conservan $L(A)$: cada generador nuevo se obtiene de los antiguos y la operación se puede deshacer.^[Aula 20, diap. 11. Aula 23, 2.ª parte, diap. 15, TPC.]

## Suma, suma directa y suplementarios · Aula 24

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Suma de subespacios|Qué se obtiene al sumar dos subespacios]]

En la intersección se buscan vectores que pertenezcan a ambos espacios. En la [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La suma repara el fallo|suma]] se elige un vector de cada uno y se los suma.

$$
F+G=\{f+g:f\in F,\ g\in G\}.
$$

Como $F$ y $G$ contienen el cero, la suma contiene a los dos. Es el menor subespacio que los contiene y se obtiene [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Sistema generador de una suma de subespacios|reuniendo sus generadores]]. La suma es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Propiedades de la suma|conmutativa y asociativa]]. Si $F\subseteq G$, se tiene $F+G=G$. En particular, $F+F=F$, $F+\{0_V\}=F$ y $F+V=V$.^[Aula 24, diaps. 2–4. La prueba de cierre y las propiedades se asignan como TPC.]

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Dimensión de una suma|Por qué se resta la intersección]]

Al contar por separado los vectores de una base de $F$ y los de una base de $G$, las direcciones compartidas se pueden contar dos veces. Para ver cuántas son, partimos de una base de $F\cap G$ y la completamos en cada subespacio. Para una base de $F+G$ basta llevar la parte común una vez y añadir lo que se incorporó en cada lado. Así se obtiene la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Fórmula de Grassmann|fórmula de Grassmann]] para subespacios de dimensión finita.^[Aula 24, diaps. 5–6.]

$$
\boxed{\dim(F+G)=\dim F+\dim G-\dim(F\cap G).}
$$

Nuestro plano $F$ y el plano horizontal $G=\{z=0\}$ se cortan en la recta $x+y=0$, $z=0$. Por tanto, su suma tiene dimensión $2+2-1=3$ y es todo $\mathbb R^3$.

### [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Suma directa|Cuándo la descomposición es única]]

Si $f+g=f'+g'$ con $f,f'\in F$ y $g,g'\in G$, entonces $f-f'=g'-g\in F\cap G$. Cuando la intersección es nula, las dos descomposiciones coinciden. Si hay un vector común $h\ne0_V$, se puede sumar $h$ a un sumando y restarlo del otro. Por eso la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Intersección trivial y unicidad|suma directa]] se escribe

$$
F+G\text{ es directa}\iff F\cap G=\{0_V\}.
$$

En dimensión finita, esto equivale a que la intersección tenga dimensión cero, a que las dimensiones de $F$ y $G$ sumen la de $F+G$ y a que la concatenación de sus bases sea una base de $F+G$.^[Aula 24, diaps. 7–8. Las cinco equivalencias se asignan como TPC.]

Para ser [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Subespacios suplementarios|suplementarios en]] $V$ hace falta, además, que $F+G=V$. Los dos planos anteriores cubren $\mathbb R^3$, pero comparten una recta. El eje vertical $H=\langle(0,0,1)\rangle$ sí es suplementario de $F$: la descomposición viene dada por

$$
(x,y,z)=\underbrace{(x,y,x+y)}_{\in F}+\underbrace{(0,0,z-x-y)}_{\in H}.
$$

En general, para [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Sumas de subespacios y suma directa#Construir un suplementario|construir un suplementario]] se completa una base de $F$ hasta una base de $V$. Los vectores añadidos generan el suplementario. Distintas elecciones pueden dar suplementarios distintos.^[Aula 24, diaps. 9–16. La construcción mediante completamiento se asigna como TPC en la diap. 12.]

## Ejercicios del boletín

- [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/01 Axiomas y subespacios — ejercicios 59–65|59–65]]. Operaciones, axiomas y criterio de subespacio.
- [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/02 Combinaciones lineales y espacio generado — ejercicios 66–77|66–77]]. Pertenencia, comparación de generados y paso a ecuaciones.
- [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/03 Independencia, bases y coordenadas — ejercicios 78–88|78–88]]. Independencia, extracción de bases y coordenadas.
- [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/04 Dimensión, intersección y suma — ejercicios 89–90|89–90]]. Dimensión con parámetro, suma e intersección.

## 📚 Fuentes

Mário Branco, FCUL, *Álgebra Linear e Geometria Analítica*, 2026/27. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/00 Índice de ejercicios|índice de ejercicios 59–90]] remite al boletín de la asignatura.

- **Aula 17.** [Espaços vetoriais](../course-docs/Aula%2017%20-%20Espa%C3%A7os%20vetoriais.pdf#page=15).
- **Aula 18.** [Subespaços vetoriais](../course-docs/Aula%2018%20-%20Subespa%C3%A7os%20vetoriais.pdf#page=2).
- **Aula 19.** [Combinações lineares](../course-docs/Aula%2019%20-%20Combina%C3%A7ao%20linear.pdf#page=2).
- **Aula 20.** [Subespaços de $K^n$](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=2).
- **Aula 21.** [Independência linear e base](../course-docs/Aula%2021%20-%20Independencia%20Linear%20y%20Bases.pdf#page=2).
- **Aula 22.** [Base e dimensão](../course-docs/Aula%2022%20-%20Bases%20e%20dimens%C3%A3o.pdf#page=2).
- **Aula 23, 1.ª parte.** [Base e dimensão](../course-docs/ALGA-2026-27-AulasTeo-slides-Aula23-BasesDim_1parte-impressao.pdf#page=2). El pie del PDF conserva la numeración del Aula 22.
- **Aula 23, 2.ª parte.** [Subespaços de $K^n$](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=2).
- **Aula 24.** [Soma de subespaços](../course-docs/Aula%2024%20-%20Soma%20de%20subespac%CC%A7os.pdf#page=2).
