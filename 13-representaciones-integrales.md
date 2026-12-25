---
titulo: "Representaciones integrales y funciones especiales"
curso: "Variable compleja"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Representaciones integrales y funciones especiales

*Una función puede definirse como una integral con un parámetro complejo, y mientras el integrando sea holomorfo en el parámetro, la función también lo es. Es la idea que fabrica las funciones especiales. La función beta, la integral de Euler y la hipergeométrica (hypergeometric function) salen de integrar sobre un segmento; la confluente de Kummer, de un límite; la inversión de la transformada de Laplace (Laplace transform), de una recta cerrada con residuos; y las funciones de Bessel (Bessel functions), de Neumann (Neumann functions) y de Hankel (Hankel functions), de un lazo que rodea un corte de rama. El lazo de Hankel (Hankel loop) prueba que 1/Γ es entera y que J_ν tiene su serie y su ecuación, y deformar el contorno sin cambiar el valor es lo que permite calcular, extender y aproximar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) probó que una integral $\int\varphi(t,z)\,dt$ es holomorfa en $z$ si el integrando lo es. El [capítulo 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) usó el teorema de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) para ver que $\Gamma$ es holomorfa y la continuó a todo el plano. Aquí la idea se vuelve método: casi todas las funciones especiales que aparecen en física e ingeniería se **definen** por una integral, y las propiedades que importan (la serie, la ecuación diferencial, el comportamiento en el infinito) se leen moviendo el camino. Del [capítulo 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) se usan los residuos y el lema de Jordan.

Las figuras y los laboratorios que muestran una función de $\mathbb C$ en $\mathbb C$ usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un cero de orden $n$ es un punto donde los colores dan $n$ vueltas antihorarias.

## Funciones definidas por integrales con un parámetro complejo

> **Imagínalo así.** Una integral con parámetro es una receta con una perilla: se mezclan ingredientes $\varphi(t,z)$ a lo largo de un camino y la perilla es $z$. Si cada ingrediente cambia con suavidad complejo-derivable al girar la perilla, el plato final también, siempre que ningún ingrediente se desborde al integrar.

El resultado que sostiene el capítulo ya está en el cap. 8 para caminos compactos. Se necesita la versión para intervalos infinitos, que se reduce a aquella con el teorema de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

**Teorema 13.1** (integrales con un parámetro sobre un intervalo infinito). Sea $\Omega\subset\mathbb C$ abierto, $-\infty\le a<b\le\infty$ y $\varphi:(a,b)\times\Omega\to\mathbb C$ continua, con $\varphi(t,\cdot)$ holomorfa en $\Omega$ para cada $t$. Si para cada compacto $K\subset\Omega$ hay una $g_K$ integrable en $(a,b)$ con $\lvert\varphi(t,z)\rvert\le g_K(t)$ para $z\in K$, entonces $F(z)=\int_a^b\varphi(t,z)\,dt$ es holomorfa en $\Omega$ y $F^{(k)}(z)=\int_a^b\partial_z^k\varphi(t,z)\,dt$.

**Demostración · [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro).** Sea $a<a_n<b_n<b$ con $a_n\to a$ y $b_n\to b$. Por el teorema del cap. 8, cada $F_n(z)=\int_{a_n}^{b_n}\varphi\,dt$ es holomorfa y $F_n^{(k)}=\int_{a_n}^{b_n}\partial_z^k\varphi\,dt$. Para $z$ en un compacto $K$, $\lvert F(z)-F_n(z)\rvert\le\int_{(a,b)\setminus[a_n,b_n]}g_K\to0$, uniformemente en $K$. Por Weierstrass ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), $F$ es holomorfa y $F_n^{(k)}\to F^{(k)}$ uniformemente sobre compactos. Falta identificar el límite de las derivadas. Sea $r>0$ con $K_r=\{w:d(w,K)\le r\}\subset\Omega$ compacto. La desigualdad de Cauchy da $\lvert\partial_z^k\varphi(t,z)\rvert\le k!\,g_{K_r}(t)/r^k$ para $z\in K$, una cota integrable; por **convergencia dominada** (*dominated convergence*: si las funciones están acotadas por una integrable, el límite pasa dentro de la integral), $\int_{a_n}^{b_n}\partial_z^k\varphi\,dt\to\int_a^b\partial_z^k\varphi\,dt$. $\blacksquare$

∎

**Ejemplo 13.2** (Γ, Laplace y Bessel como integrales con parámetro). *La función Γ.* En $\operatorname{Re}z>0$, $\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}dt$. Si $\sigma_1\le\operatorname{Re}z\le\sigma_2$ con $\sigma_1>0$, el integrando está dominado por $(t^{\sigma_1-1}+t^{\sigma_2-1})e^{-t}$, integrable: $\Gamma$ es holomorfa en el semiplano $\operatorname{Re}z>0$ (el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) la continúa a $\mathbb C$ menos los polos $0,-1,-2,\dots$).

*La transformada de Laplace.* Si $\lvert f(t)\rvert\le Me^{\sigma_0t}$, entonces $F(s)=\int_0^\infty f(t)e^{-st}dt$ está dominada por $Me^{-\delta t}$ en $\operatorname{Re}s\ge\sigma_0+\delta$: $F$ es holomorfa en $\operatorname{Re}s>\sigma_0$ y $F'(s)=-\int_0^\infty tf(t)e^{-st}dt$. (La transformada se estudia en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).)

*Diagrama: **Cinco funciones, cinco integrales.** Cada fila da una función, la integral que la define, el camino de $t$ (semirrecta, segmento, circunferencia, lazo) y dónde es holomorfa. En todas, mover $z$ sin tocar el camino mantiene la función holomorfa: es el teorema anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-1))

Hay una función que entra aquí como primer ejemplo de cómo un **coeficiente de Laurent** (*Laurent coefficient*, [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)) es una integral con parámetro: la que genera la **función generatriz** (*generating function*) de las funciones de Bessel. Para cada $x\in\mathbb C$, la función $g_x(t)=e^{\frac x2(t-1/t)}$ es holomorfa en $\mathbb C\setminus\{0\}$.

**Teorema 13.3** (función generatriz de las funciones de Bessel de orden entero). Para todo $x\in\mathbb C$ y $t\ne0$,

$$
e^{\frac x2\left(t-\frac1t\right)}=\sum_{n=-\infty}^{\infty}J_n(x)\,t^n,\qquad J_n(x)=\frac1\pi\int_0^\pi\cos(n\tau-x\operatorname{sen}\tau)\,d\tau .\tag{13.1}
$$

Cada $J_n$ es una función entera de $x$, $J_{-n}=(-1)^nJ_n$ y, para $n\ge0$, $J_n(x)=\sum_{k\ge0}\dfrac{(-1)^k}{k!\,(n+k)!}\Bigl(\dfrac x2\Bigr)^{n+2k}$.

**Demostración · [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz).** El desarrollo de Laurent de $g_x$ en $\mathbb C\setminus\{0\}$ existe (cap. 9) con coeficientes $J_n(x)=\frac1{2\pi i}\oint_{\lvert t\rvert=1}g_x(t)\,t^{-n-1}dt$. Con $t=e^{i\tau}$ se tiene $\frac x2(t-1/t)=ix\operatorname{sen}\tau$ y $dt=ie^{i\tau}d\tau$, de donde $J_n(x)=\frac1{2\pi}\int_0^{2\pi}e^{i(x\operatorname{sen}\tau-n\tau)}d\tau$. El cambio $\tau\mapsto2\pi-\tau$ cambia el signo de $\operatorname{sen}(x\operatorname{sen}\tau-n\tau)$ y deja igual el coseno; la parte imaginaria se anula y la real es simétrica respecto de $\tau=\pi$, lo que da la integral sobre $[0,\pi]$. Es entera en $x$ por el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro). Como $g_x(-1/t)=g_x(t)$, comparar coeficientes da $J_{-n}=(-1)^nJ_n$. Para la serie se multiplican los desarrollos absolutamente convergentes $e^{xt/2}=\sum_j\frac{(x/2)^jt^j}{j!}$ y $e^{-x/(2t)}=\sum_k\frac{(-x/2)^kt^{-k}}{k!}$: el coeficiente de $t^n$ con $n\ge0$ agrupa $j=n+k$ y vale $\sum_k\frac{(x/2)^{n+k}(-x/2)^k}{(n+k)!\,k!}$. $\blacksquare$

∎

Con $n=0$ queda $J_0(x)=\frac1\pi\int_0^\pi\cos(x\operatorname{sen}\tau)\,d\tau$: $J_0(1)=0{,}765198$, $J_0(5)=-0{,}177597$ y $J_0(10)=-0{,}245936$. Una integral sobre una circunferencia entrega una función con ceros y oscilaciones. Falta el caso en que el orden no es entero, que pide otro camino: el lazo de Hankel.

**Teorema 13.4** (el lazo de Hankel para 1/Γ). Sea $H$ el **lazo de Hankel** (*Hankel contour*), el camino que viene de $-\infty$ por debajo del semieje real negativo, rodea el origen en sentido antihorario y regresa a $-\infty$ por encima. Con $t^{-z}=e^{-z\operatorname{Log}t}$ (rama principal, cap. 5), para todo $z\in\mathbb C$,

$$
\frac1{\Gamma(z)}=\frac1{2\pi i}\int_He^{t}\,t^{-z}\,dt .\tag{13.2}
$$

*Diagrama: **El lazo de Hankel.** A la izquierda, el plano de $t$ con el corte de $t^{-z}$ a lo largo del semieje negativo y el lazo $H$: sale de $-\infty$ por debajo, rodea el $0$ y regresa por arriba. A la derecha, el cálculo cuando el lazo se aprieta contra el corte: los dos bordes suman $2i\operatorname{sen}(\pi z)\Gamma(1-z)$ y el círculo chico no aporta.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-2))

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel).** El integrando $e^tt^{-z}$ es holomorfo en $\mathbb C\setminus(-\infty,0]$, y sobre los dos bordes $t=se^{\pm i\pi}$ vale en módulo a lo más $e^{-s}s^{-\operatorname{Re}z}e^{\pi\lvert\operatorname{Im}z\rvert}$. Por eso el lazo se puede deformar sin cambiar la integral (Cauchy, cap. 6) y la integral es entera en $z$ por el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro). Basta probar la igualdad para $\operatorname{Re}z<1$: después se extiende por el teorema de identidad (cap. 4).

Se aprieta $H$ contra el corte: un círculo de radio $\varepsilon$ y los dos bordes. El círculo aporta a lo más $2\pi\varepsilon\cdot e^{\varepsilon}\varepsilon^{-\operatorname{Re}z}e^{\pi\lvert\operatorname{Im}z\rvert}\to0$ cuando $\varepsilon\to0$, porque $\operatorname{Re}z<1$. En el borde de abajo, $t=se^{-i\pi}$ con $s$ de $\infty$ a $0$ y $dt=-ds$, y $t^{-z}=s^{-z}e^{i\pi z}$: aporta $e^{i\pi z}\int_0^\infty e^{-s}s^{-z}ds=e^{i\pi z}\Gamma(1-z)$. En el de arriba, $t=se^{i\pi}$, $s$ de $0$ a $\infty$, $dt=-ds$: aporta $-e^{-i\pi z}\Gamma(1-z)$. La suma es $2i\operatorname{sen}(\pi z)\,\Gamma(1-z)=2\pi i/\Gamma(z)$ por la fórmula de reflexión $\Gamma(z)\Gamma(1-z)=\pi/\operatorname{sen}(\pi z)$, que se demuestra más abajo, en esta misma página (sección «La transformada de Euler y la función hipergeométrica»), con la beta y sin usar este lazo. $\blacksquare$

∎

Dos cosas salen de paso. $\Gamma$ no tiene ceros (su inversa es entera), y el lazo es una forma de evaluar $1/\Gamma$ en todo el plano sin pasar por los polos. Y el mecanismo (apretar o ensanchar el lazo sin cambiar el valor) es el que se usa en el resto del capítulo.

**Observación 13.5** (La galería). **$\Gamma(z)$** (entró en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) vuelve aquí con tres representaciones: la integral de Euler como integral con parámetro (holomorfa en $\operatorname{Re}z>0$), el lazo de Hankel para $1/\Gamma$ (entera y sin ceros, de modo que los polos simples de $\Gamma$ en $0,-1,-2,\dots$ son los ceros de $1/\Gamma$) y la beta, que la liga con la fórmula de reflexión.

## La transformada de Euler y la función hipergeométrica

> **Imagínalo así.** La **función beta** (*beta function*) reparte un peso sobre el segmento $[0,1]$: con $t^{a-1}$ se carga más cerca de $0$ y con $(1-t)^{b-1}$ más cerca de $1$. La integral de Euler agrega un tercer ingrediente, $(1-zt)^{-a}$, cuyo único defecto es que se rompe cuando $zt=1$: la función resultante vive en todo el plano excepto donde $z$ puede alcanzar ese defecto, que es $[1,\infty)$.

**Teorema 13.6** (la función beta). Si $\operatorname{Re}a>0$ y $\operatorname{Re}b>0$, $B(a,b)=\int_0^1t^{a-1}(1-t)^{b-1}dt=\dfrac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-beta).** $\Gamma(a)\Gamma(b)=\int_0^\infty\!\!\int_0^\infty x^{a-1}y^{b-1}e^{-x-y}dx\,dy$ (el integrando es absolutamente integrable por el mismo cálculo con las partes reales). El cambio $x=ut$, $y=u(1-t)$, con $u\in(0,\infty)$, $t\in(0,1)$ y jacobiano $u$, lo convierte en $\int_0^\infty u^{a+b-1}e^{-u}du\int_0^1t^{a-1}(1-t)^{b-1}dt=\Gamma(a+b)B(a,b)$. $\blacksquare$

∎

Por ejemplo $B(\tfrac12,\tfrac12)=\Gamma(\tfrac12)^2=\pi$, es decir $\int_0^1\frac{dt}{\sqrt{t(1-t)}}=\pi$, y $B(2,3)=\frac{1!\,2!}{4!}=\frac1{12}$.

**Teorema 13.7** (fórmula de reflexión de la gamma). Para todo $z\in\mathbb C\setminus\mathbb Z$,

$$
\Gamma(z)\,\Gamma(1-z)=\frac{\pi}{\operatorname{sen}(\pi z)} .\tag{13.3}
$$

En particular $\Gamma$ no tiene ceros, y $\Gamma(\tfrac12)^2=\pi$.

**Demostración · [Teorema 13.7](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-reflexion).** *Primero, $z=a\in(0,1)$.* Por la beta, con $b=1-a$ y $\Gamma(1)=1$, $\Gamma(a)\Gamma(1-a)=B(a,1-a)=\int_0^1t^{a-1}(1-t)^{-a}dt$. El cambio $t=x/(1+x)$, con $1-t=1/(1+x)$ y $dt=dx/(1+x)^2$, da $t^{a-1}(1-t)^{-a}dt=x^{a-1}(1+x)^{1-a}(1+x)^{a}\,\frac{dx}{(1+x)^2}=\frac{x^{a-1}}{1+x}dx$, con $x\in(0,\infty)$. Esa es la integral del ojo de cerradura del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cerradura), que vale $\pi/\operatorname{sen}(\pi a)$.

*Después, todo $\mathbb C\setminus\mathbb Z$.* $\Gamma(z)$ es holomorfa fuera de $\{0,-1,-2,\dots\}$ y $\Gamma(1-z)$ fuera de $\{1,2,3,\dots\}$ (cap. 12), de modo que el producto es holomorfo en $\mathbb C\setminus\mathbb Z$, que es una región (el plano sin un conjunto discreto y cerrado). Lo mismo vale para $\pi/\operatorname{sen}(\pi z)$. Las dos coinciden en $(0,1)$, que tiene puntos de acumulación en la región, y por el teorema de identidad ([cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad)) coinciden en todo $\mathbb C\setminus\mathbb Z$. Como el segundo miembro nunca se anula, $\Gamma$ no tiene ceros (en los enteros positivos vale $(n-1)!\ne0$). $\blacksquare$

∎

Con el **símbolo de Pochhammer** (*Pochhammer symbol*) $(a)_n=a(a+1)\cdots(a+n-1)$, $(a)_0=1$, la **serie hipergeométrica** (*hypergeometric series*) es

$$
{}_2F_1(a,b;c;z)=\sum_{n=0}^\infty\frac{(a)_n(b)_n}{(c)_n\,n!}\,z^n,\qquad c\notin\{0,-1,-2,\dots\}.\tag{13.4}
$$

El cociente de coeficientes consecutivos es $\frac{(a+n)(b+n)}{(c+n)(n+1)}\to1$, así que por Cauchy-Hadamard (cap. 4) el radio de convergencia es $1$, salvo una excepción que el primer laboratorio deja ver. Dentro del disco la serie define una función holomorfa; fuera, no dice nada. La integral de Euler dice el resto.

**Teorema 13.8** (integral de Euler y continuación de ₂F₁). Si $\operatorname{Re}c>\operatorname{Re}b>0$, entonces para $\lvert z\rvert<1$

$$
{}_2F_1(a,b;c;z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int_0^1t^{b-1}(1-t)^{c-b-1}(1-zt)^{-a}\,dt ,\tag{13.5}
$$

y el lado derecho (con la rama principal de la potencia) es una función holomorfa en $\mathbb C\setminus[1,\infty)$: es la continuación analítica de la serie a todo ese conjunto.

**Demostración · [Teorema 13.8](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-euler).** Para $\lvert z\rvert<1$ y $t\in[0,1]$, $(1-zt)^{-a}=\sum_n\frac{(a)_n}{n!}z^nt^n$ (serie binomial, uniformemente convergente en $t$). Se integra término a término y se usa la beta: $\int_0^1t^{b+n-1}(1-t)^{c-b-1}dt=B(b+n,c-b)=\frac{\Gamma(b+n)\Gamma(c-b)}{\Gamma(c+n)}=B(b,c-b)\frac{(b)_n}{(c)_n}$, lo que reproduce los coeficientes de [(13.4)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie2f1) y da la igualdad. Para la holomorfía fuera del disco: si $z\in\mathbb C\setminus[1,\infty)$ y $t\in[0,1]$, $1-zt\notin(-\infty,0]$ (de lo contrario $zt\ge1$ real y $z\ge1/t\ge1$), así que $(1-zt)^{-a}$ es holomorfa en $z$. Sobre un compacto $K\subset\mathbb C\setminus[1,\infty)$, $\lvert1-zt\rvert$ está acotado inferiormente por una constante positiva, de modo que $(1-zt)^{-a}$ está acotado y el integrando está dominado por una constante por $t^{\operatorname{Re}b-1}(1-t)^{\operatorname{Re}(c-b)-1}$, integrable. El [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro) da la holomorfía, y el teorema de identidad (cap. 4) que es la continuación de la serie. $\blacksquare$

∎

*Diagrama: **Serie contra integral.** Coloreado de dominio de ${}_2F_1(1,1;2;z)=-\operatorname{Log}(1-z)/z$ en $[-3,3]^2$. A la izquierda, la integral de Euler: la función vive en todo el plano menos el corte $[1,\infty)$ (el trazo grueso), donde los colores saltan. A la derecha, la suma de los primeros $20$ términos de la serie: coincide dentro del círculo $\lvert z\rvert=1$ y fuera diverge, con los colores vueltos ruido.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-3))

> **Laboratorio interactivo: Mueve a, b y c de la hipergeométrica y mira cuándo la serie se corta en un polinomio**
>
> Los dos planos muestran con el coloreado de dominio la función dada por la integral de Euler (izquierda) y la suma de los primeros $N$ términos de la serie (centro); a la derecha, las dos sobre el eje real. Mueve $a$ (de $-4$ a $3$), $b$ y $c$ (con $c\ge b+\tfrac12$) y busca los valores en que algo cambia de verdad: el corte, el disco de convergencia, los coeficientes de la lectura. Con $a=b=1$, $c=2$ y $z_0=\tfrac12$ la lectura da $2\ln2=1{,}386294$. Arrastra $z_0$ dentro y fuera del círculo punteado.
>
> Izquierda: la función por la integral de Euler (vive en todo el plano menos el corte [1, ∞)). Centro: la suma de los primeros N términos de la serie. Derecha: las dos sobre el eje real. Toca o arrastra en cualquiera de los dos planos para mover z₀. Con N = 60 y z₀ dentro del círculo punteado la serie ya coincide con la integral; sal del círculo y mira qué pasa.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-1

Lo que muestra el laboratorio tiene explicación. Si $a=-m$ con $m=0,1,2,\dots$, el factor $(a)_n=(-m)(-m+1)\cdots(-m+n-1)$ vale $0$ para $n>m$, y la serie se corta.

**Proposición 13.9** (la serie que se corta). Si $a=-m$ (o $b=-m$) con $m\in\mathbb N$, ${}_2F_1(a,b;c;z)$ es un **polinomio** de grado $\le m$, entero en $z$. Por ejemplo

$$
{}_2F_1(-2,b;c;z)=1-\frac{2b}{c}\,z+\frac{b(b+1)}{c(c+1)}\,z^2,\qquad{}_2F_1(-2,1;3;\tfrac12)=0{,}708333 .
$$

En ese caso el corte $[1,\infty)$ desaparece: la integral de Euler y el polinomio coinciden en todo $\mathbb C$, y la función no tiene dónde saltar. Los polinomios de Legendre, Jacobi y Chebyshev son casos de esta forma.

**Ejemplo 13.10** (el logaritmo y la potencia como hipergeométricas). Con $a=b=1$, $c=2$ la integral de Euler vale $\Gamma(2)\int_0^1(1-zt)^{-1}dt=-\frac{\operatorname{Log}(1-z)}z$, de modo que

$$
{}_2F_1(1,1;2;z)=-\frac{\operatorname{Log}(1-z)}z,\qquad{}_2F_1\!\left(1,1;2;\tfrac12\right)=2\ln2=1{,}386294 .
$$

Y con $c=b$ el factor $(b)_n/(c)_n$ se cancela: ${}_2F_1(a,b;b;z)=\sum_n\frac{(a)_n}{n!}z^n=(1-z)^{-a}$. Aquí la **rama principal** de $\operatorname{Log}$ (cap. 5) es la que corta en $[1,\infty)$.

**Observación 13.11** (La galería). ${}_2F_1(1,1;2;z)=-\operatorname{Log}(1-z)/z$ entra en este capítulo como la hipergeométrica que se reconoce a simple vista: la serie $\sum z^n/(n+1)$ tiene radio $1$ y la función que define es el logaritmo del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), continuado a $\mathbb C\setminus[1,\infty)$. La integral de Euler es la manera en que la continuación ocurre.

Falta el comportamiento en $z=1$, el borde del disco, donde la función puede ser finita:

**Observación 13.12** (el valor en z = 1 (Gauss)). Si $a,b,c$ son reales con $a\ge0$, $c>b>0$ y $c>a+b$, hacer $z\to1^-$ en la serie y en [(13.5)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-euler) (convergencia monótona en las dos: los términos y $(1-zt)^{-a}$ crecen con $z$) da en la integral una beta: ${}_2F_1(a,b;c;1)=\dfrac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}$. Con $a=b=1$, $c=3$ vale $\frac{\Gamma(3)\Gamma(1)}{\Gamma(2)^2}=2$, que se comprueba a mano: $\sum_{n\ge0}\frac{n!\,n!}{(3)_n\,n!}=\sum\frac2{(n+1)(n+2)}=2$.

Por último, la ecuación diferencial. Con el operador $\theta=z\,\frac d{dz}$, la función ${}_2F_1$ resuelve $\theta(\theta+c-1)w=z(\theta+a)(\theta+b)w$.

**Proposición 13.13** (la ecuación hipergeométrica). $w={}_2F_1(a,b;c;z)$ cumple $z(1-z)\,w''+\bigl[c-(a+b+1)z\bigr]\,w'-ab\,w=0$ en $\lvert z\rvert<1$ (y, por continuación, en $\mathbb C\setminus[1,\infty)$).

**Demostración · [Proposición 13.13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-hiper).** $\theta z^n=nz^n$. Si $w=\sum c_nz^n$ con $c_{n+1}/c_n=\frac{(n+a)(n+b)}{(n+1)(n+c)}$, entonces $\theta(\theta+c-1)\,c_{n+1}z^{n+1}=(n+1)(n+c)\,c_{n+1}z^{n+1}=(n+a)(n+b)\,c_nz^{n+1}=z(\theta+a)(\theta+b)\,c_nz^n$; sumando en $n$ queda $\theta(\theta+c-1)w=z(\theta+a)(\theta+b)w$ (el término $n=0$ del lado izquierdo es $0$). Con $\theta=zD$: $\theta(\theta+c-1)=z^2D^2+czD$ y $z(\theta+a)(\theta+b)=z^3D^2+(a+b+1)z^2D+abz$; al igualar y dividir entre $z$ sale la ecuación. $\blacksquare$

∎

Cómo se resuelve esta ecuación por series de Frobenius, y por qué sus dos soluciones tienen exponentes $0$ y $1-c$ en $z=0$, es materia de [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

## La hipergeométrica confluente

> **Imagínalo así.** Si en la hipergeométrica se manda el parámetro $b$ al infinito mientras se encoge $z$ en la misma proporción, las dos singularidades en $1$ y en $\infty$ se juntan en una sola, en $\infty$, más violenta. Es lo que significa «confluente»: dos puntos que se funden. A cambio, desaparece el corte y la función se vuelve entera.

**Definición 13.14** (función hipergeométrica confluente). Para $c\notin\{0,-1,-2,\dots\}$, la **función hipergeométrica confluente** (*confluent hypergeometric function*, de Kummer) es

$$
{}_1F_1(a;c;z)=M(a,c,z)=\sum_{n=0}^\infty\frac{(a)_n}{(c)_n\,n!}\,z^n .
$$

El cociente de coeficientes $\frac{a+n}{(c+n)(n+1)}\to0$: el radio es infinito y $M$ es entera.

**Teorema 13.15** (integral de Kummer). Si $\operatorname{Re}c>\operatorname{Re}a>0$,

$$
M(a,c,z)=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int_0^1e^{zt}\,t^{a-1}(1-t)^{c-a-1}\,dt\qquad(z\in\mathbb C).\tag{13.6}
$$

**Demostración · [Teorema 13.15](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-kummer-int).** Se desarrolla $e^{zt}=\sum z^nt^n/n!$ (uniformemente en $t\in[0,1]$) y se integra término a término con la beta, como en el [Teorema 13.8](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-euler): $\int_0^1t^{a+n-1}(1-t)^{c-a-1}dt=B(a,c-a)\frac{(a)_n}{(c)_n}$. $\blacksquare$

∎

Con $a=c$ queda $e^z$; con $a=1$, $c=2$, $M(1,2,z)=\sum z^n/(n+1)!=(e^z-1)/z$. Y el cambio $t\mapsto1-t$ en [(13.6)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-kummer) da en una línea la **transformación de Kummer** (*Kummer transformation*): $M(a,c,z)=e^{z}M(c-a,c,-z)$.

**Proposición 13.16** (la confluencia). Si $\operatorname{Re}c>\operatorname{Re}a>0$, $\displaystyle\lim_{b\to+\infty}{}_2F_1\!\left(a,b;c;\frac zb\right)=M(a,c,z)$ para todo $z\in\mathbb C$.

**Demostración · [Proposición 13.16](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-confluencia).** La serie es simétrica en $a$ y $b$, así que la integral de Euler también vale con ellos intercambiados: ${}_2F_1(a,b;c;w)=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int_0^1t^{a-1}(1-t)^{c-a-1}(1-wt)^{-b}dt$. Con $w=z/b$ el factor $(1-zt/b)^{-b}$ tiende a $e^{zt}$ cuando $b\to\infty$ (porque $\ln(1-x)=-x+O(x^2)$) y, para $b\ge2\lvert z\rvert$, $\lvert(1-w t)^{-b}\rvert\le e^{2\lvert z\rvert t}\le e^{2\lvert z\rvert}$ (se usa $\ln(1-x)\ge-2x$ para $0\le x\le\frac12$). Convergencia dominada y [(13.6)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-kummer). $\blacksquare$

∎

Se ve numéricamente con $a=1$, $c=2$, $z=1$: ${}_2F_1(1,b;2;\tfrac1b)=1{,}756861$; $1{,}721898$ y $1{,}718641$ para $b=10,100,1000$, hacia $M(1,2,1)=e-1=1{,}718282$.

**Proposición 13.17** (la ecuación de Kummer). $M(a,c,z)$ resuelve $z\,w''+(c-z)\,w'-a\,w=0$.

**Demostración · [Proposición 13.17](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-kummer).** La función $w_b(z)={}_2F_1(a,b;c;z/b)$ cumple, por la [Proposición 13.13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-hiper) con $z/b$ en el lugar de $z$ y derivando respecto de $z$: $z\bigl(1-\tfrac zb\bigr)w''+\bigl[c-(a+1)\tfrac zb-z\bigr]w'-a\,w=0$. Los coeficientes y las derivadas de $w_b$ convergen uniformemente sobre compactos a los de $M$ (Weierstrass, cap. 7) y los términos con $1/b$ desaparecen. $\blacksquare$

∎

Cuando $a=-n$ la serie se corta y $M(-n,1,z)$ es el **polinomio de Laguerre** (*Laguerre polynomial*) de grado $n$ (el de las funciones de onda del átomo de hidrógeno). Y las funciones de Bessel son parientes cercanos: de la serie [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) se lee directamente

$$
J_\nu(x)=\frac{(x/2)^\nu}{\Gamma(\nu+1)}\;{}_0F_1\!\left(;\nu+1;-\frac{x^2}4\right),\qquad J_\nu(x)=\frac{(x/2)^\nu e^{-ix}}{\Gamma(\nu+1)}\;{}_1F_1\!\left(\nu+\tfrac12;2\nu+1;2ix\right),
$$

donde ${}_0F_1(;c;w)=\sum\frac{w^n}{(c)_n\,n!}$. La primera es la serie de $J_\nu$ de la sección siguiente leída como hipergeométrica; la segunda es una identidad clásica (de la DLMF, *Digital Library of Mathematical Functions*, biblioteca digital de funciones matemáticas del NIST, §10.16) que se comprueba numéricamente: para $\nu=0{,}7$, $x=3$ las dos dan $0{,}187887$. Así que la ecuación de Bessel es, tras un cambio de variable, la de Kummer.

## La inversión de la transformada de Laplace con residuos (la transformada está en Ecuaciones diferenciales ordinarias)

> **Imagínalo así.** La transformada de Laplace $F(s)=\int_0^\infty f(t)e^{-st}dt$ convierte una función del tiempo en una función de una variable compleja, y en ese lado el comportamiento de $f$ está escrito en los **polos** de $F$: donde están los polos, ahí vive la dinámica. Invertir es leer los polos y devolver las exponenciales que traen consigo.

La transformada y sus reglas (derivar se vuelve multiplicar por $s$) se estudian en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html). Aquí se necesita solo que $F$ es holomorfa en un semiplano $\operatorname{Re}s>\sigma_0$ (el ejemplo del [Ejemplo 13.2](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ej-param)) y la fórmula de inversión, que cambia la integral real por una integral compleja sobre una recta, la **recta de Bromwich** (*Bromwich contour*):

$$
f(t)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}F(s)\,e^{st}\,ds\qquad(t>0,\ c>\sigma_0),\tag{13.7}
$$

donde la integral es el límite de $\int_{c-iR}^{c+iR}$ cuando $R\to\infty$. Que esto devuelve $f$ es el teorema de inversión (de Fourier y de Laplace), que se cita de ese curso. Lo que sigue prueba la parte compleja: cómo se calcula la integral cuando $F$ es meromorfa.

*Diagrama: **La recta de Bromwich y su cierre.** Coloreado de dominio de $F(s)=\frac1{(s+1)(s+2)}$ con polos en $-1$ y $-2$ (los colores giran en sentido horario). La recta $\operatorname{Re}s=c=1$ se recorre hacia arriba y un semicírculo de radio $R$ la cierra por la izquierda: la curva cerrada encierra los dos polos. A la derecha, el resultado: $f(t)=e^{-t}-e^{-2t}$ con los valores $0{,}238651$; $0{,}232544$ y $0{,}117020$ en $t=0{,}5;1;2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-4))

**Teorema 13.18** (inversión con residuos). Sea $F$ meromorfa en $\mathbb C$ con un número finito de polos $s_1,\dots,s_m$, todos con $\operatorname{Re}s_k<c$, y sea $M(R)=\max\{\lvert F(s)\rvert:\ \lvert s-c\rvert=R,\ \operatorname{Re}s\le c\}$. Si $M(R)\to0$ cuando $R\to\infty$, entonces para todo $t>0$

$$
\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}F(s)\,e^{st}\,ds=\sum_{k=1}^m\operatorname{Res}\bigl(F(s)\,e^{st},\,s_k\bigr).\tag{13.8}
$$

**Demostración · [Teorema 13.18](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-inversion).** Sea $R$ tan grande que los polos queden en $\lvert s-c\rvert<R$. El segmento $[c-iR,c+iR]$ (hacia arriba) seguido del arco $A_R:\ s=c+Re^{i\theta}$, $\theta$ de $\pi/2$ a $3\pi/2$, es una curva cerrada antihoraria que encierra todos los polos. Por el teorema de los residuos ([cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)), la integral sobre la curva es $2\pi i\sum\operatorname{Res}$. Falta ver que el arco no aporta. Con $\lvert e^{st}\rvert=e^{ct}e^{Rt\cos\theta}$,

$$
\Bigl\lvert\int_{A_R}F\,e^{st}ds\Bigr\rvert\le M(R)\,e^{ct}R\int_{\pi/2}^{3\pi/2}e^{Rt\cos\theta}d\theta=2M(R)\,e^{ct}R\int_0^{\pi/2}e^{-Rt\operatorname{sen}\varphi}d\varphi\le\frac{\pi\,M(R)\,e^{ct}}{t},
$$

donde se usó $\operatorname{sen}\varphi\ge2\varphi/\pi$ en $[0,\pi/2]$ (es el lema de Jordan del cap. 10, para el arco de la izquierda). Como $M(R)\to0$, el arco desaparece cuando $R\to\infty$ y queda [(13.8)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-inversion). $\blacksquare$

∎

La hipótesis se cumple siempre para una $F$ **racional** $P/Q$ con $\operatorname{gr}P<\operatorname{gr}Q$: en el arco, $\lvert s\rvert\ge R-\lvert c\rvert$, así que $\lvert P\rvert\le C\lvert s\rvert^{p}$ y $\lvert Q\rvert\ge c_0\lvert s\rvert^{q}$ para $R$ grande, y $M(R)\le K/R^{q-p}\to0$. Y para ella no hace falta citar el teorema de inversión: por fracciones parciales, $F=\sum\frac{\gamma}{(s-s_k)^{j+1}}$, cada una es la transformada de $\gamma\,t^je^{s_kt}/j!$, y ese es justo el residuo de $\gamma\,e^{st}/(s-s_k)^{j+1}$ en $s_k$. La suma de residuos **es** la $f$ de la tabla de transformadas.

**Ejemplo 13.19** (residuos para 1/((s + 1)(s + 2))). Con $c>-1$, los residuos de $e^{st}/((s+1)(s+2))$ son $e^{-t}/(1)=e^{-t}$ en $s=-1$ y $e^{-2t}/(-1)=-e^{-2t}$ en $s=-2$, de modo que

$$
f(t)=e^{-t}-e^{-2t},\qquad f(1)=0{,}232544 .
$$

Del mismo modo $\frac1{s^2+1}\mapsto\operatorname{sen}t$ (polos $\pm i$), $\frac1{(s+1)^2}\mapsto te^{-t}$ (polo doble) y $\frac1{(s+1)^3}\mapsto\frac{t^2e^{-t}}2$ (polo triple).

**Observación 13.20** (La galería). $G(s)=K/(s+1)^3$, el sistema de Nyquist del [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), vuelve aquí: su respuesta al impulso es $g(t)=\frac K2t^2e^{-t}$, el residuo del polo triple. Los polos con $\operatorname{Re}s<0$ dan exponenciales que decaen y los de $\operatorname{Re}s>0$ las que crecen: el criterio de estabilidad que Nyquist cuenta con ceros es aquí la posición de los polos de $F$ respecto del eje imaginario. Ojo con qué polos: $G$ tiene sus polos fijos en $-1$; lo que Nyquist decide (por ejemplo $K<8$) es la estabilidad del lazo cerrado $G/(1+G)$, cuyos polos son las raíces de $(s+1)^3+K=0$ y se mueven con $K$; el sistema es estable mientras todas queden a la izquierda del eje imaginario.

*Diagrama: **Invertir una transformada con residuos.** Se parte de $F(s)$ y $t>0$, se elige $c$ a la derecha de todas las singularidades y se pregunta si $F(s)e^{st}\to0$ sobre el arco izquierdo (con $t>0$; si no, el arco no se apaga y el caso queda fuera de este capítulo, como $e^{-as}/s$, la transformada de un escalón retrasado) y si solo tiene polos (si hay un corte de rama, el contorno se pega al corte, con el lazo de Hankel de la sección «Funciones definidas por integrales con un parámetro complejo»). Si solo hay polos, se cierra por la izquierda y se suman los residuos de $F(s)e^{st}$. Abajo, el ejemplo $1/((s+1)(s+2))$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-5))

> **Laboratorio interactivo: Elige una F(s) racional y mira la recta de Bromwich cerrarse a la izquierda y los residuos dar f(t)**
>
> Elige $F$ de la lista, arrastra la recta $\operatorname{Re}s=c$ y cambia el radio $R$ del semicírculo y el instante $t$. La lectura calcula numéricamente la integral por la recta, la del arco y la suma de residuos de los polos que quedan dentro del cierre. Con $c=1$ y $R=4$ en $\frac1{(s+1)(s+2)}$, la recta vale $0{,}273635$ y el arco $-0{,}041090$: suman $f(1)=0{,}232544$. Sube $R$ y mira el arco desaparecer. Prueba a mover la recta a la izquierda de un polo.
>
> Arrastra la recta (o usa el deslizador de c) y cambia el radio R. La lectura calcula numéricamente la integral por la recta, la del arco y los residuos de los polos que quedan dentro del cierre. Con R chico el arco no se ve despreciable; con R grande desaparece.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-2

Un resultado que se obtiene con el mismo método y reaparece abajo: cuando $F$ tiene un corte de rama, el cierre es un lazo de Hankel.

**Proposición 13.21** (la inversa de s^(−z)). Para $\operatorname{Re}z>0$, $\mathcal L\!\left[\dfrac{t^{z-1}}{\Gamma(z)}\right](s)=s^{-z}$ si $\operatorname{Re}s>0$, y, con $H$ el lazo del [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel) centrado en el origen, $\dfrac1{2\pi i}\int_He^{st}s^{-z}\,ds=\dfrac{t^{z-1}}{\Gamma(z)}$ para $t>0$.

**Demostración · [Proposición 13.21](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-potencia).** Lo primero es la definición de $\Gamma$ con el cambio $u=st$ en $\int_0^\infty t^{z-1}e^{-st}dt=\Gamma(z)s^{-z}$ (para $s>0$, y por identidad para $\operatorname{Re}s>0$). Lo segundo: con $u=st$ (un escalamiento positivo que deja igual la forma y la orientación de $H$), $ds=du/t$ y $s^{-z}=t^{z}u^{-z}$, la integral queda $t^{z-1}\cdot\frac1{2\pi i}\int_He^uu^{-z}du=t^{z-1}/\Gamma(z)$ por [(13.2)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel). $\blacksquare$

∎

Con $z=\tfrac12$: la transformada inversa de $1/\sqrt s$ es $1/\sqrt{\pi t}$, que en $t=1$ vale $0{,}564190$.

## Funciones de Bessel, de Neumann y de Hankel

> **Imagínalo así.** Un tambor circular vibra con modos cuyo perfil radial es una función de Bessel: sube y baja como un seno, pero con amplitud que se achica hacia el borde y con ceros que no están igualmente repartidos al principio. El parámetro $\nu$ (el número de nodos angulares del modo) da una función distinta por cada valor.

**Definición 13.22** (función de Bessel de primera clase). Para $\nu\in\mathbb C$ (en lo que sigue, real) y $x$ en $\mathbb C\setminus(-\infty,0]$, la **función de Bessel de primera clase** (*Bessel function of the first kind*) es

$$
J_\nu(x)=\sum_{k=0}^\infty\frac{(-1)^k}{k!\,\Gamma(\nu+k+1)}\Bigl(\frac x2\Bigr)^{\nu+2k},\tag{13.9}
$$

con $(x/2)^\nu=e^{\nu\operatorname{Log}(x/2)}$ (rama principal). Si $\nu$ es entero $\ge0$ coincide con la serie del [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz).

La serie converge para todo $x$ (el cociente de términos es $-\frac{x^2}{4k(\nu+k)}\to0$). De ella se calculan los valores y los ceros; el laboratorio los explora, y más abajo se prueba de dónde sale.

*Diagrama: **$J_0$, $J_1$ y $J_2$.** Las tres para $x\in[0,14]$, con los ceros marcados y la envolvente $\pm\sqrt{2/(\pi x)}$ punteada. Primeros ceros: $J_0$ en $2{,}404826$; $5{,}520078$; $8{,}653728$; $J_1$ en $3{,}831706$; $7{,}015587$; $J_2$ en $5{,}135622$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-6))

> **Laboratorio interactivo: Mueve el orden ν de la función de Bessel y mira cambiar sus oscilaciones y sus ceros**
>
> Mueve $\nu$ (de $0$ a $6$) y $x$. A la izquierda, $J_\nu(x)$ sobre el eje real con la envolvente $\pm\sqrt{2/(\pi x)}$ y sus ceros; a la derecha, la misma función en el plano complejo con el coloreado de dominio: los ceros reales son los puntos donde los colores giran, y para $\nu$ no entero se ve el corte de la rama principal en el semieje negativo. Con $\nu=0$ y $x=1$ la lectura da $J_0(1)=0{,}765198$. Mide la separación entre ceros consecutivos para varios $\nu$.
>
> Mueve ν y mira cómo cambia la gráfica de J_ν(x): cuántas veces cruza el cero, dónde, y cómo se achica la amplitud. A la derecha, la misma función en el plano complejo con el coloreado de dominio del cap. 1: los ceros reales son los puntos donde los colores giran. Para ν no entero la función tiene un corte en el semieje real negativo (la rama principal de z^ν, cap. 5).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-3

Lo que muestra el laboratorio se enuncia, con la prueba en otros cursos: para $\nu\ge0$ la $J_\nu$ tiene infinitos ceros reales positivos, todos simples, y entre dos ceros consecutivos de $J_\nu$ hay exactamente uno de $J_{\nu+1}$ (propiedad de Sturm, de [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html)). La distancia entre ceros tiende a $\pi$: para $J_0$ es $3{,}115253$; $3{,}133650$; $3{,}137807$, y así. Cerca del infinito, $J_\nu(x)\sim\sqrt{\frac2{\pi x}}\cos\bigl(x-\frac{\nu\pi}2-\frac\pi4\bigr)$, que el [cap. 14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html) obtiene con el método del punto de silla; con $\nu=0$ y $x=10$ da $-0{,}246761$ contra el valor exacto $-0{,}245936$.

Una forma cerrada para el orden semientero sale de la propia serie.

**Ejemplo 13.23** (J de orden 1/2). Como $\Gamma(k+\tfrac32)=\frac{(2k+1)!\sqrt\pi}{2\cdot4^kk!}$, el término $k$ de [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) con $\nu=\frac12$ es $(-1)^k\sqrt{\tfrac{2x}\pi}\,\frac{x^{2k}}{(2k+1)!}$ y la suma es

$$
J_{1/2}(x)=\sqrt{\frac2{\pi x}}\,\operatorname{sen}x,\qquad J_{-1/2}(x)=\sqrt{\frac2{\pi x}}\cos x
$$

(la segunda igual). En $x=5$, $J_{1/2}(5)=-0{,}342168$. Aquí la envolvente $\sqrt{2/(\pi x)}$ es exacta: la oscilación es un seno puro.

Del mismo modo, derivando la serie término a término se prueba que $\bigl(x^\nu J_\nu\bigr)'=x^\nu J_{\nu-1}$ y $\bigl(x^{-\nu}J_\nu\bigr)'=-x^{-\nu}J_{\nu+1}$ (ejercicio 6).

Ahora, de dónde sale la serie. La idea es la del [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz) pero con un contorno que sirve también para $\nu$ no entero: en lugar de la circunferencia $\lvert t\rvert=1$, que cruza el corte de $t^{-\nu-1}$, se usa el lazo de Hankel.

**Teorema 13.24** (integral de Schläfli). Para $x>0$ y $\nu\in\mathbb R$, con el lazo $H$ del [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel),

$$
J_\nu(x)=\frac1{2\pi i}\int_He^{\frac x2\left(t-\frac1t\right)}\,t^{-\nu-1}\,dt=\frac1{2\pi i}\int_{\infty-\pi i}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}\,dw .\tag{13.10}
$$

La segunda integral es la primera con $t=e^w$: el camino viene de $+\infty$ por la recta $\operatorname{Im}w=-\pi$, sube por un segmento vertical y vuelve a $+\infty$ por la recta $\operatorname{Im}w=+\pi$.

**Demostración · [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli).** Se desarrolla $e^{-x/(2t)}=\sum_k\frac{(-x/2)^k}{k!}t^{-k}$: sobre $H$ (con la parte circular de radio $1$) $\lvert t^{-k}\rvert\le1$ y $e^{\frac x2t}$ decae como $e^{-\frac x2s}$ en los bordes, así que la serie está dominada por $e^{x/2}$ y puede integrarse término a término. Cada término es $\frac{(-x/2)^k}{k!}\frac1{2\pi i}\int_He^{\frac x2t}t^{-\nu-k-1}dt$ y, con $s=\frac x2t$ (escalamiento positivo, $H$ queda igual), $\frac1{2\pi i}\int_He^{\frac x2t}t^{-\nu-k-1}dt=\bigl(\frac x2\bigr)^{\nu+k}\frac1{2\pi i}\int_He^ss^{-(\nu+k+1)}ds=\frac{(x/2)^{\nu+k}}{\Gamma(\nu+k+1)}$ por [(13.2)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel). La suma es [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel). Para la segunda igualdad, $t=e^w$, $dt=e^wdw$, $t^{-\nu-1}=e^{-(\nu+1)w}$ y $\frac x2(t-1/t)=x\operatorname{senh}w$; el borde de abajo del lazo ($\arg t=-\pi$) es la recta $\operatorname{Im}w=-\pi$, el círculo es el segmento vertical y el borde de arriba, $\operatorname{Im}w=+\pi$. $\blacksquare$

∎

*Diagrama: **Tres contornos en el plano $w$.** El fondo muestra dónde decae $e^{x\operatorname{senh}w-\nu w}$ (verde) y dónde crece (naranja). Hacia $+\infty$ decae en las franjas con $\lvert\operatorname{Im}w\rvert\in(\pi/2,3\pi/2)$ y hacia $-\infty$ en $\lvert\operatorname{Im}w\rvert<\pi/2$. Los contornos de $J_\nu$, $H^{(1)}_\nu$ y $H^{(2)}_\nu$ empiezan y terminan en el verde, y su tramo vertical se puede mover sin cambiar el valor.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-7))

> **Laboratorio interactivo: Deforma el contorno de la integral de Hankel y mira que el valor de la función no cambia**
>
> Elige el contorno ($J_\nu$, $H^{(1)}_\nu$ o $H^{(2)}_\nu$), mueve el tramo vertical (el deslizador de $c$, o arrástralo en el plano) y la altura $h$ de los brazos. Las barras muestran lo que aporta cada tramo y el total frente al valor de referencia. Con $\nu=0$, $x=1$ el total es $J_0(1)=0{,}765198$ en cualquier posición. Con $x$ grande y $c$ lejos de $0$ los tramos se vuelven enormes y se cancelan: el valor no cambia pero el cálculo se complica.
>
> El integrando es e^x senh w − νw. En verde decae, en naranja crece: el contorno debe empezar y terminar en el verde. Arrastra el tramo vertical o cambia la altura de los brazos: cada tramo cambia, el total no.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-4

Moverse por el plano $w$ tiene un sentido concreto en la variable $t$: el tramo vertical en $\operatorname{Re}w=c$ es la circunferencia $\lvert t\rvert=e^c$ y mover $c$ cambia el radio del lazo; mover la altura $h$ de los brazos los inclina respecto del semieje negativo. Y la ecuación de Bessel sale de la misma integral, sin Frobenius, porque el integrando cumple una identidad exacta.

**Teorema 13.25** (la ecuación de Bessel). Para $x>0$, $y=J_\nu$ cumple $x^2y''+xy'+(x^2-\nu^2)y=0$.

**Demostración · [Teorema 13.25](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-bessel).** Sea $E=e^{\frac x2(t-1/t)}$ y $\Phi=E\,t^{-\nu-1}$. Derivando, $\partial_xE=\frac12(t-\frac1t)E$ y $\partial_x^2E=\frac14(t-\frac1t)^2E$, de donde

$$
\bigl(x^2\partial_x^2+x\partial_x+x^2-\nu^2\bigr)\Phi=t^{-\nu-1}E\Bigl[\tfrac{x^2}4\bigl(t+\tfrac1t\bigr)^2+\tfrac x2\bigl(t-\tfrac1t\bigr)-\nu^2\Bigr]
$$

(se usa $\frac{x^2}4(t-\frac1t)^2+x^2=\frac{x^2}4(t+\frac1t)^2$). Por otro lado, con $a=\frac x2(t+\frac1t)$, $\ \frac d{dt}\bigl[E\,t^{-\nu}(a+\nu)\bigr]=t^{-\nu-1}E\,(a-\nu)(a+\nu)+t^{-\nu}E\,\frac x2(1-t^{-2})$, que es el mismo corchete, pues $(a-\nu)(a+\nu)=a^2-\nu^2$ y $t^{-\nu}\frac x2(1-t^{-2})=t^{-\nu-1}\frac x2(t-\frac1t)$. Entonces $x^2J_\nu''+xJ_\nu'+(x^2-\nu^2)J_\nu=\frac1{2\pi i}\int_H\frac d{dt}\bigl[E\,t^{-\nu}(a+\nu)\bigr]dt$, que vale la diferencia de los extremos del lazo, ambos en $-\infty$, donde $\lvert E\rvert=e^{-\frac x2(s-1/s)}\to0$. (Derivar bajo la integral es el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro).) $\blacksquare$

∎

> **En la práctica.** **Dónde viven las funciones de Bessel.** En `scipy.special.jv` (y `yv`, `hankel1`), que usan las rutinas Fortran de la biblioteca AMOS (nombre de su autor, D. E. Amos: un paquete clásico para funciones de Bessel de argumento complejo); en `mpmath.besselj`, con precisión arbitraria y argumento complejo. Aparecen en los modos de un tambor circular y de una **guía de onda** (*waveguide*, un tubo que conduce ondas) cilíndrica, en las fibras ópticas (los modos de una **fibra de índice escalonado**, *step-index fiber*, con un núcleo uniforme rodeado de un revestimiento, son ceros de $J_\nu$) y en el filtrado de señales (la **ventana de Kaiser**, *Kaiser window*, una ventana que suaviza los bordes de un trozo de señal antes de analizarlo, usa la función de Bessel modificada $I_0$). La ecuación hipergeométrica y la confluente están en `mpmath.hyp2f1` y `hyp1f1`. Para invertir Laplace con residuos en la práctica, `scipy.signal.residue` da los residuos $r_k$ y los polos $p_k$ de una $F$ racional y $f(t)=\sum r_ke^{p_kt}$ (con $\frac1{(s+1)(s+2)}$ da $r=(1,-1)$ en los polos $(-1,-2)$).

### Práctica (en la terminal): Compara scipy.special.jv con su representación integral

Vas a calcular $J_n(x)$ con la integral de Bessel $\frac1\pi\int_0^\pi\cos(n\tau-x\operatorname{sen}\tau)d\tau$ y, para orden no entero, con la fórmula de Schläfli de la [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli) (cuya segunda integral es una cola), y a compararlas con `scipy.special.jv` usando `scipy.integrate.quad`. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `bessel_integral.py` y ejecútalo con `python bessel_integral.py`.

```
"""Compara scipy.special.jv con su representación integral, calculada con scipy.integrate.quad.

Uso: python bessel_integral.py
"""
import warnings

import matplotlib.pyplot as plt
import numpy as np
from scipy import integrate, special

def j_entero(n, x):
    """J_n(x) = (1/π) ∫_0^π cos(nθ − x sen θ) dθ, solo para n entero."""
    valor, _ = integrate.quad(lambda t: np.cos(n * t - x * np.sin(t)), 0, np.pi, limit=200)
    return valor / np.pi

def j_schlafli(nu, x):
    """Cualquier ν real y x > 0: la integral anterior menos una cola que sale del contorno de Schläfli,
    J_ν(x) = (1/π) ∫_0^π cos(νθ − x sen θ) dθ − (sen νπ / π) ∫_0^∞ e^(−x senh t − νt) dt."""
    a, _ = integrate.quad(lambda t: np.cos(nu * t - x * np.sin(t)), 0, np.pi, limit=200)
    tmax = np.arcsinh(60 / x) + 2  # más allá, e^(−x senh t) ya es menor que 1e-26
    b, _ = integrate.quad(lambda t: np.exp(-x * np.sinh(t) - nu * t), 0, tmax, limit=200)
    return a / np.pi - np.sin(nu * np.pi) / np.pi * b

print("Orden entero: |integral de Bessel − jv|")
print("   x      n=0        n=1        n=2        n=5")
xs = [1, 10, 50, 100, 500, 1000, 5000]
with warnings.catch_warnings(record=True) as avisos:
    warnings.simplefilter("always", integrate.IntegrationWarning)
    for x in xs:
        errs = [abs(j_entero(n, x) - special.jv(n, x)) for n in (0, 1, 2, 5)]
        print(f"{x:5d}  " + "  ".join(f"{e:9.2e}" for e in errs))
print(f"quad avisó {len(avisos)} veces que no alcanzó la tolerancia")

print("\nOrden no entero con la fórmula de Schläfli (ν = 0.5, 2.5, −1.5):")
print("   x     J_0.5 (quad)    jv         error")
for x in [0.5, 5, 20, 50]:
    q = j_schlafli(0.5, x)
    print(f"{x:5.1f}  {q: .10f}  {special.jv(0.5, x): .10f}  {abs(q - special.jv(0.5, x)):.1e}")
for nu in (2.5, -1.5):
    e = max(abs(j_schlafli(nu, x) - special.jv(nu, x)) for x in (0.5, 3, 10, 30))
    print(f"ν = {nu}: mayor error en x = 0.5, 3, 10, 30: {e:.1e}")
print("\nJ_{1/2}(x) = sqrt(2/(πx)) sen x  en x = 5:", np.sqrt(2 / (np.pi * 5)) * np.sin(5), special.jv(0.5, 5))

warnings.simplefilter("ignore")  # el gráfico llega a x donde quad avisa; ya se contó arriba
xx = np.logspace(0, 3.7, 40)
plt.loglog(xx, [max(abs(j_entero(0, x) - special.jv(0, x)), 1e-17) for x in xx], "o-", label="n = 0")
plt.loglog(xx, [max(abs(j_entero(5, x) - special.jv(5, x)), 1e-17) for x in xx], "s-", label="n = 5")
plt.xlabel("x")
plt.ylabel("|integral − jv|")
plt.legend()
plt.savefig("bessel_integral.png")
plt.show()
```

2. En esta máquina, con el programa tal como está, la salida fue:

```
Orden entero: |integral de Bessel − jv|
   x      n=0        n=1        n=2        n=5
    1   1.11e-16   1.67e-16   2.78e-17   1.06e-16
   10   1.11e-16   6.94e-18   0.00e+00   0.00e+00
   50   6.94e-17   6.66e-16   5.90e-16   1.94e-16
  100   3.16e-16   1.11e-16   3.85e-16   6.25e-16
  500   8.95e-16   4.51e-17   1.35e-15   1.13e-15
 1000   4.51e-16   1.94e-15   1.03e-15   3.62e-16
 5000   2.73e-02   3.36e-03   3.07e-02   1.73e-03
quad avisó 4 veces que no alcanzó la tolerancia

Orden no entero con la fórmula de Schläfli (ν = 0.5, 2.5, −1.5):
   x     J_0.5 (quad)    jv         error
  0.5   0.5409737899   0.5409737899  5.6e-16
  5.0  -0.3421679848  -0.3421679848  1.4e-15
 20.0   0.1628807639   0.1628807639  1.3e-15
 50.0  -0.0296058319  -0.0296058319  3.3e-16
ν = 2.5: mayor error en x = 0.5, 3, 10, 30: 8.9e-16
ν = -1.5: mayor error en x = 0.5, 3, 10, 30: 8.9e-16

J_{1/2}(x) = sqrt(2/(πx)) sen x  en x = 5: -0.3421679847981618 -0.3421679847981631
```

3. Cambia `limit=200` por `limit=2000` en `j_entero`, vuelve a correrlo y mira la fila $x=5000$.

**Qué observar:** la integral y `jv` coinciden a la precisión de la máquina (del orden de $10^{-15}$) para todos los órdenes y hasta $x=1000$, con la integral de Bessel para enteros y con la de Schläfli para $\nu=\tfrac12,\ 2{,}5$ y $-1{,}5$ (la cola hace falta cuando $\sin\nu\pi\ne0$). Desde $x\approx2000$ el integrando oscila demasiado para los $200$ subintervalos de `quad`: en $x=5000$ el error ya es de $10^{-2}$ y `quad` lo avisa. Subir `limit` a $2000$ lo corrige; `jv` no sufre ese problema porque no integra, sino que usa series y expansiones asintóticas según el tamaño de $x$. La última línea confirma $J_{1/2}(x)=\sqrt{2/(\pi x)}\operatorname{sen}x$ del [Ejemplo 13.23](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ej-semi).

## Soluciones de segunda y tercera clase

> **Imagínalo así.** La ecuación de Bessel es de segundo orden y necesita dos soluciones independientes, como un resorte necesita posición y velocidad. $J_\nu$ es una; ¿cuál es la otra? Si $\nu$ no es entero, $J_{-\nu}$ sirve. Si $\nu$ es entero, $J_{-n}=\pm J_n$ no aporta nada nuevo, y hace falta una solución distinta, que se va al infinito en el origen: la función de Neumann.

Para $\nu\notin\mathbb Z$ las dos series $J_\nu$ y $J_{-\nu}$ resuelven la ecuación y son independientes: cerca de $0$, $J_\nu(x)\sim\frac{(x/2)^\nu}{\Gamma(\nu+1)}$ y $J_{-\nu}(x)\sim\frac{(x/2)^{-\nu}}{\Gamma(1-\nu)}$ tienen órdenes distintos y coeficientes no nulos (ejercicio 7). Para $\nu=n$ entero $J_{-n}=(-1)^nJ_n$ (el [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz)), así que se necesita una segunda. Se define para $\nu\notin\mathbb Z$ y se pasa al límite.

**Definición 13.26** (funciones de Neumann y de Hankel). La **función de Neumann** (*Neumann function*, de segunda clase) es

$$
Y_\nu(x)=\frac{J_\nu(x)\cos\nu\pi-J_{-\nu}(x)}{\operatorname{sen}\nu\pi}\quad(\nu\notin\mathbb Z),\qquad Y_n=\lim_{\nu\to n}Y_\nu ,
$$

y las **funciones de Hankel** (*Hankel functions*, de tercera clase) son

$$
H^{(1)}_\nu=J_\nu+iY_\nu,\qquad H^{(2)}_\nu=J_\nu-iY_\nu .
$$

Todas resuelven la ecuación de Bessel, y $J_\nu$, $Y_\nu$ son independientes para todo $\nu$ real (su **wronskiano**, *Wronskian*, el determinante $J_\nu Y_\nu'-J_\nu'Y_\nu$ que mide si dos soluciones son independientes, vale $2/(\pi x)$, que no se anula).

Para $\nu=0$ el límite introduce un logaritmo: $Y_0(x)=\frac2\pi\bigl(\ln\frac x2+\gamma\bigr)J_0(x)+\cdots$, con $\gamma$ la constante de Euler-Mascheroni, así que $Y_0(x)\to-\infty$ cuando $x\to0^+$ (con $x=0{,}01$; $0{,}1$; $1$ vale $-3{,}005456$; $-1{,}534239$; $0{,}088257$). Es la razón de que $J$ describe lo que es finito en el centro de un tambor y $Y$, lo que no.

El nombre «tercera clase» tiene una razón en el plano $w$ del [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli). Los dos contornos que empiezan en $-\infty$ dan, justamente, las funciones de Hankel.

**Teorema 13.27** (integrales de Hankel). Para $x>0$ y $\nu\in\mathbb R$,

$$
H^{(1)}_\nu(x)=\frac1{\pi i}\int_{-\infty}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}dw,\qquad H^{(2)}_\nu(x)=-\frac1{\pi i}\int_{-\infty}^{\infty-\pi i}e^{x\operatorname{senh}w-\nu w}dw,\tag{13.11}
$$

donde cada camino viene de $-\infty$ por el eje real y termina en $+\infty$ en la franja de altura $\pm\pi$. Además $J_\nu=\frac12\bigl(H^{(1)}_\nu+H^{(2)}_\nu\bigr)$.

**Demostración · [Teorema 13.27](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel-int).** Sean $I_1$ e $I_2$ las dos integrales del enunciado. Con $x>0$ el integrando decae en $-\infty$ sobre el eje real y en $+\infty$ en las franjas de altura $\pm\pi$ (diagrama 7). Se calcula $I_1$ por tramos: el eje real de $-\infty$ a $0$ (con $w=-t$), el segmento $w=i\theta$, $0\le\theta\le\pi$, y la recta $w=t+i\pi$, $t\ge0$, donde $\operatorname{senh}(t+i\pi)=-\operatorname{senh}t$. Con

$$
A=\tfrac1\pi\!\int_0^\pi\!\cos(\nu\theta-x\operatorname{sen}\theta)d\theta,\ B=\tfrac1\pi\!\int_0^\pi\!\operatorname{sen}(x\operatorname{sen}\theta-\nu\theta)d\theta,\ P=\!\int_0^\infty\!e^{\nu t-x\operatorname{senh}t}dt,\ Q=\!\int_0^\infty\!e^{-\nu t-x\operatorname{senh}t}dt
$$

queda $I_1=A+iB-\frac i\pi\bigl(P+e^{-i\nu\pi}Q\bigr)$, y $I_2=\overline{I_1}$ (con $x,\nu$ reales). Por otro lado, el camino de $\infty-\pi i$ a $-\infty$ seguido de $-\infty$ a $\infty+\pi i$ se deforma al de $J_\nu$ del [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli) (los tramos sobre el eje real se cancelan y el resto son los tramos verticales y los brazos; por Cauchy el valor no cambia), luego $J_\nu=\frac12(I_1+I_2)=A-\frac{\operatorname{sen}\nu\pi}\pi Q$. Esto es la fórmula con cola de la práctica. La fórmula análoga de Neumann, $Y_\nu(x)=B-\frac1\pi\bigl(P+\cos\nu\pi\,Q\bigr)$ (DLMF §10.9), da $J_\nu+iY_\nu=I_1$, es decir $I_1=H^{(1)}_\nu$; y $I_2=\overline{I_1}=H^{(2)}_\nu$. $\blacksquare$

∎

La de Neumann se toma de la DLMF §10.9 y se verifica: con $\nu=0{,}7$, $x=3$, ambos lados de [(13.11)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel-int) dan $0{,}187887+0{,}423602\,i$.

> **Laboratorio interactivo: Lado a lado, J, Y y |H| de Hankel: mira las dos primeras como partes de la tercera y su módulo decaer como 1/√x**
>
> Mueve $\nu$ y $x$. A la izquierda, $J_\nu$ y $Y_\nu$ sobre el eje real con la envolvente; a la derecha, el punto $H^{(1)}_\nu(x)=J_\nu(x)+iY_\nu(x)$ en el plano, con el recorrido que ha hecho desde $x=0{,}5$: una espiral que se cierra hacia el origen. Con $\nu=0$ y $x=10$ la lectura da $\lvert H\rvert=0{,}252158$ contra $\sqrt{2/(10\pi)}=0{,}252313$. Compara el cociente $\lvert H\rvert/\sqrt{2/(\pi x)}$ para $\nu$ pequeño y grande.
>
> A la izquierda, J_ν y Y_ν sobre la recta real. A la derecha, el punto H⁽¹⁾_ν(x) = J_ν(x) + i Y_ν(x) en el plano: su parte real es la primera curva y la imaginaria la segunda. Mueve x y mira cómo el punto recorre una espiral; su distancia al origen es |H|.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-5

*Diagrama: **$J_0$ en el plano complejo.** Coloreado de dominio de $J_0(z)$ en $[-12,12]\times[-6,6]$. Es entera y par: los ceros reales $\pm2{,}404826$; $\pm5{,}520078$; $\pm8{,}653728$ son puntos donde los colores dan una vuelta antihoraria. En la dirección imaginaria el módulo crece sin cota: $J_0(5i)=I_0(5)=27{,}2399$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-8))

Para $x$ grande, el [cap. 14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html) deduce con el método del punto de silla que $H^{(1)}_\nu(x)\sim\sqrt{\frac2{\pi x}}\,e^{i(x-\nu\pi/2-\pi/4)}$. Tomando partes real e imaginaria, $J$ y $Y$ son dos oscilaciones desfasadas un cuarto de ciclo bajo una misma envolvente $1/\sqrt x$, y $\lvert H^{(1)}_\nu\rvert\sim\sqrt{2/(\pi x)}$.

*Diagrama: **$J_0$, $Y_0$ y la espiral de $H^{(1)}_0$.** A la izquierda, $J_0(x)$ y $Y_0(x)$ con su envolvente $\pm\sqrt{2/(\pi x)}$; $Y_0\to-\infty$ en $0$. A la derecha, $H^{(1)}_0(x)=J_0+iY_0$ en el plano para $x\in[0{,}6;20]$: una espiral que se cierra hacia el origen; en $x=1$ vale $0{,}765198+0{,}088257\,i$ y en $x=10$ su módulo es $0{,}252158$, cerca del radio punteado $0{,}252313$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-9))

*Diagrama: **Qué se deduce de qué.** Tres columnas. En azul, las hipergeométricas: la beta da la integral de Euler (continuación de ${}_2F_1$), la confluencia da la de Kummer, y de ella la serie de Bessel. En verde, Bessel: el lazo de Hankel hace entera a $1/\Gamma$, y con él la integral de Schläfli, la serie, la ecuación y las funciones de Neumann y de Hankel. En naranja, Laplace: residuos y Jordan dan la inversión, la posición de los polos da la estabilidad y el lazo de Hankel da la inversa de $s^{-z}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-10))

## Ejercicios

**Ejercicio 13.1** ★☆☆. Calcula $B(2,3)$ y $B(\tfrac12,\tfrac32)$ con la función Γ, y $\int_0^1t(1-t)^2dt$ directamente.

**Pista.** Usa $B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$ con $\Gamma(\tfrac32)=\tfrac12\sqrt\pi$.

**Solución.** $B(2,3)=\frac{1!\,2!}{4!}=\frac1{12}$, y la integral directa $\int_0^1(t-2t^2+t^3)dt=\frac12-\frac23+\frac14=\frac1{12}$. $B(\tfrac12,\tfrac32)=\frac{\sqrt\pi\cdot\frac12\sqrt\pi}{\Gamma(2)}=\frac\pi2=1{,}570796$.

**Ejercicio 13.2** ★☆☆. Invierte $F(s)=\dfrac{s+3}{(s+1)(s+2)}$ y $F(s)=\dfrac1{(s+1)^2(s+2)}$ con residuos.

**Pista.** Calcula los residuos de $F(s)e^{st}$ en cada polo; en un polo doble es la derivada de $e^{st}/(s+2)$.

**Solución.** Para la primera, residuos $\frac{2e^{-t}}{1}=2e^{-t}$ en $-1$ y $\frac{e^{-2t}}{-1}=-e^{-2t}$ en $-2$: $f(t)=2e^{-t}-e^{-2t}$. Para la segunda, en $-2$ el residuo es $e^{-2t}$ y en $-1$ (doble) es $\frac d{ds}\frac{e^{st}}{s+2}\big|_{s=-1}=te^{-t}-e^{-t}$: $f(t)=e^{-2t}+te^{-t}-e^{-t}$, con $f(0)=0$ como debe ser, pues $F\sim1/s^3$.

**Ejercicio 13.3** ★★☆. Demuestra que $\displaystyle\sum_{n\in\mathbb Z}J_n(x)^2=1$ para $x$ real y comprueba en $x=1$ que $J_0(1)^2+2\sum_{n\ge1}J_n(1)^2\approx1$.

**Pista.** Para $x$ real, $g_x(e^{i\tau})=e^{ix\operatorname{sen}\tau}$ tiene módulo $1$ y su serie de Fourier tiene coeficientes $J_n(x)$ [(13.1)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-generatriz). Aplica la identidad de Parseval.

**Solución.** Por [(13.1)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-generatriz) con $t=e^{i\tau}$, $e^{ix\operatorname{sen}\tau}=\sum J_n(x)e^{in\tau}$. Por Parseval, $\sum_nJ_n^2=\frac1{2\pi}\int_0^{2\pi}\lvert e^{ix\operatorname{sen}\tau}\rvert^2d\tau=1$ (los $J_n$ son reales). En $x=1$: $J_0=0{,}765198$, $J_1=0{,}440051$, $J_2=0{,}114903$, $J_3=0{,}019563$, $J_4=0{,}002477$: $0{,}585527+2(0{,}193645+0{,}013203+0{,}000383+0{,}000006)\approx1{,}000000$ (hasta el redondeo de la sexta cifra).

**Ejercicio 13.4** ★★☆. Demuestra que $\dfrac d{dz}\,{}_2F_1(a,b;c;z)=\dfrac{ab}c\,{}_2F_1(a+1,b+1;c+1;z)$.

**Pista.** Deriva la serie [(13.4)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie2f1) término a término y usa $(a)_{n+1}=a\,(a+1)_n$.

**Solución.** $\frac d{dz}\sum_{n\ge0}\frac{(a)_n(b)_n}{(c)_nn!}z^n=\sum_{n\ge1}\frac{(a)_n(b)_n}{(c)_n(n-1)!}z^{n-1}=\sum_{m\ge0}\frac{(a)_{m+1}(b)_{m+1}}{(c)_{m+1}\,m!}z^m$ y $(a)_{m+1}=a(a+1)_m$, igual para $b$ y $c$: queda $\frac{ab}c\sum\frac{(a+1)_m(b+1)_m}{(c+1)_m\,m!}z^m$. (Se puede derivar término a término por el cap. 4.)

**Ejercicio 13.5** ★★☆. Calcula con residuos la inversa de $F(s)=\dfrac1{s^2+2s+5}$ y comprueba que decae.

**Pista.** Los polos son $-1\pm2i$; suma los dos residuos y usa $e^{i\varphi}-e^{-i\varphi}=2i\operatorname{sen}\varphi$.

**Solución.** Residuos: $\frac{e^{(-1+2i)t}}{4i}$ en $-1+2i$ y $\frac{e^{(-1-2i)t}}{-4i}$ en $-1-2i$. Suman $\frac{e^{-t}}{4i}(e^{2it}-e^{-2it})=\frac12e^{-t}\operatorname{sen}2t$. Decae como $e^{-t}$: los dos polos tienen $\operatorname{Re}s=-1<0$.

**Ejercicio 13.6** ★★☆. Prueba con la serie [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) que $(x^{-\nu}J_\nu)'=-x^{-\nu}J_{\nu+1}$ y deduce $J_{3/2}(x)=\sqrt{\dfrac2{\pi x}}\Bigl(\dfrac{\operatorname{sen}x}x-\cos x\Bigr)$.

**Pista.** $x^{-\nu}J_\nu=\sum\frac{(-1)^kx^{2k}}{2^{\nu+2k}k!\,\Gamma(\nu+k+1)}$; al derivar sale $k\ge1$ y se renombra $k=j+1$ con $\Gamma(\nu+j+2)$. Después, $J_{\nu+1}=\frac\nu xJ_\nu-J_\nu'$ con $\nu=\frac12$.

**Solución.** $(x^{-\nu}J_\nu)'=\sum_{k\ge1}\frac{(-1)^k2k\,x^{2k-1}}{2^{\nu+2k}k!\Gamma(\nu+k+1)}=-x^{-\nu}\sum_{j\ge0}\frac{(-1)^jx^{2j+1+\nu}}{2^{\nu+2j+1}j!\Gamma(\nu+j+2)}=-x^{-\nu}J_{\nu+1}$ (con $k=j+1$ y $\Gamma(\nu+k+1)=\Gamma(\nu+j+2)$). Entonces $J_{\nu+1}=\frac\nu xJ_\nu-J_\nu'$ y, con $J_{1/2}=\sqrt{2/\pi}\,x^{-1/2}\operatorname{sen}x$: $J_{3/2}=\frac1{2x}J_{1/2}-J_{1/2}'=\sqrt{\frac2\pi}\,x^{-1/2}\bigl(\frac{\operatorname{sen}x}x-\cos x\bigr)$. En $x=5$ vale $-0{,}169651$.

**Ejercicio 13.7** ★★☆. Prueba que, si $\nu>0$ no es entero, $J_\nu$ y $J_{-\nu}$ son linealmente independientes.

**Pista.** Mira los límites de $J_\nu(x)$ y de $J_{-\nu}(x)$ cuando $x\to0^+$ con la serie.

**Solución.** $J_\nu(x)\to0$ (como $(x/2)^\nu/\Gamma(\nu+1)$) y $\lvert J_{-\nu}(x)\rvert\to\infty$ (como $(x/2)^{-\nu}/\Gamma(1-\nu)$, con $\Gamma(1-\nu)$ finita y no nula porque $1-\nu\notin\{0,-1,\dots\}$). Si $c_1J_\nu+c_2J_{-\nu}\equiv0$, al dividir entre $J_{-\nu}$ y hacer $x\to0^+$ sale $c_2=0$ y luego $c_1=0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con contornos

```
Dame una integral $\int_\gamma e^{t}t^{-z}\,dt$ con un camino $\gamma$ de tu elección (lazo de Hankel, círculo, semirrecta) y yo diré si el valor depende del camino y por qué. Si me equivoco, dime qué condición de holomorfía o de decaimiento falló, sin darme el resultado.
```

### Prompt para la IA: Revisa mi inversión de Laplace

```
Te voy a pasar una $F(s)$ racional y mi cálculo de $f(t)$ con residuos. Revisa que haya sumado todos los polos, que la recta de Bromwich quede a la derecha de todos, que el orden de cada polo esté bien y que $f(0)$ sea coherente con el grado de $F$. Señala el primer error sin darme la respuesta.
```

## La idea clave

Una función definida como integral de contorno con un parámetro complejo es holomorfa en el parámetro, y deformar el contorno sin cambiar el valor permite estudiarla: la integral de Euler continúa la hipergeométrica al plano menos un corte y su límite da la confluente; la recta de Bromwich se cierra con residuos y devuelve la transformada inversa; y el lazo de Hankel hace entera a $1/\Gamma$, da la serie y la ecuación de las funciones de Bessel y define las de Neumann y de Hankel. **Escribir una función como integral de contorno permite moverla, extenderla y aproximarla deformando el camino.**

## Pruébate

### Pruébate

- **¿Cuándo es holomorfa una integral $\int\varphi(t,z)\,dt$ en $z$?**
  Respuesta: Cuando $\varphi(t,\cdot)$ es holomorfa para cada $t$ y el integrando está dominado, localmente en $z$, por una función integrable de $t$.
- **¿Qué dice la integral de Euler de ${}_2F_1$ y qué gana sobre la serie?**
  Respuesta: Que ${}_2F_1(a,b;c;z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int_0^1t^{b-1}(1-t)^{c-b-1}(1-zt)^{-a}dt$ y que la integral continúa la función al plano menos $[1,\infty)$, donde la serie solo vale en $\lvert z\rvert<1$.
- **¿Cuándo se corta la serie hipergeométrica en un polinomio?**
  Respuesta: Cuando $a$ o $b$ es un entero $\le0$: $(a)_n=0$ para $n$ grande.
- **¿Qué suma el teorema de inversión de Laplace y por qué desaparece el arco?**
  Respuesta: Los residuos de $F(s)e^{st}$ en los polos a la izquierda de la recta; el arco desaparece por el lema de Jordan si $F\to0$ en él (con $t>0$).
- **¿De qué contorno sale la serie de $J_\nu$?**
  Respuesta: Del lazo de Hankel con $e^{\frac x2(t-1/t)}t^{-\nu-1}$: se desarrolla $e^{-x/(2t)}$ y cada término se evalúa con la fórmula de Hankel de $1/\Gamma$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se resuelve la ecuación de Bessel por el método de Frobenius y por qué aparece un logaritmo para orden entero?
   Pista: busca «Frobenius method Bessel equation indicial equation integer order logarithm».
2. ¿Qué condiciones pide el teorema de inversión de Laplace para que la integral de Bromwich devuelva $f(t)$?
   Pista: busca «Bromwich integral inversion theorem conditions piecewise smooth exponential order».
3. ¿Qué son las funciones de Airy y cómo se relacionan con las de Bessel de orden $\pm\tfrac13$?
   Pista: busca «Airy function Bessel function order 1/3 relation».
4. ¿Cómo se invierte numéricamente una transformada de Laplace que no es racional, con el algoritmo de Talbot?
   Pista: busca «Talbot contour numerical inverse Laplace transform mpmath invertlaplace».
5. ¿Cómo aparecen los ceros de $J_0$ en las frecuencias de un tambor circular?
   Pista: busca «vibrating circular membrane Bessel zeros normal modes».

## Para saber más

### Para saber más

- [Hypergeometric function](https://en.wikipedia.org/wiki/Hypergeometric_function) · definición, integral de Euler y casos particulares, en inglés
- [Bessel function](https://en.wikipedia.org/wiki/Bessel_function) · las tres clases, sus representaciones integrales y sus ceros, en inglés
- [Hankel contour](https://en.wikipedia.org/wiki/Hankel_contour) · el lazo y las funciones que define, en inglés
- [Inverse Laplace transform](https://en.wikipedia.org/wiki/Inverse_Laplace_transform) · la integral de Bromwich y el cálculo con residuos, en inglés
- [DLMF, capítulo 10: Bessel Functions](https://dlmf.nist.gov/10) · el manual de referencia, con todas las representaciones integrales, en inglés
- [DLMF, capítulo 15: Hypergeometric Function](https://dlmf.nist.gov/15) · {}_2F_1 y sus transformaciones, en inglés
- [scipy.special.jv](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.jv.html) · la función de Bessel de orden real en SciPy, en inglés
