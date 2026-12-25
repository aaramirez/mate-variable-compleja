---
titulo: "Series asintóticas y el método del descenso más rápido"
curso: "Variable compleja"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series asintóticas y el método del descenso más rápido

*Una serie asintótica (asymptotic series) puede divergir para todo valor de la variable y, aun así, dar una aproximación mejor que muchas series convergentes: su error baja cuando la variable crece, no cuando se suman más términos. Este capítulo muestra por qué conviene detener la suma en el término más pequeño, y cómo se obtienen estas series desde una integral: el método de Laplace (Laplace's method) para integrales reales, que lee el resultado en el máximo del integrando, y el método del punto de silla (saddle-point method) o del descenso más rápido (steepest descent), que lleva la misma idea al plano complejo con el teorema de Cauchy. Con ellos se deducen el primer término de la fórmula de Stirling para Γ(z) y el de las funciones de Bessel, de Neumann y de Hankel (los términos siguientes se enuncian con su referencia), y se explica el fenómeno de Stokes: un término exponencialmente pequeño que se enciende al cruzar ciertas rectas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Las series de Taylor ([cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)) y de Laurent ([cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)) dicen cómo se parece una función a su serie cerca de un punto. Aquí la pregunta es qué hace $f(z)$ cuando $\lvert z\rvert$ (o un parámetro $\lambda$) se vuelve enorme: la de $n!$ para $n$ grande o la de las ondas de Bessel lejos de la fuente. La función gamma, su continuación y su ecuación funcional son del [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html); las funciones de Bessel y de Hankel y su representación integral son del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html): aquí se enuncian y se usan.

Las figuras y los laboratorios con coloreado de dominio usan la convención del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio-como-se-ve-una-funcion-de-en): tono = argumento de $f(z)$, brillo en anillos = módulo.

## Series asintóticas: divergentes y útiles

> **Imagínalo así.** Una receta de ajuste fino: cada corrección es más pequeña que la anterior y acerca el resultado, pero las últimas amplifican el ruido de tus medidas. Hay un punto en que seguir corrigiendo empeora todo. Una serie asintótica es así: mientras $x$ es grande, cada término acerca la suma al valor verdadero, y hay un momento en que los términos vuelven a crecer y conviene detenerse. Lo que mejora sin parar es $x$, no el número de términos.

La definición es de Poincaré. Se escribe para $x$ real positivo; el caso complejo cambia $x$ por $z$ en un sector.

**Definición 14.1** (serie asintótica). Sea $f$ definida para $x>R$. La serie formal $\sum_{n\ge0}a_nx^{-n}$ es un **desarrollo asintótico** (*asymptotic expansion*) de $f$, y se escribe $f(x)\sim\sum_{n\ge0}a_nx^{-n}$ cuando $x\to\infty$, si para cada $N\ge0$

$$
x^N\Big(f(x)-\sum_{n=0}^{N}a_nx^{-n}\Big)\longrightarrow0\qquad(x\to\infty).\tag{14.1}
$$

Es decir, el error de cada suma parcial $S_N=\sum_{n=0}^Na_nx^{-n}$ es más pequeño que su último término cuando $x$ es grande. La serie puede no converger para ningún $x$.

La diferencia con una serie convergente es qué se hace crecer. En una serie de Taylor se fija $x$ y se suman más términos ($N\to\infty$). En una asintótica se fija $N$ y se agranda $x$.

**Proposición 14.2** (unicidad). Si $f\sim\sum a_nx^{-n}$ y $f\sim\sum b_nx^{-n}$, entonces $a_n=b_n$ para todo $n$. Los desarrollos asintóticos se suman y se multiplican como series formales, y se integran término a término.

**Demostración · [Proposición 14.2](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-unicidad).** Sea $m$ el primer índice con $a_m\ne b_m$ y $d_m$ su diferencia. Por [(14.1)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-def), $x^m(f-S_m^a)\to0$ y $x^m(f-S_m^b)\to0$; al restar, $x^m(S_m^b-S_m^a)\to0$. Pero los términos de orden menor que $m$ coinciden, y entonces esa diferencia vale $-d_m$, constante y no nula: contradicción. Las demás afirmaciones son cuentas con $o(x^{-N})$ (ejercicio 3). $\blacksquare$

∎

Una serie no determina su función: la deja **salvo términos más pequeños que cualquier potencia**. Como $e^{-x}$ es menor que toda potencia de $1/x$, $f$ y $f+e^{-x}$ comparten todos los coeficientes. Ese «resto invisible» es el protagonista de la última sección.

### Un ejemplo completo

La **integral exponencial** (*exponential integral*) es $E_1(x)=\int_x^\infty e^{-t}\,dt/t$ (en SciPy, `scipy.special.exp1`). Con $t=x+s$ y $g(x)=x\,e^{x}E_1(x)$,

$$
g(x)=\int_0^\infty\frac{e^{-s}}{1+s/x}\,ds .\tag{14.2}
$$

**Proposición 14.3** (el resto de la serie de $g$). Para $x>0$ y $N\ge0$,

$$
g(x)=\sum_{n=0}^{N}(-1)^n\frac{n!}{x^n}+R_N(x),\qquad R_N(x)=\frac{(-1)^{N+1}}{x^{N+1}}\int_0^\infty\frac{e^{-s}s^{N+1}}{1+s/x}\,ds,\tag{14.3}
$$

y $R_N$ tiene el signo de $(-1)^{N+1}$ y cumple $0<\lvert R_N(x)\rvert<(N+1)!/x^{N+1}$: **el resto tiene el signo del primer término omitido y es menor que él**. En particular $g(x)\sim\sum(-1)^nn!\,x^{-n}$, y esa serie **diverge** para todo $x$.

**Demostración · [Proposición 14.3](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-resto-g).** Para $u>-1$ vale la identidad

$$
\frac1{1+u}=\sum_{n=0}^N(-u)^n+\frac{(-u)^{N+1}}{1+u}.
$$

Con $u=s/x$, se integra contra $e^{-s}$ y se usa $\int_0^\infty e^{-s}s^n\,ds=n!$: sale [(14.3)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-resto). Como $0<1/(1+s/x)<1$,

$$
0<(-1)^{N+1}R_N<x^{-N-1}\int_0^\infty e^{-s}s^{N+1}ds=(N+1)!/x^{N+1}.
$$

Entonces $x^N\lvert R_N\rvert<(N+1)!/x\to0$: se cumple [(14.1)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-def). La divergencia es el criterio del cociente (*ratio test*): $\lvert a_{n+1}/a_n\rvert=(n+1)/x\to\infty$. $\blacksquare$

∎

*Diagrama: **Convergente frente a asintótica.** A la izquierda, con $x=10$ fijo y $N$ creciente, el error de la serie convergente baja siempre y el de la asintótica baja hasta $N=9$ y luego sube. A la derecha, con $N=3$ fijo y $x$ creciente, la asintótica mejora como una potencia de $1/x$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-1))

Una convergente puede ser peor que una divergente. La serie convergente de $E_1$ (con $\gamma$ la constante de Euler) es

$$
E_1(x)=-\gamma-\ln x-\sum_{k\ge1}\frac{(-x)^k}{k\,k!},
$$

y converge para todo $x$, pero en $x=50$ su término mayor es de $5{,}96\cdot10^{18}$ y en **doble precisión** (*double precision*, unas 16 cifras decimales) la suma pierde todas sus cifras. La divergente de $g$ da en $x=50$ un error menor que $3{,}42\cdot10^{-21}$.

## Truncar en el término óptimo

> **Imagínalo así.** Subes una escalera cuyos escalones bajan y, pasado el del medio, vuelven a subir. Te detienes cuando el siguiente te alejaría. En la serie de $g$ los escalones son los términos $n!/x^n$: decrecen hasta $n\approx x$ y después crecen.

Sea $t_n=n!/x^n$. Como $t_{n+1}/t_n=(n+1)/x$, los términos bajan mientras $n+1<x$ y suben después; el más pequeño es $t_m$ con $m=\lfloor x\rfloor$. Por la proposición del resto, truncar la suma justo antes de él da un error menor que $t_m$. No se puede hacer mucho mejor, y hay una razón exacta:

**Proposición 14.4** (dos restos seguidos suman el término intermedio). Para $N\ge1$,

$$
\lvert R_{N-1}(x)\rvert+\lvert R_N(x)\rvert=t_N=N!/x^N.
$$

**Demostración · [Proposición 14.4](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-dos-restos).** Como $g=S_{N-1}+R_{N-1}=S_N+R_N$ y $S_N-S_{N-1}=(-1)^Nt_N$, se tiene $R_{N-1}-R_N=(-1)^Nt_N$. Por la proposición del resto, $(-1)^NR_{N-1}>0$ y $(-1)^{N+1}R_N>0$: tienen signos opuestos, y la resta de dos números de signos opuestos suma sus módulos. $\blacksquare$

∎

Con $N=m$, un resto de los dos vale a lo sumo $t_m/2$, y cerca del mínimo ambos valen casi $t_m/2$. Por la fórmula de Stirling de la sección 6, $t_m\approx\sqrt{2\pi x}\,e^{-x}$: **el mejor error posible con esta serie es exponencialmente pequeño, pero no es cero**. Las cifras (con $S_N$ la suma de $n=0$ a $N$):

| $x$ | mejor $N$ | error mínimo | término más chico $t_{\lfloor x\rfloor}$ |
|---|---|---|---|
| 2 | 1 | $0{,}2227$ | $0{,}5$ |
| 5 | 4 | $1{,}83\cdot10^{-2}$ | $3{,}84\cdot10^{-2}$ |
| 10 | 9 | $1{,}77\cdot10^{-4}$ | $3{,}63\cdot10^{-4}$ |
| 20 | 19 | $1{,}15\cdot10^{-8}$ | $2{,}32\cdot10^{-8}$ |

En $x=10$ el valor exacto es $g(10)=0{,}915633$. Cinco términos dan $S_4=0{,}9164$ (error $7{,}7\cdot10^{-4}$); con $N=9$ el error baja a $1{,}77\cdot10^{-4}$; con $N=24$ sube a $0{,}44$, peor que con un solo término. En $x=50$ el término más chico es $50!/50^{50}\approx3{,}42\cdot10^{-21}$.

*Diagrama: **La curva en U.** Error de $S_N$ para $x=5$, $10$ y $20$ contra $N$, en escala logarítmica, con el mínimo marcado ($N=4$, $9$ y $19$) y un recuadro: el error mínimo es del orden de $\sqrt{2\pi x}\,e^{-x}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-2))

> **Laboratorio interactivo: Suma términos de la serie asintótica de la integral exponencial y mira el error bajar hasta un mínimo y luego explotar**
>
> Elige $x$ y el último término $N$ de la suma $S_N=\sum_{n=0}^N(-1)^nn!/x^n$ de $g(x)=x\,e^xE_1(x)$. La gráfica compara el error con el término $n!/x^n$; un círculo verde marca el $N$ óptimo. Arranca en $x=10$, $N=3$ ($S_3=0{,}914$); sube $N$ hasta $9$ (error $1{,}77\cdot10^{-4}$) y sigue hasta $24$ (error $0{,}44$).
>
> La serie es S_N = Σ (−1)ⁿ n!/xⁿ (n de 0 a N) y aproxima g(x) = x·eˣ·E₁(x). Sube N: el error baja mientras los términos bajan, llega a un mínimo cerca de N = x y después sube, porque n!/xⁿ crece sin parar. Cambia x y mira moverse el mínimo y bajar su valor.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-1

> **En la práctica.** **Series que divergen y se usan igual.** Las series perturbativas de la **electrodinámica cuántica** (*quantum electrodynamics*, la teoría que describe la luz y la materia cargada) son asintóticas, no convergentes, y aun así sus primeros términos predicen magnitudes físicas con muchas cifras. Una biblioteca numérica combina una serie convergente para $x$ chico con una asintótica para $x$ grande; la integral exponencial está en `scipy.special.exp1` y en `mpmath.e1`.

## El método de Laplace para integrales reales

> **Imagínalo así.** Al elevar a una potencia enorme gana el mayor: $1{,}1^{100}\approx13\,781$ y $1^{100}=1$. $e^{\lambda h(t)}$ con $\lambda$ grande hace eso con una integral: solo cuenta el entorno del máximo de $h$, y allí la integral vale casi lo mismo que la de una campana de Gauss.

Se estudia $I(\lambda)=\int_a^bg(t)\,e^{\lambda h(t)}\,dt$ cuando $\lambda\to+\infty$.

**Teorema 14.5** (método de Laplace, primer término). Sean $g$ (real o compleja) y $h$ reales y continuas en $(a,b)$, con $-\infty\le a<b\le\infty$, tales que: (i) $h$ tiene un máximo estricto en un punto interior $c$, y para todo $\delta>0$, $\sup_{\lvert t-c\rvert\ge\delta}h<h(c)$; (ii) $h$ es $C^2$ cerca de $c$, con $h''(c)<0$; (iii) $g(c)\ne0$, y $\int_a^b\lvert g\rvert e^{\lambda_0h}\,dt<\infty$ para algún $\lambda_0>0$. Con $A=-h''(c)$,

$$
I(\lambda)\sim g(c)\,e^{\lambda h(c)}\sqrt{\frac{2\pi}{\lambda A}}\qquad(\lambda\to+\infty),\tag{14.4}
$$

es decir, el cociente de los dos lados tiende a $1$.

**Demostración · [Teorema 14.5](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-laplace).** Se puede suponer $c=0$ y $h(0)=0$ (basta trasladar y sacar el factor $e^{\lambda h(c)}$). **Lejos del máximo.** Fijado $\delta>0$ sea $\eta=-\sup_{\lvert t\rvert\ge\delta}h>0$. Para $\lambda\ge\lambda_0$,

$$
\big\lvert\int_{\lvert t\rvert\ge\delta}g\,e^{\lambda h}\big\rvert\le e^{-(\lambda-\lambda_0)\eta}\int\lvert g\rvert e^{\lambda_0h}=O(e^{-\lambda\eta}),
$$

exponencialmente pequeño frente a $\lambda^{-1/2}$.

**Cerca del máximo.** Dado $\varepsilon\in(0,A/2)$, por la continuidad de $g$ y de $h''$ hay $\delta>0$ con $\lvert g(t)-g(0)\rvert\le\varepsilon\lvert g(0)\rvert$ y $\lvert h(t)+\tfrac A2t^2\rvert\le\tfrac\varepsilon2t^2$ para $\lvert t\rvert\le\delta$ (Taylor). Entonces

$$
-\tfrac{A+\varepsilon}2t^2\le h(t)\le-\tfrac{A-\varepsilon}2t^2.
$$

Con $J_\delta=\int_{-\delta}^{\delta}e^{\lambda h}\,dt$:

$$
\sqrt{\tfrac{2\pi}{\lambda(A+\varepsilon)}}-\tfrac{2e^{-\lambda(A+\varepsilon)\delta^2/2}}{\lambda(A+\varepsilon)\delta}\ \le\ J_\delta\ \le\ \sqrt{\tfrac{2\pi}{\lambda(A-\varepsilon)}},
$$

y

$$
\big\lvert\int_{-\delta}^{\delta}g\,e^{\lambda h}-g(0)J_\delta\big\rvert\le\varepsilon\lvert g(0)\rvert\sqrt{2\pi/(\lambda(A-\varepsilon))}.
$$

Se divide todo por $g(0)\sqrt{2\pi/(\lambda A)}$: las colas y la parte lejana del máximo tienden a $0$, y el cociente queda entre $\sqrt{A/(A+\varepsilon)}-\varepsilon'$ y $\sqrt{A/(A-\varepsilon)}(1+\varepsilon)$ para $\lambda$ grande, con $\varepsilon'\to0$. Como $\varepsilon$ es arbitrario, el cociente tiende a $1$. $\blacksquare$

∎

**Ejemplo 14.6** (el primer término de Stirling). Para $\lambda>0$, $\Gamma(\lambda+1)=\int_0^\infty t^\lambda e^{-t}\,dt$, y con $t=\lambda s$,

$$
\Gamma(\lambda+1)=\lambda^{\lambda+1}\int_0^\infty e^{\lambda(\ln s-s)}\,ds .\tag{14.5}
$$

Aquí $g=1$ y $h(s)=\ln s-s$: $h'(s)=1/s-1$ se anula en $c=1$, $h(1)=-1$, $h''(1)=-1$, así que $A=1$ y por [(14.4)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-laplace) la integral vale $\sim e^{-\lambda}\sqrt{2\pi/\lambda}$. Despejando, $\Gamma(\lambda+1)\sim\sqrt{2\pi\lambda}\,(\lambda/e)^\lambda$, y como $\Gamma(\lambda+1)=\lambda\Gamma(\lambda)$, $\Gamma(\lambda)\sim\sqrt{2\pi/\lambda}\,(\lambda/e)^{\lambda}$.

Qué tan buena es la aproximación se ve en la razón entre la integral de [(14.5)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-gamma-s) (que vale $\Gamma(\lambda+1)/\lambda^{\lambda+1}$) y su primer término:

| $\lambda$ | $\int_0^\infty e^{\lambda(\ln s-s)}ds$ | $\sqrt{2\pi/\lambda}\,e^{-\lambda}$ | razón |
|---|---|---|---|
| 1 | $1$ | $0{,}922137$ | $1{,}084438$ |
| 10 | $3{,}6288\cdot10^{-5}$ | $3{,}5987\cdot10^{-5}$ | $1{,}008365$ |
| 100 | $9{,}3326\cdot10^{-45}$ | $9{,}3248\cdot10^{-45}$ | $1{,}000834$ |

La razón baja hacia $1$ como $1+\frac1{12\lambda}$: de eso se ocupa la sección 5.

*Diagrama: **El integrando de Laplace se vuelve campana.** $e^{\lambda(\ln t-t+1)}$ para $\lambda=1,10,100$ y la gaussiana $e^{-\lambda(t-1)^2/2}$ en trazos: al subir $\lambda$ la campana se estrecha y se confunde con ella. Razones integral/aproximación: $1{,}084438$; $1{,}008365$; $1{,}000834$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-3))

Las hipótesis sirven. Si $h''(c)=0$ (por ejemplo $h=-t^4$) el ancho de la campana es $\lambda^{-1/4}$ y [(14.4)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-laplace) no se aplica; si el máximo está en un extremo con $h'<0$, la integral es de orden $\lambda^{-1}$.

> **Laboratorio interactivo: Sube el parámetro grande del método de Laplace y mira el integrando concentrarse en su máximo hasta parecer una campana**
>
> Elige una de tres integrales (la de $\Gamma$, una de coseno y una con $h=-t^4$, donde falla $h''(c)\ne0$) y mueve $\lambda$. Se ven el integrando con su gaussiana y la razón con el primer término de Laplace. Arranca con la de $\Gamma$ en $\lambda=10$, donde la razón es $1{,}008365$; con $\lambda=1$ es $1{,}084438$ y con $\lambda=100$, $1{,}000834$.
>
> Sube λ con el deslizador (escala logarítmica de 1 a unos 300) y mira el integrando concentrarse en su máximo hasta parecer una campana. A la derecha, la razón entre la integral calculada (Simpson) y el primer término de Laplace, √(2π/(λA)) con A = −h″(c): se acerca a 1 como 1 + k/λ. Con t⁴ el máximo es plano (h″ = 0) y la fórmula no sirve.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-2

> **En la práctica.** **La aproximación de Laplace en estadística.** Comparar modelos pide integrales $\int e^{\lambda h(\theta)}d\theta$ sobre los parámetros, con $\lambda$ el tamaño de la muestra. Aproximarlas con la campana del teorema es la **aproximación de Laplace** (*Laplace approximation*) de la verosimilitud marginal bayesiana, y su orden dominante da el criterio de información bayesiano (*Bayesian information criterion*, BIC).

## El método del punto de silla o del descenso más rápido

> **Imagínalo así.** Para cruzar una cordillera no escalas la cima más alta: buscas el **paso**, el punto más alto del camino más bajo. Desde el paso el terreno baja hacia los dos valles, y lo que importa se concentra en el tramo que baja más rápido.

La integral ahora es de contorno, $I(\lambda)=\int_Cg(z)\,e^{\lambda f(z)}\,dz$ con $f$ y $g$ holomorfas y $\lambda\to+\infty$. Si $f$ no es real, $e^{\lambda f}$ oscila y el máximo del módulo no basta para ver qué sobrevive: en la integral real $\int_{-\pi}^{\pi}e^{i\lambda\operatorname{sen}t}\,dt$ el módulo del integrando vale $1$ en todas partes y casi todo se cancela. La salida es deformar el camino con el teorema de Cauchy ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) hasta uno donde no haya cancelaciones.

Sea $f=u+iv$. Como $u$ es armónica ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) y $\lvert e^{f}\rvert=e^{u}$, el principio del módulo máximo del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) dice que $u$ no tiene máximos ni mínimos locales: un punto $z_0$ con $f'(z_0)=0$ y $f''(z_0)\ne0$ es una **silla** (*saddle point*), donde $u$ sube en dos direcciones opuestas y baja en las otras dos.

**Proposición 14.7** (descenso más rápido). Sea $f=u+iv$ holomorfa con $f'(z_1)\ne0$. Entonces $\nabla u$ es tangente a la curva de nivel $v=\text{constante}$ que pasa por $z_1$, y $\lvert\nabla u\rvert=\lvert f'\rvert$. Por tanto, sobre esa curva $u$ cambia monótonamente y lo más rápido posible; y $e^{\lambda f}$ tiene módulo $e^{\lambda u}$ y fase constante $e^{i\lambda v}$: **no oscila**.

**Demostración · [Proposición 14.7](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-descenso).** De $f'=u_x+iv_x=u_x-iu_y$ salen $\nabla u=(\operatorname{Re}f',-\operatorname{Im}f')$ y, por Cauchy-Riemann,

$$
\nabla v=(-u_y,u_x)=(\operatorname{Im}f',\operatorname{Re}f').
$$

Así $\nabla u\cdot\nabla v=0$: $\nabla u$ es tangente a las curvas de nivel de $v$, y $\lvert\nabla u\rvert=\lvert f'\rvert\ne0$. Si se avanza sobre la curva con velocidad unitaria en la dirección de $\nabla u$ (o de $-\nabla u$), $u$ crece (o decrece) con velocidad $\lvert f'\rvert$, el máximo que permite la desigualdad de Cauchy-Schwarz entre todas las direcciones. $\blacksquare$

∎

El método usa este camino a ambos lados de cada silla. Cerca de $z_0$,

$$
f(z)\approx f(z_0)+\tfrac12f''(z_0)(z-z_0)^2,
$$

y el camino sale en las direcciones donde ese cuadrado es real negativo.

**Teorema 14.8** (método del punto de silla, primer término). Sean $f,g$ holomorfas cerca de $z_0$, con $f'(z_0)=0$, $f''(z_0)\ne0$ y $g(z_0)\ne0$. Sea $C$ un camino que, cerca de $z_0$, es el segmento $z_0+se^{i\alpha}$ ($s$ de $-\delta$ a $\delta$, recorrido en el sentido de $s$ creciente) con $\operatorname{Re}\big(f''(z_0)e^{2i\alpha}\big)<0$, y tal que $\operatorname{Re}f\le\operatorname{Re}f(z_0)-\eta$ ($\eta>0$) en el resto de $C$, con $\int_C\lvert g\rvert e^{\lambda_0\operatorname{Re}f}\lvert dz\rvert<\infty$ para algún $\lambda_0$. Sea $\varphi$ el ángulo congruente con $\tfrac{\pi-\arg f''(z_0)}2$ módulo $\pi$ más cercano a $\alpha$ (cumple $\lvert\alpha-\varphi\rvert<\pi/4$). Entonces

$$
\int_Cg(z)\,e^{\lambda f(z)}\,dz\sim g(z_0)\,e^{\lambda f(z_0)}\,e^{i\varphi}\sqrt{\frac{2\pi}{\lambda\,\lvert f''(z_0)\rvert}}\qquad(\lambda\to+\infty).\tag{14.6}
$$

**Demostración · [Teorema 14.8](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-silla).** Se saca el factor $e^{\lambda f(z_0)}$ y se supone $f(z_0)=0$. Sobre el segmento, $z=z_0+se^{i\alpha}$ y $dz=e^{i\alpha}ds$; por Taylor, $f(z)=-\kappa s^2+\rho(s)$ con $\kappa=-\tfrac12f''(z_0)e^{2i\alpha}$, $\operatorname{Re}\kappa=:a>0$ y, dado $\varepsilon\in(0,a)$, $\lvert\rho(s)\rvert\le\varepsilon s^2$ y $\lvert g(z)-g(z_0)\rvert\le\varepsilon\lvert g(z_0)\rvert$ si $\lvert s\rvert\le\delta$. Entonces $\lvert e^{\lambda f}\rvert\le e^{-\lambda(a-\varepsilon)s^2}$ y

$$
\lvert e^{\lambda\rho}-1\rvert\le\lambda\varepsilon s^2e^{\lambda\varepsilon s^2}.
$$

Se escribe

$$
g\,e^{\lambda f}-g(z_0)e^{-\lambda\kappa s^2}=(g-g(z_0))e^{\lambda f}+g(z_0)e^{-\lambda\kappa s^2}(e^{\lambda\rho}-1)
$$

y se acota la integral de cada sumando:

$$
\varepsilon\lvert g(z_0)\rvert\sqrt{\tfrac{\pi}{\lambda(a-\varepsilon)}}\quad\text{y}\quad\lvert g(z_0)\rvert\,\lambda\varepsilon\,\tfrac{\sqrt\pi}{2\,(\lambda(a-\varepsilon))^{3/2}},
$$

ambas $O(\varepsilon\lambda^{-1/2})$. El resto de $C$ aporta $O(e^{-\lambda\eta})$ como en el teorema de Laplace, y la cola de $\int_{\mathbb R}e^{-\lambda\kappa s^2}ds=\sqrt{\pi/(\lambda\kappa)}$ (raíz principal, $\operatorname{Re}\kappa>0$) también. Queda $g(z_0)\,e^{i\alpha}\sqrt{\pi/(\lambda\kappa)}\,(1+O(\varepsilon))$. Ahora $\arg\kappa\equiv2(\alpha-\varphi)\pmod{2\pi}$ porque $\arg f''=\pi-2\varphi$, y como $\lvert\alpha-\varphi\rvert<\pi/4$ la raíz principal es $\sqrt\kappa=\sqrt{\lvert f''\rvert/2}\,e^{i(\alpha-\varphi)}$: $e^{i\alpha}\sqrt{\pi/\kappa}=e^{i\varphi}\sqrt{2\pi/\lvert f''\rvert}$. Con $\varepsilon\to0$ sale [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla). $\blacksquare$

∎

*Diagrama: **La dirección del camino en la silla.** Tres sillas con dos valles azules (donde $\operatorname{Re}f$ baja) y dos colinas naranjas: $f''=-1$ (la de $\Gamma$), $\varphi=0$; $f''=-i$ ($f=i\operatorname{sen}t$ en $t=\pi/2$), $\varphi=-\pi/4$; $f''=+i$ (en $t=-\pi/2$), $\varphi=+\pi/4$. La flecha es $e^{i\varphi}$ con $\varphi=(\pi-\arg f'')/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-4))

Con $f=\ln s-s$ y el eje real se recupera Laplace ($f''=-1$, $\varphi=0$): el camino real ya es el de descenso más rápido. Con $f(t)=it^2/2$ el teorema da $\int_{\mathbb R}e^{i\lambda t^2/2}dt=\sqrt{2\pi/\lambda}\,e^{i\pi/4}$, que es exacto (Fresnel; ejercicio 4).

**Ejemplo 14.9** (J₀ con dos sillas). De la representación integral del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html), $J_0(x)=\frac1\pi\int_0^\pi\cos(x\operatorname{sen}t)\,dt$, y como $\int_{-\pi}^{\pi}\operatorname{sen}(x\operatorname{sen}t)\,dt=0$ por ser impar, $J_0(x)=\frac1{2\pi}\int_{-\pi}^{\pi}e^{ix\operatorname{sen}t}\,dt$. Aquí $\lambda=x$ y $f(t)=i\operatorname{sen}t$, $f'=i\cos t$ se anula en $t=\pm\pi/2$, y $f''=-i\operatorname{sen}t$.

En $t=\pi/2$: $f=i$, $f''=-i$, $\varphi=-\pi/4$ (el camino avanza hacia la derecha). En $t=-\pi/2$: $f=-i$, $f''=+i$, $\varphi=+\pi/4$. El integrando es periódico: el segmento real de $-\pi$ a $\pi$ se deforma, sin cambiar la integral, en los dos caminos de descenso por las sillas (los tramos verticales sobre $t=\pm\pi$ se cancelan por la periodicidad; figura 5). Por [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) la silla de $\pi/2$ aporta $e^{ix}e^{-i\pi/4}\sqrt{2\pi/x}$ y la de $-\pi/2$ su conjugado, y

$$
J_0(x)\sim\frac1{2\pi}\sqrt{\frac{2\pi}x}\Big(e^{i(x-\pi/4)}+e^{-i(x-\pi/4)}\Big)=\sqrt{\frac2{\pi x}}\cos\Big(x-\frac\pi4\Big).\tag{14.7}
$$

Para $x=10$ da $-0{,}246761$, contra $J_0(10)=-0{,}245936$. Las dos sillas tienen la misma altura ($\operatorname{Re}f=0$): se suman y su interferencia es el coseno.

*Diagrama: **El relieve de $\operatorname{Re}f$ para $f=i\operatorname{sen}t$.** Mapa de $\operatorname{Re}f=-\cos a\,\operatorname{senh}b$ en el plano de $t=a+ib$. El segmento real (punteado) es donde el integrando oscila sin decaer; las sillas en $t=\pm\pi/2$ están sobre los caminos de descenso más rápido (negros), donde el integrando es una campana.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-5))

La receta completa se resume en un diagrama de flujo.

*Diagrama: **El método del punto de silla, paso a paso.** Resolver $f'=0$ (si $f''=0$ la silla es degenerada: ejercicio 7); calcular $\varphi_j$; deformar $C$ por $\operatorname{Im}f=$ constante; comprobar que fuera de las sillas usadas $\operatorname{Re}f$ queda por debajo; sumar las contribuciones de [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) y comprobar con un número. Un recuadro aplica la receta a $J_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-6))

La comprobación del último paso no es de adorno: no toda silla se usa. Para $f(t)=i(t^3/3+t)$ las sillas son $t=\pm i$, con $\operatorname{Re}f=\mp\tfrac23$; el camino real se deforma pasando solo por $t=i$, donde $e^{\lambda f}=e^{-2\lambda/3}$, y nunca por $t=-i$ (donde sería enorme). El resultado, $e^{-2\lambda/3}\sqrt{\pi/\lambda}$, es la **función de Airy** (*Airy function*) que aparece en la sección 7.

> **Laboratorio interactivo: El punto de silla: mira el relieve de |e^{λf(t)}| y el camino de descenso más rápido que pasa por él**
>
> Elige una de tres integrales (la de $J_0$, la de $\Gamma$ o la de Airy) y mueve $\lambda$. El mapa es el relieve de $\operatorname{Re}f$; los caminos negros son los de descenso más rápido y el punteado es el camino real. La lectura da cada silla, $\varphi$, la aproximación y el valor exacto. Arranca con $J_0$ en $\lambda=10$: aproximación $-0{,}246761$ contra exacto $-0{,}245936$.
>
> El relieve es Re f: donde es menor que en la silla, e^{λ f} es exponencialmente más pequeño. Sube λ y mira el relieve afilarse. El camino de descenso más rápido (negro) sale de la silla en la dirección φ = (π − arg f″)/2, con Im f constante, y por él el integrando es una campana sin oscilar; el camino real (punteado) deja a veces un integrando grande que se cancela. En Airy la silla de t = −i no se usa.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-3

## El primer término y la estimación del resto

El primer término de Laplace tiene un error relativo de orden $1/\lambda$, con una constante que se calcula. La demostración reduce la integral a una campana de Gauss con un factor suave.

**Proposición 14.10** (el error del primer término es $O(1/\lambda)$). Sea $G$ de clase $C^2$ en $[-\delta,\delta]$ y $M=\max\lvert G''\rvert$. Para $\lambda>0$,

$$
\Big\lvert\int_{-\delta}^{\delta}G(u)\,e^{-\lambda u^2}du-G(0)\sqrt{\frac\pi\lambda}\Big\rvert\le\frac{M}{4\lambda}\sqrt{\frac\pi\lambda}+\lvert G(0)\rvert\frac{e^{-\lambda\delta^2}}{\lambda\delta}.\tag{14.8}
$$

**Demostración · [Proposición 14.10](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-resto).** La parte impar de $G$ se integra a $0$ sobre el intervalo simétrico, así que solo cuenta la par $G_e(u)=\tfrac12(G(u)+G(-u))$. Es de clase $C^2$ con $G_e'(0)=0$ y $\lvert G_e''\rvert\le M$, y por Taylor $\lvert G_e(u)-G(0)\rvert\le\tfrac M2u^2$. Con $\int_{\mathbb R}u^2e^{-\lambda u^2}du=\tfrac{\sqrt\pi}{2\lambda^{3/2}}$,

$$
\big\lvert\int_{-\delta}^{\delta}(G_e-G(0))e^{-\lambda u^2}\big\rvert\le\frac M2\cdot\frac{\sqrt\pi}{2\lambda^{3/2}}=\frac M{4\lambda}\sqrt{\frac\pi\lambda}.
$$

Falta la cola, $G(0)\big(\int_{\mathbb R}-\int_{-\delta}^{\delta}\big)e^{-\lambda u^2}du$, de módulo $\le\lvert G(0)\rvert\,e^{-\lambda\delta^2}/(\lambda\delta)$ porque $\int_\delta^\infty e^{-\lambda u^2}du\le e^{-\lambda\delta^2}/(2\lambda\delta)$. $\blacksquare$

∎

Para aplicarla a $\int g\,e^{\lambda h}$ se hace el cambio $h(t)-h(c)=-u^2$ (posible con $h\in C^5$ y $g\in C^2$, porque $h''(c)<0$; en general $G\in C^{m-3}$ si $h\in C^m$), que deja la integral como $\int G(u)e^{-\lambda u^2}du$ con $G=(g\circ t)\,t'$ de clase $C^2$: el error relativo del primer término es $\le M/(4\lvert G(0)\rvert\lambda)$ más un término exponencialmente pequeño. Con $f$ holomorfa el cambio $f(z)-f(z_0)=-w^2$ es analítico y la cuenta es igual, con $G$ analítica.

Con más términos de Taylor se obtiene toda la serie (**lema de Watson**, *Watson's lemma*; *Digital Library of Mathematical Functions*, DLMF: [§2.3](https://dlmf.nist.gov/2.3)). Para $\Gamma$ sale la de Stirling:

**Ejemplo 14.11** (de dónde salen 1/12 y 1/288). En [(14.5)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-gamma-s) se pone $\ln s-s+1=-\tau^2/2$, que para $s>1$ y $s<1$ define $s(\tau)$ analítica con

$$
s=1+\tau+\frac{\tau^2}3+\frac{\tau^3}{36}-\frac{\tau^4}{270}+\frac{\tau^5}{4320}+\cdots,\qquad\frac{ds}{d\tau}=1+\frac{2\tau}3+\frac{\tau^2}{12}-\frac{2\tau^3}{135}+\frac{\tau^4}{864}+\cdots
$$

(la serie la calcula SymPy, o se despeja a mano). La integral queda $e^{-\lambda}\int e^{-\lambda\tau^2/2}\frac{ds}{d\tau}d\tau$. Solo cuenta la parte par $1+\tau^2/12+\tau^4/864$, y con $\int_{\mathbb R}\tau^{2k}e^{-\lambda\tau^2/2}d\tau=\sqrt{2\pi/\lambda}\,(2k-1)!!/\lambda^k$:

$$
\frac{\Gamma(\lambda+1)}{\sqrt{2\pi\lambda}\,(\lambda/e)^\lambda}\sim1+\frac1{12\lambda}+\frac{3}{864\,\lambda^2}+\cdots=1+\frac1{12\lambda}+\frac1{288\lambda^2}+\cdots
$$

Para $\lambda=10$, $1+\tfrac1{120}+\tfrac1{28\,800}=1{,}008368$ contra la razón $1{,}008365$ de la tabla.

## La fórmula de Stirling para Γ(z) y el desarrollo asintótico de Bessel

> **Imagínalo así.** El factorial $n!$ crece más rápido que cualquier potencia, y calcularlo multiplicando uno por uno es lento. La fórmula de Stirling lo da casi de golpe con una raíz, una potencia y una exponencial, y su error relativo baja como $1/n$, $1/n^2$, $1/n^3$ según cuántas correcciones se agreguen.

**Teorema 14.12** (fórmula de Stirling). Para $\Gamma$ (la función gamma, cap. 12), cuando $z\to\infty$ en el sector $\lvert\arg z\rvert\le\pi-\delta$,

$$
\Gamma(z)\sim e^{-z}z^{z}\sqrt{\frac{2\pi}z}\sum_{k\ge0}\frac{g_k}{z^k},\qquad g_0=1,\ g_1=\tfrac1{12},\ g_2=\tfrac1{288},\ g_3=-\tfrac{139}{51840},\ g_4=-\tfrac{571}{2488320}.\tag{14.9}
$$

La formulación y los coeficientes son los de [DLMF §5.11](https://dlmf.nist.gov/5.11). Se prueba aquí el primer término en el semiplano derecho; el sector completo sale de la integral de Hankel del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html).

**Demostración · [Teorema 14.12](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-stirling).** Sea $z=\lambda e^{i\theta}$ con $\lvert\theta\rvert<\pi/2$. De $\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt$ ([cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) y $t=zs$, se rota el camino de la semirrecta $\arg s=-\theta$ a la real: el integrando es holomorfo en el sector entre ambas, decae en el infinito porque $\operatorname{Re}(zs)\ge\lambda\lvert s\rvert\cos\theta>0$, y cerca de $0$ el arco no aporta porque $\operatorname{Re}z>0$ (Cauchy). Queda

$$
\Gamma(z)=z^z\int_0^\infty e^{\lambda F(s)}\frac{ds}s,\qquad F(s)=e^{i\theta}(\ln s-s).
$$

Aquí $g(s)=1/s$, la silla es $s=1$ ($F'(1)=0$), $F(1)=-e^{i\theta}$ de modo que $e^{\lambda F(1)}=e^{-z}$, y $F''(1)=-e^{i\theta}=e^{i(\theta+\pi)}$, de donde $\varphi=-\theta/2$. El camino es el eje real ($\alpha=0$, con $\lvert\alpha-\varphi\rvert=\lvert\theta\rvert/2<\pi/4$) y fuera de $s=1$ se cumple

$$
\operatorname{Re}F(s)=\cos\theta\,(\ln s-s)<-\cos\theta=\operatorname{Re}F(1),
$$

con límite $-\infty$ en $0$ y en $\infty$. Por [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla),

$$
\Gamma(z)\sim z^ze^{-z}e^{-i\theta/2}\sqrt{2\pi/\lambda}=z^ze^{-z}\sqrt{2\pi/z},
$$

pues $\sqrt z=\sqrt\lambda\,e^{i\theta/2}$. $\blacksquare$

∎

**Observación 14.13** (La galería). **$\Gamma(z)$** (entró en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) con sus polos en $0,-1,-2,\dots$ de residuo $(-1)^n/n!$; vuelve en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html) y aquí con la fórmula de Stirling). El sector $\lvert\arg z\rvert\le\pi-\delta$ deja fuera justo el semieje real negativo, donde están todos sus polos.

*Diagrama: **El error de Stirling con uno, dos y tres términos.** Error relativo de la aproximación a $\Gamma(x)$ para $x$ de 1 a 30, en escala doble logarítmica: baja como $1/x$, $1/x^2$ y $1/x^3$. En $x=1$ los errores son $7{,}79\cdot10^{-2}$, $1{,}02\cdot10^{-3}$ y $2{,}18\cdot10^{-3}$: **el tercer término empeora**. En $x=10$ son $8{,}30\cdot10^{-3}$, $3{,}18\cdot10^{-5}$ y $2{,}67\cdot10^{-6}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-7))

| $x$ | 1 término | 2 términos | 3 términos | 4 términos (con $g_3$) |
|---|---|---|---|---|
| 1 | $7{,}79\cdot10^{-2}$ | $1{,}02\cdot10^{-3}$ | $2{,}18\cdot10^{-3}$ | $2{,}89\cdot10^{-4}$ |
| 2 | $4{,}05\cdot10^{-2}$ | $5{,}19\cdot10^{-4}$ | $3{,}14\cdot10^{-4}$ | $7{,}26\cdot10^{-6}$ |
| 5 | $1{,}65\cdot10^{-2}$ | $1{,}15\cdot10^{-4}$ | $2{,}12\cdot10^{-5}$ | $1{,}17\cdot10^{-7}$ |
| 10 | $8{,}30\cdot10^{-3}$ | $3{,}18\cdot10^{-5}$ | $2{,}67\cdot10^{-6}$ | $1{,}50\cdot10^{-8}$ |

En $x=1$ la fórmula con tres términos da $1{,}0022$ en lugar de $\Gamma(1)=1$: solo para $x$ grande el error es del orden del primer término omitido.

### Sobre rayos en el plano

La fórmula vale en todo el sector, no solo en la recta real. Sobre la circunferencia $\lvert z\rvert=10$, con dos términos, el error relativo es casi el mismo en todas las direcciones lejos del semieje negativo:

| $\arg z$ | error relativo |
|---|---|
| $0^\circ$ | $3{,}18\cdot10^{-5}$ |
| $45^\circ$ | $3{,}27\cdot10^{-5}$ |
| $90^\circ$ | $3{,}48\cdot10^{-5}$ |
| $135^\circ$ | $3{,}69\cdot10^{-5}$ |
| $170^\circ$ | $5{,}38\cdot10^{-5}$ |
| $175^\circ$ | $4{,}2\cdot10^{-3}$ |
| $179^\circ$ | $0{,}334$ |

Cerca de $180^\circ$, donde $\Gamma$ tiene polos, la fórmula deja de servir: por eso el sector es $\lvert\arg z\rvert\le\pi-\delta$ con $\delta$ fijo.

*Diagrama: **$\Gamma$ coloreada y el sector de Stirling.** A la izquierda, el coloreado de dominio de $\Gamma(z)$ (convención del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)): polos simples en $0,-1,\dots,-4$ y ningún cero; el sector $\lvert\arg z\rvert<\pi-\delta$ (trazos) deja fuera el semieje negativo. A la derecha, el error de Stirling con dos términos sobre $\lvert z\rvert=10$ según el ángulo: casi plano hasta $170^\circ$ y explosivo después.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-8))

> **Laboratorio interactivo: Compara Γ(z) con la fórmula de Stirling sobre rayos de distinto ángulo y mira el error relativo en cada uno**
>
> Mueve el punto $z$ sobre el coloreado de $\Gamma$ y elige 1, 2 o 3 términos; la gráfica da el error relativo en todos los ángulos del radio elegido. Arranca en $\lvert z\rvert=10$, $\arg z=0$ con 2 términos, error $3{,}18\cdot10^{-5}$; sube el ángulo hasta $170^\circ$ ($5{,}38\cdot10^{-5}$) y luego hasta $179^\circ$ ($0{,}334$).
>
> Arrastra el punto en el plano, o usa los deslizadores: la fórmula de Stirling Γ(z) ≈ √(2π/z)(z/e)ᶻ(1 + 1/(12z) + 1/(288z²)) vale en todo el sector |arg z| ≤ π − δ. A la derecha, el error relativo en cada ángulo para el radio elegido. Hasta unos 170° el error casi no cambia; al acercarte al semieje negativo, donde Γ tiene sus polos, se dispara. La colorización es la del curso (cap. 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-4

### Práctica (en la terminal): Compara scipy.special.gamma con Stirling de 1, 2 y 3 términos

En la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado (los comandos del cap. 1 lo crearon; si lo cerraste, actívalo de nuevo):

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `stirling.py` y ejecútalo con `python stirling.py`. Calcula el error relativo de la fórmula de Stirling con $g_0$, $g_0+g_1/x$ y $g_0+g_1/x+g_2/x^2$ frente a `scipy.special.gamma`, dibuja los tres errores contra $x$ y compara qué pasa con `gamma` y `gammaln` cuando $x$ es muy grande.

```
"""Compara scipy.special.gamma con la fórmula de Stirling con 1, 2 y 3 términos.

Uso: python stirling.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import special

G = [1.0, 1 / 12, 1 / 288]          # g0, g1, g2 (DLMF 5.11.4)

def stirling(x, terminos):
    """sqrt(2 pi / x) (x / e)^x (g0 + g1/x + ...) con el número de términos pedido."""
    base = np.sqrt(2 * np.pi / x) * (x / np.e) ** x
    return base * sum(G[k] / x**k for k in range(terminos))

print(f"{'x':>5} {'1 término':>12} {'2 términos':>12} {'3 términos':>12}")
for x in [1.0, 2.0, 5.0, 10.0, 20.0, 50.0]:
    exacto = special.gamma(x)
    e = [abs(stirling(x, k) / exacto - 1) for k in (1, 2, 3)]
    print(f"{x:5.0f} {e[0]:12.3e} {e[1]:12.3e} {e[2]:12.3e}")

x = np.geomspace(1, 100, 400)
exacto = special.gamma(x)
for k in (1, 2, 3):
    plt.loglog(x, np.abs(stirling(x, k) / exacto - 1), label=f"{k} término(s)")
plt.xlabel("x")
plt.ylabel("error relativo")
plt.legend()
plt.savefig("stirling.png", dpi=120)
plt.show()

# Para x grande, gamma desborda y gammaln no
print(special.gamma(171.5), special.gamma(172.0))
print(special.gammaln(172.0))
x = 172.0
print((x - 0.5) * np.log(x) - x + 0.5 * np.log(2 * np.pi) + 1 / (12 * x))
```

2. Se abre una ventana con tres curvas y se guarda `stirling.png`. Cambia la lista de valores de `x` (por ejemplo, agrega `0.5` o `100.0`) y mira qué pasa con el tercer término.

En esta máquina, la salida del programa fue:

```
    x    1 término   2 términos   3 términos
    1    7.786e-02    1.018e-03    2.184e-03
    2    4.050e-02    5.186e-04    3.143e-04
    5    1.651e-02    1.154e-04    2.121e-05
   10    8.296e-03    3.176e-05    2.674e-06
   20    4.158e-03    8.310e-06    3.350e-07
   50    1.665e-03    1.365e-06    2.145e-08
9.483367566824803e+307 inf
711.71472580229
711.7147258028359
```

**Qué observar:** el error baja como una potencia de $1/x$: con un término se divide entre $2$ al duplicar $x$, con dos entre cerca de $4$ y con tres entre cerca de $8$. Pero en $x=1$ el tercer término empeora ($2{,}18\cdot10^{-3}$ contra $1{,}02\cdot10^{-3}$). Y `gamma(172.0)` da `inf` (desborda la doble precisión) mientras `gammaln` y Stirling en logaritmos dan $711{,}7147$.

### El desarrollo asintótico de Bessel

Las funciones de Bessel $J_\nu$, de Neumann $Y_\nu$ y de Hankel $H^{(1)}_\nu$, $H^{(2)}_\nu$ son del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html), donde $H^{(1)}_\nu=J_\nu+iY_\nu$ tiene la integral

$$
H^{(1)}_\nu(x)=\frac1{\pi i}\int_{-\infty}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}\,dw\qquad(x>0,\ \nu\text{ real}).\tag{14.10}
$$

Es una integral del tipo de este capítulo, con $\lambda=x$, $f(w)=\operatorname{senh}w$ y $g(w)=e^{-\nu w}$, y una sola silla basta para el primer término.

**Proposición 14.14** (primer término de $H^{(1)}_\nu$, $J_\nu$ e $Y_\nu$). Para $\nu$ real fijo y $x\to+\infty$, con $\omega=x-\tfrac12\nu\pi-\tfrac14\pi$,

$$
H^{(1)}_\nu(x)\sim\sqrt{\frac2{\pi x}}\,e^{i\omega},\qquad J_\nu(x)=\sqrt{\frac2{\pi x}}\cos\omega+O(x^{-3/2}),\qquad Y_\nu(x)=\sqrt{\frac2{\pi x}}\operatorname{sen}\omega+O(x^{-3/2}).\tag{14.11}
$$

**Demostración · [Proposición 14.14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-hankel-silla).** La derivada $f'=\cosh w$ se anula en $w_0=i\pi/2$, donde $f(w_0)=i$ y $f''(w_0)=\operatorname{senh}(i\pi/2)=i$: $\operatorname{Re}f(w_0)=0$ y $\varphi=(\pi-\pi/2)/2=\pi/4$. Con $w=a+ib$, $\operatorname{Im}f=\cosh a\,\operatorname{sen}b$ y $\operatorname{Re}f=\operatorname{senh}a\,\cos b$. La curva de nivel $\operatorname{Im}f=1$ por la silla es $b=\arcsin(1/\cosh a)$ si $a<0$ y $b=\pi-\arcsin(1/\cosh a)$ si $a>0$: tiene tangente $e^{i\pi/4}$ en $w_0$, viene de $-\infty$ (con $b\to0$) y llega a $+\infty$ con $b\to\pi$, que son los extremos del camino de Hankel. Sobre ella $\operatorname{Re}f<0$ salvo en $w_0$ y $\operatorname{Re}f\to-\infty$ en los extremos, tan rápido que $e^{x\operatorname{Re}f}$ vence a $e^{-\nu a}$. Por Cauchy el camino de Hankel se reemplaza por esa curva, con el segmento tangente cerca de la silla: se cumplen las hipótesis de [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) con $\alpha=\varphi=\pi/4$. Como $g(w_0)=e^{-i\nu\pi/2}$,

$$
\int e^{x\operatorname{senh}w-\nu w}dw\sim e^{-i\nu\pi/2}\,e^{ix}\,e^{i\pi/4}\sqrt{\frac{2\pi}x}.
$$

Al multiplicar por $1/(\pi i)=e^{-i\pi/2}/\pi$ queda $\frac1\pi\sqrt{2\pi/x}\,e^{i(x-\nu\pi/2+\pi/4-\pi/2)}=\sqrt{2/(\pi x)}\,e^{i\omega}$. Para $x$ y $\nu$ reales, $J_\nu$ e $Y_\nu$ son reales y $H^{(1)}_\nu=J_\nu+iY_\nu$: son su parte real y su parte imaginaria. Como $f$ y $g$ son enteras, la estimación del resto de la sección 5 da un error relativo $O(1/x)$ en $H^{(1)}_\nu$, o sea absoluto $O(x^{-3/2})$ en cada parte. $\blacksquare$

∎

Con $\nu=0$ es [(14.7)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-j0) otra vez, ahora con una silla en lugar de dos. En $x=10$ da $H^{(1)}_0\approx-0{,}246761+0{,}052641\,i$ contra el valor exacto $-0{,}245936+0{,}055671\,i$: $J_0$ y $Y_0$ salen de la misma cuenta. Los términos siguientes **no se prueban aquí**. Se enuncian con los coeficientes

$$
a_k(\nu)=\frac{(4\nu^2-1^2)(4\nu^2-3^2)\cdots(4\nu^2-(2k-1)^2)}{k!\,8^k},\tag{14.12}
$$

y valen, según [DLMF §10.17](https://dlmf.nist.gov/10.17),

$$
H^{(1)}_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\,e^{i\omega}\sum_{k\ge0}\frac{i^ka_k(\nu)}{z^k},
$$

$$
J_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\Big(\cos\omega\sum_k\frac{(-1)^ka_{2k}}{z^{2k}}-\sin\omega\sum_k\frac{(-1)^ka_{2k+1}}{z^{2k+1}}\Big),
$$

$$
Y_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\Big(\sin\omega\sum_k\frac{(-1)^ka_{2k}}{z^{2k}}+\cos\omega\sum_k\frac{(-1)^ka_{2k+1}}{z^{2k+1}}\Big),
$$

la de $H^{(1)}$ en $-\pi+\delta\le\arg z\le2\pi-\delta$ y las de $J_\nu$ e $Y_\nu$ en $\lvert\arg z\rvert\le\pi-\delta$. Las de $J_\nu$ e $Y_\nu$ son la parte real y la imaginaria de la de $H^{(1)}_\nu$ para $z$ real, y la de $J_\nu$ es la mitad de la suma de las de $H^{(1)}$ y $H^{(2)}$ (su sector es la intersección de los de ambas). Con $a_1(0)=-\tfrac18$, el término siguiente de $J_0$ es

$$
J_0(x)\sim\sqrt{\frac2{\pi x}}\Big(\cos\big(x-\tfrac\pi4\big)+\frac{\operatorname{sen}(x-\pi/4)}{8x}+\cdots\Big).
$$

| $x$ | $J_0(x)$ | error con 1 término | error con 2 términos |
|---|---|---|---|
| 1 | $0{,}765198$ | $1{,}44\cdot10^{-2}$ | $3{,}56\cdot10^{-2}$ |
| 5 | $-0{,}177597$ | $7{,}22\cdot10^{-3}$ | $6{,}19\cdot10^{-4}$ |
| 10 | $-0{,}245936$ | $8{,}25\cdot10^{-4}$ | $1{,}67\cdot10^{-4}$ |
| 50 | $0{,}055812$ | $2{,}46\cdot10^{-4}$ | $1{,}52\cdot10^{-6}$ |

Como con Stirling, el segundo término ayuda desde $x=5$ y empeora en $x=1$. Para el módulo de Hankel, $\lvert H^{(1)}_0(10)\rvert=0{,}252158$ contra $\sqrt{2/(10\pi)}=0{,}252313$.

*Diagrama: **$J_0$ y su aproximación asintótica.** Arriba, $J_0(x)$ y $\sqrt{2/(\pi x)}\cos(x-\pi/4)$ para $x\in[0,30]$: casi coinciden pasado $x=5$. Abajo, el error absoluto con uno y con dos términos, en escala logarítmica, para $x$ de 1 a 50, con los valores de la tabla marcados. El recuadro anota que en $x=1$ el segundo término empeora.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-9))

> **En la práctica.** **Las bibliotecas numéricas lo usan.** `scipy.special.gamma` desborda para $x>171{,}6$ (la práctica); para cantidades grandes se trabaja con `gammaln` o `loggamma`, así se calculan factoriales en combinatoria y en entropía. `scipy.special.jv` y `hankel1` entregan $J_\nu$ y $H^{(1)}_\nu$ en todo el plano. Y $J_0\sim\sqrt{2/\pi x}\cos(x-\pi/4)$ es la onda cilíndrica: lejos de la fuente su amplitud baja como $1/\sqrt r$.

## El fenómeno de Stokes

> **Imagínalo así.** Una vela junto a un reflector: mientras el reflector alumbra, la vela es invisible, aunque está encendida. Se «enciende» cuando el reflector alumbra lo más posible respecto de ella, pero tú la notas mucho después, cuando el reflector se debilita. Una serie asintótica conoce solo al reflector; la vela es un término exponencialmente pequeño que el desarrollo no ve.

En el desarrollo de $\operatorname{Ai}$ (abajo) hay dos exponenciales, $e^{-\zeta}$ y $e^{+\zeta}$, y en una región una domina a la otra. En una dirección el término pequeño está apagado y en otra está encendido, y lo notable es el paso de una a otra. Según [DLMF §2.11(iv)](https://dlmf.nist.gov/2.11), las semirrectas donde una contribución alcanza su dominancia máxima sobre otra se llaman **líneas de Stokes** (*Stokes lines*); al cruzarlas, los términos exponencialmente pequeños se «encienden» de forma suave, y a esto se le llama **fenómeno de Stokes** (*Stokes phenomenon*). Aquí se llaman **líneas de anti-Stokes** las semirrectas donde las dos exponenciales tienen el mismo módulo.

La función de Airy $\operatorname{Ai}(w)$ ([DLMF cap. 9](https://dlmf.nist.gov/9.7)) es la solución de $y''=wy$ que decae en $w\to+\infty$; admite la representación $\operatorname{Ai}(w)=\frac1{2\pi}\int_{\mathbb R}e^{i(t^3/3+wt)}dt$, cuyo caso $w=x^{2/3}$ es el del final de la sección 4. Con $\zeta=\tfrac23w^{3/2}$, [DLMF 9.7.5](https://dlmf.nist.gov/9.7) da

$$
\operatorname{Ai}(w)\sim\frac{e^{-\zeta}}{2\sqrt\pi\,w^{1/4}}\sum_{k\ge0}(-1)^k\frac{u_k}{\zeta^k},\qquad\lvert\arg w\rvert\le\pi-\delta,\tag{14.13}
$$

con $u_0=1$ y $u_k=\dfrac{(2k+1)(2k+3)\cdots(6k-1)}{216^k\,k!}$, y [DLMF 9.7.9](https://dlmf.nist.gov/9.7) da, para $w=-x$ ($x>0$), una expresión con $\cos(\xi-\tfrac\pi4)$ y $\operatorname{sen}(\xi-\tfrac\pi4)$, con $\xi=\tfrac23x^{3/2}$, válida en $\lvert\arg x\rvert\le\tfrac23\pi-\delta$.

Hay una diferencia: [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) tiene **una** exponencial, y la de $\operatorname{Ai}(-x)$ tiene **dos**. Al escribir el coseno con exponenciales y poner $w=xe^{i\pi}$ (entonces $\zeta=-i\xi$ y $w^{1/4}=x^{1/4}e^{i\pi/4}$), el primer sumando es exactamente el de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) y el segundo es $i\,e^{+\zeta}/(2\sqrt\pi\,w^{1/4})$ por su serie. Así, en $\arg w=\pi$,

$$
\operatorname{Ai}(w)\sim\frac{e^{-\zeta}}{2\sqrt\pi\,w^{1/4}}\sum(-1)^k\frac{u_k}{\zeta^k}\;+\;i\,\frac{e^{+\zeta}}{2\sqrt\pi\,w^{1/4}}\sum\frac{u_k}{\zeta^k},\tag{14.14}
$$

y el término $e^{+\zeta}$, que en [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) no aparece, está encendido con coeficiente $i$ (por simetría, con $-i$ en $\arg w=-\pi$). ¿Dónde se enciende? Donde $e^{-\zeta}$ domina al máximo a $e^{+\zeta}$, es decir, donde $\zeta$ es real y negativo: $\arg\zeta=\tfrac32\arg w=\pm\pi$, o sea $\arg w=\pm\tfrac{2\pi}3$. Las rectas de anti-Stokes ($\operatorname{Re}\zeta=0$, ambas del mismo módulo) están en $\arg w=\pm\tfrac\pi3$ y en $\arg w=\pi$. (La estimación 9.7.23 del resto en DLMF, $O(e^{-2\lvert\zeta\rvert}\zeta^{-m})$, es el tamaño de lo que la serie no ve.)

*Diagrama: **Las líneas de Stokes de $\operatorname{Ai}$.** A la izquierda, el plano de $w$ con las semirrectas de Stokes ($\pm120^\circ$, en naranja, donde se enciende $e^{+\zeta}$; y $0^\circ$, en azul, donde $\zeta$ también es real pero no hay encendido), las de anti-Stokes ($\pm60^\circ$ y $180^\circ$) y el sector de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai). A la derecha, $\operatorname{Re}T(\theta)$ para $\lvert w\rvert=2,4,6$: casi $0$ antes de $120^\circ$, $\tfrac12$ en $120^\circ$ y casi $1$ después, cada vez más abrupto.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-10))

Para ver el fenómeno hace falta medir lo que le falta a la serie dominante. Sea $D_N(w)$ la serie de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) truncada en el término óptimo: $N=\lfloor2\lvert\zeta\rvert\rfloor$ términos ($k=0,\dots,N-1$), como en [DLMF 9.7.18](https://dlmf.nist.gov/9.7), y $T(w)=\dfrac{\operatorname{Ai}(w)-D_N(w)}{i\,e^{+\zeta}/(2\sqrt\pi\,w^{1/4})}$. Si el término pequeño estuviera apagado, $T\approx0$; si estuviera encendido con coeficiente $i$, $T\approx1$. Calculado con aritmética de precisión arbitraria:

| $\lvert w\rvert$ | $\operatorname{Re}T$ en $60^\circ$ | en $90^\circ$ | en $120^\circ$ | en $150^\circ$ | en $175^\circ$ |
|---|---|---|---|---|---|
| 2 | $0{,}004$ | $0{,}045$ | $0{,}485$ | $0{,}931$ | $0{,}981$ |
| 4 | $-1{,}1\cdot10^{-6}$ | $0{,}0067$ | $0{,}494$ | $0{,}984$ | $0{,}997$ |
| 6 | $-2\cdot10^{-10}$ | $3\cdot10^{-4}$ | $0{,}497$ | $0{,}995$ | $0{,}999$ |

$T$ es $0$ antes de la recta de Stokes, vale $\tfrac12$ sobre ella ($\arg w=120^\circ$) y pasa a $1$ después. (En $\theta=0$ también hay $\zeta$ real, pero allí la única exponencial presente, $e^{-\zeta}$, es la subdominante y la dominante $e^{+\zeta}$ tiene coeficiente cero: no hay nada que encender.) La transición es suave, y su ancho baja con el tamaño $\lvert\zeta\rvert$: es el resultado de Berry (1989) que cita DLMF en §2.11(iv). El comportamiento en las líneas de Stokes se enuncia aquí con las referencias, sin demostrarlo: una prueba completa necesita la teoría de re-expansiones del resto (DLMF §9.7(v), Olver).

> **Laboratorio interactivo: Gira el argumento de w y mira encenderse un término exponencialmente pequeño al cruzar la línea de Stokes**
>
> Arrastra el punto $w=re^{i\theta}$ (o usa los deslizadores). A la izquierda, las semirrectas de Stokes y anti-Stokes; a la derecha, $\operatorname{Re}T(\theta)$. La lectura compara $\operatorname{Ai}(w)$ con la serie dominante truncada y da $T$. Arranca en $r=4$, $\theta=60^\circ$ (término apagado, $T\approx-10^{-6}$); salta a $120^\circ$ ($T=0{,}494-0{,}167i$) y a $150^\circ$ ($T\approx0{,}984$).
>
> Se compara Ai(w) con la serie asintótica dominante e^{−ζ}/(2√π w^{1/4})·Σ(−1)ᵏuₖ/ζᵏ truncada en N = ⌊2|ζ|⌋ términos (k = 0, …, N−1; ζ = ⅔w^{3/2}). Lo que falta, dividido por el término pequeño i·e^{+ζ}/(2√π w^{1/4}), es el multiplicador T de Stokes. Gira θ: T está apagado (≈ 0) antes de 120°, vale ½ sobre la línea de Stokes y se enciende (≈ 1) después. Sube r y la transición se vuelve más abrupta.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-5

> **En la práctica.** **Dónde se ve Stokes.** En mecánica cuántica, el **método WKB** (*WKB method*, por Wentzel, Kramers y Brillouin: una aproximación semiclásica) da exponenciales que cambian de coeficiente al cruzar un **punto de retorno** (*turning point*), y las ondas de Airy describen la luz cerca de una **cáustica** (*caustic*, la curva brillante donde se juntan los rayos). `mpmath.airyai` y `scipy.special.airy` evalúan $\operatorname{Ai}$ para $w$ complejo, y el laboratorio compara su valor con la serie truncada.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Calcula $S_0,\dots,S_4$ de la serie de $g(x)=x\,e^xE_1(x)$ en $x=10$ y comprueba con $g(10)=0{,}915633$ que cada resto $R_N=g-S_N$ tiene el signo del primer término omitido y es menor que él en módulo.

**Pista.** Los términos son $1,-0{,}1,\ 0{,}02,\ -0{,}006,\ 0{,}0024,\ -0{,}0012$.

**Solución.** $S_0=1$, $S_1=0{,}9$, $S_2=0{,}92$, $S_3=0{,}914$, $S_4=0{,}9164$, y $R_N=g-S_N=-0{,}084367$; $+0{,}015633$; $-0{,}004367$; $+0{,}001633$; $-0{,}000767$. Los primeros términos omitidos son $-0{,}1$; $+0{,}02$; $-0{,}006$; $+0{,}0024$; $-0{,}0012$: los signos coinciden y cada resto es menor en módulo.

**Ejercicio 14.2** ★☆☆. Estima $\Gamma(10)=362\,880$ con la fórmula de Stirling con uno y con dos términos, y calcula el error relativo. Repite con $\Gamma(5)=24$.

**Pista.** Un término: $\sqrt{2\pi/x}\,(x/e)^x$; dos: se multiplica por $1+\frac1{12x}$.

**Solución.** Para $x=10$: $359\,869{,}6$ con un término (error relativo $8{,}30\cdot10^{-3}$) y $362\,868{,}5$ con dos ($3{,}18\cdot10^{-5}$). Para $x=5$: $23{,}6038$ ($1{,}65\cdot10^{-2}$) y $23{,}9972$ ($1{,}15\cdot10^{-4}$).

**Ejercicio 14.3** ★★☆. Demuestra que si $f\sim\sum a_nx^{-n}$ y $h\sim\sum b_nx^{-n}$, entonces $fh\sim\sum c_nx^{-n}$ con $c_n=\sum_{k=0}^na_kb_{n-k}$.

**Pista.** Escribe $f=S_N^a+r_N$, $h=S_N^b+s_N$ con $r_N,s_N=o(x^{-N})$ y multiplica.

**Solución.** $fh=S_N^aS_N^b+S_N^as_N+S_N^br_N+r_Ns_N$. Como $S_N^a$ y $S_N^b$ son acotadas, $S_N^as_N$, $S_N^br_N$ y $r_Ns_N$ son $o(x^{-N})$. Y $S_N^aS_N^b=\sum_{n=0}^{2N}c_nx^{-n}$ difiere de $\sum_{n\le N}c_nx^{-n}$ por términos de orden $x^{-(N+1)}$ o menor, que son $o(x^{-N})$. Entonces $x^N\big(fh-\sum_{n\le N}c_nx^{-n}\big)\to0$.

**Ejercicio 14.4** ★☆☆. Con el teorema del punto de silla, calcula el primer término de $I(\lambda)=\int_{-\infty}^{\infty}e^{i\lambda t^2}dt$ y comprueba que coincide con el valor de Fresnel, $\int_{-\infty}^\infty\cos(\lambda t^2)dt=\sqrt{\pi/(2\lambda)}$.

**Pista.** $f(t)=it^2$, $f''=2i$. La dirección es $\varphi=(\pi-\pi/2)/2$.

**Solución.** La silla es $t=0$, $f''=2i$, $\varphi=\pi/4$, $f(0)=0$, $g=1$: $I\sim e^{i\pi/4}\sqrt{2\pi/(2\lambda)}=e^{i\pi/4}\sqrt{\pi/\lambda}$. Su parte real es $\sqrt{\pi/\lambda}\cos\tfrac\pi4=\sqrt{\pi/(2\lambda)}$, que es el valor de Fresnel (y la fórmula es exacta aquí).

**Ejercicio 14.5** ★★☆. Para $\operatorname{Ai}(w)$, con $\zeta=\tfrac23w^{3/2}$, halla las semirrectas $\arg w\in(-\pi,\pi]$ donde (a) $\zeta$ es real, (b) $\zeta$ es imaginaria pura. Di cuál es de Stokes y cuál de anti-Stokes, y en qué zonas domina $e^{-\zeta}$.

**Pista.** $\arg\zeta=\tfrac32\arg w$ y $e^{-\zeta}$ domina a $e^{\zeta}$ cuando $\operatorname{Re}\zeta<0$.

**Solución.** (a) $\tfrac32\theta\in\pi\mathbb Z$: $\theta=0,\pm\tfrac{2\pi}3$ (Stokes: $\zeta$ real, una exponencial domina al máximo; en $\theta=\pm2\pi/3$ es $\zeta<0$ y se enciende $e^{+\zeta}$; en $\theta=0$ la que está presente, $e^{-\zeta}$, es la subdominante y no hay encendido). (b) $\tfrac32\theta\in\tfrac\pi2+\pi\mathbb Z$: $\theta=\pm\tfrac\pi3,\pi$ (anti-Stokes: $\lvert e^{\zeta}\rvert=\lvert e^{-\zeta}\rvert$). $\operatorname{Re}\zeta<0$ cuando $\tfrac\pi3<\lvert\theta\rvert\le\pi$: ahí domina $e^{-\zeta}$.

**Ejercicio 14.6** ★★☆. Comprueba que para $\nu=\tfrac12$ el desarrollo de Hankel de $J_\nu$ se reduce a su primer término y da exactamente $J_{1/2}(x)=\sqrt{2/(\pi x)}\operatorname{sen}x$.

**Pista.** $a_k(\nu)$ contiene el factor $4\nu^2-1^2$.

**Solución.** Con $\nu=\tfrac12$, $4\nu^2-1=0$ y entonces $a_k(\tfrac12)=0$ para $k\ge1$. Queda $J_{1/2}(x)\sim\sqrt{2/(\pi x)}\cos\omega$ con

$$
\omega=x-\tfrac\pi4-\tfrac\pi4=x-\tfrac\pi2,
$$

y $\cos(x-\tfrac\pi2)=\operatorname{sen}x$. Es exacto porque la serie no tiene más términos.

**Ejercicio 14.7** ★★★. Una silla **degenerada**: calcula el orden en $\lambda$ de $I(\lambda)=\int_{\mathbb R}e^{i\lambda t^3/3}dt$, donde $f(t)=it^3/3$ tiene $f'(0)=f''(0)=0$. Relaciónalo con $\operatorname{Ai}(0)=1/(3^{2/3}\Gamma(2/3))=0{,}355028$.

**Pista.** Cambia $t=\lambda^{-1/3}u$ y usa $\operatorname{Ai}(0)=\frac1{2\pi}\int e^{iu^3/3}du$.

**Solución.** Con $t=\lambda^{-1/3}u$, $dt=\lambda^{-1/3}du$ y $\lambda t^3/3=u^3/3$, entonces

$$
I(\lambda)=\lambda^{-1/3}\int_{\mathbb R}e^{iu^3/3}du=2\pi\operatorname{Ai}(0)\,\lambda^{-1/3}=2{,}230707\,\lambda^{-1/3}
$$

(exacto). El orden es $\lambda^{-1/3}$, no $\lambda^{-1/2}$: con $f''(z_0)=0$ el teorema no se aplica.

## Con la IA

### Prompt para la IA: Ponme a prueba con una serie asintótica

```
Dame una serie asintótica concreta (la de $x\,e^xE_1(x)$ o la de $\Gamma(x)$) y un valor de $x$. Pídeme que decida dónde truncar y que estime el error con el primer término omitido; compáralo tú con el valor exacto.
```

### Prompt para la IA: Revisa mi aplicación del punto de silla

```
Te doy una integral $\int g(z)e^{\lambda f(z)}dz$ y mi cálculo con las sillas y las direcciones $\varphi_j$. Compruébalo paso a paso: si olvidé una silla, si el camino pasa por ella, si la dirección es correcta y si coincide con un valor numérico.
```

## La idea clave

Una serie asintótica hace pequeño el error cuando la variable crece, no cuando se suman más términos, y lo mejor que logra es una precisión exponencialmente pequeña pero no nula, deteniéndose en el término más chico. Esas series salen de integrales: el método de Laplace lee el valor de $\int g\,e^{\lambda h}$ en el máximo de $h$ y el del punto de silla lo hace en el plano complejo, deformando el camino con Cauchy hasta donde el integrando no oscila. Con ellos se prueban el primer término de la fórmula de Stirling y los de las funciones de Bessel, de Neumann y de Hankel, y el fenómeno de Stokes advierte que un término invisible para la serie puede encenderse al cambiar de dirección. **Una serie asintótica no converge, pero truncada en el lugar correcto aproxima mejor que muchas que sí convergen.**

Mirando todo el curso, salió de una sola condición. En el [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) derivar en $\mathbb C$ era una rotación con cambio de escala; los [caps. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) y [7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) la volvieron una rigidez total: el borde determina el interior y la función es analítica. Los [capítulos 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) a [11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html) hicieron de las singularidades una contabilidad (residuos, ceros menos polos), y el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) mostró que una función conoce más que su fórmula. Este capítulo cierra con su uso más práctico: sin fórmula cerrada, una integral de contorno y un camino bien elegido dan la aproximación.

## Pruébate

### Pruébate

- **¿Qué distingue una serie asintótica de una convergente?**
  Respuesta: En la convergente el error baja al sumar más términos con $x$ fijo; en la asintótica baja al agrandar $x$ con el número de términos fijo, y la serie puede divergir para todo $x$.
- **¿Por qué el resto de la serie de $x\,e^xE_1(x)$ tiene el signo del primer término omitido?**
  Respuesta: Porque es $(-1)^{N+1}x^{-N-1}$ por una integral positiva, y esa integral es menor que $(N+1)!$, así que el resto es menor en módulo que el primer término omitido.
- **¿Dónde se trunca la serie de $g(x)$ y qué error se alcanza?**
  Respuesta: Justo antes del término más chico, $n\approx x$; el error queda del orden de $\sqrt{2\pi x}\,e^{-x}$, exponencialmente pequeño pero no cero.
- **¿Qué hipótesis pide el método de Laplace?**
  Respuesta: Un máximo estricto e interior de $h$ con $h''(c)<0$ y $g(c)\ne0$; si $h''(c)=0$ el orden del resultado cambia.
- **¿Por qué se deforma el camino hacia el de descenso más rápido?**
  Respuesta: Porque allí $\operatorname{Im}f$ es constante, el integrando no oscila y $\operatorname{Re}f$ baja lo más rápido posible: solo contribuye el entorno de la silla.
- **¿Qué es una línea de Stokes?**
  Respuesta: Una semirrecta donde una exponencial domina al máximo a otra; al cruzarla se enciende, de forma suave, el término exponencialmente pequeño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la sumación de Borel y cómo asigna un valor a una serie divergente como $\sum(-1)^nn!/x^n$?
   Pista: busca «Borel summation divergent series».
2. ¿Qué enuncia el lema de Watson y cómo da todos los términos de una serie asintótica de Laplace?
   Pista: busca «Watson's lemma asymptotic expansion Laplace integral».
3. ¿Qué dice Berry sobre el ancho de la transición de Stokes y qué función error aparece?
   Pista: busca «Berry smoothing of the Stokes phenomenon erfc».

## Para saber más

### Para saber más

- [DLMF §2.3, Integrals of a real variable](https://dlmf.nist.gov/2.3) · el método de Laplace y el lema de Watson, con términos de orden superior, en inglés
- [DLMF §2.11, Remainder terms; Stokes phenomenon](https://dlmf.nist.gov/2.11) · cotas del resto, mejora exponencial y la definición de línea de Stokes, en inglés
- [DLMF §5.11, Asymptotic expansions of the gamma function](https://dlmf.nist.gov/5.11) · la serie de Stirling, sus coeficientes y las cotas de error, en inglés
- [DLMF §9.7, Airy functions: asymptotic expansions](https://dlmf.nist.gov/9.7) · los desarrollos de Ai y Bi y sus sectores de validez, en inglés
- [DLMF §10.17, Bessel functions: asymptotic expansions](https://dlmf.nist.gov/10.17) · los desarrollos de Hankel para J_\nu, Y_\nu y H^{(1,2)}_\nu, en inglés
- [Stokes phenomenon](https://en.wikipedia.org/wiki/Stokes_phenomenon) · el fenómeno de Stokes en la función de Airy y su historia, en inglés
- [scipy.special.gamma](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.gamma.html) · la función gamma de SciPy, con sus límites de desbordamiento, en inglés
