---
titulo: "Series de Laurent y singularidades aisladas"
curso: "Variable compleja"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series de Laurent y singularidades aisladas

*Una serie de Taylor describe una función cerca de un punto donde es holomorfa. ¿Qué pasa cerca de un punto donde falla? Este capítulo responde con las series de Laurent, que se desarrollan en un anillo y llevan potencias negativas, y con ellas clasifica las singularidades aisladas en tres tipos: evitables, polos y esenciales. Demuestra el teorema de Riemann (una función acotada cerca de una singularidad la tiene evitable) y el de Casorati-Weierstrass (cerca de una esencial, la función se acerca a todo valor), enuncia el gran teorema de Picard y termina con las funciones meromorfas y el punto del infinito. El ejemplo que lo recorre es e^(1/z), cuyo coloreado de dominio repite todos los colores a cualquier escala.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) probó que una función holomorfa en un disco es igual a su serie de Taylor en todo el disco. Falta lo que ocurre cuando el centro del desarrollo es un punto donde la función **no** es holomorfa, como $1/z$ en $0$ o $e^{1/z}$ en $0$: ahí no hay serie de Taylor, pero sí una serie con potencias negativas, válida en un anillo. De sus coeficientes se lee si la función se puede arreglar en el punto, si explota como una potencia o si se comporta de forma salvaje. El coeficiente de $1/(z-a)$, $c_{-1}$, se usará en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) para calcular integrales; aquí solo se lo nombra. Se usan el coloreado del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), la integral y el índice del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) y Taylor y Liouville del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

## Determinaciones del logaritmo y módulos de periodicidad

> **Imagínalo así.** Un caminante rodea un lago con una brújula que, además de la dirección, cuenta las vueltas. Al volver al punto de partida la dirección es la misma, pero el contador no. Ese número de más es lo que un logaritmo «gana» al dar la vuelta: su módulo de periodicidad. Si el caminante no rodea ningún agujero, el contador vuelve a cero.

El logaritmo, con sus infinitas **determinaciones** (*determinations*, o ramas), es del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), y que $\oint dz/z=2\pi i$ es del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html). Aquí se juntan en una sola idea que servirá para las series de Laurent. La pregunta es para qué funciones $f$ tiene sentido hablar de $\log f$.

**Definición 9.1** (determinación del logaritmo de f). Sea $f$ holomorfa en un abierto $\Omega$ y sin ceros. Una **determinación del logaritmo** (*determination of the logarithm*) de $f$ en $\Omega$ es una función holomorfa $L:\Omega\to\mathbb C$ con $e^{L}=f$. Derivando, $L'=f'/f$: la derivada logarítmica es la que hay que integrar. Si $L$ existe y $\Omega$ es una región, las demás son $L+2\pi ik$, $k\in\mathbb Z$ (la diferencia de dos determinaciones es continua con valores en $2\pi i\mathbb Z$, luego constante).

Para una curva cerrada $\gamma$ en $\Omega$ se define su **periodo** (*period*) como $P(\gamma)=\oint_\gamma\dfrac{f'}{f}\,dz$, y el **módulo de periodicidad** (*period module*) de $f$ es el conjunto $\{P(\gamma)\}$ de todos los periodos. Es la medida de cuánto crece un logaritmo continuo al volver al punto de partida.

**Proposición 9.2** (los periodos son múltiplos enteros de 2πi). Si $f$ es holomorfa y sin ceros en $\Omega$ y $\gamma$ es una curva cerrada en $\Omega$, entonces $P(\gamma)=2\pi i\,n(f\circ\gamma,0)\in2\pi i\mathbb Z$, donde $n(f\circ\gamma,0)$ es el número de vueltas de la curva imagen alrededor de $0$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-periodo).** La curva $f\circ\gamma$ es cerrada, de clase $C^1$ a trozos y no pasa por $0$. Con $w=f(\gamma(t))$, $dw=f'(\gamma(t))\gamma'(t)\,dt$, así que $\oint_\gamma\frac{f'}{f}dz=\int_a^b\frac{f'(\gamma(t))\gamma'(t)}{f(\gamma(t))}dt=\oint_{f\circ\gamma}\frac{dw}{w}=2\pi i\,n(f\circ\gamma,0)$, y el índice es un entero por el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html). $\blacksquare$

∎

*Diagrama: **Un periodo se ve como vueltas.** A la izquierda, la imagen de la circunferencia $\lvert z\rvert=1$ por $f(z)=z^2e^z$: una curva que da dos vueltas antihorarias alrededor de $0$. A la derecha, el argumento continuo de $f(e^{it})$, que sube de $0$ a $4\pi$ mientras $t$ recorre la circunferencia. El periodo vale $2\pi i\cdot2=4\pi i$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-1))

**Teorema 9.3** (cuándo existe el logaritmo). Sea $f$ holomorfa y sin ceros en una región $\Omega$. Existe una determinación del logaritmo de $f$ en $\Omega$ si y solo si todos los periodos de $f$ son $0$.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-existe-log).** Si existe $L$, entonces $f'/f=L'$ tiene primitiva y su integral sobre toda curva cerrada es $0$ (teorema fundamental, [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)). Al revés, si todos los periodos son $0$, la integral de $f'/f$ no depende del camino. Se fija $a\in\Omega$, se elige $c$ con $e^c=f(a)$ y se define $L(z)=c+\int_a^zf'/f$ por cualquier camino; es holomorfa con $L'=f'/f$. Entonces $(fe^{-L})'=(f'-fL')e^{-L}=0$, así que $fe^{-L}$ es constante, y vale $f(a)e^{-c}=1$. Por tanto $e^L=f$. $\blacksquare$

∎

El caso favorable ya se conoce: si $\Omega$ es simplemente conexa, todos los periodos son $0$ y el logaritmo existe siempre (parte (c) del [teorema del cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva)). El caso favorable ya se conoce: si $\Omega$ es simplemente conexa, todos los periodos son $0$ y el logaritmo existe siempre (parte (c) del [teorema del cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva)). Dos ejemplos fijan la idea. Para $f(z)=z$ en $\mathbb C\setminus\{0\}$ el periodo de la circunferencia unidad es $\oint dz/z=2\pi i\ne0$: es otra forma del teorema del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), que no hay un logaritmo continuo en todo el plano pinchado. Para $f(z)=e^{1/z}$ la derivada logarítmica es $f'/f=-1/z^2$, que tiene la primitiva $1/z$ en $\mathbb C\setminus\{0\}$: todos los periodos son $0$ y **sí** hay logaritmo, y sus determinaciones son

$$
L_k(z)=\frac1z+2\pi ik,\qquad k\in\mathbb Z .\tag{9.1}
$$

Esto explica el coloreado de $e^{1/z}$. Como $1/z=u+iv$ con $u=\operatorname{Re}(1/z)=x/\lvert z\rvert^2$ y $v=\operatorname{Im}(1/z)=-y/\lvert z\rvert^2$, se tiene $e^{1/z}=e^ue^{iv}$: el **argumento** de $f$ es $v$ (módulo $2\pi$) y $\log_2\lvert f\rvert=u/\ln2$. El tono depende solo de $v=-y/\lvert z\rvert^2$ y el brillo solo de $u=x/\lvert z\rvert^2$. Las curvas $u=c$ son circunferencias que pasan por el origen y son tangentes al eje imaginario, y las curvas $v=c$ son circunferencias que pasan por el origen y son tangentes al eje real. Cerca de $0$, $\lvert v\rvert$ crece sin cota: el argumento da vueltas sin fin.

> **Laboratorio interactivo: Coloreado de dominio de e^(1/z): haz zoom en el origen y mira aparecer todos los colores una y otra vez**
>
> Baja el semiancho $L$ de la ventana con el deslizador o con los botones: la imagen siempre muestra la rueda de colores completa, a cualquier escala, porque el argumento $\operatorname{Im}(1/z)$ recorre todos los valores. Mueve la sonda (el círculo) con los dos deslizadores o arrástrala sobre la imagen; la lectura da $1/z_0$, $\lvert f(z_0)\rvert=e^{\operatorname{Re}(1/z_0)}$ y el argumento, y cuenta las vueltas de la rueda sobre el segmento del eje imaginario. Arranca en $L=2$ con la sonda en $z_0=1+i$, donde $f(z_0)=e^{(1-i)/2}$.
>
> Baja L con el deslizador o con los botones: la ventana se achica alrededor del origen y la rueda de colores sigue apareciendo completa, una y otra vez, sin importar cuánto acerques. Mueve la sonda (el círculo) con los dos deslizadores, o arrástrala en la imagen. Los anillos de brillo y las franjas de color son circunferencias que pasan por el origen: el módulo depende de Re(1/z) y el color de Im(1/z).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-1

**Observación 9.4** (La galería). **$e^{1/z}$** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) y en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) tiene en $0$ una singularidad esencial y **residuo** (*residue*) $1$ (el coeficiente $c_{-1}$ de su desarrollo, que se calcula abajo). Es holomorfa en $\mathbb C\setminus\{0\}$ y su logaritmo $1/z$ no tiene ningún corte.

Para saber cuáles son los módulos posibles hay que conocer el desarrollo de Laurent; el resultado de esta sección, que en un anillo el módulo de periodicidad está generado por **un solo número**, se demuestra al final de la siguiente.

## El desarrollo de Laurent en un anillo

> **Imagínalo así.** Una dona tiene un agujero en el centro y un borde exterior. Si la función falla en el agujero, lo que ocurre en la dona se separa en dos aportes: el que «viene de afuera», una serie de potencias, y el que «viene del agujero», una serie en potencias de $1/(z-a)$. La función es la suma de los dos.

Un **anillo** (*annulus*) es $A(a;r,R)=\{z:r<\lvert z-a\rvert<R\}$, con $0\le r<R\le\infty$. Una **serie de Laurent** (*Laurent series*) con centro $a$ es una serie doblemente infinita $\sum_{n=-\infty}^{\infty}c_n(z-a)^n$. Se dice que converge cuando convergen sus dos mitades: la **parte regular** (*regular part*) $\sum_{n\ge0}c_n(z-a)^n$ y la **parte principal** (*principal part*) $\sum_{k\ge1}c_{-k}(z-a)^{-k}$. Primero un lema que se usará dos veces.

**Lema 9.5** (la integral sobre circunferencias concéntricas no cambia). Sea $H$ holomorfa en $A(a;r,R)$. La integral $I(\rho)=\oint_{\lvert z-a\rvert=\rho}H\,dz$ no depende de $\rho\in(r,R)$.

**Demostración · [Lema 9.5](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-invariancia).** Con $z=a+\rho e^{it}$, $I(\rho)=\int_0^{2\pi}H(a+\rho e^{it})\,i\rho e^{it}dt$. Como $H$ es de clase $C^\infty$ ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), se puede derivar bajo la integral:

$$
I'(\rho)=\int_0^{2\pi}\big[H'(a+\rho e^{it})\,i\rho e^{2it}+iH(a+\rho e^{it})e^{it}\big]dt .
$$

Como $\frac{d}{dt}H(a+\rho e^{it})=H'(a+\rho e^{it})\,i\rho e^{it}$, el primer sumando es $\int_0^{2\pi}e^{it}\frac{d}{dt}H(\cdots)\,dt=\big[e^{it}H(\cdots)\big]_0^{2\pi}-\int_0^{2\pi}ie^{it}H(\cdots)dt$. El término entre corchetes vale $0$ por periodicidad, y lo que queda cancela al segundo sumando: $I'(\rho)=0$. $\blacksquare$

∎

**Teorema 9.6** (desarrollo de Laurent). Sea $f$ holomorfa en $A=A(a;r,R)$. Entonces, para todo $z\in A$,

$$
f(z)=\sum_{n=-\infty}^{\infty}c_n(z-a)^n,\qquad c_n=\frac1{2\pi i}\oint_{\lvert w-a\rvert=\rho}\frac{f(w)}{(w-a)^{n+1}}\,dw ,\tag{9.2}
$$

con cualquier $\rho\in(r,R)$ en la fórmula de $c_n$. La parte regular converge en $\lvert z-a\rvert<R$ y la principal en $\lvert z-a\rvert>r$, ambas absoluta y uniformemente en cada subanillo cerrado. Además hay **unicidad**: si $f(z)=\sum b_n(z-a)^n$ con convergencia uniforme sobre una circunferencia $\lvert z-a\rvert=\rho$, entonces $b_n=c_n$ para todo $n$. Y vale la desigualdad $\lvert c_n\rvert\le M(\rho)\rho^{-n}$, con $M(\rho)=\max_{\lvert z-a\rvert=\rho}\lvert f\rvert$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-laurent).** *Paso 1: la fórmula de Cauchy en el anillo.* Sean $r<\rho_1<\lvert z-a\rvert<\rho_2<R$. La función $g(w)=\frac{f(w)-f(z)}{w-z}$ para $w\ne z$, $g(z)=f'(z)$, es holomorfa en $A$: lejos de $z$ es un cociente, y cerca de $z$, si $f(w)=\sum_{k\ge0}\alpha_k(w-z)^k$ (Taylor, [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), entonces $g(w)=\sum_{k\ge1}\alpha_k(w-z)^{k-1}$ es una serie de potencias. Por el lema, $\oint_{\rho_2}g=\oint_{\rho_1}g$ (las dos con $\lvert w-a\rvert=\rho_j$). Escribiendo $g$ y usando que $\oint_{\rho_2}\frac{dw}{w-z}=2\pi i$ (el índice de la circunferencia de radio $\rho_2$ en un punto de su disco es $1$) y $\oint_{\rho_1}\frac{dw}{w-z}=0$ ($z$ queda fuera de la circunferencia de radio $\rho_1$; [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), se obtiene

$$
f(z)=\frac1{2\pi i}\oint_{\rho_2}\frac{f(w)}{w-z}dw-\frac1{2\pi i}\oint_{\rho_1}\frac{f(w)}{w-z}dw .\tag{9.3}
$$

*Paso 2: desarrollar cada integral.* En $\lvert w-a\rvert=\rho_2$ vale $\frac1{w-z}=\sum_{n\ge0}\frac{(z-a)^n}{(w-a)^{n+1}}$, con convergencia uniforme en $w$ (cociente $\lvert z-a\rvert/\rho_2<1$), de modo que se integra término a término y la primera integral es $\sum_{n\ge0}c_n(z-a)^n$ con $c_n$ como en [(9.2)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-laurent). En $\lvert w-a\rvert=\rho_1$ vale $-\frac1{w-z}=\frac1{(z-a)-(w-a)}=\sum_{k\ge0}\frac{(w-a)^k}{(z-a)^{k+1}}$, uniforme porque $\rho_1/\lvert z-a\rvert<1$, y menos la segunda integral es $\sum_{k\ge0}\big[\tfrac1{2\pi i}\oint f(w)(w-a)^kdw\big](z-a)^{-k-1}=\sum_{n\le-1}c_n(z-a)^n$ con $n=-k-1$. Por el lema, la fórmula de $c_n$ da el mismo valor con $\rho_1$ que con $\rho_2$ (o cualquier $\rho$), porque $f(w)(w-a)^{-n-1}$ es holomorfa en $A$.

*Paso 3: convergencia y cota.* La estimación $ML$ del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) en la fórmula de $c_n$ da $\lvert c_n\rvert\le M(\rho)\rho^{-n}$ para todo $\rho\in(r,R)$. Para $n\ge0$ y $\lvert z-a\rvert<\rho<R$ queda $\lvert c_n(z-a)^n\rvert\le M(\rho)(\lvert z-a\rvert/\rho)^n$, geométrica convergente: la parte regular converge en $\lvert z-a\rvert<R$. Para $n=-k$, $k\ge1$, y $\rho>r$ con $\rho<\lvert z-a\rvert$, $\lvert c_{-k}(z-a)^{-k}\rvert\le M(\rho)(\rho/\lvert z-a\rvert)^k$: la parte principal converge en $\lvert z-a\rvert>r$. El criterio $M$ de Weierstrass da la convergencia uniforme en subanillos cerrados.

*Paso 4: unicidad.* Si $f=\sum b_n(z-a)^n$ uniformemente sobre $\lvert z-a\rvert=\rho$, se multiplica por $(z-a)^{-k-1}$ y se integra término a término: $\oint(z-a)^{n-k-1}dz=2\pi i$ si $n=k$ y $0$ en otro caso (cap. 6), de modo que $\oint f(z)(z-a)^{-k-1}dz=2\pi i\,b_k$, es decir $b_k=c_k$. $\blacksquare$

∎

*Diagrama: **De dónde salen las dos mitades.** Un anillo de centro $a$ entre un hueco interior de radio $r$ (donde $f$ puede fallar) y un radio exterior $R$. Dentro, dos circunferencias, $\rho_1$ y $\rho_2$, las dos recorridas en sentido antihorario (el signo $-$ de la fórmula equivale a recorrer $\rho_1$ en sentido horario), con el punto $z$ entre ellas. A la derecha, la fórmula de Cauchy del anillo: la integral exterior da la parte regular, que converge hasta $R$, y la interior la parte principal, que converge desde $r$; los coeficientes no dependen de la circunferencia elegida.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-2))

Si $r=0$ y $f$ es holomorfa en todo el disco, $c_n=0$ para $n<0$ (el integrando es holomorfo y su integral es $0$) y la serie de Laurent es la de Taylor. Si solo lo es en $0<\lvert z-a\rvert<R$, la parte principal recoge lo que falla en $a$.

La unicidad tiene una consecuencia que sorprende al principio: una misma función tiene **varios** desarrollos de Laurent según el anillo. Es la galería: $1/(z(z-1))$ se descompone en fracciones simples como $\frac1{z-1}-\frac1z$. En $0<\lvert z\rvert<1$, $\frac1{z-1}=-\sum_{n\ge0}z^n$, y entonces

$$
\frac1{z(z-1)}=-\frac1z-1-z-z^2-\cdots\qquad(0<\lvert z\rvert<1).\tag{9.4}
$$

En $\lvert z\rvert>1$, $\frac1{z-1}=\frac1z\cdot\frac1{1-1/z}=\sum_{n\ge1}z^{-n}$, y entonces

$$
\frac1{z(z-1)}=\frac1{z^2}+\frac1{z^3}+\frac1{z^4}+\cdots\qquad(\lvert z\rvert>1).\tag{9.5}
$$

No hay contradicción con la unicidad: son anillos distintos, separados por la circunferencia $\lvert z\rvert=1$, que pasa por el polo $z=1$. El coeficiente $c_{-1}$ vale $-1$ en el primer anillo y $0$ en el segundo (los dos polos juntos suman $-1+1$), y alrededor de $1$, en $0<\lvert z-1\rvert<1$, el desarrollo es $\frac1{z-1}-1+(z-1)-\cdots$ con $c_{-1}=1$.

**Observación 9.7** (La galería). **$\dfrac1{z(z-1)}$** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)) tiene dos polos simples, en $0$ y en $1$, y dos desarrollos de Laurent alrededor de $0$ según el anillo: [(9.4)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-g-dentro) y [(9.5)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-g-fuera). Su hermana $1/(z(z-2))$ es del [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html).

*Diagrama: **$1/(z(z-1))$ en el plano.** El coloreado de dominio con sus dos polos (colores horarios) en $0$ y en $1$, y dos circunferencias unitarias, la de centro $0$ y la de centro $1$, que reparten el plano en anillos. A la derecha, los tres desarrollos de Laurent de las tres regiones y el valor de $c_{-1}$ en cada una. La rueda de colores es la del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-3))

> **Laboratorio interactivo: Mueve el anillo de un desarrollo de Laurent y mira cambiar los coeficientes al cruzar una singularidad**
>
> Elige una función de la lista y arrastra el punto de la circunferencia $\lvert z-a\rvert=\rho$ (o usa el deslizador); también puedes mover el centro $a$. El anillo sombreado es el más grande alrededor de $a$ que contiene a la circunferencia sin singularidades. Las barras muestran los coeficientes $c_n$ de $n=-6$ a $6$, calculados con la fórmula integral. Cuando la circunferencia cruza una singularidad, los coeficientes cambian de golpe. Arranca con $1/(z(z-1))$, $a=0$ y $\rho=0{,}5$, donde $c_{-1}=c_0=c_1=\cdots=-1$; con $\rho=2$ queda $c_{-2}=c_{-3}=\cdots=1$ y $c_{-1}=0$.
>
> Arrastra el punto de la circunferencia (o usa el deslizador de ρ) y cruza una singularidad: los coeficientes se calculan con c_n = (1/2πi)∮ f(w)(w − a)^−n−1 dw sobre la circunferencia, y cambian de golpe al pasar de un anillo al siguiente. Cambia también el centro a. Las barras usan escala logarítmica con signo (hacia arriba positivo, hacia abajo negativo).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-2

La unicidad y la invariancia dan también el resultado anunciado en la sección anterior.

**Corolario 9.8** (logaritmos en un anillo). Sea $f$ holomorfa y sin ceros en $A=A(a;r,R)$, y sea $m=\frac1{2\pi i}\oint_{\lvert z-a\rvert=\rho}\frac{f'}{f}dz\in\mathbb Z$. Entonces $f(z)=(z-a)^me^{h(z)}$ con $h$ holomorfa en $A$, y el módulo de periodicidad de $f$ en $A$ es $2\pi i\,m\,\mathbb Z$. En particular, $f$ tiene un logaritmo holomorfo en $A$ si y solo si $m=0$.

**Demostración · [Corolario 9.8](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-log-anillo).** La integral no depende de $\rho$ por el lema de invariancia, y es entera por la proposición [Proposición 9.2](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-periodo). Sea $g=f/(z-a)^m$, que es holomorfa y sin ceros en $A$, con $g'/g=f'/f-m/(z-a)$ y $c_{-1}(g'/g)=\frac1{2\pi i}\oint g'/g=m-m=0$. La serie de Laurent de $g'/g$ en $A$ no tiene el término $(z-a)^{-1}$, así que se puede tomar primitiva término a término, $h(z)=\sum_{n\ne-1}c_n(z-a)^{n+1}/(n+1)$, que converge en $A$ (dividir por $n+1$ no cambia los radios). Entonces $(ge^{-h})'=0$ y $g=Ke^{h}$; absorbiendo $K=e^{\kappa}$ en $h$ queda $f=(z-a)^me^{h}$. Con esa forma, $f'/f=m/(z-a)+h'$, y como $h'$ tiene primitiva, el periodo de una curva cerrada $\gamma$ en $A$ es $m\oint_\gamma\frac{dz}{z-a}=2\pi i\,m\,n(\gamma,a)$; como $n(\gamma,a)$ toma todos los valores enteros (círculos recorridos varias veces), el módulo es $2\pi im\mathbb Z$. $\blacksquare$

∎

Por eso $e^{1/z}$ ($m=0$) tiene logaritmo y $z$ ($m=1$) no, y por eso $z^2e^z$ del diagrama 1 ($m=2$) tiene el módulo $4\pi i\mathbb Z$.

### Práctica (en la terminal): Calcula con SymPy los desarrollos de Laurent de 1/(z(z − 1)) en 0 < |z| < 1 y en |z| > 1

Vas a calcular con `sympy.series` los dos desarrollos de la galería y a comprobarlos en un punto de cada anillo. Trabajas en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `laurent.py` y ejecútalo con `python laurent.py`. Para el anillo exterior sustituye $z=1/w$ y desarrolla en $w=0$: es la idea de la sección final del capítulo.

```
"""Desarrollos de Laurent de 1/(z(z - 1)) en 0 < |z| < 1 y en |z| > 1, con SymPy.

Uso: python laurent.py
"""
import sympy as sp

z, w = sp.symbols("z w")
f = 1 / (z * (z - 1))

# Anillo 0 < |z| < 1: serie alrededor de 0 (con el término 1/z)
dentro = sp.series(f, z, 0, 6).removeO()
print("0 < |z| < 1:  ", dentro)

# Anillo |z| > 1: se sustituye z = 1/w y se desarrolla en w = 0
fuera_w = sp.series(f.subs(z, 1 / w), w, 0, 7).removeO()
fuera = sp.expand(fuera_w.subs(w, 1 / z))
print("|z| > 1:      ", fuera)

# Comprobación numérica en un punto de cada anillo
for punto, serie, nombre in [(0.5, dentro, "z = 0,5"), (2.0, fuera, "z = 2   ")]:
    exacto = float(f.subs(z, punto))
    aprox = float(serie.subs(z, punto))
    print(f"{nombre}: f = {exacto:.6f}, serie truncada = {aprox:.6f}")
```

2. En esta máquina la salida fue:

```
0 < |z| < 1:   -z**5 - z**4 - z**3 - z**2 - z - 1 - 1/z
|z| > 1:       z**(-2) + z**(-3) + z**(-4) + z**(-5) + z**(-6)
z = 0,5: f = -4.000000, serie truncada = -3.968750
z = 2   : f = 0.500000, serie truncada = 0.484375
```

3. Cambia `f` por `1 / (z * (z - 2))` y compara con los coeficientes $-\tfrac12,-\tfrac14,-\tfrac18,\dots$ en $0<\lvert z\rvert<2$.

**Qué observar:** que es la misma función con dos desarrollos distintos según el anillo: el primero tiene parte principal ($-1/z$) y potencias positivas; el segundo solo potencias negativas. Cada serie truncada se acerca al valor exacto solo en su propio anillo (en $z=0{,}5$ la del anillo exterior daría un valor sin sentido, porque $0{,}5$ no está en $\lvert z\rvert>1$).

## Singularidades evitables, polos y esenciales

> **Imagínalo así.** Una grieta en un vidrio puede ser de tres clases: un rasguño que se repara y deja el vidrio liso (evitable), un pozo cuya profundidad crece sin límite hacia el centro (un polo, con su orden como rapidez) o un astillado en infinitos fragmentos cada vez más finos (esencial). La parte principal de Laurent es la radiografía que las distingue.

Una **singularidad aislada** (*isolated singularity*) de $f$ en $a$ es un punto donde $f$ no está definida o no es holomorfa, pero lo es en un disco pinchado $0<\lvert z-a\rvert<R$. En ese anillo, con $r=0$, el desarrollo de Laurent existe, y se clasifica por su parte principal.

**Definición 9.9** (tipos de singularidad aislada). Sea $\sum c_n(z-a)^n$ el desarrollo de Laurent de $f$ en $0<\lvert z-a\rvert<R$. La singularidad en $a$ es:

- **evitable** (*removable*) si $c_{-k}=0$ para todo $k\ge1$ (la parte principal es cero);
- un **polo de orden $m$** (*pole*) si $c_{-m}\ne0$ y $c_{-k}=0$ para $k>m$ (la parte principal tiene un número finito de términos; con $m=1$, polo **simple**);
- **esencial** (*essential*) si $c_{-k}\ne0$ para infinitos $k$.

Ejemplos con las cifras de la galería: $\frac{\operatorname{sen}z}{z}=1-\frac{z^2}{6}+\cdots$ es evitable en $0$ (valor $1$); $\frac{e^z}{z^3}=\frac1{z^3}+\frac1{z^2}+\frac1{2z}+\frac16+\cdots$ es un polo de orden $3$ con $c_{-1}=\tfrac12$; $\frac{1-\cos z}{z^4}=\frac1{2z^2}-\frac1{24}+\cdots$ es un polo de orden $2$; y $e^{1/z}=\sum_{n\ge0}\frac{z^{-n}}{n!}=1+\frac1z+\frac1{2z^2}+\cdots$ es esencial en $0$, con $c_{-1}=1$. La parte principal de un polo de una racional son sus fracciones simples ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)).

La clasificación se puede hacer sin calcular la serie, mirando cómo se porta $\lvert f\rvert$ cerca del punto. Para el primer caso basta una cota.

**Teorema 9.10** (Riemann de la singularidad evitable). Sea $f$ holomorfa en $0<\lvert z-a\rvert<R$. Son equivalentes: (i) $f$ se extiende a una función holomorfa en $D(a,R)$; (ii) $f$ está acotada cerca de $a$; (iii) $\lim_{z\to a}(z-a)f(z)=0$. En ese caso $f(a)=\lim_{z\to a}f(z)=c_0$.

**Demostración · [Teorema 9.10](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-riemann).** (i)⇒(ii)⇒(iii) es inmediato ((ii)⇒(iii) porque $\lvert(z-a)f\rvert\le M\lvert z-a\rvert\to0$). Falta (iii)⇒(i). Para $k\ge1$ y $0<\rho<R$, la fórmula de los coeficientes y la estimación $ML$ dan $\lvert c_{-k}\rvert=\big\lvert\frac1{2\pi i}\oint_{\lvert w-a\rvert=\rho}f(w)(w-a)^{k-1}dw\big\rvert\le\rho^{k}\max_{\lvert w-a\rvert=\rho}\lvert f\rvert$. Por (iii), para todo $\epsilon>0$ y $\rho$ pequeño, $\max\lvert f\rvert\le\epsilon/\rho$, y entonces $\lvert c_{-k}\rvert\le\epsilon\rho^{k-1}\le\epsilon R^{k-1}$. Como $\epsilon$ es arbitrario, $c_{-k}=0$ para todo $k\ge1$: la parte principal es $0$ y $f=\sum_{n\ge0}c_n(z-a)^n$, que es holomorfa en $D(a,R)$ con valor $c_0$ en $a$. $\blacksquare$

∎

Para los polos, la caracterización es por el comportamiento al infinito de $\lvert f\rvert$.

**Teorema 9.11** (caracterización de los polos). Sea $f$ holomorfa en $0<\lvert z-a\rvert<R$ y $m\ge1$. Son equivalentes: (i) $f$ tiene en $a$ un polo de orden $m$; (ii) $f(z)=g(z)/(z-a)^m$ con $g$ holomorfa en $D(a,R)$ y $g(a)\ne0$; (iii) $\lvert f(z)\rvert\to\infty$ cuando $z\to a$ y $1/f$ (con $1/f(a):=0$) tiene un cero de orden $m$ en $a$. En ese caso $\lim_{z\to a}(z-a)^mf(z)=c_{-m}\ne0$.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-polos).** (i)⇒(ii): $g(z)=(z-a)^mf(z)=\sum_{n\ge-m}c_n(z-a)^{n+m}$ es una serie de potencias que converge en $D(a,R)$, con $g(a)=c_{-m}\ne0$. (ii)⇒(iii): cerca de $a$, $\lvert g\rvert\ge\lvert g(a)\rvert/2>0$, así que $\lvert f\rvert\ge\frac{\lvert g(a)\rvert}{2}\lvert z-a\rvert^{-m}\to\infty$; y $1/f=(z-a)^m/g$ es holomorfa en $a$ con un cero de orden $m$. (iii)⇒(i): si $1/f=(z-a)^mh$ con $h$ holomorfa y $h(a)\ne0$ (Taylor), $f=(z-a)^{-m}(1/h)$ y $1/h=\sum d_n(z-a)^n$ con $d_0\ne0$ cerca de $a$; por la unicidad el desarrollo de $f$ es $\sum_{n\ge0}d_n(z-a)^{n-m}$: parte principal con $m$ términos y $c_{-m}=d_0\ne0$. El límite sale de (ii). $\blacksquare$

∎

Una consecuencia es la **tricotomía** (*trichotomy*): o existe $\lim f(z)$ finito (evitable); o $\lvert f\rvert\to\infty$ (polo: $1/f\to0$ está acotada, por Riemann se extiende con valor $0$ y su cero tiene orden finito); o **no existe límite en $\hat{\mathbb C}$** y la singularidad es esencial.

*Diagrama: **Los tres tipos, coloreados.** $\frac{\operatorname{sen}z}{z}$ (evitable: cerca de $0$ el color es uniforme, porque el límite es $1$), $1/z^2$ (polo de orden $2$: los colores dan dos vueltas horarias y los anillos se aprietan) y $e^{1/z}$ (esencial: la rueda de colores se repite sin fin). Debajo de cada uno, su parte principal y lo que pasa con el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-4))

*Diagrama: **Clasificar una singularidad aislada.** ¿Está $f$ acotada cerca de $a$? Si sí, es evitable (Riemann). Si no, ¿tiende $\lvert f\rvert$ a $\infty$? Si sí, es un polo cuyo orden $m$ es el mayor $k$ con $c_{-k}\ne0$. Si no, es esencial. A la derecha, la misma decisión con la serie de Laurent: ningún término de la parte principal, un número finito o infinitos.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-5))

> **Laboratorio interactivo: Clasificador: escribe f y un punto y mira calcularse paso a paso la parte principal y decidirse si es evitable, polo o esencial**
>
> Elige una función de la galería o escribe la tuya (el analizador es propio: números, `z`, `i`, `pi`, `e`, `+ - * / ^`, paréntesis y las funciones `exp`, `sin`, `cos`, `tan`, `sinh`, `cosh`, `log` y `sqrt`; nunca se evalúa texto como código) y un punto $a$. El laboratorio calcula los coeficientes de Laurent con la fórmula integral sobre una circunferencia pequeña, muestra la parte principal y decide el tipo; a la derecha ves el coloreado de $f$ alrededor de $a$. Arranca con $1/(z(z-1))$ en $a=0$: polo simple con $c_{-1}=-1$.
>
> El laboratorio elige una circunferencia pequeña |z − a| = ρ donde f es holomorfa, calcula en ella los coeficientes de Laurent c_n = (1/2πi)∮ f(w)(w − a)^−n−1 dw y decide: sin parte principal, evitable; una parte principal finita, polo (el orden es el mayor k con c_−k ≠ 0); infinitos términos, esencial. La imagen es el coloreado de f alrededor de a.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-3

## El teorema de Casorati-Weierstrass

> **Imagínalo así.** En un pueblo extraño, por mucho que te acerques al centro y por pequeño que sea el vecindario que mires, siempre hay alguien cuyo premio está tan cerca como quieras del número que pediste. Es lo que hace una función cerca de una singularidad esencial.

El caso evitable y el del polo tienen imágenes controladas: en un entorno pequeño de un evitable, $f$ queda cerca de $c_0$, y en uno de un polo, $\lvert f\rvert$ es enorme. En una esencial ocurre lo contrario, y de forma radical.

**Teorema 9.12** (Casorati-Weierstrass). Si $f$ tiene una singularidad esencial aislada en $a$, entonces para todo $\delta>0$ pequeño la imagen $f\big(\{0<\lvert z-a\rvert<\delta\}\big)$ es **densa** (*dense*) en $\mathbb C$: para todo $w_0\in\mathbb C$ y todo $\epsilon>0$ hay $z$ con $0<\lvert z-a\rvert<\delta$ y $\lvert f(z)-w_0\rvert<\epsilon$. Recíprocamente, si una singularidad aislada tiene esa propiedad, es esencial.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-casorati).** Por contradicción: supón que existen $w_0\in\mathbb C$, $\epsilon>0$ y $\delta>0$ con $\lvert f(z)-w_0\rvert\ge\epsilon$ en $0<\lvert z-a\rvert<\delta$. Entonces $g(z)=\dfrac1{f(z)-w_0}$ es holomorfa en ese disco pinchado y $\lvert g\rvert\le1/\epsilon$. Por el teorema de Riemann [Teorema 9.10](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-riemann), $g$ se extiende a una función holomorfa en $D(a,\delta)$. Hay dos casos. Si $g(a)\ne0$, $f=w_0+1/g$ es holomorfa en $a$ y la singularidad es evitable. Si $g(a)=0$, $g$ no es idénticamente cero y tiene un cero de orden $m\ge1$ en $a$; entonces $f-w_0=1/g$ cumple [Teorema 9.11](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-polos) (iii) y $f$ tiene un polo de orden $m$. En ambos casos $a$ no es esencial: contradicción. Para el recíproco, la imagen de un entorno de una singularidad evitable queda cerca de $c_0$ y la de un polo queda fuera de un disco grande: ninguna es densa. $\blacksquare$

∎

*Diagrama: **La demostración en un esquema.** Se supone que la imagen no es densa; entonces $g=1/(f-w_0)$ es acotada, Riemann la extiende, y según $g(a)$ valga o no $0$, $f$ resulta evitable o con un polo. Ninguna de las dos es una singularidad esencial.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-6))

> **Laboratorio interactivo: Elige un valor w y un radio, y mira al laboratorio encontrar z cerca de 0 con e^(1/z) cerca de w: Casorati-Weierstrass**
>
> Elige $w$ (arrastra el punto o usa los deslizadores de módulo y argumento) y el radio $r$. A la derecha se amplía el disco $\lvert z\rvert<r$ y se dibujan las soluciones exactas de $e^{1/z}=w$ que caen dentro. La lectura da la primera solución dentro del disco, su módulo y la comprobación $e^{1/z_k}=w$. Baja $r$: siempre quedan infinitas. Con $w=0$ no hay ninguna. Arranca con $w=i$ y $r=0{,}2$: $\lvert z_k\rvert=0{,}127324;\ 0{,}015527;\ 0{,}001588$ para $k=1,10,100$.
>
> Arrastra w (izquierda) o usa los deslizadores: la lista de soluciones de e^1/z = w es z_k = 1/(Log w + 2πik). A la derecha, las que caen dentro del disco |z| < r (el disco se amplía para llenar la imagen). Baja r: siempre quedan infinitas, cada vez más pegadas al origen. Con w = 0 no hay ninguna.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-4

## e^(1/z): todos los valores cerca del origen (el teorema de Picard, enunciado)

> **Imagínalo así.** Casorati dice que el pueblo reparte premios «cerca de» cualquiera que pidas. Para $e^{1/z}$ ocurre más: reparte **exactamente** cada premio, infinitas veces, en cualquier vecindario; solo se niega a dar el cero. Picard dice que esa es, a lo más, la única negativa posible.

Para $e^{1/z}$ se puede resolver la ecuación $e^{1/z}=w$ a mano, usando lo que se sabe del logaritmo ([cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)).

**Proposición 9.13** (las soluciones de e^(1/z) = w). Si $w\ne0$, las soluciones de $e^{1/z}=w$ en $z\ne0$ son

$$
z_k=\frac1{\operatorname{Log}w+2\pi ik},\qquad k\in\mathbb Z\quad(k\ne0\text{ si }w=1),\tag{9.6}
$$

todas distintas, con $\lvert z_k\rvert\to0$ cuando $\lvert k\rvert\to\infty$. Si $w=0$, no hay solución.

**Demostración · [Proposición 9.13](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-exp-valores).** $e^{u}=w$ equivale a $u\in\log w=\operatorname{Log}w+2\pi i\mathbb Z$ ([cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)); con $u=1/z$ queda $z=1/u$, que existe cuando $u\ne0$. Se tiene $u=0$ solo si $\operatorname{Log}w+2\pi ik=0$, es decir $\ln\lvert w\rvert=0$ y $\operatorname{Arg}w=-2\pi k\in(-\pi,\pi]$, lo que obliga a $k=0$ y $w=1$. Los $u_k=\operatorname{Log}w+2\pi ik$ son distintos y $\lvert u_k\rvert\ge2\pi\lvert k\rvert-\lvert\operatorname{Log}w\rvert\to\infty$, luego $\lvert z_k\rvert\to0$. Como $e^u\ne0$ para todo $u$, $w=0$ no se alcanza. $\blacksquare$

∎

Las cifras de la galería, con $w=i$ ($\operatorname{Log}i=i\pi/2$), son $\lvert z_k\rvert=1/(\pi/2+2\pi k)$:

| $k$ | $\lvert z_k\rvert$ |
|---|---|
| 1 | 0,127324 |
| 10 | 0,015527 |
| 100 | 0,001588 |

En cada disco $\lvert z\rvert<r$ caen las soluciones con $\lvert k\rvert$ grande, que son infinitas. Hay además una imagen geométrica: como $\operatorname{Re}(1/z_k)=\ln\lvert w\rvert$ para todo $k$, **todas las soluciones están sobre la circunferencia de nivel $\operatorname{Re}(1/z)=\ln\lvert w\rvert$**, una circunferencia que pasa por el origen, y en ella se amontonan hacia $0$, a razón de $2\pi$ de argumento de $1/z$ por solución.

*Diagrama: **$e^{1/z}$ a dos escalas.** El coloreado de dominio de $e^{1/z}$ en el cuadrado de lado $3$ y, a la derecha, el cuadrado diez veces más pequeño del centro: la imagen es cualitativamente la misma, con la rueda completa repitiéndose. Debajo, las fórmulas $\arg f=\operatorname{Im}(1/z)$ y $\log_2\lvert f\rvert=\operatorname{Re}(1/z)/\ln2$ y el comportamiento en cada semiplano.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-7))

*Diagrama: **Las soluciones de $e^{1/z}=w$.** Con $w$ de módulo $e^2$ y argumento $\pi/2$, las soluciones $z_k=1/\big(2+i(\pi/2+2\pi k)\big)$ están sobre la circunferencia $\operatorname{Re}(1/z)=2$ (diámetro $1/2$) y se amontonan en $0$. A la derecha, los módulos $\lvert z_k\rvert$ para $w=i$ y para $w=-1$ en $k=1,10,100$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-8))

Esto muestra que Casorati-Weierstrass, que solo asegura que los valores se acercan tanto como se quiera a cada $w_0$, queda corto para $e^{1/z}$: aquí se alcanza todo valor $\neq 0$, infinitas veces. Un teorema profundo dice que pasa siempre.

**Teorema 9.14** (gran teorema de Picard (enunciado)). Si $f$ tiene una singularidad esencial aislada en $a$, entonces en todo disco pinchado $0<\lvert z-a\rvert<\delta$ la función $f$ toma **todos** los valores complejos, con a lo más **un** valor excepcional, y cada valor que toma lo toma infinitas veces. La demostración es larga y se omite (véase *Para saber más*); $e^{1/z}$ muestra que el valor excepcional puede existir, y $\operatorname{sen}(1/z)$ que puede no haber ninguno.

Un corolario conocido es el **pequeño teorema de Picard** (*little Picard theorem*): una función entera no constante omite a lo más un valor ($e^z$ omite $0$). Se deduce del grande: un polinomio no constante toma todos los valores (teorema fundamental del álgebra, [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), y una entera que no es polinomio tiene una singularidad esencial en $\infty$ (sección siguiente).

## Funciones meromorfas y el punto del infinito

> **Imagínalo así.** Una carretera con baches aislados es transitable casi siempre. Una función **meromorfa** es así: holomorfa salvo en polos aislados. El infinito es un bache más: para estudiarlo se da vuelta al mapa con $w=1/z$ y pasa a ser el origen.

**Definición 9.15** (función meromorfa). Una función es **meromorfa** (*meromorphic*) en un abierto $\Omega$ si es holomorfa en $\Omega$ salvo en un conjunto $P$ sin puntos de acumulación en $\Omega$, y cada punto de $P$ es un polo.

Ejemplos: las racionales, $\tan z$, $1/\operatorname{sen}z$ y $\Gamma(z)$ (cap. 12) son meromorfas en $\mathbb C$. La suma y el producto de meromorfas son meromorfas (las singularidades evitables que aparezcan se arreglan), y si $f\not\equiv0$ en una región, $1/f$ también lo es, porque los ceros de $f$ son aislados: las meromorfas en una región forman un **cuerpo** (*field*: se puede sumar, multiplicar y dividir por lo que no es cero, como en $\mathbb Q$ o $\mathbb R$). En cambio $e^{1/z}$ no es meromorfa en $\mathbb C$ (el $0$ es una esencial).

Para estudiar $f$ «en el infinito», se supone $f$ holomorfa en $\{\lvert z\rvert>R_0\}$ y se mira $g(w)=f(1/w)$ en $0<\lvert w\rvert<1/R_0$. Se dice que $f$ tiene en $\infty$ la clase de singularidad que $g$ tiene en $0$. Con el desarrollo de Laurent $f(z)=\sum c_nz^n$ en $\lvert z\rvert>R_0$, se tiene $g(w)=\sum c_nw^{-n}$ y la **parte principal en el infinito** (*principal part at infinity*) es $\sum_{n\ge1}c_nz^n$. Entonces:

- $\infty$ es **evitable** si $c_n=0$ para todo $n\ge1$: existe $\lim_{z\to\infty}f=c_0$ y se define $f(\infty)=c_0$;
- $\infty$ es un **polo de orden $m$** si $c_m\ne0$ y $c_n=0$ para $n>m$: $f(z)\sim c_mz^m$;
- $\infty$ es **esencial** si $c_n\ne0$ para infinitos $n\ge1$.

Con las cuentas de la galería: $z^2$ tiene un polo de orden $2$ en $\infty$; $\frac1{z(z-1)}$ tiene un cero de orden $2$ (evitable, con $f(\infty)=0$); $\frac{z^2-1}{z^2+1}$ es evitable con $f(\infty)=1$; $e^{1/z}$ es evitable con $f(\infty)=1$ (aunque es esencial en $0$); y $e^z$, $\operatorname{sen}z$ son esenciales en $\infty$, porque $e^z=\sum z^n/n!$ tiene infinitos términos. En cambio $\tan z$ no tiene clasificación en $\infty$: sus polos $\pi/2+k\pi$ se acumulan allí, y $\infty$ **no es una singularidad aislada**.

*Diagrama: **El infinito de $f$ es el origen de $g(w)=f(1/w)$.** Tres coloreados de $g$ cerca de $w=0$: $f=z^2$ da $1/w^2$ (polo doble: el infinito es un polo de orden $2$), $f=(z^2-1)/(z^2+1)$ da una $g$ holomorfa en $0$ con valor $1$ (evitable) y $f=e^z$ da $e^{1/w}$ (esencial).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-9))

> **Laboratorio interactivo: Sigue a f(z) cuando |z| crece con la sustitución z = 1/w y mira en la esfera si el infinito es polo, evitable o esencial**
>
> Elige una función y sube $\lvert z\rvert$. A la izquierda, en la esfera de Riemann, el círculo $\lvert z\rvert=R$ y su rayo se acercan al polo norte $N=\infty$. A la derecha, la imagen por $f$ de ese círculo (naranja) y del rayo (azul): se aprieta contra $N$ si el infinito es un polo, contra un punto $c$ si es evitable, y recorre la esfera si es esencial. La lectura clasifica el infinito con los coeficientes de Laurent. Arranca con $z^2$: polo de orden $2$.
>
> A la izquierda, el plano de z envuelto en la esfera: el círculo |z| = R y su rayo se acercan al polo norte N = ∞ al subir R. A la derecha, la imagen por f de ese círculo (naranja) y del rayo (azul). Si f(z) → ∞ el círculo imagen se aprieta contra N (polo); si f(z) → c, contra el punto c (evitable); si recorre la esfera entera (o su cobertura densa) por muy grande que sea R, la singularidad es esencial. Los puntos del lado oculto se dibujan huecos.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-5

Liouville es el teorema de Riemann en el infinito.

**Proposición 9.16** (enteras y su comportamiento en el infinito). Sea $f=\sum c_nz^n$ entera. (a) $\infty$ es evitable si y solo si $f$ es constante; (b) $\infty$ es un polo de orden $m$ si y solo si $f$ es un polinomio de grado $m$; (c) $\infty$ es esencial si y solo si $f$ no es un polinomio (una entera **trascendente**: $e^z$, $\operatorname{sen}z$).

**Demostración · [Proposición 9.16](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-enteras).** Como $f$ es entera, su serie de Taylor es su serie de Laurent en $\lvert z\rvert>R_0$ para todo $R_0$. Las condiciones sobre los $c_n$, $n\ge1$, de la clasificación en el infinito son entonces: ninguno distinto de cero (a: $f=c_0$), un número finito con último $c_m\ne0$ (b: polinomio de grado $m$) o infinitos (c). Para (a), también: si $f$ es acotada, $g(w)=f(1/w)$ lo es, es evitable en $0$ por Riemann, y $f$ es constante. $\blacksquare$

∎

Las únicas meromorfas «sin problemas en el infinito» son las racionales.

**Teorema 9.17** (meromorfas en la esfera de Riemann). Sea $f$ meromorfa en $\mathbb C$ y con $\infty$ evitable o polo (**meromorfa en $\hat{\mathbb C}$**). Entonces $f$ es una función racional (un cociente de polinomios), y recíprocamente.

**Demostración · [Teorema 9.17](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-racionales).** Como $\infty$ no es esencial, no hay polos en $\lvert z\rvert>R_0$ para algún $R_0$; los polos en $\mathbb C$ son entonces los de un disco cerrado, finitos por no acumularse: $a_1,\dots,a_s$. Sea $p_j(z)=\sum_{k=1}^{m_j}c^{(j)}_{-k}(z-a_j)^{-k}$ la parte principal de $f$ en $a_j$, y $q(z)=\sum_{n=1}^{m}c_nz^n$ la parte principal en $\infty$ (un polinomio, o $0$ si $\infty$ es evitable). La función $h=f-\sum_jp_j-q$ tiene en cada $a_j$ una singularidad evitable (se resta justo la parte principal; los demás $p_i$ y $q$ son holomorfos allí), así que es entera; y en $\infty$, $f-q$ tiene parte principal $0$ y cada $p_j\to0$, de modo que $h$ está acotada en $\lvert z\rvert>R_0$, y también en el disco cerrado. Por Liouville ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), $h$ es constante. Entonces $f=\text{cte}+\sum_jp_j+q$ es racional. Recíprocamente, una racional tiene finitos polos y $\infty$ evitable o polo (su orden en $\infty$ es grado del numerador menos grado del denominador). $\blacksquare$

∎

La demostración da de paso la descomposición en fracciones simples del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html): una racional es una constante más las partes principales de sus polos más un polinomio.

*Diagrama: **Quién es quién.** Un mapa de funciones: los polinomios dentro de las enteras y dentro de las racionales; las enteras trascendentes ($e^z$, $\operatorname{sen}z$) con una esencial en $\infty$; las racionales (meromorfas en $\hat{\mathbb C}$) con $\infty$ evitable o polo; y las meromorfas que no son ni lo uno ni lo otro ($\tan z$, $\Gamma$), con polos que se acumulan en $\infty$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-10))

> **En la práctica.** **La serie de Laurent está en el procesamiento de señales.** La **transformada Z** (*Z-transform*) de una señal $x[n]$ (una lista de números, uno por instante $n$) es la serie de Laurent $X(z)=\sum x[n]z^{-n}$, y su **región de convergencia** (*region of convergence*) es un anillo. La misma fórmula $X(z)=z/(z-a)$ describe dos señales según el anillo: en $\lvert z\rvert>\lvert a\rvert$, $x[n]=a^n$ para $n\ge0$ (señal **causal**, *causal*: empieza en el instante $0$ y no tiene pasado); en $\lvert z\rvert<\lvert a\rvert$, $x[n]=-a^n$ para $n<0$ (**anticausal**, *anticausal*: vive solo antes del instante $0$). Son desarrollos análogos a los dos de $1/(z(z-1))$, uno por anillo. `scipy.signal.residuez` da las fracciones simples. En el computador, la aritmética **IEEE 754** (*Institute of Electrical and Electronics Engineers*, norma de coma flotante) hace que con números de NumPy (`np.float64(1.0)/0.0` o `np.divide(1.0, 0.0)`) la división dé `inf` (un polo) y `0.0/0.0` dé `nan`, con un aviso (en Python puro, `1.0/0.0` lanza `ZeroDivisionError`): ninguna arregla sola una evitable como $\operatorname{sen}z/z$ en $0$.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Halla los desarrollos de Laurent de $\dfrac1{z(z-2)}$ en $0<\lvert z\rvert<2$ y en $\lvert z\rvert>2$, y el valor de $c_{-1}$ en cada uno.

**Pista.** Usa $\frac1{z(z-2)}=\frac12\big(\frac1{z-2}-\frac1z\big)$ y desarrolla $\frac1{z-2}$ en serie geométrica de $z/2$ o de $2/z$ según el anillo.

**Solución.** En $0<\lvert z\rvert<2$, $\frac1{z-2}=-\frac12\sum_{n\ge0}(z/2)^n$, luego $f=-\frac1{2z}-\frac14-\frac z8-\frac{z^2}{16}-\cdots$ y $c_{-1}=-\tfrac12$. En $\lvert z\rvert>2$, $\frac1{z-2}=\sum_{n\ge0}2^nz^{-n-1}$, luego $f=\frac12\sum_{n\ge1}2^nz^{-n-1}=\frac1{z^2}+\frac2{z^3}+\frac4{z^4}+\cdots$ y $c_{-1}=0$.

**Ejercicio 9.2** ★☆☆. Clasifica la singularidad en $0$ de: (a) $\frac{\operatorname{sen}z}z$, (b) $\frac{1-\cos z}{z^4}$, (c) $\frac{e^z}{z^3}$, (d) $ze^{1/z}$. Para cada una da la parte principal o el límite.

**Pista.** Desarrolla el numerador en serie y divide; en (d) multiplica la serie de $e^{1/z}$ por $z$.

**Solución.** (a) Evitable, límite $1$. (b) $1-\cos z=\frac{z^2}2-\frac{z^4}{24}+\cdots$, luego $f=\frac1{2z^2}-\frac1{24}+\cdots$: polo de orden $2$. (c) $\frac1{z^3}+\frac1{z^2}+\frac1{2z}+\frac16+\cdots$: polo de orden $3$, $c_{-1}=\tfrac12$. (d) $z+1+\frac1{2z}+\frac1{6z^2}+\cdots$: infinitos términos en la parte principal, esencial, con $c_{-1}=\tfrac12$.

**Ejercicio 9.3** ★☆☆. Di qué clase de singularidad tiene en $\infty$ cada una: $z^2-1$; $\dfrac1{z^2+1}$; $e^{1/z}$; $\dfrac{z^3+1}{z^2-1}$.

**Pista.** Mira el comportamiento de $f(z)$ cuando $\lvert z\rvert\to\infty$, o el desarrollo de $f(1/w)$ en $w=0$.

**Solución.** $z^2-1$: polo de orden $2$. $1/(z^2+1)$: evitable con $f(\infty)=0$ y cero de orden $2$. $e^{1/z}$: evitable con $f(\infty)=1$. $(z^3+1)/(z^2-1)$: grado $3-2=1$, polo simple.

**Ejercicio 9.4** ★★☆. Demuestra que si $f$ tiene un polo de orden $m$ en $a$, entonces $f'/f$ tiene un polo simple en $a$ con $c_{-1}=-m$, y que si $f$ tiene un cero de orden $n$, $c_{-1}(f'/f)=n$.

**Pista.** Escribe $f=(z-a)^{\mp k}g$ con $g(a)\ne0$ y deriva logarítmicamente.

**Solución.** Con $f=(z-a)^{-m}g$, $g(a)\ne0$: $\frac{f'}f=\frac{-m}{z-a}+\frac{g'}g$, y $g'/g$ es holomorfa cerca de $a$ porque $g(a)\ne0$; entonces $f'/f$ tiene un polo simple y su coeficiente de $1/(z-a)$ es $-m$. Con un cero de orden $n$ se tiene $f=(z-a)^ng$ y el mismo cálculo da $+n$. (Este es el hecho que, integrado, cuenta ceros y polos en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html).)

**Ejercicio 9.5** ★★☆. Demuestra que $\operatorname{sen}(1/z)$ tiene una singularidad esencial en $0$ sin calcular su serie de Laurent.

**Pista.** Mira dónde vale $0$ y qué pasaría si fuera evitable o un polo.

**Solución.** $\operatorname{sen}(1/z)$ se anula en $z_k=1/(k\pi)$, que se acumulan en $0$. Si fuera evitable, se extendería a una holomorfa con ceros que se acumulan, luego idénticamente cero (identidad, [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)): falso. Si fuera un polo, $\lvert f\rvert\to\infty$, imposible con $f(z_k)=0$. Queda esencial.

**Ejercicio 9.6** ★★☆. Resuelve $e^{1/z}=-1$ y da los tres $\lvert z_k\rvert$ más grandes.

**Pista.** Usa [(9.6)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-soluciones) con $\operatorname{Log}(-1)=i\pi$.

**Solución.** $z_k=\dfrac1{i\pi(2k+1)}$, puramente imaginarias, con $\lvert z_k\rvert=\dfrac1{\pi\lvert2k+1\rvert}$. Los tres mayores son $0{,}318310$ ($k=0,-1$), $0{,}106103$ ($k=1,-2$) y $0{,}063662$ ($k=2,-3$). Hay infinitas más, con $\lvert z_k\rvert\to0$.

**Ejercicio 9.7** ★★★. Sea $a$ una singularidad aislada de $f$ y supón que $\operatorname{Re}f\le M$ en un disco pinchado alrededor de $a$. Demuestra que $a$ es evitable.

**Pista.** Considera $g=1/(f-M-1)$: está acotada. Luego descarta el caso en que $g(a)=0$ mirando $\operatorname{Re}f$ sobre una dirección bien elegida.

**Solución.** Como $\operatorname{Re}(f-M-1)\le-1$, $\lvert f-M-1\rvert\ge1$ y $g=1/(f-M-1)$ está acotada por $1$; por Riemann se extiende. Si $g(a)\ne0$, $f=M+1+1/g$ es holomorfa en $a$. Si $g(a)=0$ con orden $m\ge1$, $f-M-1=(z-a)^{-m}u(z)$ con $u(a)\ne0$; sea $\varphi$ con $\cos(\arg u(a)-m\varphi)=1$ y $z=a+\epsilon e^{i\varphi}$: $\operatorname{Re}(f-M-1)\approx\epsilon^{-m}\lvert u(a)\rvert\to+\infty$ contradice $\le-1$. Luego solo queda el primer caso.

## Con la IA

### Prompt para la IA: Ponme a prueba clasificando singularidades

```
Dame cinco funciones con una singularidad aislada, de modo que haya al menos una evitable, un polo de orden mayor que $1$ y una esencial. Pídeme que las clasifique y que justifique con la parte principal de Laurent o con el comportamiento de $\lvert f\rvert$. Si me equivoco, dime qué término de la serie decide.
```

### Prompt para la IA: Revisa mi desarrollo de Laurent

```
Te voy a dar una función racional y dos anillos. Te escribiré el desarrollo de Laurent que obtuve en cada anillo. Dime si alguno está mal, en qué anillo es válido de verdad y cuánto vale $c_{-1}$, y pregúntame por qué la misma función tiene desarrollos distintos.
```

## La idea clave

Una serie de Laurent es una serie de Taylor con potencias negativas: la parte regular viene de afuera del anillo y la principal del agujero. Una función tiene un desarrollo distinto en cada anillo limitado por sus singularidades. Cerca de una singularidad aislada la parte principal decide el tipo: vacía, evitable (Riemann: basta que $f$ esté acotada); finita, un polo, cuyo orden es el de la potencia más negativa; infinita, esencial, donde $f$ se acerca a todo valor (Casorati-Weierstrass) y, de hecho, lo toma salvo a lo más uno (Picard). El infinito se estudia con $w=1/z$, y las funciones sin esenciales, incluso en $\infty$, son las racionales. **Cerca de una singularidad aislada, la parte principal de Laurent dice todo lo que importa.**

## Pruébate

### Pruébate

- **¿Por qué una función puede tener varios desarrollos de Laurent con el mismo centro?**
  Respuesta: Porque el desarrollo es válido en un anillo, y la misma función tiene un desarrollo distinto en cada anillo limitado por sus singularidades; por ejemplo, $1/(z(z-1))$ tiene uno en $0<\lvert z\rvert<1$ y otro en $\lvert z\rvert>1$.
- **¿Qué dice el teorema de Riemann sobre una singularidad aislada?**
  Respuesta: Si $f$ está acotada cerca del punto, la singularidad es evitable: la parte principal es cero y poniendo $f(a)=\lim f$ queda holomorfa.
- **¿Cómo se distingue un polo de una singularidad esencial usando $\lvert f\rvert$?**
  Respuesta: En un polo $\lvert f\rvert\to\infty$ al acercarse al punto; en una esencial no existe el límite de $f$ en $\hat{\mathbb C}$.
- **¿Qué es el orden de un polo en términos de la parte principal?**
  Respuesta: Es el mayor $m$ con $c_{-m}\ne0$; equivale a que $(z-a)^mf(z)$ tenga un límite finito distinto de $0$.
- **¿Qué afirma Casorati-Weierstrass y por qué queda corto para $e^{1/z}$?**
  Respuesta: Que cerca de una esencial la imagen de todo disco pinchado es densa; para $e^{1/z}$ se alcanza exactamente todo $w\ne0$, infinitas veces, con $z_k=1/(\operatorname{Log}w+2\pi ik)$.
- **¿Qué valor omite $e^{1/z}$ y qué dice Picard al respecto?**
  Respuesta: Omite el $0$; Picard dice que una esencial omite a lo más un valor y toma los demás infinitas veces.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se invierte una transformada Z racional cuando tiene polos dentro y fuera del círculo unidad?
   Pista: busca «inverse Z-transform partial fractions two-sided signal».
2. ¿Cómo evalúan las bibliotecas numéricas $\operatorname{sen}z/z$ cerca de $0$ sin perder cifras?
   Pista: busca «sinc function numerical evaluation removable singularity».
3. ¿Cómo se demuestra el gran teorema de Picard?
   Pista: busca «great Picard theorem proof Montel modular function».
4. ¿Qué es el teorema de Mittag-Leffler y qué dice sobre construir una función meromorfa con polos y partes principales prescritos?
   Pista: busca «Mittag-Leffler theorem principal parts».

## Para saber más

### Para saber más

- [Laurent series](https://en.wikipedia.org/wiki/Laurent_series) · definición, existencia y unicidad, y ejemplos de desarrollos en distintos anillos, en inglés
- [Removable singularity](https://en.wikipedia.org/wiki/Removable_singularity) · singularidades evitables y el teorema de Riemann, en inglés
- [Riemann's theorem on removable singularities](https://en.wikipedia.org/wiki/Riemann%27s_theorem_on_removable_singularities) · el teorema de Riemann con sus variantes, en inglés
- [Essential singularity](https://en.wikipedia.org/wiki/Essential_singularity) · singularidades esenciales, con los teoremas de Casorati-Weierstrass y de Picard, en inglés
- [Casorati-Weierstrass theorem](https://en.wikipedia.org/wiki/Casorati%E2%80%93Weierstrass_theorem) · enunciado y demostración, en inglés
- [Picard theorem](https://en.wikipedia.org/wiki/Picard_theorem) · los teoremas grande y pequeño de Picard, en inglés
- [Meromorphic function](https://en.wikipedia.org/wiki/Meromorphic_function) · funciones meromorfas y el cuerpo que forman, en inglés
- [Mittag-Leffler's theorem](https://en.wikipedia.org/wiki/Mittag-Leffler%27s_theorem) · construir meromorfas con polos dados, en inglés
- [Z-transform](https://en.wikipedia.org/wiki/Z-transform) · la serie de Laurent en el procesamiento de señales y su región de convergencia, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · variantes del coloreado de dominio, en inglés
- [Series expansions in SymPy](https://docs.sympy.org/latest/modules/series/series.html) · series y los desarrollos con potencias negativas, en inglés
- [scipy.signal.residuez](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.residuez.html) · fracciones simples de una función racional en z^{-1}, en inglés
