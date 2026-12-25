---
titulo: "La versión homológica del teorema de Cauchy"
curso: "Variable compleja"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La versión homológica del teorema de Cauchy

*El teorema de Cauchy del capítulo 6 y la fórmula del capítulo 7 valen en un disco. Pero las singularidades viven en regiones con agujeros, y ahí un camino cerrado puede dar vueltas alrededor de un agujero y la integral ya no se anula. Este capítulo cambia la condición: en lugar de exigirle a la región que no tenga agujeros, se le exige al camino que no dé vueltas alrededor de ninguno. Con cadenas y ciclos (caminos sumados con coeficientes enteros) se define cuándo un ciclo es homólogo a cero (homologous to zero), se prueba que la integral de una función holomorfa sobre él es cero y que la fórmula integral de Cauchy vale con el índice como multiplicador. La demostración completa es la de Dixon, que usa integrales con un parámetro y el teorema de Liouville. Al final, en las regiones simplemente conexas, toda holomorfa tiene primitiva y, si no se anula, logaritmo y raíces. El hilo es 1/(z(z − 2)), con agujeros en 0 y en 2, cuya integral solo depende de cuántas vueltas da el ciclo alrededor de cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) probó el teorema de Cauchy en un disco (la integral de una holomorfa sobre un camino cerrado del disco vale cero) y definió el **índice** $n(\gamma,a)=\frac1{2\pi i}\oint_\gamma\frac{dz}{z-a}$, un entero que no cambia dentro de cada componente conexa del complemento de $\gamma^*$ y vale $0$ en la no acotada. El [capítulo 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) agregó la fórmula integral de Cauchy en un disco, las derivadas, el desarrollo de Taylor y el teorema de Liouville. Todo eso ocurre en discos. Pero las singularidades de las funciones reales de interés (polos, ramas) dejan **agujeros**, y en una región con agujeros un camino cerrado puede rodearlos: la integral de $1/z$ sobre una circunferencia vale $2\pi i$ aunque $1/z$ sea holomorfa en todo el plano perforado.

¿Qué condición sobre el camino, y no sobre la región, garantiza que $\int_\gamma f\,dz=0$ para **toda** $f$ holomorfa en $\Omega$? Que el camino no dé vueltas alrededor de ningún punto que quede fuera de $\Omega$. El coloreado de dominio sigue como hilo ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio)): el tono es el argumento de la función, el brillo en anillos es su módulo, un cero de orden $n$ da $n$ vueltas antihorarias de los colores y un polo, $n$ vueltas horarias.

*Diagrama: **El hilo del capítulo.** Coloreado de dominio de $1/(z(z-2))$ en $[-1{,}6;3{,}6]\times[-1{,}9;1{,}9]$: dos polos, en $0$ y en $2$, donde los colores giran en sentido horario. Tres ciclos antihorarios (una circunferencia alrededor de $0$, una alrededor de $2$ y una que rodea a los dos) con sus índices $n_0$ y $n_2$ y el valor de la integral: $-\pi i$, $+\pi i$ y $0$. El valor es $\pi i\,(n_2-n_0)$: solo cuentan las vueltas alrededor de cada agujero.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-1))

## Cadenas y ciclos, e integración sobre ellos

> **Imagínalo así.** Una libreta de viajes: cada línea dice «recorrí este camino tantas veces». Hacerlo al revés se anota con signo menos, y dos líneas del mismo camino se suman. La integral mira solo el saldo de la libreta, no el orden de las líneas ni cómo se parametrizó cada viaje. Un **ciclo** es una libreta donde cada viaje vuelve al punto de partida.

Se empieza con un camino cerrado y la función del hilo. Sus fracciones simples ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) son $\frac1{z(z-2)}=\frac12\bigl(\frac1{z-2}-\frac1z\bigr)$, y bastan para calcular su integral con solo la definición del índice.

**Observación 8.1** (La galería). $\dfrac1{z(z-2)}$ es la pieza de este capítulo (aparecía en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) como función de un laboratorio): polos simples en $0$ y $2$, con «residuos» (*residues*) $-\tfrac12$ y $\tfrac12$, los coeficientes de las fracciones simples, holomorfa en $\Omega=\mathbb C\setminus\{0,2\}$. Vuelve en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) y en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html).

**Proposición 8.2** (la integral del hilo). Sea $\gamma$ un camino cerrado en $\mathbb C\setminus\{0,2\}$ y $n_0=n(\gamma,0)$, $n_2=n(\gamma,2)$. Entonces

$$
\oint_\gamma\frac{dz}{z(z-2)}=\pi i\,(n_2-n_0) .\tag{8.1}
$$

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-hilo).** Por las fracciones simples, la integral es $\frac12\oint_\gamma\frac{dz}{z-2}-\frac12\oint_\gamma\frac{dz}{z}$, y por la definición del índice, $\oint_\gamma\frac{dz}{z-a}=2\pi i\,n(\gamma,a)$. Queda $\frac12\,2\pi i\,n_2-\frac12\,2\pi i\,n_0$. $\blacksquare$

∎

Con la circunferencia $\lvert z\rvert=1$ (antihoraria) los índices son $(n_0,n_2)=(1,0)$ y la integral vale $-\pi i=-3{,}141593\,i$; con $\lvert z-2\rvert=1$, $(0,1)$ y $+3{,}141593\,i$; con $\lvert z-1\rvert=3$, que rodea a los dos, $(1,1)$ y $0$. En el laboratorio se dibuja un ciclo cualquiera.

> **Laboratorio interactivo: Dibuja un ciclo en una región con agujeros y mira el índice de cada agujero decidir si la integral se anula**
>
> Elige una función y un ciclo (una circunferencia, dos vueltas, un ocho o un conmutador), arrástralo, cambia su tamaño o dibuja el tuyo a mano. Junto a cada cruz, que es un agujero de $\Omega=\mathbb C\setminus\{0,2\}$, aparece el índice del ciclo. La lectura compara la integral numérica con lo que predicen los índices, y avisa si el ciclo es homólogo a cero (índice $0$ en los dos agujeros). Arranca con $\lvert z\rvert=1$ y $1/(z(z-2))$: $n_0=1$, $n_2=0$ y la integral vale $-\pi i=-3{,}141593\,i$. Pasa a $e^z$: vale $0$ para todo ciclo. Con $1/(z(z-2))$ agranda la circunferencia hasta rodear a los dos agujeros y mira qué le pasa a la integral.
>
> Arrastra el ciclo con el ratón o el dedo, o usa los deslizadores; con «Dibujar» traza uno a mano (se cierra solo al soltar). Los números junto a las cruces son los índices n₀ y n₂. Colores del fondo: tono = argumento, anillos de brillo = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-1

*Diagrama: **Seis ciclos y su integral.** Circunferencia en $0$ $(1,0)$: $-\pi i$. Circunferencia en $2$ $(0,1)$: $+\pi i$. Circunferencia que rodea a los dos $(1,1)$: $0$. Dos vueltas en $0$ $(2,0)$: $-2\pi i$. Ocho, con una vuelta antihoraria en $0$ y una horaria en $2$, $(1,-1)$: $-2\pi i$. Conmutador $(0,0)$: $0$. En cada caso, $\pi i(n_2-n_0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-2))

Un solo camino cerrado no alcanza. El ocho se recorre en una sola pieza, pero sus índices son $+1$ y $-1$: hay que poder sumar caminos con coeficientes enteros.

**Definición 8.3** (cadena y ciclo). Sea $\Omega$ abierto. Una **cadena** (*chain*) en $\Omega$ es una suma formal $\Gamma=n_1\gamma_1+\dots+n_m\gamma_m$ de caminos $\gamma_k$ en $\Omega$ (como en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html): continuos y $C^1$ a trozos), con $n_k\in\mathbb Z$. Su **traza** es $\Gamma^*=\bigcup\gamma_k^*$, y para $f$ continua en $\Gamma^*$,

$$
\int_\Gamma f\,dz=\sum_{k=1}^mn_k\int_{\gamma_k}f\,dz .\tag{8.2}
$$

Dos cadenas son **iguales** si dan la misma integral para toda $f$ continua en un abierto que contenga las dos trazas. Un **ciclo** (*cycle*) es una cadena que es suma de caminos cerrados. Para $a\notin\Gamma^*$ el índice de un ciclo es $n(\Gamma,a)=\sum n_k\,n(\gamma_k,a)=\frac1{2\pi i}\int_\Gamma\frac{dz}{z-a}$.

Con esa igualdad las propiedades de la integral del cap. 6 son álgebra: $-\gamma$ es $\gamma$ recorrido al revés; si $\gamma$ se parte en dos tramos, $\gamma=\gamma_1+\gamma_2$; y reparametrizar no cambia la cadena. La integral y el índice son lineales en la cadena: $n(\Gamma+\Gamma',a)=n(\Gamma,a)+n(\Gamma',a)$ y $n(-\Gamma,a)=-n(\Gamma,a)$. El índice de un ciclo sigue siendo un entero, por serlo el de cada camino cerrado.

El ejemplo que más se usa es el de cortar un rectángulo. Si $R=[a,b]\times[c,d]$ y $\partial R$ es su borde recorrido en sentido antihorario (los cuatro lados, como en la demostración de Goursat del cap. 6), se corta con la recta vertical $x=t$, $a<t<b$, en $R_1=[a,t]\times[c,d]$ y $R_2=[t,b]\times[c,d]$.

**Lema 8.4** (los lados comunes se cancelan). Con ese corte, $\partial R_1+\partial R_2=\partial R$ como cadenas.

**Demostración · [Lema 8.4](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-rectangulos).** El lado de abajo de $R$ es la suma de los de abajo de $R_1$ y $R_2$ (propiedad de partir un camino), y lo mismo el de arriba; el lado izquierdo de $R$ es el de $R_1$ y el derecho el de $R_2$. Queda el lado $x=t$: en $\partial R_1$ se recorre hacia arriba, y en $\partial R_2$, hacia abajo. Como $\int_{\gamma^-}f\,dz=-\int_\gamma f\,dz$, las dos integrales se cancelan para toda $f$ continua. $\blacksquare$

∎

Es la cancelación de aristas con que el cap. 6 dividió un rectángulo en cuatro para Goursat. No usa que $f$ sea holomorfa: es la cadena la que se simplifica, no la función.

*Diagrama: **Sumar cadenas.** El rectángulo $R=[-1,3]\times[-1,1]$ cortado por $x=1$ en $R_1$ (azul) y $R_2$ (verde), ambos antihorarios; el lado común, en naranja, se recorre hacia arriba en uno y hacia abajo en el otro. A la derecha, la tabla de coeficientes de las siete aristas: el lado común queda con $+1-1=0$ y la suma es $\partial R$. Con $1/(z(z-2))$ las integrales son $-\pi i$ y $+\pi i$, con suma $0=\oint_{\partial R}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-3))

> **Laboratorio interactivo: Suma y resta caminos como si fueran números: una cadena que se cancela con otra**
>
> Mueve la recta vertical que parte el rectángulo $R=[-1,3]\times[-1,1]$ en $R_1$ y $R_2$ (arrastrándola o con el deslizador). La tabla muestra el coeficiente de cada una de las siete aristas en $\partial R_1$, en $\partial R_2$ y en la suma; la lectura compara $\oint_{\partial R_1}f+\oint_{\partial R_2}f$ con $\oint_{\partial R}f$. Arranca con $t=1$, $f=1/(z(z-2))$: $-\pi i$ y $+\pi i$ suman $0$. Elige $\bar z$ (no holomorfa) y mira que la suma sigue siendo el borde de $R$ ($16i$, el doble del área por $i$). Después cambia a $R_1-R_2$ y mira el lado común duplicarse en lugar de cancelarse.
>
> Arrastra la recta vertical (o usa el deslizador). El lado común aparece dos veces, una en cada rectángulo y con sentidos contrarios; cuando se suman los dos rectángulos, esas dos aristas se cancelan y queda el borde de R. Con «R₁ − R₂» no se cancelan: se duplican.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-2

## Ciclos homólogos a cero

> **Imagínalo así.** Dos recorridos de una ciudad con dos plazas en obras son «el mismo» si cada uno da el mismo número de vueltas netas a cada plaza, sin importar las calles que usó. La **homología** (*homology*) es esa contabilidad por agujeros.

**Definición 8.5** (ciclo homólogo a cero). Sea $\Omega\subset\mathbb C$ abierto y $\Gamma$ un ciclo en $\Omega$. Se dice que $\Gamma$ es **homólogo a cero** (*homologous to zero*) en $\Omega$, y se escribe $\Gamma\sim0$, si

$$
n(\Gamma,a)=0\qquad\text{para todo }a\in\mathbb C\setminus\Omega .\tag{8.3}
$$

Dos ciclos $\Gamma_0,\Gamma_1$ son **homólogos** si $\Gamma_0-\Gamma_1\sim0$, es decir, si tienen el mismo índice en cada punto fuera de $\Omega$.

Por la linealidad del índice, la homología es una relación de equivalencia compatible con sumas y múltiplos. Si $\Omega=\mathbb C$ la condición no pide nada y todo ciclo es homólogo a cero. En la región del hilo, $\Omega=\mathbb C\setminus\{0,2\}$, el complemento es $\{0,2\}$, y un ciclo es homólogo a cero si y solo si $n_0=n_2=0$; dos ciclos son homólogos si y solo si tienen los mismos $(n_0,n_2)$.

El caso que el cap. 6 ya cubría es el de un disco.

**Proposición 8.6** (en un disco todo ciclo es homólogo a cero). Si $\Omega=D(c,r)$ y $\Gamma$ es un ciclo en $\Omega$, entonces $\Gamma\sim0$.

**Demostración · [Proposición 8.6](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-disco).** Sea $a\notin\Omega$. El conjunto $\mathbb C\setminus D(c,r)$ es conexo, no acotado y no toca a $\Gamma^*\subset\Omega$, así que está contenido en una sola componente conexa de $\mathbb C\setminus\Gamma^*$, y esa es la no acotada. Por el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) el índice de cada camino cerrado es constante en esa componente y vale $0$ ahí; sumando sobre los caminos de $\Gamma$, $n(\Gamma,a)=0$. $\blacksquare$

∎

En una región con agujeros hay ciclos que sí rodean. Uno interesante es el **conmutador** (*commutator*): partiendo del punto $1$, se recorre un lazo $a$ alrededor de $0$ (la circunferencia $\lvert z\rvert=1$), un lazo $b$ alrededor de $2$ ($\lvert z-2\rvert=1$), luego $a$ al revés y $b$ al revés (por circunferencias de radio $0{,}8$ para que se vean los cuatro trazos, unidas por segmentos que se recorren ida y vuelta y se cancelan). Como cadena es $a+b-a'-b'$, y por la linealidad $n_0=1-1=0$ y $n_2=1-1=0$. Es un ciclo homólogo a cero. Y, sin embargo, no se puede encoger a un punto sin pasar por $0$ o por $2$: el orden en que se recorren los lazos importa para la forma del camino y es invisible para el índice.

*Diagrama: **Homólogo a cero no es lo mismo que contráctil.** A la izquierda, el conmutador $a\,b\,a^{-1}b^{-1}$ con base en $1$: cada agujero queda rodeado una vez en cada sentido, índices $(0,0)$ e integral $0$. A la derecha, un ocho, con índices $(1,-1)$ e integral $-2\pi i$: no es homólogo a cero. Abajo, la regla: homotópico a cero implica homólogo a cero, pero no al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-4))

Si un camino cerrado se deforma de forma continua dentro de $\Omega$ hasta un punto (es **homotópico** (*homotopic*) a cero), es homólogo a cero: para $a\notin\Omega$ el índice del camino deformado varía de forma continua con la deformación (por la estimación ML (*ML estimate*, del cap. 6: la integral no pasa de máximo por longitud)) y es entero, luego es constante, y vale $0$ al final. La recíproca es falsa, como muestra el conmutador (ver *Para investigar*). El teorema de este capítulo pide lo débil, la homología, y por eso es más fuerte.

> **Laboratorio interactivo: Deforma dos ciclos en una región con agujeros y mira si son homólogos comparando sus índices en cada agujero**
>
> Dos ciclos, A (azul) y B (verde), con forma a elegir (circunferencia, dos vueltas, ocho, conmutador), tamaño y posición. Arrastra el punto de cada ciclo o usa los deslizadores. La tabla da los índices de A, de B y de $A-B$ en $0$ y en $2$, y la integral de la función elegida sobre cada uno. Arranca con A $=\lvert z\rvert=1$ y B, una circunferencia de radio $0{,}7$ centrada en $-0{,}3+0{,}2i$: los dos tienen índices $(1,0)$, son homólogos y la integral de $1/(z(z-2))$ vale $-3{,}141593\,i$ sobre ambos. Cambia B a un ocho y mira cómo dejan de ser homólogos y la diferencia deja de ser $0$. Prueba el conmutador contra una circunferencia pequeña alrededor de $1$.
>
> Arrastra el punto de cada ciclo para trasladarlo, o usa los deslizadores para cambiar tamaño y posición. Dos ciclos son homólogos en Ω = ℂ∖{0, 2} cuando tienen el mismo índice en 0 y en 2; entonces las integrales de toda función holomorfa en Ω coinciden.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-3

## Funciones analíticas definidas por integrales con un parámetro

> **Imagínalo así.** Un micrófono en cada punto $w$ de un camino emite una señal $\varphi(w)$, y el oyente en $z$ recibe cada señal atenuada por la distancia compleja $1/(w-z)$. Mientras el oyente no esté sobre el camino, un pequeño paso suyo cambia el total de forma suave. Si cruza el camino, algo salta.

La demostración de Dixon necesita fabricar funciones holomorfas con una integral. El resultado es el siguiente.

**Teorema 8.7** (integrales con un parámetro). Sea $\gamma:[a,b]\to\mathbb C$ un camino, $U\subset\mathbb C$ abierto y $\varphi:U\times\gamma^*\to\mathbb C$ continua, tal que para cada $w\in\gamma^*$ la función $z\mapsto\varphi(z,w)$ es holomorfa en $U$. Entonces

$$
F(z)=\int_\gamma\varphi(z,w)\,dw\tag{8.4}
$$

es holomorfa en $U$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-parametro).** *$F$ es continua.* Sea $z_0\in U$ y $\overline D(z_0,\rho)\subset U$. Como $\varphi$ es continua en el compacto $\overline D(z_0,\rho)\times\gamma^*$, es uniformemente continua: dado $\varepsilon>0$ hay $\delta\in(0,\rho)$ con $\lvert\varphi(z,w)-\varphi(z_0,w)\rvert<\varepsilon$ para todo $w\in\gamma^*$ si $\lvert z-z_0\rvert<\delta$. Por la estimación ML (cap. 6), $\lvert F(z)-F(z_0)\rvert\le\varepsilon\,L(\gamma)$.

*Morera.* Sea $T$ un triángulo cerrado dentro de $D(z_0,\rho)$. Parametrizando $\partial T$ por $s\in[0,3]$ (tres tramos) y $\gamma$ por $t\in[a,b]$, el integrando $\varphi(\sigma(s),\gamma(t))\sigma'(s)\gamma'(t)$ es continuo a trozos sobre el rectángulo de parámetros, así que se puede cambiar el orden de integración (Fubini para integrales de funciones continuas a trozos sobre rectángulos compactos):

$$
\oint_{\partial T}F(z)\,dz=\int_\gamma\Bigl(\oint_{\partial T}\varphi(z,w)\,dz\Bigr)dw=0 ,
$$

porque para cada $w$ la función $\varphi(\cdot,w)$ es holomorfa en el disco y el teorema de Cauchy en un disco ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) da $0$ en el paréntesis. Por el teorema de Morera del cap. 6, $F$ es holomorfa en $D(z_0,\rho)$. $\blacksquare$

∎

El caso que más se usa es el de $\varphi(z,w)=g(w)/(w-z)$, que es holomorfa en $z$ fuera de $w$.

**Corolario 8.8** (la integral de tipo Cauchy). Sea $\gamma$ un camino y $g$ continua en $\gamma^*$. Entonces

$$
F(z)=\int_\gamma\frac{g(w)}{w-z}\,dw\tag{8.5}
$$

es holomorfa en $\mathbb C\setminus\gamma^*$, y $F^{(k)}(z)=k!\int_\gamma\frac{g(w)}{(w-z)^{k+1}}\,dw$ para todo $k\ge0$.

**Demostración · [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo).** $\varphi(z,w)=g(w)/(w-z)$ es continua en $(\mathbb C\setminus\gamma^*)\times\gamma^*$ y holomorfa en $z$, y el teorema da la holomorfía. Para las derivadas, sea $z\notin\gamma^*$, $\delta=\operatorname{dist}(z,\gamma^*)$ y $\lvert h\rvert<\delta/2$. Con $x=w-z$ se verifica $x^{-k}-(x-h)^{-k}=-h\,k\int_0^1(x-sh)^{-k-1}ds$, de modo que $\frac{(x-h)^{-k}-x^{-k}}{h}\to kx^{-k-1}$ cuando $h\to0$, uniformemente en $w\in\gamma^*$ (allí $\lvert x\rvert\ge\delta$ y $\lvert x-sh\rvert\ge\delta/2$). Como $g$ está acotada en $\gamma^*$, se puede pasar al límite bajo la integral en $\frac{G_k(z+h)-G_k(z)}{h}$ con $G_k(z)=\int_\gamma g(w)(w-z)^{-k}dw$ y queda $G_k'=k\,G_{k+1}$. Por inducción, $F=G_1$ y $F^{(k)}=k!\,G_{k+1}$. $\blacksquare$

∎

Es la integral de la fórmula de Cauchy, pero con $g$ cualquiera, no los valores de una holomorfa. El ejemplo más claro tiene respuesta cerrada.

**Ejemplo 8.9** (un segmento con densidad constante). Sea $\gamma=[-1,1]$ y $g=\varphi=1$. Entonces $F(z)=\int_{-1}^1\frac{dw}{w-z}=\operatorname{Log}\frac{z-1}{z+1}$ para $z\notin[-1,1]$. En efecto, el cociente $q(z)=\frac{z-1}{z+1}$ es real $\le0$ solo si $z\in(-1,1]$, así que $\operatorname{Log}q$ es holomorfa en $\mathbb C\setminus[-1,1]$ con derivada $q'/q=\frac1{z-1}-\frac1{z+1}$, que es $\int_{-1}^1\frac{dw}{(w-z)^2}$ (el corolario con $k=1$); las dos funciones difieren en una constante y ambas tienden a $0$ en el infinito. Por ejemplo, $F(i)=\operatorname{Log}i=\tfrac{\pi}2i=1{,}570796\,i$.

En un punto $x\in(-1,1)$, acercándose por arriba, $q$ tiende al eje real negativo con parte imaginaria positiva y $\operatorname{Arg}q\to\pi$; por abajo, $\to-\pi$. Entonces $F(x+i0)-F(x-i0)=2\pi i=2\pi i\,\varphi(x)$: $F$ es holomorfa a cada lado del camino, pero **salta** al cruzarlo, y el salto es $2\pi i$ por la densidad. Con $\varphi(w)=w$ el mismo cálculo da $F(z)=2+z\operatorname{Log}\frac{z-1}{z+1}$, con salto $2\pi ix$ y $F(i)=2-\tfrac\pi2=0{,}429204$ (ejercicio 5).

*Diagrama: **La integral con parámetro y su salto.** A la izquierda, el coloreado de dominio de $F(z)=\operatorname{Log}\frac{z-1}{z+1}$: holomorfa fuera del segmento $[-1,1]$ (colores suaves), con un salto de color a lo largo de él, donde el argumento de $F$ pasa de cerca de $\pi$ (arriba) a cerca de $-\pi$ (abajo). A la derecha, $\operatorname{Im}F(iy)$: $\pi-2\arctan y$ para $y>0$ y $-\pi-2\arctan y$ para $y<0$; el salto en $y=0$ es $2\pi$, y en $y=1$ vale $\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-5))

> **Laboratorio interactivo: Mueve z y mira la función ∫ φ(w)/(w − z) dw definida a cada lado del camino, con su salto al cruzarlo**
>
> Elige el camino (el segmento $[-1,1]$ o la circunferencia $\lvert w\rvert=1$) y la densidad $\varphi$, y arrastra $z$. El coloreado es el de $F$. La lectura da $F(z)$, la derivada medida en cuatro direcciones (se parecen: $F$ es holomorfa a cada lado) y el valor de $F$ justo a ambos lados del camino, con su diferencia comparada con $2\pi i\,\varphi$. Arranca en el segmento con $\varphi=1$ y $z=i$, donde $F(i)=\tfrac\pi2i=1{,}570796\,i$. Con la circunferencia verás que dentro vale la parte analítica de $\varphi$ y fuera, su parte con potencias negativas.
>
> Arrastra z (o usa los deslizadores) y cruza el camino: a cada lado F es holomorfa, y al cruzarlo salta exactamente 2πi·φ. Colores: tono = argumento de F, anillos = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-4

Falta una propiedad más de funciones con parámetro, que sale de la definición de derivada: el cociente incremental de una holomorfa.

**Lema 8.10** (el cociente incremental es continuo y holomorfo). Sea $f$ holomorfa en un abierto $\Omega$. Se define $g:\Omega\times\Omega\to\mathbb C$ por $g(z,w)=\dfrac{f(w)-f(z)}{w-z}$ si $z\ne w$ y $g(z,z)=f'(z)$. Entonces $g$ es continua en $\Omega\times\Omega$, y para cada $w$, $z\mapsto g(z,w)$ es holomorfa en $\Omega$.

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cociente).** *Holomorfa en $z$.* En $\Omega\setminus\{w\}$ es un cociente de holomorfas con denominador no nulo. Cerca de $w$, $f(z)=\sum_{n\ge0}a_n(z-w)^n$ en un disco $D(w,r)\subset\Omega$ ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), y entonces $g(z,w)=\sum_{n\ge1}a_n(z-w)^{n-1}$ en ese disco (incluido $z=w$, donde da $a_1=f'(w)$): una serie de potencias, holomorfa.

*Continua.* Fuera de la diagonal es evidente. En un punto $(a,a)$ sea $D(a,r)\subset\Omega$. Para $z,w\in D(a,r)$ el segmento que los une está en el disco, y $\frac d{dt}f\bigl(w+t(z-w)\bigr)=f'\bigl(w+t(z-w)\bigr)(z-w)$ da, para todo par (también $z=w$),

$$
g(z,w)=\int_0^1f'\bigl(w+t(z-w)\bigr)\,dt .\tag{8.6}
$$

La derivada $f'$ es continua (es holomorfa, por el cap. 7), y una integral sobre $[0,1]$ de una función continua en $(t,z,w)$ es continua en $(z,w)$. $\blacksquare$

∎

## El teorema y la fórmula integral de Cauchy en su forma homológica

Con índices en lugar de discos, la fórmula integral del cap. 7 se enuncia para cualquier región. La demostración es la de Dixon (sección siguiente); aquí se enuncia y se saca el resto.

**Teorema 8.11** (fórmula integral de Cauchy, forma homológica). Sea $\Omega\subset\mathbb C$ abierto, $f$ holomorfa en $\Omega$ y $\Gamma$ un ciclo en $\Omega$ **homólogo a cero** en $\Omega$. Entonces, para todo $a\in\Omega\setminus\Gamma^*$,

$$
n(\Gamma,a)\,f(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}\,dw .\tag{8.7}
$$

El factor $n(\Gamma,a)$ es nuevo: con una circunferencia recorrida una vez, $n=1$ y es la fórmula del cap. 7; con dos vueltas, $n=2$ y la integral duplica a $f(a)$; con un ciclo que no rodea a $a$, $n=0$ y la integral vale $0$.

**Teorema 8.12** (Cauchy en su forma homológica). Con las mismas hipótesis: (a) (**teorema de Cauchy**) $\displaystyle\int_\Gamma f\,dz=0$; (b) (**derivadas**) $n(\Gamma,a)\,f^{(k)}(a)=\dfrac{k!}{2\pi i}\displaystyle\int_\Gamma\frac{f(w)}{(w-a)^{k+1}}\,dw$ para $a\in\Omega\setminus\Gamma^*$ y $k\ge0$.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico).** *(a).* El conjunto $\Omega\setminus\Gamma^*$ no es vacío: $\Gamma^*$ es una unión finita de imágenes de intervalos por funciones $C^1$ a trozos, que tienen medida cero y no cubren ningún disco. Sea $a$ en él y $F(z)=(z-a)f(z)$, holomorfa en $\Omega$ con $F(a)=0$. Por el [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) aplicado a $F$:

$$
0=n(\Gamma,a)F(a)=\frac1{2\pi i}\int_\Gamma\frac{(w-a)f(w)}{w-a}\,dw=\frac1{2\pi i}\int_\Gamma f(w)\,dw .
$$

*(b).* En el abierto $\Omega\setminus\Gamma^*$, $n(\Gamma,\cdot)$ es localmente constante ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), así que la derivada $k$-ésima del lado izquierdo de [(8.7)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-formula) es $n(\Gamma,a)f^{(k)}(a)$. El lado derecho es una integral de tipo Cauchy con $g=f/(2\pi i)$ sobre $\Gamma$, cuya derivada $k$-ésima, por el [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo), es $\frac{k!}{2\pi i}\int_\Gamma f(w)(w-a)^{-k-1}dw$. $\blacksquare$

∎

De (a) sale lo que le da el nombre al capítulo: lo único que importa es la clase de homología.

**Corolario 8.13** (invariancia por homología). Si $\Gamma_0$ y $\Gamma_1$ son ciclos homólogos en $\Omega$ y $f$ es holomorfa en $\Omega$, entonces $\int_{\Gamma_0}f\,dz=\int_{\Gamma_1}f\,dz$.

**Demostración · [Corolario 8.13](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-invariancia).** $\Gamma_0-\Gamma_1\sim0$, y por el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a) y la linealidad, $\int_{\Gamma_0}f-\int_{\Gamma_1}f=\int_{\Gamma_0-\Gamma_1}f=0$. $\blacksquare$

∎

El teorema de Cauchy en un disco ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) y la fórmula del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) son el caso $\Omega=D$ (por el [Proposición 8.6](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-disco)) con $\Gamma$ una circunferencia. En el hilo, la fórmula da un caso con índice mayor que 1:

**Ejemplo 8.14** (la fórmula con índice 2). Sea $\Omega=\mathbb C\setminus\{2\}$, $f(z)=e^z/(z-2)$ y $\Gamma$ la circunferencia $\lvert z\rvert=1$ recorrida dos veces. Como $n(\Gamma,2)=0$, $\Gamma\sim0$ en $\Omega$, y $n(\Gamma,0)=2$. La fórmula del [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) en $a=0$ da

$$
\int_\Gamma\frac{e^w}{w(w-2)}\,dw=2\pi i\cdot2\,f(0)=4\pi i\cdot\frac{1}{-2}=-2\pi i=-6{,}283185\,i .
$$

La aplicación práctica se resume en un procedimiento.

*Diagrama: **¿Se puede aplicar el teorema?** Diagrama de flujo para calcular $\int_\Gamma f\,dz$: (1) comprobar que $f$ es holomorfa en $\Omega$ y $\Gamma\subset\Omega$; (2) calcular $n(\Gamma,a)$ para cada agujero $a$; (3) si todos son $0$, la integral es $0$; (4) si no, mirar si $f$ tiene primitiva en $\Omega$ (entonces también es $0$); (5) si no, la integral es $\sum_jn(\Gamma,a_j)\oint_{c_j}f$, con $c_j$ un círculo pequeño en cada agujero (cap. 10). Para $1/(z(z-2))$ eso es $\pi i(n_2-n_0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-6))

### Práctica (en la terminal): Calcula la integral de 1/(z(z − 2)) sobre varios ciclos y compárala con los índices

Vas a integrar $1/(z(z-2))$ sobre ocho ciclos de $\mathbb C\setminus\{0,2\}$ (circunferencias, un cuadrado, dos vueltas, un ocho y un conmutador) y a calcular sus índices contando cuánto gira el ángulo de $z-a$. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `ciclos.py` y ejecútalo con `python ciclos.py`.

```
"""Integral de 1/(z(z - 2)) sobre ciclos de la región plana sin los puntos 0 y 2: solo importan los índices.

Uso: python ciclos.py
"""
import numpy as np
import matplotlib.pyplot as plt

X, W = np.polynomial.legendre.leggauss(8)          # nodos y pesos de Gauss en [-1, 1]

def circulo(c, r, n=200, sentido=1, vueltas=1):
    """Polígono inscrito de n vértices por vuelta en la circunferencia |z - c| = r."""
    t = np.linspace(0, 2 * np.pi * vueltas, n * vueltas, endpoint=False)
    return c + r * np.exp(1j * sentido * t)

def f(z):
    return 1 / (z * (z - 2))

def integral(P, g):
    """Integral de g sobre el polígono cerrado de vértices P: Gauss en cada lado."""
    dz = np.roll(P, -1) - P
    z = P[:, None] + dz[:, None] * (X[None, :] + 1) / 2
    return np.sum(g(z) * dz[:, None] * W[None, :] / 2)

def indice(P, a):
    """Vueltas de P alrededor de a: cambio total del ángulo de P - a, entre 2π."""
    ang = np.angle(P - a)
    paso = np.diff(np.append(ang, ang[0]))
    paso = (paso + np.pi) % (2 * np.pi) - np.pi     # cada lado gira menos de π
    return paso.sum() / (2 * np.pi)

cuadrado = np.array([-1 - 1j, 1 - 1j, 1 + 1j, -1 + 1j])
cuadrado = np.concatenate([np.linspace(cuadrado[k], cuadrado[(k + 1) % 4], 50, endpoint=False) for k in range(4)])

# Un ciclo es una lista de caminos cerrados; su integral y su índice son la suma de los de cada uno.
CICLOS = {
    "círculo |z| = 1": [circulo(0, 1)],
    "círculo |z - 2| = 1": [circulo(2, 1)],
    "círculo |z - 1| = 3": [circulo(1, 3)],
    "círculo |z - 1| = 0.4": [circulo(1, 0.4)],
    "cuadrado de lado 2 en 0": [cuadrado],
    "dos vueltas en |z| = 1": [circulo(0, 1, vueltas=2)],
    "ocho (+1 en 0, -1 en 2)": [circulo(0, 1), circulo(2, 1, sentido=-1)],
    "conmutador a b a^-1 b^-1": [circulo(0, 1), circulo(2, 1), circulo(0, 0.8, sentido=-1), circulo(2, 0.8, sentido=-1)],
}

print("ciclo                          n0   n2   integral numérica        pi i (n2 - n0)")
for nombre, ciclo in CICLOS.items():
    n0 = round(sum(indice(P, 0) for P in ciclo))
    n2 = round(sum(indice(P, 2) for P in ciclo))
    I = sum(integral(P, f) for P in ciclo)
    esperado = 1j * np.pi * (n2 - n0)
    print(f"{nombre:28s} {n0:4d} {n2:4d}   {round(I.real, 9) + 0.0:+.6f} {round(I.imag, 9) + 0.0:+.6f} i    {esperado.imag:+.6f} i")

fig, ejes = plt.subplots(2, 4, figsize=(13, 6.4))
for ax, (nombre, ciclo) in zip(ejes.flat, CICLOS.items()):
    for P in ciclo:
        Q = np.append(P, P[0])
        ax.plot(Q.real, Q.imag, lw=1.4)
    ax.plot([0, 2], [0, 0], "kx", ms=9, mew=2)
    ax.set_title(nombre, fontsize=9)
    ax.set_aspect("equal")
    ax.set_xlim(-2.5, 4.5)
    ax.set_ylim(-3.5, 3.5)
fig.tight_layout()
plt.savefig("ciclos.png", dpi=110)
plt.show()
```

2. Agrega al diccionario `CICLOS` un ciclo propio (por ejemplo, tres vueltas alrededor de `2`, o una circunferencia centrada en `1` de radio `1.2`) y predice la última columna antes de ejecutar. En esta máquina, la salida fue:

```
ciclo                          n0   n2   integral numérica        pi i (n2 - n0)
círculo |z| = 1                 1    0   +0.000000 -3.141593 i    -3.141593 i
círculo |z - 2| = 1             0    1   +0.000000 +3.141593 i    +3.141593 i
círculo |z - 1| = 3             1    1   +0.000000 +0.000000 i    +0.000000 i
círculo |z - 1| = 0.4           0    0   +0.000000 +0.000000 i    +0.000000 i
cuadrado de lado 2 en 0         1    0   +0.000000 -3.141593 i    -3.141593 i
dos vueltas en |z| = 1          2    0   +0.000000 -6.283185 i    -6.283185 i
ocho (+1 en 0, -1 en 2)         1   -1   +0.000000 -6.283185 i    -6.283185 i
conmutador a b a^-1 b^-1        0    0   +0.000000 +0.000000 i    +0.000000 i
```

**Qué observar:** la columna de la integral coincide con $\pi i(n_2-n_0)$ en los ocho ciclos, sin importar si son circunferencias, un cuadrado o un ocho: el cuadrado y la circunferencia que rodean solo a $0$ dan lo mismo, $-\pi i$. El conmutador, que da cuatro vueltas, vale $0$ porque sus índices son $(0,0)$, y las dos vueltas en $0$ valen el doble que una. El cálculo del índice usa solo el cambio del ángulo, sin ninguna integral: un entero (se redondea) que decide el valor.

El mapa de dependencias de todo el capítulo es el siguiente.

*Diagrama: **Qué implica qué.** Arriba, lo que viene de antes: Morera y Cauchy en un disco (cap. 6) y Liouville (cap. 7). De Morera y Cauchy sale el teorema de las integrales con parámetro, y con el lema del cociente incremental y Liouville, la demostración de Dixon. De Dixon sale la fórmula homológica; de ella, el teorema de Cauchy homológico (aplicándola a $(z-a)f$) y la invariancia por homología; y para regiones simplemente conexas, primitiva, logaritmo y raíces.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-7))

## La demostración de Dixon

Dixon probó el [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) sin ninguna construcción geométrica: define una función auxiliar, prueba que es entera y que tiende a cero, y concluye con Liouville. Los pasos son los de la figura.

*Diagrama: **La demostración de Dixon en cinco pasos.** (1) El cociente incremental $g$ es continuo y holomorfo en $z$. (2) $h(z)=\frac1{2\pi i}\int_\Gamma g(z,w)\,dw$ es holomorfa en $\Omega$ (integral con parámetro). (3) $h_1(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}dw$ es holomorfa en $U=\{n(\Gamma,z)=0\}$ y coincide con $h$ en $\Omega\cap U$. (4) $\Omega\cup U=\mathbb C$ (aquí entra $\Gamma\sim0$), así que el pegado $H$ es entera. (5) $H\to0$ en el infinito: por Liouville, $H\equiv0$, y de $h\equiv0$ sale la fórmula.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-8))

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula).** *Demostración (Dixon).* Sea $\Gamma=\sum n_k\gamma_k$ un ciclo en $\Omega$ homólogo a cero y $f$ holomorfa en $\Omega$. Se supone, para fijar ideas, que $\Gamma^*\subset\overline D(0,\rho)$ y se llama $L=\sum\lvert n_k\rvert L(\gamma_k)$ y $M=\max_{\Gamma^*}\lvert f\rvert$.

*Paso 1.* Sea $g$ el cociente incremental del [Lema 8.10](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cociente): continuo en $\Omega\times\Omega$ y holomorfo en $z$.

*Paso 2.* Se define, para $z\in\Omega$,

$$
h(z)=\frac1{2\pi i}\int_\Gamma g(z,w)\,dw .\tag{8.8}
$$

Como $g$ es continua en $\Omega\times\Gamma^*$ y holomorfa en $z$, el [Teorema 8.7](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-parametro) da que $h$ es holomorfa en $\Omega$. Aquí $\Gamma^*\subset\Omega$ es esencial: $g(z,w)$ solo está definida para $w\in\Omega$.

*Paso 3.* Sea $U=\{z\in\mathbb C\setminus\Gamma^*:\ n(\Gamma,z)=0\}$. Es abierto, porque $n(\Gamma,\cdot)$ es localmente constante en el abierto $\mathbb C\setminus\Gamma^*$. En $U$ se define

$$
h_1(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}\,dw ,\tag{8.9}
$$

holomorfa en $U$ por el [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo). Si $z\in\Omega\cap U$, como $z\notin\Gamma^*$ se pueden separar las dos partes de $g$:

$$
h(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}\,dw-f(z)\,\frac1{2\pi i}\int_\Gamma\frac{dw}{w-z}=h_1(z)-f(z)\,n(\Gamma,z)=h_1(z),\tag{8.10}
$$

porque $n(\Gamma,z)=0$.

*Paso 4.* La hipótesis $\Gamma\sim0$ dice que todo $a\in\mathbb C\setminus\Omega$ cumple $n(\Gamma,a)=0$ (y $a\notin\Gamma^*\subset\Omega$): es decir, $\mathbb C\setminus\Omega\subset U$, y $\Omega\cup U=\mathbb C$. Se define $H=h$ en $\Omega$ y $H=h_1$ en $U$; por [(8.10)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-h-h1) las dos definiciones coinciden donde se traslapan. $H$ es holomorfa en cada uno de los dos abiertos que cubren $\mathbb C$: es **entera**.

*Paso 5.* Si $\lvert z\rvert>\rho$, el conjunto $\{\lvert z\rvert>\rho\}$ es conexo, no acotado y no toca a $\Gamma^*$, así que $n(\Gamma,z)=0$ ahí (cap. 6): $z\in U$ y $H(z)=h_1(z)$. Por la estimación ML,

$$
\lvert H(z)\rvert\le\frac1{2\pi}\cdot\frac{L\,M}{\lvert z\rvert-\rho}\longrightarrow0\qquad(\lvert z\rvert\to\infty) ,\tag{8.11}
$$

de modo que $H$ está acotada fuera de un disco, y dentro, por continuidad en un compacto: $H$ es entera y acotada. Por Liouville ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)) es constante, y como tiende a $0$, $H\equiv0$.

*Conclusión.* En particular $h\equiv0$ en $\Omega$. Para $a\in\Omega\setminus\Gamma^*$, por la misma separación de [(8.10)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-h-h1),

$$
0=h(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}\,dw-f(a)\,n(\Gamma,a) ,
$$

que es la fórmula [(8.7)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-formula). $\blacksquare$

∎

Cada hipótesis tiene su paso: $\Gamma\subset\Omega$ da el 2, $\Gamma\sim0$ da el 4 y la holomorfía de $f$ da el 1. Si $\Gamma$ rodea a un agujero $a$, ese punto no está en $\Omega$ ni en $U$: $H$ no está definida en $a$, no es entera, y Liouville no aplica.

*Diagrama: **Por qué $\Omega\cup U$ cubre el plano.** Arriba, el ciclo es una circunferencia pequeña alrededor de $1$ (homóloga a cero): $\Omega=\mathbb C\setminus\{0,2\}$ y $U$ es todo el plano salvo el disco interior, con los dos agujeros dentro de $U$; la unión es todo $\mathbb C$. Abajo, el ciclo es la circunferencia $\lvert z\rvert=1$: $U$ deja fuera el disco que contiene a $0$, y $0$ no está ni en $\Omega$ ni en $U$: queda un hueco y el argumento no funciona.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-9))

> **Laboratorio interactivo: La demostración de Dixon paso a paso: mira la función auxiliar volverse entera y luego nula**
>
> Elige un ciclo y una función y avanza con los botones. En el paso 1, mueve $w_0$ por el ciclo y mira que $g(\cdot,w_0)$ no tiene ningún salto en $z=w_0$. En el 2, arrastra $z$ y mira $h(z)$, $h_1(z)$ y el índice. En el 3 se pegan en todo el plano si los dos agujeros tienen índice $0$. En el 4 se pinta $H$: con un ciclo homólogo a cero queda negro (valor $0$); con uno que no lo es, tiene singularidades y nada se anula. Arranca con la circunferencia pequeña alrededor de $1$ y $f=1/(z(z-2))$; prueba también $\lvert z\rvert=1$ y el ocho.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-5

La versión del capítulo 6, con rectángulos y Goursat, necesita un disco, porque solo allí construye una primitiva. La de Dixon no construye ninguna: usa solo Cauchy en un disco (a través de Morera) y Liouville, y por eso cubre cualquier región.

## Regiones simplemente conexas: existencia de primitiva y de logaritmo

> **Imagínalo así.** Una isla sin lagos: cualquier cuerda cerrada tendida sobre ella se recoge sin enredarse. Si la isla tiene un lago, una cuerda que lo rodee queda atrapada. En una región «sin lagos» toda cuerda cerrada tiene saldo $0$ respecto de lo que hay afuera, y el teorema de Cauchy vale siempre.

**Definición 8.15** (región simplemente conexa). Una región $\Omega$ es **simplemente conexa** (*simply connected*) si todo ciclo en $\Omega$ es homólogo a cero en $\Omega$; es decir, $n(\gamma,a)=0$ para todo camino cerrado $\gamma$ en $\Omega$ y todo $a\notin\Omega$.

Es la definición que usan las demostraciones; las otras (todo camino cerrado es homotópico a un punto; el complemento en la esfera de Riemann es conexo) son equivalentes para regiones del plano (*Para investigar*). Una condición suficiente se prueba rápido.

**Lema 8.16** (complemento sin partes acotadas). Si toda componente conexa de $\mathbb C\setminus\Omega$ es no acotada, $\Omega$ es simplemente conexa.

**Demostración · [Lema 8.16](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-complemento).** Sea $a\notin\Omega$ y $K$ su componente conexa en $\mathbb C\setminus\Omega$, no acotada. Si $\gamma$ es un ciclo en $\Omega$, $K$ es conexo, no toca a $\gamma^*\subset\Omega$ y no es acotado: está en la componente no acotada de $\mathbb C\setminus\gamma^*$, donde el índice vale $0$. $\blacksquare$

∎

Así, un disco, el plano, un semiplano y $\mathbb C\setminus(-\infty,0]$ son simplemente conexas: en el último, el complemento es el semieje real negativo, conexo y no acotado. En cambio, $\mathbb C\setminus\{0\}$ y $\mathbb C\setminus\{0,2\}$ no lo son (la circunferencia $\lvert z\rvert=1$ tiene índice $1$ respecto de $0$), ni un anillo $\{1<\lvert z\rvert<2\}$, ni $\mathbb C\setminus[0,2]$: el ciclo $\lvert z-1\rvert=3$ tiene índice $1$ respecto de cada punto del segmento.

**Teorema 8.17** (primitiva y logaritmo en una región simplemente conexa). Sea $\Omega$ una región simplemente conexa y $f$ holomorfa en $\Omega$. Entonces:

(a) $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $\Omega$;

(b) $f$ tiene una **primitiva** (*antiderivative*): existe $F$ holomorfa en $\Omega$ con $F'=f$;

(c) si además $f(z)\ne0$ para todo $z\in\Omega$, existe $g$ holomorfa en $\Omega$ con $e^{g}=f$ (un **logaritmo** de $f$), y para cada $n\ge1$ una $h$ holomorfa con $h^n=f$.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva).** (a) Es el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a) con $\Gamma=\gamma$.

(b) Se fija $z_0\in\Omega$. Una región se conecta por poligonales (*polygonal paths*: caminos hechos de segmentos; [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)): sea $\sigma_z$ una poligonal en $\Omega$ de $z_0$ a $z$ y $F(z)=\int_{\sigma_z}f\,dw$. No depende de la poligonal: si $\sigma$ y $\sigma'$ unen $z_0$ con $z$, $\sigma-\sigma'$ es un ciclo, y por (a) $\int_\sigma f=\int_{\sigma'}f$. Para $\lvert h\rvert$ pequeño con $D(z,r)\subset\Omega$, se puede tomar $\sigma_{z+h}=\sigma_z+[z,z+h]$, de modo que

$$
\frac{F(z+h)-F(z)}h-f(z)=\frac1h\int_{[z,z+h]}\bigl(f(w)-f(z)\bigr)\,dw ,\tag{8.12}
$$

cuyo módulo, por la estimación ML, es a lo más $\sup_{w\in[z,z+h]}\lvert f(w)-f(z)\rvert\to0$ por la continuidad de $f$. Entonces $F'=f$.

(c) $f'/f$ es holomorfa en $\Omega$ (el denominador no se anula), y por (b) tiene una primitiva $G$. Entonces $\bigl(fe^{-G}\bigr)'=f'e^{-G}-fG'e^{-G}=0$, de modo que $fe^{-G}$ es constante en la región, igual a $c\ne0$. Si $c=e^{c_0}$, $g=G+c_0$ cumple $e^g=f$. Para las raíces, $h=e^{g/n}$ da $h^n=e^g=f$. $\blacksquare$

∎

Es la respuesta a la deuda del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html): no hay rama continua del logaritmo en $\mathbb C\setminus\{0\}$, pero **sí en toda región simplemente conexa que no contiene al $0$**. Basta tomar $f(z)=z$ en (c): $g$ es continua con $e^{g(z)}=z$, una rama en el sentido del cap. 5. La rama principal $\operatorname{Log}$ es la de $\mathbb C\setminus(-\infty,0]$, y cualquier otra en esa región difiere en $2\pi ik$.

**Observación 8.18** (La galería). $\operatorname{Log}z$ (rama principal, el corte en el semieje real negativo, que es la de NumPy) es el logaritmo de $f(z)=z$ en la región simplemente conexa $\mathbb C\setminus(-\infty,0]$. Vuelve en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html), en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) y en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html).

La condición del teorema es suficiente, no necesaria, y el hilo lo muestra: $1/(z(z-2))$ **no** tiene primitiva en $\mathbb C\setminus\{0,2\}$ (la integral sobre $\lvert z\rvert=1$ vale $-\pi i\ne0$, y por (a) una función con primitiva integra $0$ sobre todo cerrado), pero **sí** la tiene en $\Omega'=\mathbb C\setminus[0,2]$, que no es simplemente conexa.

**Ejemplo 8.19** (una primitiva sin simple conexidad). Sea $G(z)=\tfrac12\operatorname{Log}\frac{z-2}{z}$. El cociente $q=\frac{z-2}{z}=1-\frac2z$ es real $\le0$ solo si $z\in(0,2]$, así que $G$ es holomorfa en $\Omega'$, con $G'=\frac12\frac{q'}{q}=\frac12\cdot\frac{2/z^2}{(z-2)/z}=\frac1{z(z-2)}$. Es una primitiva de la función del hilo en $\Omega'$, aunque $\Omega'$ no sea simplemente conexa. La razón está en los índices: para un ciclo $\Gamma$ en $\Omega'$, el segmento $[0,2]$ es conexo y no toca a $\Gamma^*$, así que $n_0=n_2$ y la integral $\pi i(n_2-n_0)$ es $0$. Numéricamente, $G(3)-G(-1)=-\ln3=-1{,}098612$, y la integral de $1/(z(z-2))$ de $-1$ a $3$ por la semicircunferencia superior $1+2e^{i\theta}$ o por la inferior da $-1{,}098612$ en las dos.

*Diagrama: **Simplemente conexas y primitivas.** A la izquierda, el coloreado de dominio de $G=\tfrac12\operatorname{Log}\frac{z-2}{z}$, con el segmento $[0,2]$ como corte: es una primitiva de $1/(z(z-2))$ en $\mathbb C\setminus[0,2]$. A la derecha, una tabla de regiones (disco, $\mathbb C\setminus(-\infty,0]$, $\mathbb C\setminus\{0\}$, $\mathbb C\setminus\{0,2\}$, $\mathbb C\setminus[0,2]$) con si son simplemente conexas y si la función del hilo tiene primitiva en ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-10))

> **En la práctica.** **Dónde vive todo esto hoy.** Contar vueltas es un cálculo corriente. En NumPy, el índice de un polígono respecto de un punto es el cambio total del ángulo: `np.unwrap(np.angle(P - a))` corrige los saltos de $2\pi$, y la diferencia entre el último y el primer valor, entre $2\pi$, es el entero de este capítulo. En gráficos decide qué se pinta: la regla `nonzero` del atributo `fill-rule` (regla de relleno) de SVG (*Scalable Vector Graphics*, gráficos vectoriales) llena un punto si el camino da vueltas netas distintas de $0$ a su alrededor (el índice), mientras que `evenodd` solo cuenta la paridad de los cruces, y por eso una curva de dos vueltas deja un hueco con una regla y lo llena con la otra. Para integrar sobre una poligonal, `mpmath.quad` acepta una lista de puntos complejos y suma los segmentos que los unen: es una integral sobre una cadena.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula $\oint\frac{dz}{z(z-2)}$ sobre $\lvert z-1\rvert=\tfrac32$ y sobre $\lvert z+1\rvert=\tfrac32$, ambas antihorarias.

**Pista.** Mira cuáles de los puntos $0$ y $2$ están dentro de cada circunferencia y usa [(8.1)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-hilo).

**Solución.** La primera rodea a $0$ (distancia $1$ de su centro) y a $2$ (distancia $1$): $(n_0,n_2)=(1,1)$ y la integral es $\pi i(1-1)=0$. La segunda rodea a $0$ (distancia $1$) pero no a $2$ (distancia $3$): $(1,0)$ y vale $-\pi i=-3{,}141593\,i$.

**Ejercicio 8.2** ★★☆. Sea $\Gamma=C_0+C_2$ con $C_0:\lvert z\rvert=1$ y $C_2:\lvert z-2\rvert=1$, antihorarias. ¿Es $\Gamma$ homólogo a cero en $\mathbb C\setminus\{0,2\}$? ¿Y la integral de $1/(z(z-2))$ sobre $\Gamma$?

**Pista.** Suma los índices en cada agujero. Después calcula la integral con [(8.1)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-hilo).

**Solución.** Los índices son $n_0=1$ y $n_2=1$, no ambos cero: **no** es homólogo a cero. Sin embargo la integral de $1/(z(z-2))$ es $\pi i(1-1)=0$. El teorema no promete que la integral sea $\ne0$ cuando $\Gamma\not\sim0$, y para esta función solo cuenta $n_2-n_0$. (Con $1/z$ la integral sería $2\pi i$.)

**Ejercicio 8.3** ★☆☆. Sea $\Gamma$ la circunferencia $\lvert z-1\rvert=1$ recorrida dos veces, antihoraria. Calcula $\int_\Gamma\frac{e^w}{(w-1)^2}\,dw$.

**Pista.** $e^w$ es entera: toda $\Gamma$ es homóloga a cero. Aplica (b) del [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) con $k=1$ y $a=1$, con $n(\Gamma,1)=2$.

**Solución.** $n(\Gamma,1)=2$ y $f=e^w$, $f'(1)=e$. Por (b): $2e=\frac1{2\pi i}\int_\Gamma\frac{e^w}{(w-1)^2}dw$, es decir, la integral vale $4\pi i\,e=34{,}158937\,i$.

**Ejercicio 8.4** ★★☆. Calcula $\oint_{\lvert z\rvert=2}\frac{e^z}{z^2}\,dz$ sin integrar sobre $\lvert z\rvert=2$: demuestra que $\lvert z\rvert=2$ es homólogo a $\lvert z\rvert=1$ en $\mathbb C\setminus\{0\}$ y usa la fórmula de las derivadas en $\lvert z\rvert=1$.

**Pista.** Los dos círculos tienen índice $1$ respecto de $0$, y $0$ es el único punto fuera de la región.

**Solución.** Su diferencia tiene índice $1-1=0$ en $0$, único punto fuera de $\Omega=\mathbb C\setminus\{0\}$, luego es homóloga a cero y por el [Corolario 8.13](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-invariancia) las dos integrales coinciden. Sobre $\lvert z\rvert=1$, la fórmula de las derivadas con $f=e^z$, $a=0$, $k=1$ da $\oint\frac{e^z}{z^2}dz=2\pi i\,f'(0)=2\pi i=6{,}283185\,i$. Es también el valor sobre $\lvert z\rvert=2$.

**Ejercicio 8.5** ★★☆. Prueba que $\int_{-1}^1\frac{w\,dw}{w-z}=2+z\operatorname{Log}\frac{z-1}{z+1}$ para $z\notin[-1,1]$, que su salto en $x\in(-1,1)$ es $2\pi i\,x$ y que en $z=i$ vale $2-\frac\pi2=0{,}429204$.

**Pista.** $\frac{w}{w-z}=1+\frac{z}{w-z}$.

**Solución.** $\int_{-1}^1\frac{w}{w-z}dw=\int_{-1}^11\,dw+z\int_{-1}^1\frac{dw}{w-z}=2+z\operatorname{Log}\frac{z-1}{z+1}$, por el [Ejemplo 8.9](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-salto). Como $\operatorname{Log}$ salta $2\pi i$ en $[-1,1]$ y $z\to x$, el salto es $2\pi i\,x$. En $z=i$: $2+i\cdot\frac\pi2i=2-\frac\pi2$.

**Ejercicio 8.6** ★☆☆. Demuestra que el anillo $A=\{1<\lvert z\rvert<2\}$ no es simplemente conexo, y que $\mathbb C\setminus\{0\}$ no admite un logaritmo de $f(z)=z$ por el teorema de esta sección.

**Pista.** Busca un ciclo en la región con un índice distinto de $0$ respecto de un punto fuera.

**Solución.** La circunferencia $\lvert z\rvert=\frac32$ está en $A$ y tiene índice $1$ respecto de $0\notin A$: no es homóloga a cero. Para $\mathbb C\setminus\{0\}$ ocurre igual con $\lvert z\rvert=1$, y el teorema no se aplica (ni podría: el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) probó que no existe rama continua).

**Ejercicio 8.7** ★★★. Sea $f$ holomorfa en $\Omega=\mathbb C\setminus\{a_1,\dots,a_m\}$ y $\Gamma$ un ciclo en $\Omega$. Si $c_j$ es una circunferencia pequeña antihoraria alrededor de $a_j$, demuestra que $\int_\Gamma f\,dz=\sum_jn(\Gamma,a_j)\int_{c_j}f\,dz$.

**Pista.** Considera el ciclo $\Gamma-\sum_jn(\Gamma,a_j)\,c_j$ y calcula su índice en cada $a_k$.

**Solución.** Las circunferencias $c_j$ se toman de radio tan pequeño que están en $\Omega$ y que $c_j$ no rodea a $a_k$ si $k\ne j$ (así $n(c_j,a_k)=\delta_{jk}$). El ciclo $\Gamma'=\Gamma-\sum_jn(\Gamma,a_j)c_j$ tiene en $a_k$ el índice $n(\Gamma,a_k)-n(\Gamma,a_k)=0$, y $\mathbb C\setminus\Omega=\{a_1,\dots,a_m\}$: es homólogo a cero. Por el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a), $\int_{\Gamma'}f=0$, que es la identidad. (Es el teorema de los residuos, [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html), una vez que $\int_{c_j}f=2\pi i\operatorname{Res}(f,a_j)$.)

**Ejercicio 8.8** ★★★. Demuestra que $f(z)=z(z-1)$ no tiene raíz cuadrada holomorfa en $\mathbb C\setminus\{0,1\}$, pero sí en $\mathbb C\setminus[0,1]$.

**Pista.** Si $h^2=f$, entonces $h'/h=f'/(2f)$. Integra sobre una circunferencia pequeña alrededor de $0$; $\oint_\gamma h'/h\,dz=\oint_{h\circ\gamma}dw/w\in2\pi i\mathbb Z$. Para la existencia, $h(z)=z\,e^{\frac12\operatorname{Log}\frac{z-1}{z}}$.

**Solución.** Si $h^2=f$ con $h$ holomorfa en $\mathbb C\setminus\{0,1\}$, $h$ no se anula y $h'/h=\frac12(\frac1z+\frac1{z-1})$. Sobre $\gamma$, la circunferencia de radio $\frac12$ en torno a $0$, la integral es $\frac12\cdot2\pi i=\pi i$. Pero $\oint_\gamma\frac{h'}h\,dz=\oint_{h\circ\gamma}\frac{dw}w=2\pi i\,n(h\circ\gamma,0)\in2\pi i\mathbb Z$, y $\pi i\notin2\pi i\mathbb Z$: contradicción. En $\mathbb C\setminus[0,1]$ el cociente $\frac{z-1}z=1-\frac1z$ es real $\le0$ solo si $z\in(0,1]$, así que $\operatorname{Log}\frac{z-1}z$ es holomorfa allí y $h(z)=z\,e^{\frac12\operatorname{Log}\frac{z-1}z}$ cumple $h^2=z^2\cdot\frac{z-1}z=z(z-1)$.

**Ejercicio 8.9** ★★☆. Sea $\Omega=\mathbb C\setminus\{0\}$, $f(z)=1/z$ y $\Gamma$ la circunferencia $\lvert z\rvert=1$. Calcula $h(z)$ y $h_1(z)$ de la demostración de Dixon y explica en qué paso falla el argumento.

**Pista.** Descompón $\frac1{w(w-z)}$ en fracciones simples, usa la definición del índice y recuerda que $h=h_1-n\,f$.

**Solución.** Con $\frac1{w(w-z)}=\frac1z\bigl(\frac1{w-z}-\frac1w\bigr)$, la integral de $h_1$ es $h_1(z)=\frac1{2\pi i}\oint\frac{dw}{w(w-z)}=\frac1z\bigl(n(\Gamma,z)-n(\Gamma,0)\bigr)=\frac{n(\Gamma,z)-1}z$. Para $\lvert z\rvert>1$, $n(\Gamma,z)=0$ y $h_1(z)=-\frac1z=h(z)$. Para $0<\lvert z\rvert<1$, $n=1$, $h_1(z)=0$ y $h(z)=h_1-f=-\frac1z$. Así $h(z)=-1/z$ en todo $\Omega$: no es entera. Falla el paso 4: $0\notin\Omega$ y $n(\Gamma,0)=1$, de modo que $0\notin U$ y $H$ no está definida en $0$, y Liouville no se puede aplicar. Por eso la fórmula falla: para $0<\lvert a\rvert<1$, $n(\Gamma,a)f(a)=\frac1a$, pero $\frac1{2\pi i}\oint\frac{dw}{w(w-a)}=0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con los índices

```
Dame un ciclo descrito con palabras («una vuelta antihoraria alrededor de $0$, dos horarias alrededor de $2$ y una que rodea a los dos») y una función con polos en esos puntos. Yo calculo los índices y la integral con las fracciones simples; tú compruebas cada paso. Si me equivoco, dime en cuál sin darme el resultado.
```

### Prompt para la IA: Revisa mi demostración de Dixon

```
Te voy a pasar mi demostración de la fórmula homológica de Cauchy. Revisa que aparezcan los cinco pasos (el cociente incremental, que $h$ es holomorfa, que $h_1$ coincide con $h$ donde se traslapan, que $\Omega\cup U=\mathbb C$ y el decaimiento con Liouville) y señala el primer paso donde yo suponga algo sin justificarlo, sin escribirme la demostración.
```

## La idea clave

Un ciclo se resume en un número entero por cada agujero de la región: cuántas vueltas netas da a su alrededor. Si todos son cero (ciclo homólogo a cero), la integral de toda función holomorfa se anula y la fórmula de Cauchy vale con el índice como multiplicador; si no, la integral solo depende de esos enteros. La demostración de Dixon hace la prueba con una función auxiliar que resulta entera y nula, sin construir primitivas. En regiones simplemente conexas todos los ciclos son homólogos a cero: toda holomorfa tiene primitiva y, si no se anula, logaritmo y raíces. **Lo que importa de un camino es cuántas vueltas da alrededor de cada singularidad, no su forma.**

## Pruébate

### Pruébate

- **¿Cuándo un ciclo $\Gamma$ es homólogo a cero en $\Omega$?**
  Respuesta: Cuando $n(\Gamma,a)=0$ para todo $a\in\mathbb C\setminus\Omega$: no da vueltas netas alrededor de ningún punto que quede fuera de la región.
- **¿Cuánto vale $\oint\frac{dz}{z(z-2)}$ sobre un ciclo con índices $n_0$ y $n_2$?**
  Respuesta: $\pi i(n_2-n_0)$, por las fracciones simples y la definición del índice.
- **¿Qué dice el teorema de Cauchy homológico?**
  Respuesta: Si $f$ es holomorfa en $\Omega$ y $\Gamma\sim0$ en $\Omega$, entonces $\int_\Gamma f\,dz=0$; y vale $n(\Gamma,a)f(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}dw$.
- **¿Por qué una integral $\int_\gamma\varphi(z,w)\,dw$ con $\varphi$ holomorfa en $z$ es holomorfa?**
  Respuesta: Es continua por la continuidad uniforme sobre compactos, y por Fubini sus integrales sobre triángulos son $0$ (Cauchy en un disco para cada $w$); Morera la declara holomorfa.
- **¿Cuál es la idea de la demostración de Dixon?**
  Respuesta: La función $h$ (integral del cociente incremental) y la integral de tipo Cauchy $h_1$ se pegan en una función entera que tiende a $0$; por Liouville vale $0$.
- **¿Qué garantiza que una región simplemente conexa tenga primitivas y logaritmos?**
  Respuesta: Que todo camino cerrado es homólogo a cero: las integrales sobre cerrados valen $0$, así la integral desde un punto fijo no depende del camino y define $F$ con $F'=f$; con $f'/f$ se obtiene el logaritmo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las fórmulas de Sokhotski-Plemelj y cómo generalizan el salto $2\pi i\,\varphi$ de una integral de tipo Cauchy?
   Pista: busca «Sokhotski-Plemelj formula Cauchy integral jump».
2. ¿Por qué el conmutador $a\,b\,a^{-1}b^{-1}$ no se puede contraer a un punto en $\mathbb C\setminus\{0,2\}$, y qué es el grupo fundamental de esa región?
   Pista: busca «fundamental group of the plane minus two points free group».
3. ¿Cómo se prueba que «los ciclos son homólogos a cero», «todo camino cerrado es homotópico a un punto» y «el complemento en la esfera de Riemann es conexo» equivalen para regiones del plano?
   Pista: busca «simply connected plane domain equivalent conditions Rudin».
4. ¿Qué dice el teorema de Runge y por qué se enuncia con ciclos y homología?
   Pista: busca «Runge's theorem rational approximation complex analysis».
5. ¿Qué es el primer grupo de homología $H_1$ de un espacio y cuánto vale para el plano sin dos puntos?
   Pista: busca «first homology group plane minus two points».

## Para saber más

### Para saber más

- [Cauchy's integral theorem](https://en.wikipedia.org/wiki/Cauchy%27s_integral_theorem) · las versiones del teorema, incluida la homológica, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · el índice de una curva y sus usos, en inglés
- [Simply connected space](https://en.wikipedia.org/wiki/Simply_connected_space) · las definiciones equivalentes, en inglés
- [Cauchy's integral formula](https://en.wikipedia.org/wiki/Cauchy%27s_integral_formula) · la fórmula y sus derivadas, en inglés
- [Sokhotski-Plemelj theorem](https://en.wikipedia.org/wiki/Sokhotski%E2%80%93Plemelj_theorem) · el salto de una integral de tipo Cauchy, en inglés
- [numpy.unwrap](https://numpy.org/doc/stable/reference/generated/numpy.unwrap.html) · corregir los saltos de 2\pi para contar vueltas, en inglés
- [SVG fill-rule](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill-rule) · la regla nonzero y evenodd, en inglés
- [mpmath: quad](https://mpmath.org/doc/current/calculus/integration.html) · integrar sobre una poligonal en el plano complejo, en inglés
