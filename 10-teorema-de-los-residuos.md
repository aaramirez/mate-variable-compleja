---
titulo: "El teorema de los residuos y el cálculo de integrales"
curso: "Variable compleja"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El teorema de los residuos y el cálculo de integrales

*De la serie de Laurent de una singularidad solo sobrevive un coeficiente cuando se da una vuelta completa: el residuo (residue), el de 1/(z − a). El teorema de los residuos (residue theorem) dice que la integral de f sobre un contorno es 2πi por la suma de los residuos encerrados, y convierte una integral difícil en álgebra de polos. Con él se calculan integrales reales que ninguna primitiva alcanza: las trigonométricas sobre [0, 2π] con z = e^(iθ), las racionales sobre toda la recta con un semicírculo grande, las de Fourier con el lema de Jordan (Jordan's lemma), las que tienen polos en el eje con una muesca (*indentation*, un arco pequeño que esquiva el polo) y las de potencias con un ojo de cerradura (keyhole) alrededor de un corte de rama. Al final, el mismo método suma series: Σ 1/n² = π²/6.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) dejó la serie de Laurent y la clasificación de las singularidades aisladas. Este capítulo usa un solo coeficiente de esa serie, el de $1/(z-a)$, porque es el único que una integral sobre un camino cerrado no destruye. El resultado es el teorema de los residuos, la herramienta de cálculo más eficaz de toda la variable compleja: una integral que habría que resolver con ingenio, o que no tiene primitiva elemental, se vuelve una suma de números que se leen en la función.

Las figuras y los laboratorios usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un polo de orden $n$ es un punto donde los colores dan $n$ vueltas en sentido horario.

## El residuo y cómo calcularlo en un polo

> **Imagínalo así.** Alrededor de una fuente de agua metida en el fondo de un estanque, lo único que mide un anillo de sensores es cuánta agua sale en total, no la forma de la fuente: puede ser un caño grueso, un chorro fino o varios. El **residuo** (*residue*) es ese caudal neto de una singularidad: de todos los términos de la serie de Laurent, solo uno «sale» de la singularidad; los demás giran sin aportar, y al dar la vuelta completa se cancelan.

Sea $a$ una singularidad aislada de $f$. En el anillo $0<\lvert z-a\rvert<r$ la serie de Laurent del [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) es $f(z)=\sum_{n\in\mathbb Z}c_n(z-a)^n$.

**Definición 10.1** (residuo). El **residuo** de $f$ en $a$ es el coeficiente $c_{-1}$ de $(z-a)^{-1}$ en su serie de Laurent en $0<\lvert z-a\rvert<r$. Se escribe $\operatorname{Res}(f,a)$. Si $a$ es una singularidad evitable, $\operatorname{Res}(f,a)=0$.

La razón de que ese coeficiente sea especial está en la integral sobre un círculo pequeño.

**Proposición 10.2** (el residuo es una integral). Si $0<\rho<r$ y $C_\rho$ es la circunferencia $\lvert z-a\rvert=\rho$ recorrida una vez en sentido antihorario, entonces

$$
\operatorname{Res}(f,a)=\frac1{2\pi i}\oint_{C_\rho}f(z)\,dz .\tag{10.1}
$$

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-res-integral).** La serie de Laurent converge uniformemente sobre el compacto $C_\rho$ (cap. 9), así que se integra término a término. Con $z=a+\rho e^{it}$, $\oint_{C_\rho}(z-a)^n\,dz=i\rho^{n+1}\int_0^{2\pi}e^{i(n+1)t}dt$, que vale $0$ si $n\ne-1$ (la integral de $e^{imt}$, $m\ne0$, sobre un periodo es nula) y $2\pi i$ si $n=-1$. Solo sobrevive $c_{-1}$. $\blacksquare$

∎

Esto ya calcula un residuo sin desarrollar nada, y es la prueba de la que depende todo lo demás. Para los polos hay fórmulas que evitan la serie.

**Teorema 10.3** (residuo en un polo). Sea $a$ un polo de $f$ de orden $m\ge1$ y $g(z)=(z-a)^mf(z)$ (holomorfa en $a$ y con $g(a)\ne0$).

1. En general, $\displaystyle\operatorname{Res}(f,a)=\frac{g^{(m-1)}(a)}{(m-1)!}=\frac1{(m-1)!}\lim_{z\to a}\frac{d^{\,m-1}}{dz^{m-1}}\bigl[(z-a)^mf(z)\bigr]$.
2. Si $m=1$, $\operatorname{Res}(f,a)=\lim_{z\to a}(z-a)f(z)$.
3. Si $f=p/q$ con $p,q$ holomorfas en $a$, $p(a)\ne0$, $q(a)=0$ y $q'(a)\ne0$, entonces $a$ es un polo simple y $\operatorname{Res}(f,a)=p(a)/q'(a)$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-formulas).** (1) Como $g$ es holomorfa en un disco alrededor de $a$, es igual a su serie de Taylor (cap. 7): $f(z)=\dfrac{g(z)}{(z-a)^m}=\sum_{k\ge0}\dfrac{g^{(k)}(a)}{k!}(z-a)^{k-m}$. El exponente es $-1$ cuando $k=m-1$, y ese coeficiente es $g^{(m-1)}(a)/(m-1)!$. (2) es (1) con $m=1$. (3) Como $q(a)=0$ y $q'(a)\ne0$, $q(z)=(z-a)h(z)$ con $h$ holomorfa y $h(a)=q'(a)$, así que $(z-a)f(z)=p(z)/h(z)\to p(a)/q'(a)$. $\blacksquare$

∎

El orden $m$ de la fórmula (1) puede ser **cualquiera mayor o igual** que el orden real: con un $m$ de más, $g$ solo gana un cero en $a$ y la derivada de más no cambia el resultado. Con un $m$ de menos, $g$ explota en $a$ y la fórmula deja de valer. Un polo no obliga a un residuo distinto de cero: $\cos z/z^2$ tiene un polo doble en $0$ y residuo $0$.

**Observación 10.4** (La galería). Este capítulo reúne piezas de la galería del curso: $1/(1+z^2)$, con polos en $\pm i$ (entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)); $1/(z(z-2))$, con residuos $-\tfrac12$ en $0$ y $\tfrac12$ en $2$ (entró en el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html)); $1/(z(z-1))$ y $e^{1/z}$, con residuo $1$ en $0$ y singularidad esencial (entraron en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)); y $\operatorname{Log}z$ con su corte de rama (cap. 5). También la racional $(z^2+1)/(z(z-2))$ del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html), cuyas fracciones simples $1-\frac{1/2}{z}+\frac{5/2}{z-2}$ dan los residuos $-\tfrac12$ en $0$ y $\tfrac52$ en $2$: en un polo simple el residuo es el numerador de la fracción simple.

*Diagrama: **Cómo calcular un residuo.** Se clasifica la singularidad (cap. 9) y se elige el método: evitable, residuo 0; polo simple, el límite de $(z-a)f$ o el cociente $p(a)/q'(a)$; polo de orden $m$, la derivada de orden $m-1$ de $(z-a)^mf$ dividida por $(m-1)!$; esencial, el coeficiente $c_{-1}$ de Laurent. Abajo, cuatro advertencias, entre ellas que SymPy cubre los polos pero se rinde ante una esencial.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-1))

En la calculadora, cada función tiene un polo de orden conocido; elige el $m$ con el que aplicas la fórmula y mira los pasos.

> **Laboratorio interactivo: Calculadora de residuos: en un polo de orden m, mira los pasos de la fórmula con la derivada de orden m − 1**
>
> Elige una de las ocho funciones (todas con un polo en $a$, que está en el centro del coloreado de dominio) y el $m$ con el que aplicas la fórmula. Con $m$ igual al orden real, la lectura muestra $g$, la derivada que se toma y el resultado; con un $m$ mayor, el mismo residuo con más trabajo; con un $m$ menor, el aviso de que la fórmula no se aplica. El círculo de prueba de radio $\rho$ comprueba el valor con 64 puntos. Los residuos de referencia: $-\tfrac12$ para $1/(z(z-2))$ en $0$; $\tfrac12$ para $e^z/z^3$ en $0$; $-i/4$ para $1/(z^2+1)^2$ en $i$.
>
> El centro del dibujo es el polo a. Los colores dan alrededor de a tantas vueltas en sentido horario como el orden del polo (rojo → amarillo → verde al revés). Elige m (el orden real o uno mayor) y mira los pasos de la fórmula; con m menor que el orden real, g no es holomorfa en a y la fórmula no se aplica.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-1

Los residuos «con la derivada» son una cuenta rutinaria. Con $e^z/z^3$ en $0$: $g=e^z$, $g''(0)/2!=\tfrac12$. Con $1/(z^2+1)^2$ en $i$ (polo doble porque $z^2+1=(z-i)(z+i)$): $g=1/(z+i)^2$, $g'(i)=-2/(2i)^3=-i/4$. Una esencial no tiene fórmula, y $e^{1/z}=\sum_{n\ge0}\frac1{n!}z^{-n}$ da el residuo $1$ leyéndolo en la serie.

## El teorema de los residuos

Es la primera vez que se hace lo que anunciaba el cap. 8: una integral sobre un camino cerrado se calcula con lo que pasa en pocos puntos.

**Teorema 10.5** (teorema de los residuos). Sea $\Omega$ una región, $A=\{a_1,\dots,a_m\}\subset\Omega$ un conjunto finito, $f$ holomorfa en $\Omega\setminus A$ y $\gamma$ un ciclo (cap. 8) en $\Omega\setminus A$ homólogo a $0$ en $\Omega$, es decir, con $n(\gamma,w)=0$ para todo $w\notin\Omega$. Entonces

$$
\oint_\gamma f(z)\,dz=2\pi i\sum_{k=1}^m n(\gamma,a_k)\operatorname{Res}(f,a_k).\tag{10.2}
$$

En todos los contornos de este capítulo (circunferencias, semicírculos, rectángulos) el camino es simple y antihorario, de modo que $n(\gamma,a)=1$ para los puntos de adentro y $0$ para los de afuera, como se calculó a mano en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html), y la suma se reduce a los residuos encerrados.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-teorema).** Para cada $k$, sea $P_k(z)=\sum_{n\ge1}c^{(k)}_{-n}(z-a_k)^{-n}$ la parte principal de $f$ en $a_k$ (cap. 9). Esa serie converge para todo $z\ne a_k$: es la parte de Laurent que converge «hacia afuera» en el anillo $0<\lvert z-a_k\rvert<\infty$, así que $P_k$ es holomorfa en $\mathbb C\setminus\{a_k\}$. Cerca de $a_k$, $f-P_k$ es la serie de potencias $\sum_{n\ge0}c_n(z-a_k)^n$ (la parte no negativa de Laurent), holomorfa en el disco, y los $P_j$ con $j\ne k$ son holomorfas en $a_k$. Entonces $g=f-\sum_jP_j$ está acotada cerca de cada $a_k$ y, por el teorema de Riemann sobre singularidades evitables (cap. 9), se extiende a una función holomorfa en todo $\Omega$.

Por el teorema de Cauchy homológico del [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html), $\oint_\gamma g\,dz=0$. Además $\oint_\gamma(z-a)^{-n}dz=0$ si $n\ge2$ (tiene primitiva $(z-a)^{1-n}/(1-n)$ en $\mathbb C\setminus\{a\}$) y $\oint_\gamma(z-a)^{-1}dz=2\pi i\,n(\gamma,a)$. Integrando término a término la serie de $P_k$ (converge uniformemente sobre el compacto $\gamma$), $\oint_\gamma P_k\,dz=2\pi i\,n(\gamma,a_k)\,c^{(k)}_{-1}$. Al sumar, $\oint_\gamma f\,dz=\oint_\gamma g\,dz+\sum_k\oint_\gamma P_k\,dz=2\pi i\sum_kn(\gamma,a_k)\operatorname{Res}(f,a_k)$. $\blacksquare$

∎

*Diagrama: **El teorema de los residuos.** Una curva cerrada $\gamma$, antihoraria, con tres singularidades adentro (con sus residuos $-\tfrac12$, $\tfrac52$ y $i$) y dos afuera. La integral vale $2\pi i\,(-\tfrac12+\tfrac52+i)=-2\pi+4\pi i$: las de afuera no cuentan.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-2))

*Diagrama: **Esquema de la demostración.** Se resta de $f$ la parte principal de cada singularidad. Lo que queda, $g$, es holomorfa y su integral es $0$ (Cauchy homológico); cada parte principal solo aporta su término $c_{-1}/(z-a)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-3))

Con dos ejemplos de la galería se ve cómo se usa y por qué el índice importa. Con $1/(z(z-1))$, que en $0<\lvert z\rvert<1$ vale $-1/z-1-z-\dots$ (cap. 9), el residuo en $0$ es $-1$, y el residuo en $1$ es $1$ (de $1/z\to1$ en $z-1$). Sobre $\lvert z\rvert=\tfrac12$ la integral vale $2\pi i\cdot(-1)=-2\pi i$; sobre $\lvert z\rvert=2$ encierra los dos polos y vale $2\pi i(-1+1)=0$, lo mismo que dice el segundo desarrollo de Laurent, $1/z^2+1/z^3+\dots$, que no tiene término en $1/z$. Con $e^{1/z}$, la integral sobre $\lvert z\rvert=1$ vale $2\pi i$ aunque la singularidad sea esencial: no hace falta ninguna fórmula, basta leer el coeficiente de $1/z$.

Mientras un polo se mueve sin cruzar la curva, la integral no cambia; en el momento en que entra, salta en $2\pi i$ por su residuo. Eso es lo que muestra el laboratorio.

> **Laboratorio interactivo: Mueve polos dentro y fuera del contorno y mira el resultado saltar en múltiplos de 2πi**
>
> Arrastra los polos (puntos blancos), el centro de la curva o su borde. La lectura compara la integral calculada con 2400 puntos y $2\pi i\sum\operatorname{Res}$ de los polos de adentro. Con la galería $1/(z(z-2))$, centro en $0$ y $\rho=1$ sale $-\pi i=-3{,}141593\,i$ (solo cuenta el polo en $0$); al agrandar $\rho$ hasta que entre el polo en $2$ salta a $0$. La gráfica de la derecha es una escalera: la suma de residuos encerrados en función del radio. Prueba la última opción, con dos residuos que se cancelan: con dentro los dos polos la integral vale $0$, y al sacar uno salta a $\pm2\pi i$.
>
> Arrastra los puntos blancos (los polos) o el centro del contorno (cruz negra); arrastra el borde del círculo para cambiar el radio, o usa los deslizadores. A la derecha, la suma de los residuos encerrados en función del radio: una escalera que salta al cruzar un polo.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-2

> **En la práctica.** **Dónde se usa el teorema de los residuos.** La respuesta en frecuencia de un filtro o un circuito se obtiene de integrales como las del resto del capítulo, y en electrónica y control la **transformada inversa de Laplace** (*inverse Laplace transform*, que recupera la señal en el tiempo a partir de su transformada) se calcula sumando los residuos de la transformada ([cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html)). En probabilidad, la **función característica** (*characteristic function*, la transformada de Fourier de una distribución) de la distribución de Cauchy (*Cauchy distribution*), $e^{-\lvert t\rvert}$, es una integral de Fourier que se resuelve con residuos (sección «Integrales de Fourier y el lema de Jordan»). En física, las relaciones de Kramers-Kronig, que ligan la parte real e imaginaria de una respuesta, salen de Cauchy y de un contorno con muesca (sección «Contornos con muescas y con cortes de rama»). En SymPy, `residue` hace las cuentas de los polos; en una singularidad esencial como $e^{1/z}$ se rinde con `NotImplementedError`, y hay que leer el coeficiente en la serie.

## Integrales trigonométricas en [0, 2π]

El primer uso del teorema convierte una integral real en una compleja. Una integral sobre $[0,2\pi]$ de una función de $\cos\theta$ y $\operatorname{sen}\theta$ es una integral sobre la circunferencia unidad, parametrizada por $z=e^{i\theta}$.

**Proposición 10.6** (integrales trigonométricas). Sea $R(u,v)$ una función racional de dos variables sin polos para $u^2+v^2=1$. Con $z=e^{i\theta}$, $\cos\theta=\tfrac12(z+z^{-1})$, $\operatorname{sen}\theta=\tfrac1{2i}(z-z^{-1})$ y $d\theta=dz/(iz)$,

$$
\int_0^{2\pi}R(\cos\theta,\operatorname{sen}\theta)\,d\theta=\oint_{\lvert z\rvert=1}\tilde R(z)\,\frac{dz}{iz}=2\pi\sum_{\lvert a\rvert<1}\operatorname{Res}\!\left(\frac{\tilde R(z)}{z},a\right),\tag{10.3}
$$

con $\tilde R(z)=R\bigl(\tfrac12(z+z^{-1}),\tfrac1{2i}(z-z^{-1})\bigr)$, una función racional de $z$ sin polos sobre el círculo.

La proposición es el cambio de variable (la parametrización del círculo, cap. 6) seguido del teorema de los residuos con el círculo antihorario, donde $n=1$ adentro y $0$ afuera; los polos sobre el círculo son los que hacen que la integral real no exista.

**Ejemplo 10.7** (la integral de 1/(2 + cos θ)). Para $\int_0^{2\pi}\frac{d\theta}{2+\cos\theta}$, la sustitución da

$$
\oint_{\lvert z\rvert=1}\frac{1}{2+\frac12(z+z^{-1})}\frac{dz}{iz}=\oint_{\lvert z\rvert=1}\frac{2\,dz}{i\,(z^2+4z+1)} .
$$

Las raíces de $z^2+4z+1$ son $z_{1,2}=-2\pm\sqrt3$. Solo $z_1=-2+\sqrt3=-0{,}267949$ está dentro del círculo ($z_2=-3{,}732051$ es su inverso, $z_1z_2=1$). El residuo en $z_1$ es $\dfrac{2}{i(z_1-z_2)}=\dfrac{2}{2i\sqrt3}=\dfrac1{i\sqrt3}$, y la integral vale

$$
2\pi i\cdot\frac1{i\sqrt3}=\frac{2\pi}{\sqrt3}=3{,}627599 .
$$

Un cálculo directo con `scipy.integrate.quad` da $3{,}6275987285$.

El mismo argumento, con $a>\lvert b\rvert$, da $\int_0^{2\pi}\frac{d\theta}{a+b\cos\theta}=\frac{2\pi}{\sqrt{a^2-b^2}}$: el polo de adentro es $(-a+\sqrt{a^2-b^2})/b$ y el de afuera su inverso, porque el producto de las raíces de $bz^2+2az+b$ es $1$. Si $a\le\lvert b\rvert$, los dos polos caen sobre el círculo y no hay integral.

*Diagrama: **Una integral trigonométrica sobre el círculo unidad.** Coloreado de dominio de la función que queda tras la sustitución, con los dos polos (los colores giran en sentido horario), el círculo unidad y el único polo de adentro, $z_1=-2+\sqrt3$. A la derecha, la cuenta completa hasta $2\pi/\sqrt3$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-4))

> **Laboratorio interactivo: Convierte ∫₀^2π dθ/(2 + cos θ) con z = e^(iθ) y mira el círculo unitario y el polo que queda dentro**
>
> La integral general es $\int_0^{2\pi}d\theta/(a+b\cos\theta)$ y el caso del título es $a=2$, $b=1$. Mueve $a$ y $b$ y mira dónde caen los dos polos: uno siempre dentro, otro fuera, mientras $a>b$. Con $a=2$, $b=1$ el polo de adentro es $-0{,}267949$ y el área bajo la curva (derecha) es $2\pi/\sqrt3=3{,}627599$. Sube $b$ hasta $a$ y mira cómo los polos llegan al círculo y la integral deja de existir. El punto $z=e^{i\theta}$ recorre el círculo con el deslizador de $\theta$ y su posición en la curva se marca en la gráfica de la derecha.
>
> La integral de la derecha, ∫₀^2π dθ/(a + b cos θ), se convierte con z = e^(iθ) en una integral sobre el círculo unitario de la izquierda. Solo el polo de adentro cuenta. Con a = 2 y b = 1 el polo de adentro está en −2 + √3 y el área vale 2π/√3. Mueve b hasta que alcance a: los dos polos llegan al círculo.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-3

## Integrales impropias racionales: el semicírculo grande

Una integral sobre toda la recta real se cierra con un arco grande en el semiplano superior. Todo depende de que el arco se apague.

**Teorema 10.8** (integrales racionales). Sean $P$, $Q$ polinomios con $\operatorname{gr}Q\ge\operatorname{gr}P+2$ y $Q$ sin raíces reales. Entonces $\int_{-\infty}^{\infty}\frac{P(x)}{Q(x)}dx$ converge y

$$
\int_{-\infty}^{\infty}\frac{P(x)}{Q(x)}\,dx=2\pi i\sum_{\operatorname{Im}a>0}\operatorname{Res}\!\left(\frac PQ,a\right).\tag{10.4}
$$

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-racional).** Sea $f=P/Q$ y $q=\operatorname{gr}Q$, $p=\operatorname{gr}P\le q-2$. Para $\lvert z\rvert=R$ grande, $\lvert P(z)\rvert\le AR^p$ y, como $Q(z)=c\,z^q(1+O(1/z))$, $\lvert Q(z)\rvert\ge\tfrac12\lvert c\rvert R^q$; entonces $\lvert f(z)\rvert\le K/R^2$ con $K$ constante. En particular $\lvert f(x)\rvert\le K/x^2$ para $\lvert x\rvert$ grande y la integral converge absolutamente.

Sea $C_R$ el arco $Re^{it}$, $0\le t\le\pi$, y $\gamma_R$ el segmento $[-R,R]$ seguido de $C_R$: es antihorario y para $R$ mayor que el módulo de todos los polos encierra exactamente los polos del semiplano superior ($n=1$ en ellos). Por el teorema de los residuos, $\int_{-R}^Rf\,dx+\int_{C_R}f\,dz=2\pi i\sum\operatorname{Res}$. La estimación ML (cap. 6) da $\bigl\lvert\int_{C_R}f\,dz\bigr\rvert\le\pi R\cdot K/R^2=\pi K/R\to0$. Al hacer $R\to\infty$ queda [(10.4)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-racional). $\blacksquare$

∎

Con $f=1/(1+z^2)$, la única singularidad del semiplano superior es $i$, con residuo $1/(2i)$: $\int_{\mathbb R}\frac{dx}{1+x^2}=2\pi i\cdot\frac1{2i}=\pi$. Con $f=1/(1+z^4)$, los polos de arriba son $e^{i\pi/4}$ y $e^{3i\pi/4}$, y el residuo en una raíz $a$ de $z^4=-1$ es $\frac1{4a^3}=-\frac a4$ (porque $a^4=-1$ da $1/a^3=-a$). La suma es $-\frac14(e^{i\pi/4}+e^{3i\pi/4})=-\frac14\,i\sqrt2$, y

$$
\int_{-\infty}^{\infty}\frac{dx}{1+x^4}=2\pi i\cdot\Bigl(-\frac{i\sqrt2}{4}\Bigr)=\frac{\pi}{\sqrt2}=2{,}221441 .
$$

*Diagrama: **El semicírculo de radio $R$ para $1/(1+z^2)$.** El contorno con $R=2$ encierra $i$ y no $-i$. A la derecha, la integral sobre el segmento y sobre el arco para $R=2,5,10,50$: segmento más arco vale siempre $\pi$ (para $R>1$), y la cota ML $\pi R/(R^2-1)$ acompaña al arco hasta $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-5))

El arco de $1/(1+z^2)$ vale $\pi-2\arctan R$: para $R=2$, $0{,}927295$, con cota ML $2{,}094395$; para $R=50$, $0{,}039995$. La hipótesis del grado es necesaria: con $f=z/(1+z^2)$, $\lvert f\rvert\sim1/R$ y la cota ML da $\pi R\cdot\tfrac1R=\pi$; el arco no se apaga (tiende a $\pi i$), y la integral sobre la recta no converge, solo existe su valor principal.

> **Laboratorio interactivo: Agranda el semicírculo y mira la integral sobre el arco desaparecer mientras la del segmento se acerca a la real**
>
> Elige $f$ y mueve $R$ (o arrastra horizontalmente sobre el dibujo). El segmento (verde) tiende al valor real; el arco (naranja) tiende a $0$, acompañado por su cota ML. Con $1/(1+z^2)$: segmento $2{,}214297$; $2{,}746802$; $2{,}942255$; $3{,}101598$ para $R=2,5,10,50$. Con $R<1$ no hay polos dentro y la suma es $0$. Elige la última función, $z/(1+z^2)$: el arco no se apaga y la integral en toda la recta no converge.
>
> Contorno: el segmento [−R, R] más el arco de radio R, antihorario. Arrastra horizontalmente sobre el dibujo de la izquierda (de izquierda a derecha, R crece) o usa el deslizador. A la derecha, en escala logarítmica de R: la integral del segmento (verde) tiende al valor buscado, la del arco (naranja) a 0, y la cota ML (gris) las acompaña. Con R = 2, 5, 10, 50 y f = 1/(1 + z²) el segmento vale 2,214297; 2,746802; 2,942255; 3,101598.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-4

### Práctica (en la terminal): Calcula los residuos de 1/(1 + x⁴) con SymPy y compara la integral con scipy.integrate.quad

Vas a calcular $\int_{\mathbb R}dx/(1+x^4)$ con residuos exactos, a comprobarla con integración numérica y a ver el semicírculo apagarse. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `residuos.py` y ejecútalo con `python residuos.py`.

```
"""Residuos con SymPy y comprobación numérica de integrales reales.

Uso: python residuos.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import quad
import matplotlib.pyplot as plt

z = sp.symbols("z")

# 1. ∫ dx/(1 + x^4) en toda la recta: semicírculo grande, polos con Im z > 0
f = 1 / (1 + z**4)
polos = sp.solve(sp.Eq(1 + z**4, 0), z)
arriba = [p for p in polos if sp.im(p) > 0]
print("Polos de 1/(1 + z^4):", [sp.nsimplify(p) for p in polos])
print("Los del semiplano superior:", arriba)
residuos = [sp.simplify(sp.residue(f, z, p)) for p in arriba]
for p, r in zip(arriba, residuos):
    print(f"  Res en {p}:  {r}   (1/(4 z^3) = {sp.simplify(1 / (4 * p**3))})")
total = sp.simplify(2 * sp.pi * sp.I * sum(residuos))
print("2 pi i * suma de residuos =", total, "=", sp.N(total, 12))
valor, error = quad(lambda x: 1 / (1 + x**4), -np.inf, np.inf)
print(f"scipy.integrate.quad  = {valor:.12f}   (error estimado {error:.1e})")
print(f"pi / sqrt(2)          = {np.pi / np.sqrt(2):.12f}")

# 2. ∫ cos x/(1 + x^2) dx = Re ∫ e^{ix}/(1 + x^2) dx: el factor e^{iz} se controla con Jordan
g = sp.exp(sp.I * z) / (1 + z**2)
rg = sp.simplify(sp.residue(g, z, sp.I))
print("\nRes de e^{iz}/(1 + z^2) en i:", rg, "->", sp.simplify(2 * sp.pi * sp.I * rg))
coseno, _ = quad(lambda x: 1 / (1 + x**2), 0, np.inf, weight="cos", wvar=1)
print(f"quad con weight='cos' (de 0 a inf, por 2) = {2 * coseno:.12f}   pi/e = {np.pi / np.e:.12f}")

# 3. El semicírculo: segmento + arco = 2 pi i Res, y el arco se apaga
print("\n   R     segmento      arco (|.|)    cota ML      segmento + arco")
for R in (2, 5, 10, 50):
    segmento, _ = quad(lambda x: 1 / (1 + x**4), -R, R)
    t = np.linspace(0, np.pi, 20001)
    w = R * np.exp(1j * t)
    arco = np.trapezoid(1 / (1 + w**4) * 1j * w, t)
    print(f"{R:4d}   {segmento:.6f}   {abs(arco):.6f}   {np.pi * R / (R**4 - 1):.6f}   {abs(segmento + arco):.6f}")

fig, ax = plt.subplots(figsize=(5, 4))
t = np.linspace(0, np.pi, 200)
ax.plot(2 * np.cos(t), 2 * np.sin(t), color="C0")
ax.plot([-2, 2], [0, 0], color="C0")
for p in polos:
    c = complex(p)
    ax.plot(c.real, c.imag, "x", color="C1" if c.imag > 0 else "0.5", markersize=10, mew=2)
ax.set_aspect("equal")
ax.set_xlabel("Re z")
ax.set_ylabel("Im z")
ax.set_title("1/(1 + z^4): cuatro polos, dos dentro del semicírculo")
plt.savefig("residuos.png")
plt.show()
```

2. Después cambia `4` por `6` en los polinomios `1 + z**4`, `1 + x**4`, `1 + w**4` y en la cota `R**4` (la comparación con $1/(4z^3)$ y con $\pi/\sqrt2$ deja de aplicar: ahora el residuo es $1/(6z^5)$ y el valor es $2\pi/3=2{,}094395$). Con el `4` original, en esta máquina, la salida fue:

```
Polos de 1/(1 + z^4): [-sqrt(2)/2 - sqrt(2)*I/2, -sqrt(2)/2 + sqrt(2)*I/2, sqrt(2)/2 - sqrt(2)*I/2, sqrt(2)/2 + sqrt(2)*I/2]
Los del semiplano superior: [-sqrt(2)/2 + sqrt(2)*I/2, sqrt(2)/2 + sqrt(2)*I/2]
  Res en -sqrt(2)/2 + sqrt(2)*I/2:  sqrt(2)*(1 - I)/8   (1/(4 z^3) = sqrt(2)*(1 - I)/8)
  Res en sqrt(2)/2 + sqrt(2)*I/2:  sqrt(2)*(-1 - I)/8   (1/(4 z^3) = sqrt(2)/(2*(1 + I)**3))
2 pi i * suma de residuos = sqrt(2)*pi/2 = 2.22144146908
scipy.integrate.quad  = 2.221441469079   (error estimado 4.5e-09)
pi / sqrt(2)          = 2.221441469079

Res de e^{iz}/(1 + z^2) en i: -I*exp(-1)/2 -> pi*exp(-1)
quad con weight='cos' (de 0 a inf, por 2) = 1.155727349784   pi/e = 1.155727349791

   R     segmento      arco (|.|)    cota ML      segmento + arco
   2   2.140255   0.081186   0.418879   2.221441
   5   2.216112   0.005330   0.025173   2.221441
  10   2.220775   0.000667   0.003142   2.221441
  50   2.221436   0.000005   0.000025   2.221441
```

**Qué observar:** el valor exacto de los residuos, $2\pi i\sum\operatorname{Res}=\sqrt2\,\pi/2=\pi/\sqrt2=2{,}221441$, coincide con el de `scipy.integrate.quad` en los 12 dígitos impresos. Cada residuo es $1/(4z^3)$, como en la teoría. La última tabla muestra el teorema por dentro: segmento más arco vale siempre $2{,}221441$ y el arco, acotado por $\pi R/(R^4-1)$, se apaga muy rápido, mucho más que con $1/(1+x^2)$ porque el denominador sube cuatro grados. La parte 2 es el valor $\pi/e$ de la sección «Integrales de Fourier y el lema de Jordan».

## Integrales de Fourier y el lema de Jordan

Una integral como $\int_{\mathbb R}f(x)e^{iax}dx$ (la **transformada de Fourier**, *Fourier transform*, de $f$) tiene un problema con el semicírculo: si $f$ decae solo como $1/x$, la estimación ML no basta (da $\pi$). La salvación es que $\lvert e^{iaz}\rvert=e^{-a\operatorname{Im}z}$ es pequeño arriba cuando $a>0$, y el lema de Jordan lo cuantifica.

**Lema 10.9** (lema de Jordan). Sea $a>0$ y $f$ continua en $\{\lvert z\rvert\ge R_0,\ \operatorname{Im}z\ge0\}$. Sea $M(R)=\max_{z\in C_R}\lvert f(z)\rvert$ sobre el arco $C_R:\ z=Re^{it}$, $0\le t\le\pi$. Entonces

$$
\Bigl\lvert\int_{C_R}f(z)\,e^{iaz}\,dz\Bigr\rvert\le\frac{\pi}{a}\,M(R),\tag{10.5}
$$

y si $M(R)\to0$ cuando $R\to\infty$, la integral tiende a $0$.

**Demostración · [Lema 10.9](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-jordan).** Con $z=Re^{it}$, $dz=iRe^{it}dt$ y $\lvert e^{iaz}\rvert=e^{-aR\operatorname{sen}t}$, por lo que $\bigl\lvert\int_{C_R}fe^{iaz}dz\bigr\rvert\le M(R)\,R\int_0^\pi e^{-aR\operatorname{sen}t}\,dt=2M(R)\,R\int_0^{\pi/2}e^{-aR\operatorname{sen}t}\,dt$ (el seno es simétrico respecto de $\pi/2$). En $[0,\pi/2]$ el seno es cóncavo y queda por encima de su cuerda: $\operatorname{sen}t\ge2t/\pi$. Entonces

$$
\int_0^{\pi/2}e^{-aR\operatorname{sen}t}\,dt\le\int_0^{\pi/2}e^{-2aRt/\pi}dt=\frac{\pi}{2aR}\bigl(1-e^{-aR}\bigr)\le\frac\pi{2aR},
$$

y el producto da $\le2M(R)R\cdot\frac\pi{2aR}=\frac\pi aM(R)$. $\blacksquare$

∎

Para $a<0$ el mismo argumento vale en el semiplano inferior, con el contorno cerrado hacia abajo (horario, con un signo menos). La cota ya no depende del grado: basta que $f$ tienda a $0$ en el arco, aunque lo haga muy despacio.

*Diagrama: **El lema de Jordan.** A la izquierda, $\operatorname{sen}\theta\ge2\theta/\pi$ en $[0,\pi/2]$. A la derecha, con $aR=10$, el integrando $e^{-aR\operatorname{sen}\theta}$ de $0$ a $\pi$ (área $0{,}202253$) y la cota con la cuerda (área $0{,}314145\le\pi/10$). Abajo, la cadena de desigualdades.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-6))

**Teorema 10.10** (integrales de Fourier racionales). Sea $f=P/Q$ con $\operatorname{gr}Q\ge\operatorname{gr}P+1$ y $Q$ sin raíces reales, y $a>0$. Entonces

$$
\int_{-\infty}^{\infty}f(x)\,e^{iax}\,dx=2\pi i\sum_{\operatorname{Im}w>0}\operatorname{Res}\bigl(f(z)e^{iaz},w\bigr).\tag{10.6}
$$

Si $f$ es real en el eje real, $\int f\cos(ax)\,dx$ y $\int f\operatorname{sen}(ax)\,dx$ son la parte real y la imaginaria de este número.

**Demostración · [Teorema 10.10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-fourier).** Es la demostración del teorema racional con el lema de Jordan en lugar de la estimación ML: $M(R)\le K/R\to0$, así que el arco desaparece. La integral converge (condicionalmente si $\operatorname{gr}Q=\operatorname{gr}P+1$) como límite de las integrales sobre $[-R,R]$ por [(10.5)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-jordan). $\blacksquare$

∎

Con $f=1/(1+z^2)$ y $a=1$, la función $e^{iz}/(1+z^2)$ tiene residuo $e^{-1}/(2i)$ en $i$ y

$$
\int_{-\infty}^{\infty}\frac{\cos x}{1+x^2}\,dx=\operatorname{Re}\,2\pi i\cdot\frac{e^{-1}}{2i}=\frac\pi e=1{,}155727,
$$

y la parte imaginaria $\int\frac{\operatorname{sen}x}{1+x^2}dx$ es $0$ (integrando impar). En general, $\int_{\mathbb R}\frac{\cos ax}{x^2+b^2}dx=\frac\pi be^{-ab}$ para $a,b>0$. Dividida por $\pi$, la función $1/(1+x^2)$ es la densidad de la distribución de Cauchy, y esta integral dice que su función característica es $e^{-\lvert t\rvert}$.

## Contornos con muescas y con cortes de rama

Hay integrales donde un polo cae justo sobre el eje, y otras donde el integrando no es univaluado. Las dos se resuelven cambiando la forma del contorno: en la primera se esquiva el polo con una **muesca** (*indentation*), un semicírculo pequeño; en la segunda se rodea el corte.

**Lema 10.11** (el semicírculo pequeño). Sea $f$ con un polo simple en $a$, y $c_\varepsilon$ el arco de la circunferencia $\lvert z-a\rvert=\varepsilon$ de ángulo $\alpha$ recorrido en sentido antihorario. Entonces $\displaystyle\lim_{\varepsilon\to0}\int_{c_\varepsilon}f(z)\,dz=i\alpha\operatorname{Res}(f,a)$.

**Demostración · [Lema 10.11](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-muesca).** Cerca de $a$, $f(z)=\dfrac{c}{z-a}+h(z)$ con $c=\operatorname{Res}(f,a)$ y $h$ holomorfa, luego acotada por una constante $K$ en un disco alrededor de $a$. Con $z=a+\varepsilon e^{it}$, $\int_{c_\varepsilon}\frac{c\,dz}{z-a}=c\int_{t_0}^{t_0+\alpha}i\,dt=i\alpha c$, y por la estimación ML $\bigl\lvert\int_{c_\varepsilon}h\,dz\bigr\rvert\le K\cdot\alpha\varepsilon\to0$. $\blacksquare$

∎

Un semicírculo recorrido en sentido horario ($\alpha=-\pi$) aporta $-i\pi\operatorname{Res}$: la mitad de lo que aportaría una vuelta, y con el signo cambiado.

**Teorema 10.12** (integral de Dirichlet). $\displaystyle\int_0^\infty\frac{\operatorname{sen}x}{x}\,dx=\frac\pi2$.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-dirichlet).** La función $f(z)=e^{iz}/z$ tiene un polo simple en $0$ con residuo $1$. Sea $\gamma$ el contorno formado por el segmento $[-R,-\varepsilon]$, el semicírculo pequeño $c_\varepsilon$ de $-\varepsilon$ a $\varepsilon$ (horario, por arriba del polo), el segmento $[\varepsilon,R]$ y el arco grande $C_R$ (antihorario). Como $f$ es holomorfa dentro de $\gamma$, $\oint_\gamma f\,dz=0$. Los segmentos suman $\int_\varepsilon^R\frac{e^{ix}-e^{-ix}}{x}dx=2i\int_\varepsilon^R\frac{\operatorname{sen}x}{x}dx$ (en $[-R,-\varepsilon]$ se cambia $x\to-x$). Por el lema anterior, $\int_{c_\varepsilon}f\,dz\to-i\pi$. Por el lema de Jordan con $f(z)=1/z$ y $M(R)=1/R$, $\int_{C_R}\to0$. Entonces $0=2i\int_0^\infty\frac{\operatorname{sen}x}{x}dx-i\pi$, de donde la integral vale $\pi/2$. $\blacksquare$

∎

*Diagrama: **El contorno con muesca.** El semicírculo grande $C_R$ y el pequeño $c_\varepsilon$ alrededor del polo en $0$, con los dos tramos del eje real. Cada pieza se calcula aparte: total $0$; $C_R\to0$ (Jordan); $c_\varepsilon\to-\pi i$; los tramos $\to2i\int_0^\infty\operatorname{sen}x/x\,dx$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-7))

La integral $\int_{\mathbb R}\frac{e^{ix}}{x}dx$ no existe como integral impropia, pero sí su **valor principal de Cauchy** (*Cauchy principal value*): el límite de $\int_{\lvert x\rvert>\varepsilon}$ cuando $\varepsilon\to0$, que vale $i\pi$ por lo anterior. Es la forma en que aparece siempre un polo sobre el eje: cada muesca aporta $\mp i\pi\operatorname{Res}$, y lo que queda en el eje es un valor principal.

Cuando el integrando tiene una potencia no entera, hay que elegir una rama y el corte estorba. Se pone el corte justo donde se integra y se rodea con un **contorno de ojo de cerradura** (*keyhole contour*). Para $z^{a-1}$ con $0<a<1$ se usa $\arg z\in(0,2\pi)$, con el corte en $[0,\infty)$, que no es la rama principal del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) (esa corta en el semieje negativo, y aquí estorbaría porque el polo $-1$ cae en él).

**Teorema 10.13** (potencias y el ojo de cerradura). Para $0<a<1$,

$$
\int_0^\infty\frac{x^{a-1}}{1+x}\,dx=\frac{\pi}{\operatorname{sen}(\pi a)} .\tag{10.7}
$$

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cerradura).** En $\mathbb C\setminus[0,\infty)$ sea $z^{a-1}=\exp\bigl((a-1)(\ln\lvert z\rvert+i\arg z)\bigr)$ con $\arg z\in(0,2\pi)$; $f(z)=z^{a-1}/(1+z)$ es holomorfa allí salvo en el polo simple $z=-1=e^{i\pi}$, con residuo $e^{i\pi(a-1)}=-e^{i\pi a}$. El contorno es: el borde de arriba del corte de $\varepsilon$ a $R$, donde $z=x$ y $f=x^{a-1}/(1+x)$; el círculo $\lvert z\rvert=R$ antihorario; el borde de abajo de $R$ a $\varepsilon$, donde $z=xe^{2\pi i}$ y $z^{a-1}=x^{a-1}e^{2\pi ia}$; y el círculo $\lvert z\rvert=\varepsilon$ en sentido horario. (Se aplica el teorema con el corte desplazado una distancia $\delta$ y se hace $\delta\to0$; $f$ tiene límites continuos por los dos lados.) Como $\lvert z^{a-1}\rvert=\lvert z\rvert^{a-1}$, en el círculo grande, $\lvert f\rvert\le R^{a-1}/(R-1)$ y la integral es a lo más $2\pi R^{a}/(R-1)\to0$ (pues $a<1$); en el pequeño, $\lvert f\rvert\le\varepsilon^{a-1}/(1-\varepsilon)$ y la integral es a lo más $2\pi\varepsilon^{a}/(1-\varepsilon)\to0$ (pues $a>0$). Quedan los bordes: $I-e^{2\pi ia}I=2\pi i\,(-e^{i\pi a})$, con $I=\int_0^\infty\frac{x^{a-1}}{1+x}dx$. Entonces $I=\dfrac{-2\pi i\,e^{i\pi a}}{1-e^{2\pi ia}}=\dfrac{-2\pi i}{e^{-i\pi a}-e^{i\pi a}}=\dfrac{-2\pi i}{-2i\operatorname{sen}\pi a}=\dfrac\pi{\operatorname{sen}\pi a}$. $\blacksquare$

∎

*Diagrama: **El ojo de cerradura.** El corte en el semieje real positivo, rodeado por el borde de arriba (argumento $0$), el círculo grande, el borde de abajo (argumento $2\pi$, que multiplica por $e^{2\pi ia}$) y el círculo pequeño. Adentro queda el polo en $-1$. Con $a=\tfrac12$ la integral vale $\pi=3{,}141593$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-8))

Con $a=\tfrac12$ resulta $\int_0^\infty\frac{dx}{\sqrt x(1+x)}=\pi$. Esta integral es la pieza que usa el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-reflexion): es la función beta $B(a,1-a)=\Gamma(a)\Gamma(1-a)$, y de ella sale la fórmula de reflexión de la gamma, que allí se demuestra.

*Diagrama: **Qué contorno para cada integral.** Un diagrama de flujo: se baja por preguntas (¿es una suma sobre los enteros?, ¿una integral de $0$ a $2\pi$?, ¿una potencia $x^{a-1}$?, ¿toda la recta?, ¿lleva $e^{iax}$?) y cada respuesta afirmativa da el contorno: el cuadrado de la sección siguiente, el círculo unidad, el ojo de cerradura, el semicírculo grande con estimación ML o con Jordan. Al final, si hay polos simples sobre el eje, se agregan muescas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-9))

## Sumar series con residuos: Σ 1/n² = π²/6

Los residuos también suman series: si una función tiene residuos $f(n)$ en los enteros, la integral sobre un contorno enorme, que se apaga, obliga a que la suma de todos los residuos sea cero. La función que hace ese papel es $\pi\cot(\pi z)$. El resultado más famoso es el **problema de Basilea** (*Basel problem*): sumar los inversos de los cuadrados de los enteros positivos.

**Lema 10.14** (π cot(πz) en los cuadrados). La función $\pi\cot(\pi z)=\pi\cos(\pi z)/\operatorname{sen}(\pi z)$ tiene polos simples en los enteros, con residuo $1$ en cada uno. Sea $C_N$ el borde del cuadrado de vértices $(\pm(N+\tfrac12))(1\pm i)$. Entonces $\lvert\pi\cot(\pi z)\rvert\le\pi\coth(\pi/2)<4$ sobre $C_N$, para todo $N\ge0$.

**Demostración · [Lema 10.14](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cot).** Los ceros de $\operatorname{sen}(\pi z)$ son los enteros, simples, con derivada $\pi\cos(\pi n)\ne0$, y el numerador $\pi\cos(\pi n)$ da residuo $\pi\cos(\pi n)/(\pi\cos(\pi n))=1$ (fórmula $p/q'$). En los lados verticales, $z=\pm(N+\tfrac12)+iy$, $\cot(\pi z)=-\tan(i\pi y)=-i\tanh(\pi y)$, de módulo $\le1$. En los horizontales, $z=x\pm i(N+\tfrac12)$, $\lvert\cot(x+iy)\rvert^2=\frac{\cos^2x+\operatorname{senh}^2y}{\operatorname{sen}^2x+\operatorname{senh}^2y}\le\frac{1+\operatorname{senh}^2y}{\operatorname{senh}^2y}=\coth^2y$, y $\coth y\le\coth(\pi/2)=1{,}0903$ para $\lvert y\rvert\ge\pi/2$ (aquí $\lvert y\rvert=\pi(N+\tfrac12)\ge\pi/2$). $\blacksquare$

∎

**Teorema 10.15** (el problema de Basilea). $\displaystyle\sum_{n=1}^\infty\frac1{n^2}=\frac{\pi^2}6$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-basilea).** Sea $g(z)=\pi\cot(\pi z)/z^2$. En $n\ne0$, el residuo de $g$ es $1/n^2$ (polo simple de $\pi\cot\pi z$ con residuo $1$ por $1/z^2$ holomorfa allí). En $0$, $\pi z\cot\pi z=1-\frac{(\pi z)^2}3-\dots$ es holomorfa y par, así que $g(z)=\frac1{z^3}\bigl(1-\frac{\pi^2z^2}3-\dots\bigr)$ y el residuo, el coeficiente de $1/z$, es $-\pi^2/3$. El cuadrado $C_N$ encierra los enteros de $-N$ a $N$; por el teorema de los residuos,

$$
\frac1{2\pi i}\oint_{C_N}g\,dz=-\frac{\pi^2}3+2\sum_{n=1}^N\frac1{n^2}.\tag{10.8}
$$

En $C_N$, $\lvert z\rvert\ge N+\tfrac12$ y la longitud del cuadrado es $8(N+\tfrac12)$, así que por el lema y la estimación ML $\bigl\lvert\oint_{C_N}g\,dz\bigr\rvert\le4\cdot\frac{8(N+1/2)}{(N+1/2)^2}=\frac{32}{N+1/2}\to0$. Por tanto $2\sum_{n\ge1}1/n^2=\pi^2/3$. $\blacksquare$

∎

Las sumas parciales son $1$, $1{,}25$, $1{,}463611$, $1{,}549768$ y $1{,}634984$ para $N=1,2,5,10,100$; el límite es $\pi^2/6=1{,}644934$, y el error $\pi^2/6-S_N$ es menos la mitad de $\frac1{2\pi i}\oint_{C_N}g\,dz$ (por [(10.8)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-basilea)), que baja como $1/N$.

*Diagrama: **El cuadrado de $\pi\cot(\pi z)/z^2$.** Coloreado de dominio con los polos en los enteros (y uno triple en $0$), el cuadrado $C_2$ y las sumas parciales $S_N$ que suben hacia $\pi^2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-10))

> **Laboratorio interactivo: Agranda el contorno cuadrado de π cot(πz)/z² y mira los residuos en los enteros sumarse hasta π²/6**
>
> Mueve $N$ de $1$ a $100$: el cuadrado $C_N$ encierra los polos de $-N$ a $N$. La lectura da el valor numérico de $\frac1{2\pi i}\oint_{C_N}g\,dz$, la suma de los residuos $-\pi^2/3+2S_N$ (coinciden), y $S_N$. Con $N=1$ la integral vale $-1{,}289868$; con $N=10$, $-0{,}190333$; con $N=100$, $-0{,}019900$: se apaga, y con ella el error de $S_N$ respecto de $\pi^2/6$.
>
> El cuadrado C_N pasa a medio camino entre enteros, así que nunca toca un polo. La integral dividida entre 2πi es la suma de los residuos encerrados: −π²/3 (el residuo en 0) más 2·(1 + 1/4 + … + 1/N²). Cuando N crece, la integral se apaga y la suma de los residuos tiene que valer 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-5

El método sirve para toda $f$ racional con $\operatorname{gr}Q\ge\operatorname{gr}P+2$ y sin polos enteros: $\sum_{n\in\mathbb Z}f(n)=-\sum_{a}\operatorname{Res}(\pi\cot(\pi z)f(z),a)$, sumando sobre los polos de $f$. Con $\pi\cot(\pi z)/z^4$ sale $\sum1/n^4=\pi^4/90$ (ejercicio 8), y con $\pi\cot(\pi z)/(z^2+1)$, $\sum_{n\in\mathbb Z}\frac1{n^2+1}=\pi\coth\pi$.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula $\oint_{\lvert z\rvert=1}\dfrac{z^2+1}{z(z-2)}\,dz$ y $\oint_{\lvert z\rvert=3}\dfrac{z^2+1}{z(z-2)}\,dz$.

**Pista.** Los residuos de $(z^2+1)/(z(z-2))$ son $-\tfrac12$ en $0$ y $\tfrac52$ en $2$ (fracciones simples del cap. 2). ¿Qué polos quedan dentro de cada círculo?

**Solución.** En $\lvert z\rvert=1$ solo está $0$: $2\pi i\cdot(-\tfrac12)=-\pi i$. En $\lvert z\rvert=3$ están los dos: $2\pi i(-\tfrac12+\tfrac52)=4\pi i$.

**Ejercicio 10.2** ★☆☆. Halla $\operatorname{Res}(1/\operatorname{sen}z,\,0)$ y $\operatorname{Res}\bigl(1/(z^2(z-1)),\,0\bigr)$ y $\operatorname{Res}\bigl(1/(z^2(z-1)),\,1\bigr)$.

**Pista.** Para el primero, $p/q'$ con $q=\operatorname{sen}z$. Para el segundo, $m=2$ y $g=1/(z-1)$.

**Solución.** $q'(0)=\cos0=1$, residuo $1$. Con $g=1/(z-1)$, $g'=-1/(z-1)^2$ y $g'(0)=-1$: residuo $-1$ en $0$. En $1$, polo simple: $\lim(z-1)f=1/z^2\big|_1=1$. La suma de los residuos, $0$, es coherente con $f\sim1/z^3$ en el infinito.

**Ejercicio 10.3** ★★☆. Calcula $\displaystyle\int_0^{2\pi}\frac{d\theta}{5+4\cos\theta}$ con residuos.

**Pista.** Es el caso $a=5$, $b=4$: el denominador de $z$ es $4z^2+10z+4$.

**Solución.** $4z^2+10z+4=0$ tiene raíces $-\tfrac12$ y $-2$; solo $-\tfrac12$ está dentro. El integrando es $\frac{2}{i(4z^2+10z+4)}$, con residuo $\frac2{i\cdot4(z_1-z_2)}=\frac{2}{i\cdot4\cdot\frac32}=\frac1{3i}$ en $z_1=-\tfrac12$. La integral vale $2\pi i\cdot\frac1{3i}=\frac{2\pi}3=\frac{2\pi}{\sqrt{25-16}}$ ($2{,}094395$).

**Ejercicio 10.4** ★★☆. Calcula $\displaystyle\int_{-\infty}^{\infty}\frac{dx}{(x^2+1)(x^2+4)}$ con residuos y compara con fracciones simples.

**Pista.** Los polos de arriba son $i$ y $2i$. Los residuos son $\frac1{2i\cdot3}$ y $\frac1{4i\cdot(-3)}$.

**Solución.** En $i$: $\frac1{2i(4-1)}=\frac1{6i}$. En $2i$: $\frac1{(1-4)\cdot4i}=-\frac1{12i}$. Suma: $\frac1{12i}$, y la integral vale $2\pi i\cdot\frac1{12i}=\frac\pi6=0{,}523599$. Con fracciones simples, $\frac13\bigl(\frac1{x^2+1}-\frac1{x^2+4}\bigr)$ da $\frac13(\pi-\frac\pi2)=\frac\pi6$.

**Ejercicio 10.5** ★★☆. Demuestra que $\displaystyle\int_{-\infty}^{\infty}\frac{\cos ax}{x^2+b^2}\,dx=\frac\pi be^{-ab}$ para $a,b>0$.

**Pista.** Toma $f(z)=e^{iaz}/(z^2+b^2)$: el único polo de arriba es $ib$. Verifica que se cumple la hipótesis del lema de Jordan.

**Solución.** $\operatorname{Res}(f,ib)=\frac{e^{-ab}}{2ib}$. Con $M(R)\le1/(R^2-b^2)\to0$ el lema de Jordan hace desaparecer el arco, y $\int_{\mathbb R}\frac{e^{iax}}{x^2+b^2}dx=2\pi i\frac{e^{-ab}}{2ib}=\frac\pi be^{-ab}$. Es real, así que su parte real es la del enunciado. (Con $a=b=1$: $\pi/e$.)

**Ejercicio 10.6** ★★☆. Demuestra que $\displaystyle\int_0^\infty\frac{dx}{1+x^3}=\frac{2\pi}{3\sqrt3}$ usando [(10.7)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-cerradura).

**Pista.** Cambia de variable $u=x^3$ y elige el $a$ que corresponde.

**Solución.** Con $u=x^3$, $x=u^{1/3}$ y $dx=\tfrac13u^{-2/3}du$: la integral es $\tfrac13\int_0^\infty\frac{u^{-2/3}}{1+u}du$, que es $\tfrac13\cdot\frac{\pi}{\operatorname{sen}(\pi/3)}$ con $a-1=-\tfrac23$, es decir $a=\tfrac13$. Como $\operatorname{sen}(\pi/3)=\tfrac{\sqrt3}2$, vale $\frac{2\pi}{3\sqrt3}=1{,}209200$.

**Ejercicio 10.7** ★★★. Demuestra que $\displaystyle\int_0^\infty\frac{\operatorname{sen}^2x}{x^2}\,dx=\frac\pi2$ con una muesca y la función $(1-e^{2iz})/z^2$.

**Pista.** En $0$, $(1-e^{2iz})/z^2=-2i/z+2+\dots$: polo simple con residuo $-2i$. El arco grande no necesita Jordan, porque $\lvert1-e^{2iz}\rvert\le2$ arriba.

**Solución.** Como en la integral de Dirichlet: $0=\int_{\lvert x\rvert>\varepsilon}\frac{1-e^{2ix}}{x^2}dx+\int_{c_\varepsilon}+\int_{C_R}$. El arco grande es a lo más $\pi R\cdot2/R^2\to0$; el pequeño (horario) tiende a $-i\pi\cdot(-2i)=-2\pi$. La parte real de la primera es $\int_{\mathbb R}\frac{1-\cos2x}{x^2}dx=2\int_{\mathbb R}\frac{\operatorname{sen}^2x}{x^2}dx$ (la imaginaria, $-\operatorname{sen}2x/x^2$, es impar y se cancela). Entonces $2\int_{\mathbb R}\frac{\operatorname{sen}^2x}{x^2}dx=2\pi$ y $\int_0^\infty\frac{\operatorname{sen}^2x}{x^2}dx=\frac\pi2$.

**Ejercicio 10.8** ★★★. Demuestra que $\sum_{n\ge1}1/n^4=\pi^4/90$ con $\pi\cot(\pi z)/z^4$.

**Pista.** $\pi z\cot\pi z=1-\frac{\pi^2z^2}3-\frac{\pi^4z^4}{45}-\dots$. El residuo en $0$ es el coeficiente de $z^4$ en esta serie.

**Solución.** $\pi\cot(\pi z)/z^4=z^{-5}(\pi z\cot\pi z)$, y el coeficiente de $z^{-1}$ es el de $z^4$: $-\pi^4/45$. En los enteros $n\ne0$ el residuo es $1/n^4$. El mismo argumento de [Teorema 10.15](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-basilea) (la integral sobre $C_N$ tiende a $0$ porque $\lvert g\rvert\le4/(N+\frac12)^4$) da $-\frac{\pi^4}{45}+2\sum_{n\ge1}\frac1{n^4}=0$, es decir $\sum1/n^4=\pi^4/90=1{,}082323$.

**Ejercicio 10.9** ★★★. Demuestra que $\sum_{n\in\mathbb Z}\dfrac1{n^2+1}=\pi\coth\pi$ con $\pi\cot(\pi z)/(z^2+1)$.

**Pista.** Los polos de $g$ son los enteros (residuo $1/(n^2+1)$) y $\pm i$. Recuerda que $\cot(i\pi)=-i\coth\pi$.

**Solución.** La integral sobre $C_N$ tiende a $0$ (el lema da $\lvert\pi\cot\rvert<4$ y $\lvert z^2+1\rvert\ge(N+\tfrac12)^2-1$). En $i$: $\frac{\pi\cot(i\pi)}{2i}=\frac{-i\pi\coth\pi}{2i}=-\frac{\pi\coth\pi}2$; en $-i$, el mismo valor. La suma de todos los residuos es $0$: $\sum_{n\in\mathbb Z}\frac1{n^2+1}-\pi\coth\pi=0$. Vale $3{,}153348$.

**Ejercicio 10.10** ★★☆. Calcula $\oint_{\lvert z\rvert=2}z\,e^{1/z}\,dz$.

**Pista.** Singularidad esencial en $0$: desarrolla $e^{1/z}$ y multiplica por $z$.

**Solución.** $ze^{1/z}=z+1+\frac1{2z}+\frac1{6z^2}+\dots$ en $0<\lvert z\rvert<\infty$, con $c_{-1}=\tfrac12$. La integral vale $2\pi i\cdot\tfrac12=\pi i$.

## Con la IA

### Prompt para la IA: Ponme a prueba con residuos

```
Dame una integral real de un tipo distinto en cada ronda (trigonométrica, racional, de Fourier, con un polo en el eje, con una potencia). Yo elijo el contorno y digo qué polos cuentan; tú me corriges y, si me equivoco, dime cuál condición fallaba (el grado, el lema de Jordan, el signo de $a$, el corte de rama), sin darme el valor hasta que lo calcule.
```

### Prompt para la IA: Revisa mi demostración de Dirichlet

```
Te voy a pasar mi demostración de $\int_0^\infty\operatorname{sen}x/x\,dx=\pi/2$ con la muesca. Revisa el signo del semicírculo pequeño, la parte de los segmentos y por qué el arco grande se apaga. Señala el primer error sin darme la demostración.
```

## La idea clave

El residuo es el coeficiente de $1/(z-a)$ de Laurent: es la integral de $f$ sobre un círculo pequeño dividida por $2\pi i$, y en un polo de orden $m$ es la derivada de orden $m-1$ de $(z-a)^mf$ sobre $(m-1)!$. El teorema de los residuos dice que una integral cerrada es $2\pi i$ por la suma de los residuos encerrados; con el contorno adecuado (círculo unidad, semicírculo grande con ML o Jordan, muesca, ojo de cerradura, cuadrado con $\pi\cot\pi z$) resuelve integrales reales y sumas de series. **Una integral sobre un contorno solo ve las singularidades encerradas: la suma de sus residuos.**

## Pruébate

### Pruébate

- **¿Qué es el residuo de $f$ en $a$?**
  Respuesta: El coeficiente $c_{-1}$ de $1/(z-a)$ en la serie de Laurent, igual a $\frac1{2\pi i}\oint f\,dz$ sobre un círculo pequeño alrededor de $a$.
- **¿Cómo se calcula en un polo de orden $m$?**
  Respuesta: $\frac1{(m-1)!}\lim_{z\to a}\frac{d^{m-1}}{dz^{m-1}}\bigl[(z-a)^mf(z)\bigr]$; en un polo simple, $\lim(z-a)f(z)$, o $p(a)/q'(a)$ si $f=p/q$.
- **¿Qué dice el teorema de los residuos?**
  Respuesta: Que $\oint_\gamma f\,dz=2\pi i\sum n(\gamma,a_k)\operatorname{Res}(f,a_k)$: solo cuentan las singularidades encerradas, cada una con su índice.
- **¿Por qué el semicírculo grande da la integral real de $P/Q$?**
  Respuesta: Porque con $\operatorname{gr}Q\ge\operatorname{gr}P+2$, $\lvert f\rvert\le K/R^2$ y la cota ML hace que el arco tienda a $0$; queda el eje real.
- **¿Para qué sirve el lema de Jordan?**
  Respuesta: Para que el arco desaparezca en $\int f e^{iax}dx$ cuando $f\to0$ aunque lo haga solo como $1/R$, usando $\operatorname{sen}t\ge2t/\pi$.
- **¿Qué aporta un semicírculo pequeño horario alrededor de un polo simple del eje?**
  Respuesta: $-i\pi\operatorname{Res}$: la mitad de una vuelta, con el signo cambiado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de la curva de Jordan y por qué asegura que una curva simple cerrada tiene índice $1$ adentro y $0$ afuera?
   Pista: busca «Jordan curve theorem winding number».
2. ¿Cómo calcula SymPy una integral definida, y por qué `sympy.residue` falla con una singularidad esencial?
   Pista: busca «SymPy residue series expansion essential singularity».
3. ¿Qué son las relaciones de Kramers-Kronig y por qué dependen de que la respuesta sea holomorfa en un semiplano?
   Pista: busca «Kramers-Kronig relations causality analytic».
4. ¿Cómo se calcula $\int_0^\infty\frac{\ln x}{1+x^2}dx$ con un ojo de cerradura, y por qué hay que usar $\ln^2 z$ en vez de $\ln z$?
   Pista: busca «keyhole contour logarithm integral ln x over 1+x^2».
5. ¿Cómo integra QUADPACK una integral oscilatoria sobre un intervalo infinito (`weight="cos"` en `scipy.integrate.quad`)?
   Pista: busca «QUADPACK QAWF Fourier integral».

## Para saber más

### Para saber más

- [Residue theorem](https://en.wikipedia.org/wiki/Residue_theorem) · el teorema y sus consecuencias, en inglés
- [Methods of contour integration](https://en.wikipedia.org/wiki/Methods_of_contour_integration) · los contornos de este capítulo, con más ejemplos, en inglés
- [Jordan's lemma](https://en.wikipedia.org/wiki/Jordan%27s_lemma) · enunciado y demostración, en inglés
- [Cauchy principal value](https://en.wikipedia.org/wiki/Cauchy_principal_value) · el valor principal y las muescas, en inglés
- [Dirichlet integral](https://en.wikipedia.org/wiki/Dirichlet_integral) · la integral de sen x/x y sus demostraciones, en inglés
- [Basel problem](https://en.wikipedia.org/wiki/Basel_problem) · Σ 1/n² = π²/6 y sus demostraciones, en inglés
- [Kramers–Kronig relations](https://en.wikipedia.org/wiki/Kramers%E2%80%93Kronig_relations) · una aplicación física de Cauchy y los residuos, en inglés
- [Characteristic function (probability theory)](https://en.wikipedia.org/wiki/Characteristic_function_%28probability_theory%29) · la función característica, en inglés
- [SymPy: residue](https://docs.sympy.org/latest/modules/series/series.html) · cálculo de residuos con SymPy, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · integración numérica, con pesos cos y sin, en inglés
- [mpmath: integración numérica](https://mpmath.org/doc/current/calculus/integration.html) · cuadratura de alta precisión, en inglés
