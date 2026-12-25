---
titulo: "La fórmula integral de Cauchy y sus consecuencias"
curso: "Variable compleja"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fórmula integral de Cauchy y sus consecuencias

*Una función holomorfa en un disco queda atada a lo que vale en su borde: la fórmula integral de Cauchy (Cauchy integral formula) reconstruye f(z) en cualquier punto de adentro con una integral sobre la circunferencia. De ahí sale la rigidez de la teoría, y el capítulo la explora con preguntas que cada laboratorio deja probar antes de dar la respuesta. ¿Cuántas veces se puede derivar una función holomorfa, y es igual a su serie de Taylor? ¿Puede una función derivable en todo el plano quedarse por debajo de un tope? ¿Puede su módulo tener una cima en el interior de un disco? ¿Cuánto puede alejar un punto de su sitio una función del disco en sí mismo? ¿Qué pasa con el límite uniforme de funciones holomorfas?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) dejó el teorema de Cauchy: la integral de una función holomorfa sobre un camino cerrado de un disco vale cero. Este capítulo lo usa una vez más, con una función auxiliar muy sencilla, y de ese único uso sale lo más fuerte de la teoría. Las preguntas que lo guían: ¿cuántas veces se puede derivar una función holomorfa?, ¿se parece a su serie de Taylor?, ¿puede quedarse por debajo de un tope en todo el plano?, ¿puede su módulo tener una cima en el interior de un disco? En los reales las respuestas son otras, y eso es lo que hace de la variable compleja una teoría tan rígida.

Las figuras y los laboratorios usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un cero de orden $n$ es un punto donde los colores dan $n$ vueltas antihorarias.

## La fórmula integral de Cauchy

> **Imagínalo así.** En una habitación donde la temperatura ya se estabilizó, basta medir las paredes para saber la temperatura en cada punto del aire: nadie puede «inventar» un valor adentro. La fórmula de Cauchy es la receta exacta para una función holomorfa: el valor en un punto del interior es un promedio de los valores del borde, con un peso que depende de la posición del punto.

Se necesita primero un resultado técnico: el teorema de Cauchy del cap. 6 sigue valiendo si la función falla en **un punto**, siempre que siga siendo continua.

**Lema 7.1** (Cauchy con un punto excepcional). Sea $D$ un disco, $z\in D$ y $g:D\to\mathbb C$ continua en $D$ y holomorfa en $D\setminus\{z\}$. Entonces $\oint_\sigma g\,dw=0$ para todo camino cerrado $\sigma$ en $D$.

La idea: un triángulo que no toca a $z$ se resuelve con Goursat; uno que lo toca se corta en pedazos, y el pedazo que contiene a $z$ se puede hacer tan chico que su integral se pierde, porque $g$ es acotada.

**Demostración · [Lema 7.1](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-excepcion).** Es la observación sobre el punto excepcional del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html): Goursat da $\oint_{\partial R}g=0$ en todo rectángulo $R\subset D$ aunque contenga a $z$, porque $g$ es continua y el pedazo que lo contiene se achica hasta que su integral se pierde; con eso la primitiva se construye como allí, y de la primitiva sale $\oint_\sigma g=0$. $\blacksquare$

∎

**Teorema 7.2** (fórmula integral de Cauchy). Sea $f$ holomorfa en un abierto $\Omega$, sea $\overline D(a,R)\subset\Omega$ y sea $\gamma$ la circunferencia $\lvert w-a\rvert=R$ recorrida una vez en sentido antihorario. Para todo $z$ con $\lvert z-a\rvert<R$,

$$
f(z)=\frac1{2\pi i}\oint_\gamma\frac{f(w)}{w-z}\,dw .\tag{7.1}
$$

La **fórmula integral de Cauchy** (*Cauchy integral formula*) se prueba así: la función $(f(w)-f(z))/(w-z)$ no es holomorfa en $z$, pero sí continua allí; su integral es cero por el lema, y lo que queda es $f(z)$ por la integral de $1/(w-z)$, que es $2\pi i$.

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-cauchy).** Como $\overline D(a,R)$ es compacto y $\Omega$ es abierto, hay un $R'>R$ con $D=D(a,R')\subset\Omega$. Fija $z$ con $\lvert z-a\rvert<R$ y define en $D$

$$
g(w)=\frac{f(w)-f(z)}{w-z}\quad(w\ne z),\qquad g(z)=f'(z).
$$

Es continua en $D$ (la derivada es el límite del cociente) y holomorfa fuera de $z$. Por el [Lema 7.1](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-excepcion), $\oint_\gamma g\,dw=0$, es decir $\oint_\gamma\frac{f(w)}{w-z}dw=f(z)\oint_\gamma\frac{dw}{w-z}$. El índice $n(\gamma,z)=\frac1{2\pi i}\oint_\gamma\frac{dw}{w-z}$ es entero y continuo en $z$ (cap. 6), luego constante en el disco conexo $D(a,R)$, y en $z=a$ vale $\frac1{2\pi i}\int_0^{2\pi}\frac{iRe^{it}}{Re^{it}}dt=1$. Entonces $\oint_\gamma\frac{f(w)}{w-z}dw=2\pi i\,f(z)$. $\blacksquare$

∎

**Observación 7.3** (Cualquier camino cerrado del disco). La misma demostración, con un camino cerrado $\sigma$ cualquiera de $D$ en lugar de $\gamma$, da $n(\sigma,z)\,f(z)=\frac1{2\pi i}\oint_\sigma\frac{f(w)}{w-z}dw$ para $z\notin\sigma$. El [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) lo prueba en regiones cualesquiera.

**Observación 7.4** (La galería). $e^z$ (entró en los [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y [5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)) es la función entera de periodo $2\pi i$ con la que se comprueba la fórmula: con $z_0=0{,}5$, $f(z_0)=e^{0{,}5}=1{,}648721$. Su contraejemplo es $\bar z$ (cap. 2), que no es holomorfa en ningún punto y a la que la fórmula no sirve: $\oint_{\lvert z\rvert=1}\bar z\,dz=2\pi i$.

*Diagrama: **La fórmula integral de Cauchy.** A la izquierda, un disco con su borde $\gamma$ recorrido en sentido antihorario, un punto $z_0$ adentro y cuatro puntos $w_k$ del borde unidos a $z_0$. A la derecha, el coloreado de dominio de $e^z$: el anillo exterior son los valores en el borde y el disco de adentro se reconstruye solo con la integral, sin usar la función en el interior.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-1))

Al parametrizar $w=a+Re^{it}$, con $dw=iRe^{it}dt$, la fórmula se lee como un promedio:

$$
f(z)=\frac1{2\pi}\int_0^{2\pi}f\bigl(a+Re^{it}\bigr)\,\frac{Re^{it}}{a+Re^{it}-z}\,dt .\tag{7.2}
$$

El peso $Re^{it}/(w-z)$ crece cuando $z$ se acerca al punto $w$ del borde. Lo importante es la dirección de la flecha: los valores en $\gamma$ **determinan** los de adentro. En el laboratorio 1, cambiar el borde cambia el disco entero.

> **Laboratorio interactivo: Cambia los valores de una función en el borde de un disco y mira cómo cambia todo el interior**
>
> Elige la función $f$ cuyos valores se toman en la circunferencia unidad y súmale al borde un término $\varepsilon w^k$. El anillo exterior pinta los valores del borde; el disco pinta $F(z)=\frac1{2\pi i}\oint g(w)/(w-z)\,dw$, lo que la fórmula de Cauchy reconstruye con ellos. Arrastra $z_0$ y compara $F(z_0)$ con $f(z_0)$. Prueba $k$ de $-2$ a $3$ y mira qué cambia en el interior y qué dice la lectura del borde.
>
> El anillo exterior son los valores del borde (los que tú cambias); el disco es lo que la fórmula de Cauchy reconstruye con ellos. Arrastra el punto z₀ con el ratón o el dedo, o usa los deslizadores. Colores: tono = argumento, anillos de brillo = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-1

La fórmula también es un algoritmo. Si se reemplaza la integral por la **regla del trapecio** (*trapezoidal rule*) con $N$ puntos igualmente repartidos, $w_k=a+Re^{2\pi ik/N}$, queda

$$
f(z)\approx\frac1N\sum_{k=0}^{N-1}f(w_k)\,\frac{w_k-a}{w_k-z} ,\tag{7.3}
$$

porque $dw=i(w-a)\,dt$ y $dt=2\pi/N$ entre nodos.

> **Laboratorio interactivo: Con N puntos del borde, calcula f(z₀) con la fórmula de Cauchy y mira el error caer al subir N**
>
> Elige $f$, el número de puntos $N$ (de $2$ a $64$), el radio $r$ del círculo y la posición de $z_0$ (arrástralo). La gráfica de la derecha, en escala logarítmica, dibuja el error para cada $N$ y la curva punteada $(\lvert z_0\rvert/r)^N$. Con $f=e^z$, $z_0=0{,}5$ y $r=1$ los errores son $1{,}19$; $0{,}156$; $6{,}49\cdot10^{-3}$; $2{,}52\cdot10^{-5}$ y $3{,}84\cdot10^{-10}$ con $N=2,4,8,16,32$. Acerca $z_0$ al círculo y mira cómo se frena la caída; elige $\bar z$ o $1/z$ y mira que no hay caída.
>
> La fórmula de Cauchy se calcula con N puntos del círculo: f(z₀) ≈ (1/N)·Σ f(wₖ)·wₖ/(wₖ − z₀), con wₖ = r·e^(2πik/N). Arrastra z₀ en el plano; a la derecha, el error de la estimación para cada N.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-2

Que el error caiga tan rápido tiene una causa exacta, que se calcula con el desarrollo de $f$ y la serie geométrica.

**Proposición 7.5** (el error de la regla del trapecio). Sea $f(w)=\sum_{n\ge0}c_nw^n$ holomorfa en un disco que contiene a $\overline D(0,r)$, $\lvert z\rvert<r$ y $q=z/r$. La regla [(7.3)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-trapecio) con $a=0$ y radio $r$ vale

$$
T_N=\frac1{1-q^N}\sum_{n\ge0}c_nr^n\,q^{\,n\bmod N},\qquad T_N-f(z)=\frac{q^Nf(z)+\sum_{n\ge N}c_nr^n\bigl(q^{\,n\bmod N}-q^n\bigr)}{1-q^N}.\tag{7.4}
$$

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-error-trapecio).** Con $w=re^{2\pi ik/N}$, $\frac{w}{w-z}=\sum_{j\ge0}(z/w)^j$ (converge, pues $\lvert z/w\rvert<1$), de modo que $T_N=\sum_nc_n\sum_{j\ge0}z^j\,\frac1N\sum_kw_k^{\,n-j}$. La suma $\frac1N\sum_kw_k^{m}$ vale $r^m$ si $N$ divide a $m$ y $0$ si no (suma de una progresión geométrica de raíces de la unidad). Entonces solo cuentan los $j\equiv n\pmod N$, $j\ge0$, que son $j=(n\bmod N)+sN$, $s\ge0$, y $\sum_s z^{j}r^{n-j}=r^n\,q^{\,n\bmod N}/(1-q^N)$. La segunda igualdad sale de restar $f(z)=\sum c_nr^nq^n$. $\blacksquare$

∎

Para $e^z$, $z=0{,}5$, $r=1$ y $N=8$, el término principal $q^Nf(z)=0{,}5^8\cdot1{,}648721=0{,}00644$ explica casi todo el error medido, $0{,}00649$: el resto son los coeficientes $c_n=1/n!$ con $n\ge N$. El error baja como $(\lvert z\rvert/r)^N$: **geométricamente**, y es más lento cuanto más cerca del borde está $z$.

### Práctica (en la terminal): Evalúa f(z₀) con la fórmula de Cauchy y compara con el valor directo

Vas a calcular con NumPy $e^{0{,}5}$, sus derivadas y los coeficientes de Taylor de $e^z$ solo con valores de $e^z$ sobre la circunferencia unidad, y a ver qué pasa con una función que no es holomorfa. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `formula_cauchy.py` y ejecútalo con `python formula_cauchy.py`.

```
"""Fórmula integral de Cauchy con la regla del trapecio: f(z0), derivadas y coeficientes de Taylor.

Uso: python formula_cauchy.py
"""
import numpy as np
import matplotlib.pyplot as plt
from math import factorial

def nodos(N, c=0.0, r=1.0):
    """N puntos igualmente repartidos de la circunferencia |w - c| = r."""
    return c + r * np.exp(2j * np.pi * np.arange(N) / N)

def cauchy(f, z0, N, c=0.0, r=1.0, n=0):
    """f^(n)(z0) = n!/(2πi) ∮ f(w)/(w - z0)^(n+1) dw. Con w = c + r e^(iθ), dw = i (w - c) dθ,
    la integral es n! por el promedio de f(w) (w - c)/(w - z0)^(n+1) sobre los N nodos."""
    w = nodos(N, c, r)
    return factorial(n) * np.mean(f(w) * (w - c) / (w - z0) ** (n + 1))

f, z0 = np.exp, 0.5
exacto = f(z0)

print(f"f = exp, z0 = {z0}, circunferencia |w| = 1; valor directo {exacto:.12f}")
print(" N   estimación       error      0.5^N * f(z0)")
Ns = np.arange(1, 65)
errores = []
for N in Ns:
    errores.append(abs(cauchy(f, z0, N) - exacto))
    if N in (2, 4, 8, 16, 32):
        print(f"{N:2d}   {cauchy(f, z0, N).real:.9f}   {errores[-1]:.2e}   {z0**N * exacto:.2e}")

print("\nDerivadas de e^z en z0 = 0.5 con N = 64 (todas valen e^0.5):")
for n in range(4):
    print(f"n = {n}: {cauchy(f, z0, 64, n=n).real:.10f}")

print("\nCoeficientes de Taylor de e^z en 0 con la FFT (N = 64) y 1/n!:")
c = np.fft.fft(f(nodos(64))) / 64
for n in range(6):
    print(f"c_{n} = {c[n].real:.10f}   1/{n}! = {1 / factorial(n):.10f}")

print("\nContraejemplo: conj(w) no es holomorfa, N = 64, z0 = 0.5")
print(f"estimación {cauchy(np.conj, z0, 64):.6f}   conj(z0) = {np.conj(z0):.6f}")

plt.semilogy(Ns, np.maximum(errores, 1e-17), "o-", label="error de la regla del trapecio")
plt.semilogy(Ns, z0 ** Ns * exacto, "--", label="|z0|^N · |f(z0)|")
plt.xlabel("N, puntos del borde")
plt.ylabel("error")
plt.legend()
plt.savefig("formula_cauchy.png")
plt.show()
```

2. Cambia `z0` a `0.9` y vuelve a correrlo. En esta máquina, con `z0 = 0.5`, la salida fue:

```
f = exp, z0 = 0.5, circunferencia |w| = 1; valor directo 1.648721270700
 N   estimación       error      0.5^N * f(z0)
 2   2.840908309   1.19e+00   4.12e-01
 4   1.804869274   1.56e-01   1.03e-01
 8   1.655213096   6.49e-03   6.44e-03
16   1.648746429   2.52e-05   2.52e-05
32   1.648721271   3.84e-10   3.84e-10

Derivadas de e^z en z0 = 0.5 con N = 64 (todas valen e^0.5):
n = 0: 1.6487212707
n = 1: 1.6487212707
n = 2: 1.6487212707
n = 3: 1.6487212707

Coeficientes de Taylor de e^z en 0 con la FFT (N = 64) y 1/n!:
c_0 = 1.0000000000   1/0! = 1.0000000000
c_1 = 1.0000000000   1/1! = 1.0000000000
c_2 = 0.5000000000   1/2! = 0.5000000000
c_3 = 0.1666666667   1/3! = 0.1666666667
c_4 = 0.0416666667   1/4! = 0.0416666667
c_5 = 0.0083333333   1/5! = 0.0083333333

Contraejemplo: conj(w) no es holomorfa, N = 64, z0 = 0.5
estimación -0.000000-0.000000j   conj(z0) = 0.500000
```

**Qué observar:** con $32$ puntos del borde el error ya es de $4\cdot10^{-10}$, y coincide con $0{,}5^N\,f(z_0)$ de la [(7.4)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-error): la regla del trapecio, que en general converge despacio, converge aquí geométricamente porque la función es analítica y la circunferencia es periódica. La misma suma da las derivadas (todas valen $e^{0{,}5}$) y, con la **FFT** (*Fast Fourier Transform*, transformada rápida de Fourier), los coeficientes $1/n!$. Con $\bar z$ la estimación es $0$, no $0{,}5$: la fórmula no funciona sin holomorfía. Con $z_0=0{,}9$ el error con $N=32$ es de $0{,}087$, contra $4\cdot10^{-10}$ con $z_0=0{,}5$: arrimarse al borde frena la convergencia.

## Derivadas de todos los órdenes y el desarrollo de Taylor

> **Imagínalo así.** Derivar $f(z)$ con la fórmula de Cauchy solo toca el denominador $1/(w-z)$: el borde no se mueve. Es como cambiar la perilla del peso sin tocar las paredes, y por eso se puede derivar tantas veces como se quiera: cada derivada pone una potencia más del mismo denominador.

**Lema 7.6** (la integral de Cauchy es holomorfa). Sea $\gamma$ la circunferencia $\lvert w-a\rvert=R$, $\varphi$ continua sobre $\gamma$, $n\ge1$ y $F_n(z)=\oint_\gamma\frac{\varphi(w)}{(w-z)^n}dw$ para $\lvert z-a\rvert<R$. Entonces $F_n$ es holomorfa y $F_n'=n\,F_{n+1}$.

**Demostración · [Lema 7.6](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-integral-n).** Fija $z$ con $\lvert z-a\rvert<R$ y $\delta>0$ con $\lvert w-z\rvert\ge2\delta$ para $w\in\gamma$. Para $\lvert h\rvert<\delta$ sean $u=1/(w-z-h)$ y $v=1/(w-z)$; entonces $\lvert v\rvert,\lvert u\rvert\le1/\delta$ y $u-v=h\,uv$. Como $u^n-v^n=(u-v)\sum_{k=0}^{n-1}u^kv^{n-1-k}$,

$$
\frac{u^n-v^n}{h}=\sum_{k=0}^{n-1}u^{k+1}v^{\,n-k}.
$$

Cuando $h\to0$, $u\to v$ uniformemente en $w\in\gamma$ (porque $\lvert u-v\rvert\le\lvert h\rvert/\delta^2$), y cada sumando tiende a $v^{n+1}$, así que el lado derecho tiende a $n\,v^{n+1}$ uniformemente. Se integra $\varphi(w)\cdot$ esa expresión sobre $\gamma$ (con longitud finita y $\varphi$ acotada) y se obtiene $\frac{F_n(z+h)-F_n(z)}h\to n\,F_{n+1}(z)$. $\blacksquare$

∎

**Teorema 7.7** (derivadas de todos los órdenes). Sea $f$ holomorfa en $\Omega\supset\overline D(a,R)$. Entonces $f$ tiene derivadas complejas de todos los órdenes, cada $f^{(n)}$ es holomorfa y, para $\lvert z-a\rvert<R$,

$$
f^{(n)}(z)=\frac{n!}{2\pi i}\oint_{\lvert w-a\rvert=R}\frac{f(w)}{(w-z)^{n+1}}\,dw .\tag{7.5}
$$

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-derivadas).** Por la fórmula [(7.1)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy), $f=\frac1{2\pi i}F_1$ con $\varphi=f$. Por el [Lema 7.6](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-integral-n), $f'=\frac1{2\pi i}F_2$ y, por inducción, $f^{(n)}=\frac{n!}{2\pi i}F_{n+1}$, que es [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas). Cada $F_{n+1}$ es holomorfa por el lema, luego cada $f^{(n)}$ también. $\blacksquare$

∎

Dos consecuencias inmediatas. La primera es que **ser derivable una vez en el sentido complejo obliga a serlo infinitas veces**, algo que en $\mathbb R$ es falso: $x\mapsto x^2\operatorname{sen}(1/x)$ (con valor $0$ en $0$) es derivable pero su derivada no es continua. La segunda cierra una deuda del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html).

**Corolario 7.8** (partes real e imaginaria). Si $f=u+iv$ es holomorfa, $u$ y $v$ son de clase $C^\infty$ y son armónicas: $u_{xx}+u_{yy}=0$ y $v_{xx}+v_{yy}=0$.

**Demostración · [Corolario 7.8](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-armonicas).** Como $f'=u_x+iv_x$ y $f''$ existen y son continuas (son holomorfas), todas las parciales de $u$ y $v$ de cualquier orden existen y son continuas, pues $f^{(n)}$ es combinación de ellas. Con Cauchy-Riemann $u_x=v_y$, $u_y=-v_x$ y la igualdad de las parciales cruzadas (por ser $C^2$): $u_{xx}+u_{yy}=\partial_x v_y-\partial_y v_x=0$; igual con $v$. $\blacksquare$

∎

La fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) también calcula integrales sin parametrizar. El procedimiento está en el diagrama.

*Diagrama: **Calcular una integral de contorno con la fórmula.** Se escribe $\varphi=g/(w-a)^{n+1}$ y se pregunta dos cosas: si $g$ es holomorfa en $\gamma$ y adentro (si no, hay más singularidades y se usan fracciones simples o residuos, cap. 10) y si $a$ está dentro de $\gamma$ (si no, la integral es $0$). Si sí, vale $2\pi i\,g^{(n)}(a)/n!$. Abajo, el ejemplo con $e^w/(w-1)^3$ en $\lvert w\rvert=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-2))

**Ejemplo 7.9** (una integral con un polo triple). Sea $\gamma$ la circunferencia $\lvert w\rvert=2$. Entonces $\oint_\gamma\frac{e^w}{(w-1)^3}dw$ tiene $a=1$ dentro, $g(w)=e^w$ entera y $n=2$, de modo que vale $\frac{2\pi i}{2!}g''(1)=\pi i\,e\approx8{,}5397\,i$.

Ahora el desarrollo. La idea es la serie geométrica sobre el borde: $\frac1{w-z}$ se abre en potencias de $z-a$ con coeficientes que dependen de $w$, y la integral lleva cada una a un coeficiente de Taylor.

**Teorema 7.10** (desarrollo de Taylor). Sea $f$ holomorfa en $\Omega$, $a\in\Omega$ y $D(a,\rho)\subset\Omega$. Entonces, para todo $z\in D(a,\rho)$,

$$
f(z)=\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}\,(z-a)^n .\tag{7.6}
$$

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor).** Fija $z$ con $\lvert z-a\rvert<\rho$ y elige $r$ con $\lvert z-a\rvert<r<\rho$. Sobre $\gamma:\lvert w-a\rvert=r$, con $q=\lvert z-a\rvert/r<1$,

$$
\frac1{w-z}=\frac1{(w-a)-(z-a)}=\sum_{n\ge0}\frac{(z-a)^n}{(w-a)^{n+1}},\qquad\Bigl\lvert\frac{f(w)\,(z-a)^n}{(w-a)^{n+1}}\Bigr\rvert\le\frac{\max_\gamma\lvert f\rvert}{r}\,q^n .
$$

La serie $\sum q^n$ converge, así que por el criterio $M$ de Weierstrass la serie converge **uniformemente** en $w\in\gamma$ y puede integrarse término a término: $f(z)=\sum_{n}\bigl[\frac1{2\pi i}\oint_\gamma\frac{f(w)}{(w-a)^{n+1}}dw\bigr](z-a)^n$. Por [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) con $z=a$, el corchete es $f^{(n)}(a)/n!$. $\blacksquare$

∎

Es el resultado que faltaba en el cap. 4, donde se vio que una serie de potencias define una función holomorfa; aquí va la dirección contraria.

**Corolario 7.11** (holomorfa es lo mismo que analítica). Una función es holomorfa en un abierto $\Omega$ si y solo si es **analítica** (*analytic*) en $\Omega$: cerca de cada punto es la suma de su serie de Taylor. Además, el radio de convergencia del desarrollo en $a$ es al menos $d(a,\mathbb C\setminus\Omega)$, la distancia de $a$ al borde del dominio; y si $f$ se vuelve infinita en un punto $b$ en el borde de ese disco, el radio es exactamente $\lvert b-a\rvert$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-analitica).** Una dirección es el cap. 4 (la suma de una serie de potencias es holomorfa) y la otra, el teorema [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor): el mayor disco $D(a,\rho)$ contenido en $\Omega$ tiene $\rho=d(a,\mathbb C\setminus\Omega)$ y allí la serie converge a $f$. Si el radio $\rho'$ fuera mayor que $\lvert b-a\rvert$, con $f$ no acotada cerca de $b$ pero igual a la suma de la serie en $D(a,\lvert b-a\rvert)$, la suma de la serie sería continua en $b$, y por tanto acotada cerca de él: contradicción. $\blacksquare$

∎

**Observación 7.12** (La galería). $\frac1{1+z^2}$ (entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)) tiene polos en $\pm i$ y es holomorfa en todo $\mathbb C\setminus\{\pm i\}$: el corolario da el radio del desarrollo en $x_0$ real, $\sqrt{1+x_0^2}$, que vale $1$; $1{,}118034$; $1{,}414214$ y $2{,}236068$ en $x_0=0;\ 0{,}5;\ 1;\ 2$. Lo que en el cap. 4 era un fenómeno observado, aquí es un teorema.

*Diagrama: **El radio de Taylor es la distancia a la singularidad.** Coloreado de dominio de $1/(1+z^2)$ con los dos polos en $\pm i$ (los colores giran en sentido horario) y tres discos de convergencia, con centros $0$; $0{,}5$ y $1$ y radios $1$; $1{,}118034$ y $1{,}414214$: cada uno toca a los dos polos. A la derecha, los radios para centros $0$, $0{,}5$, $1$ y $2$ y la rueda de colores.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-3))

La consecuencia práctica: una función perfecta en la recta real puede tener una serie de Taylor inútil lejos del centro, porque un polo complejo cercano limita el radio. Es un asunto del plano complejo.

## La desigualdad de Cauchy y el teorema de Liouville

> **Imagínalo así.** Una función **entera** (*entire function*) es holomorfa en todo $\mathbb C$, sin un solo punto donde falle: los polinomios, $e^z$, $\operatorname{sen}z$, $\cos z$. En la recta real hay muchas funciones que no pasan de un tope, como $\operatorname{sen}x$ o $e^{-x^2}$. ¿Y en el plano? El laboratorio deja probar con las funciones enteras que se conocen, y pide encontrar una que se quede por debajo de algún tope en todo el plano.

> **Laboratorio interactivo: Busca una función entera que se quede por debajo de un tope en todo el plano: prueba polinomios, sen z, eᶻ y e^(−z²)**
>
> Elige una función y un tope $M=10^m$. El plano de la izquierda (ventana de radio $R$) está coloreado donde $\lvert f\rvert\le M$ y teñido de naranja donde $\lvert f\rvert>M$; la gráfica de la derecha es el máximo de $\lvert f\rvert$ sobre cada circunferencia $\lvert z\rvert=r$. Sube $R$ (hasta $40$) y $M$ (hasta $10^{12}$), y con el polinomio elige tú los coeficientes. Busca una función y un tope tales que $\lvert f\rvert$ no se salga en ninguna ventana, sabiendo que una ventana finita no prueba nada sobre el plano entero. Las dos últimas opciones son de comparación.
>
> Busca una f entera y un tope M tales que |f| no pase de M en toda la ventana, y sube R hasta el máximo para ver qué pasa en el plano entero. A la izquierda, el plano: coloreado normal donde |f| ≤ M y teñido de naranja donde |f| > M. A la derecha, el máximo de |f| sobre cada circunferencia |z| = r.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-3

Para entender lo que pasó hace falta una cota general, la **desigualdad de Cauchy** (*Cauchy estimates*), que sale de la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas).

**Teorema 7.13** (desigualdad de Cauchy). Sea $f$ holomorfa en $\Omega\supset\overline D(a,r)$ y $M(r)=\max_{\lvert w-a\rvert=r}\lvert f(w)\rvert$. Entonces, para todo $n\ge0$,

$$
\lvert f^{(n)}(a)\rvert\le\frac{n!\,M(r)}{r^n}.\tag{7.7}
$$

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-cauchy-ineq).** Por [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) con $z=a$, $f^{(n)}(a)=\frac{n!}{2\pi i}\oint\frac{f(w)}{(w-a)^{n+1}}dw$. En la circunferencia, $\lvert f(w)\rvert\le M(r)$ y $\lvert w-a\rvert^{n+1}=r^{n+1}$, y la longitud es $2\pi r$. La estimación ML (*ML estimate*: la integral no pasa de $M\cdot L$) del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) da $\lvert f^{(n)}(a)\rvert\le\frac{n!}{2\pi}\cdot\frac{M(r)}{r^{n+1}}\cdot2\pi r=\frac{n!\,M(r)}{r^n}$. $\blacksquare$

∎

*Diagrama: **La cota de Cauchy.** A la izquierda, el disco de radio $r$ con $\lvert f\rvert\le M(r)$ en su borde. A la derecha, la cota $n!\,e^r/r^n$ para $f=e^z$ en $a=0$ (escala logarítmica), con $n=1,2,5$: baja hasta un mínimo en $r=n$, de $2{,}718282$; $3{,}694528$ y $5{,}699065$, por encima del valor real $\lvert f^{(n)}(0)\rvert=1$. La cota vale para cualquier $r$ y el truco está en elegirlo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-4))

Esa libertad para elegir $r$ es la que decide el teorema siguiente (**teorema de Liouville**, *Liouville's theorem*): cuando $M$ no depende de $r$, se puede mandar $r$ al infinito.

**Teorema 7.14** (Liouville). Toda función entera y acotada es constante.

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-liouville).** Sea $f$ entera con $\lvert f\rvert\le M$ en todo $\mathbb C$. Para cualquier $a$ y cualquier $r>0$, la desigualdad [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) con $n=1$ da $\lvert f'(a)\rvert\le M/r$. Haciendo $r\to\infty$, $f'(a)=0$ para todo $a$. Una función con derivada nula en todo $\mathbb C$ (conexo) es constante: $f(z)-f(0)=\int_0^1f'(tz)\,z\,dt=0$. $\blacksquare$

∎

*Diagrama: **Por dónde se escapan.** Escala logarítmica del máximo de $\lvert f\rvert$ en $\lvert z\rvert=r$ para $1$, $z^2$, $\operatorname{sen}z$, $e^z$ y $e^{-z^2}$. Solo la constante se queda en $1$. $\operatorname{sen}z$ sube como $e^r/2$ por el eje imaginario ($\lvert\operatorname{sen}(iy)\rvert=\operatorname{senh}y=10{,}0179$ en $y=3$), $e^z$ por el eje real positivo, y $e^{-z^2}$ como $e^{r^2}$ por el eje imaginario ($\lvert e^{-(iy)^2}\rvert=e^{y^2}=8103{,}08$ en $y=3$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-5))

Es un teorema de rigidez: **en el plano no hay funciones holomorfas de «campana»**, como $e^{-x^2}$, que se aplanen en todas las direcciones. Toda función entera no constante, como $\operatorname{sen}z$, $e^z$ o $e^{-z^2}$, tiene que escaparse por alguna dirección, aunque en la recta real parezca buena. Por eso $e^{-\lvert z\rvert^2}$, que es acotada y no constante, no es holomorfa, y $1/(1+z^2)$, acotada lejos del origen, tiene que fallar en algún punto (falla en $\pm i$).

**Observación 7.15** (Liouville con crecimiento). La misma demostración (la **desigualdad de Cauchy**, *Cauchy estimates*, con $n=1$ y $r\to\infty$) prueba más: si $f$ es entera y $\lvert f(z)\rvert\le A+B\lvert z\rvert^k$ para todo $z$, entonces $f$ es un polinomio de grado $\le k$ (la desigualdad [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) da $f^{(n)}(0)=0$ para $n>k$; es el ejercicio 4). Y el teorema es la pieza detrás de un resultado de otro curso: en [Análisis funcional, cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html), que el espectro de un operador acotado de un espacio de Hilbert complejo no es vacío se prueba con Liouville aplicado a la resolvente (*resolvent*, $(zI-A)^{-1}$).

## El teorema fundamental del álgebra en tres líneas

**Teorema 7.16** (teorema fundamental del álgebra). Todo polinomio no constante $p(z)=c_nz^n+\dots+c_0$ con coeficientes complejos tiene una raíz en $\mathbb C$. (En inglés, *fundamental theorem of algebra*.)

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-fta).** Si $p$ no tuviera ninguna raíz, $g=1/p$ sería entera. Como $\lvert p(z)\rvert\ge\lvert z\rvert^n\bigl(\lvert c_n\rvert-\sum_{k<n}\lvert c_k\rvert\lvert z\rvert^{k-n}\bigr)\to\infty$, existe $R$ con $\lvert g\rvert\le1$ fuera de $\overline D(0,R)$, y adentro $g$ es continua en un compacto, luego acotada. Por Liouville $g$ es constante, luego $p$ también: contradicción. $\blacksquare$

∎

Por inducción (dividir por $z-z_1$, que da un cociente de grado $n-1$) sale que un polinomio de grado $n$ es $c_n\prod_{j=1}^n(z-z_j)$ y tiene **exactamente $n$ raíces** contadas con multiplicidad. El teorema no dice dónde están.

**Observación 7.17** (La galería). $p(z)=z^5+3z+1$ entra en este capítulo como el polinomio que el teorema deja sin resolver: sus cinco raíces son $-0{,}331989$ (la única real) y $-0{,}839072\pm0{,}943852i$ y $1{,}005067\pm0{,}937259i$, de módulos $0{,}3320$; $1{,}2629$ y $1{,}3743$. No hay fórmula con radicales para su grado, pero la desigualdad triangular ya la acota: si $\lvert z\rvert\ge2$, $\lvert p(z)\rvert\ge\lvert z\rvert^5-3\lvert z\rvert-1\ge32-7=25>0$, así que las cinco raíces están en $\lvert z\rvert<2$. La única que cae en $\lvert z\rvert<1$ se cuenta con Rouché en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), y vuelve allí.

*Diagrama: **El polinomio $z^5+3z+1$ en el plano.** Coloreado de dominio en $[-2,2]^2$: cada raíz es un punto donde los colores dan una vuelta antihoraria. Las circunferencias $\lvert z\rvert=1$ y $\lvert z\rvert=2$ separan la raíz real $-0{,}331989$, las cuatro complejas y el exterior sin raíces.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-6))

En las bibliotecas numéricas, `numpy.roots` calcula las raíces de $p$ como los valores propios de su matriz compañera (*companion matrix*, cuyo polinomio característico es $p$); el teorema garantiza que son $n$ y no menos.

## El principio del módulo máximo

> **Imagínalo así.** El módulo $\lvert f\rvert$ de una función holomorfa es un relieve sobre el plano. ¿Puede haber una cima en el interior de un disco, que supere a todo lo que la rodea? El laboratorio permite subir por la colina desde cualquier punto.

> **Laboratorio interactivo: El módulo |f| como relieve sobre el plano: busca una cima en el interior**
>
> Elige $f$ y el radio $\rho$ del disco. A la izquierda, el relieve de $\lvert f\rvert$ (más alto = más intenso; gíralo con el deslizador); a la derecha, la vista de arriba, con líneas de nivel. Arrastra $z_0$ por la vista de arriba o ponlo al azar, y pulsa «Subir la colina»: sube por la pendiente más fuerte hasta que ya no puede, y el recuento anota dónde termina cada subida. Prueba todas las funciones, también la última, que no es holomorfa.
>
> Arrastra z₀ por la vista de arriba (o usa «Poner z₀ al azar») y lee |f(z₀)|. El botón sube por la colina de |f| con pasos cada vez más cortos hasta que ya no se puede subir más; cuenta dónde termina cada subida. Prueba varias funciones, varios radios y varios puntos de partida.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-4

Para entender lo que pasó en el laboratorio hace falta un caso particular de la fórmula de Cauchy: el del centro de la circunferencia.

**Teorema 7.18** (propiedad del valor medio). Si $f$ es holomorfa en $\Omega\supset\overline D(a,r)$, entonces

$$
f(a)=\frac1{2\pi}\int_0^{2\pi}f\bigl(a+re^{it}\bigr)\,dt .\tag{7.8}
$$

**Demostración · [Teorema 7.18](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-valor-medio).** Es la fórmula [(7.2)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-promedio) con $z=a$: el peso $re^{it}/(a+re^{it}-a)$ vale $1$. $\blacksquare$

∎

La **propiedad del valor medio** (*mean value property*) dice que el valor en el centro es el promedio de los valores en el borde. Un promedio no puede superar al mayor de los valores promediados: de eso sale el **principio del módulo máximo** (*maximum modulus principle*).

**Lema 7.19** (constante en un disco, constante en la región). Si $f$ es holomorfa en una región $\Omega$ y $f'=0$ en un disco $D\subset\Omega$, entonces $f$ es constante en $\Omega$.

**Demostración · [Lema 7.19](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-const-region).** Sea $A=\{z\in\Omega:f^{(n)}(z)=0\ \text{para todo }n\ge1\}$. No es vacío, pues contiene a $D$. Es cerrado en $\Omega$, porque cada $f^{(n)}$ es continua. Es abierto: si $z_0\in A$, el desarrollo [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor) en $z_0$ solo tiene el término constante, así que $f$ es constante en un disco alrededor de $z_0$ y todas sus derivadas se anulan allí. Como $\Omega$ es conexa, $A=\Omega$; entonces $f$ es localmente constante y, por conexidad, constante. $\blacksquare$

∎

**Teorema 7.20** (principio del módulo máximo). Sea $f$ holomorfa en una región $\Omega$. Si $\lvert f\rvert$ tiene un máximo local en $a\in\Omega$, entonces $f$ es constante.

**Demostración · [Teorema 7.20](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-maximo).** Sea $\rho>0$ con $\lvert f(z)\rvert\le\lvert f(a)\rvert$ en $D(a,\rho)\subset\Omega$. Para $0<r<\rho$, por [(7.8)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-media),

$$
\lvert f(a)\rvert\le\frac1{2\pi}\int_0^{2\pi}\lvert f(a+re^{it})\rvert\,dt\le\lvert f(a)\rvert ,
$$

así que $\int_0^{2\pi}\bigl(\lvert f(a)\rvert-\lvert f(a+re^{it})\rvert\bigr)dt=0$, con integrando continuo y no negativo: es idénticamente cero. Entonces $\lvert f\rvert=\lvert f(a)\rvert=c$ en todos los círculos de radio $r<\rho$, es decir, en $D(a,\rho)$. Si $c=0$, $f=0$ ahí. Si $c>0$, de $u^2+v^2=c^2$ se deriva respecto de $x$ y de $y$: $uu_x+vv_x=0$ y $uu_y+vv_y=0$; con Cauchy-Riemann ($u_y=-v_x$, $v_y=u_x$) la segunda dice $-uv_x+vu_x=0$. El sistema en $(u_x,v_x)$ tiene determinante $-(u^2+v^2)=-c^2\ne0$, así que $u_x=v_x=0$ y $f'=u_x+iv_x=0$ en $D(a,\rho)$: $f$ es constante en el disco. Por el [Lema 7.19](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-const-region), $f$ es constante en toda la región $\Omega$. $\blacksquare$

∎

*Diagrama: **El máximo vive en el borde.** A la izquierda, el disco cerrado $\lvert z\rvert\le1$ con $z=1$ (donde $\lvert e^z\rvert$ es máximo, igual a $e=2{,}718282$), $z=-1$ (el mínimo, $1/e=0{,}367879$) y un punto interior $z_0=0{,}3+0{,}4i$. A la derecha, la imagen del disco por $e^z$, que queda entre las circunferencias $\lvert w\rvert=1/e$ y $\lvert w\rvert=e$ y las toca solo en puntos del borde.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-7))

**Corolario 7.21** (forma débil, mínimo y parte real). Sea $\Omega$ acotada, $f$ continua en $\overline\Omega$ y holomorfa en $\Omega$. Entonces $\max_{\overline\Omega}\lvert f\rvert$ se alcanza en la frontera. Si además $f$ no se anula en $\Omega$, $\lvert f\rvert$ también alcanza su mínimo en la frontera. Y si $f$ es holomorfa en una región y no constante, $\operatorname{Re}f$ no tiene máximos locales.

**Demostración · [Corolario 7.21](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-max-debil).** El máximo existe por compacidad. Si se alcanza en un punto interior, es un máximo local y $f$ es constante en cada componente del interior; por continuidad tiene el mismo valor en un punto de su frontera, que no es vacía por ser acotada. Para el mínimo, se aplica lo anterior a $1/f$. Para $\operatorname{Re}f$: $\lvert e^{f}\rvert=e^{\operatorname{Re}f}$, y $e^f$ es holomorfa; un máximo local de $\operatorname{Re}f$ es uno de $\lvert e^f\rvert$, y entonces $e^f$ es constante y $f'=0$. $\blacksquare$

∎

Dos advertencias. La forma débil necesita una región **acotada**: $f(z)=e^{-iz}$ es holomorfa en el semiplano superior $\mathbb H$ y continua hasta el eje real, donde $\lvert f\rvert=1$, pero $\lvert f(x+iy)\rvert=e^{y}$ no está acotada adentro (el principio de Phragmén-Lindelöf agrega condiciones de crecimiento para esos casos). Y la condición «sin ceros» del mínimo es necesaria: $f(z)=z$ tiene $\lvert f\rvert=0$ adentro del disco, en $0$.

> **En la práctica.** **Dónde se usa el principio.** En teoría de control, la norma $H^\infty$ (*H-infinity norm*) de un sistema estable (el mayor valor de la ganancia $\lvert H(s)\rvert$ en todas las frecuencias) se calcula sobre el eje imaginario, porque $H$ es holomorfa y acotada en el semiplano derecho y el máximo de $\lvert H\rvert$ está en la frontera. En electrostática y flujos potenciales, la parte real $\operatorname{Re}f$ de una función holomorfa es un potencial sin máximos interiores, y la temperatura de equilibrio de la analogía de arriba no tiene puntos calientes dentro de la habitación. En los asistentes de demostración (*proof assistants*, programas que comprueban demostraciones paso a paso), `mathlib`, la biblioteca de Lean, tiene el módulo máximo como `Complex.eqOn_of_isPreconnected_of_isMaxOn_norm`.

## El lema de Schwarz

> **Imagínalo así.** Una función que lleva el disco unidad dentro de sí mismo y deja fijo el centro puede girar y comprimir hacia el centro, pero no estirar: ¿cuánto se puede alejar un punto de su sitio?

**Teorema 7.22** (lema de Schwarz). Sea $f:\mathbb D\to\mathbb D$ holomorfa con $f(0)=0$. Entonces $\lvert f(z)\rvert\le\lvert z\rvert$ para todo $z\in\mathbb D$ y $\lvert f'(0)\rvert\le1$. Si $\lvert f(z_0)\rvert=\lvert z_0\rvert$ para algún $z_0\ne0$, o si $\lvert f'(0)\rvert=1$, entonces $f(z)=e^{i\varphi}z$ para una constante real $\varphi$.

La idea: dividir por $z$ quita el cero y deja una función con $\lvert g\rvert\le1/r$ sobre cada círculo; el módulo máximo la baja a $1$ adentro.

**Demostración · [Teorema 7.22](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-schwarz).** Por Taylor, $f(z)=\sum_{n\ge1}c_nz^n$ en $\mathbb D$, así que $g(z)=f(z)/z=\sum_{n\ge1}c_nz^{n-1}$ (con $g(0)=f'(0)$) es holomorfa en $\mathbb D$. Si $0<r<1$ y $\lvert z\rvert=r$, $\lvert g(z)\rvert=\lvert f(z)\rvert/r<1/r$. Por el [Corolario 7.21](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-max-debil) en $\overline D(0,r)$, $\lvert g(z)\rvert\le1/r$ para $\lvert z\rvert\le r$. Fijado $z\in\mathbb D$, haciendo $r\to1$ queda $\lvert g(z)\rvert\le1$: $\lvert f(z)\rvert\le\lvert z\rvert$ y $\lvert f'(0)\rvert=\lvert g(0)\rvert\le1$. Si $\lvert f(z_0)\rvert=\lvert z_0\rvert$ con $z_0\ne0$, o $\lvert f'(0)\rvert=1$, entonces $\lvert g\rvert$ vale $1$ en un punto de $\mathbb D$ y nunca pasa de $1$: tiene un máximo interior, así que $g$ es constante, $g\equiv e^{i\varphi}$, y $f(z)=e^{i\varphi}z$. $\blacksquare$

∎

**Observación 7.23** (La galería). La función de este capítulo para el lema es $f(z)=z\,\frac{z-0{,}5}{1-0{,}5z}$: lleva el disco en el disco, fija el $0$ y cumple $f'(0)=-0{,}5$, de modo que no hay igualdad: $\lvert f(0{,}8i)\rvert=0{,}700739\le0{,}8$ y, en las circunferencias de radio $0{,}3$; $0{,}6$ y $0{,}9$, el máximo de $\lvert f\rvert$ es $0{,}208696$; $0{,}507692$ y $0{,}868966$. Vuelve aquí $C(z)=\frac{z-i}{z+i}$ (Cayley, cap. 3), que lleva el semiplano superior al disco con $C(i)=0$ y permite pasar el lema a otro dominio.

*Diagrama: **Schwarz con $f(z)=z(z-0{,}5)/(1-0{,}5z)$.** A la izquierda, el disco con las circunferencias de radio $0{,}3$; $0{,}6$ y $0{,}9$. A la derecha, la imagen de cada una (trazo continuo) junto a la circunferencia del mismo radio (punteada): cada imagen queda dentro de la suya. El punto $z=0{,}8i$ va a $f(z)=-0{,}4138-0{,}5655i$, de módulo $0{,}7007<0{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-8))

> **Laboratorio interactivo: Aplica funciones del disco en el disco con f(0) = 0 y mira f(z) quedar siempre dentro del círculo de radio |z|: el lema de Schwarz**
>
> Elige una función del disco en el disco con $f(0)=0$ (o una de las dos de comparación), arrastra $z$ y mira $f(z)$ y la imagen de toda la circunferencia $\lvert\zeta\rvert=\lvert z\rvert$ frente al círculo del mismo radio. La lectura revisa $3\,600$ puntos del disco y da el mayor cociente $\lvert f(z)\rvert/\lvert z\rvert$ y $\lvert f'(0)\rvert$. Con $z(z-a)/(1-az)$ y $a=0{,}5$ da $f'(0)=-0{,}5$. Con $a\to\pm1$ el cociente máximo se acerca a $1$.
>
> Arrastra z por el disco de la izquierda (o usa los deslizadores). A la derecha, el punto f(z) y la imagen de toda la circunferencia |ζ| = |z| (curva azul) frente al círculo de radio |z| (punteado, verde). Cambia de función, o mueve a en la primera.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-5

La consecuencia más famosa es la descripción de todas las transformaciones del disco que lo llevan a sí mismo sin romperlo; son transformaciones de Möbius, como las del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html).

**Proposición 7.24** (automorfismos del disco). Para $a\in\mathbb D$, $\varphi_a(z)=\dfrac{z-a}{1-\bar az}$ es una biyección holomorfa de $\mathbb D$ en $\mathbb D$, con inversa $\varphi_{-a}$ y $\varphi_a(a)=0$. Las biyecciones holomorfas de $\mathbb D$ en $\mathbb D$ (los **automorfismos**, *disc automorphisms*, cuya inversa también es holomorfa, hecho que el cap. 11 prueba) son exactamente las $z\mapsto e^{i\theta}\varphi_a(z)$ con $\theta\in\mathbb R$, $a\in\mathbb D$.

**Demostración · [Proposición 7.24](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-aut).** Que $\varphi_a$ es una biyección de $\mathbb D$ en sí mismo con inversa $\varphi_{-a}$ está demostrado en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-disco). Las rotaciones $e^{i\theta}z$ también son automorfismos. Recíprocamente, sea $f$ un automorfismo y $c=f(0)$. Entonces $g=\varphi_c\circ f$ es un automorfismo con $g(0)=0$, y también $g^{-1}$. Por Schwarz, $\lvert g(z)\rvert\le\lvert z\rvert$ y $\lvert g^{-1}(w)\rvert\le\lvert w\rvert$; con $w=g(z)$ la segunda dice $\lvert z\rvert\le\lvert g(z)\rvert$. Luego $\lvert g(z)\rvert=\lvert z\rvert$ y $g(z)=e^{i\theta}z$. Entonces $f=\varphi_{-c}(e^{i\theta}z)=\dfrac{e^{i\theta}z+c}{1+\bar c\,e^{i\theta}z}=e^{i\theta}\varphi_a(z)$ con $a=-c\,e^{-i\theta}$. $\blacksquare$

∎

**Proposición 7.25** (Schwarz en el semiplano). Si $f:\mathbb H\to\mathbb D$ es holomorfa y $f(i)=0$, entonces $\lvert f(z)\rvert\le\lvert C(z)\rvert=\Bigl\lvert\dfrac{z-i}{z+i}\Bigr\rvert$ para todo $z\in\mathbb H$.

**Demostración · [Proposición 7.25](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-schwarz-cayley).** $C$ es una biyección holomorfa de $\mathbb H$ en $\mathbb D$ (cap. 3) con $C(i)=0$. La función $g=f\circ C^{-1}:\mathbb D\to\mathbb D$ es holomorfa con $g(0)=f(i)=0$. Por Schwarz, $\lvert g(w)\rvert\le\lvert w\rvert$; con $w=C(z)$ queda $\lvert f(z)\rvert\le\lvert C(z)\rvert$. $\blacksquare$

∎

Hay una versión invariante, el **lema de Schwarz-Pick** (*Schwarz-Pick lemma*): si $f:\mathbb D\to\mathbb D$ es holomorfa, $\dfrac{\lvert f'(z)\rvert}{1-\lvert f(z)\rvert^2}\le\dfrac1{1-\lvert z\rvert^2}$; es decir, $f$ no aumenta la distancia de Poincaré del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html). Con $a=f(z)$, la función $g=\varphi_a\circ f\circ\varphi_{-z}$ lleva $\mathbb D$ en $\mathbb D$ y fija $0$, así que por Schwarz $\lvert g'(0)\rvert\le1$; y como $\varphi_a'(a)=1/(1-\lvert a\rvert^2)$ y $\varphi_{-z}'(0)=1-\lvert z\rvert^2$, la regla de la cadena da $\lvert g'(0)\rvert=\lvert f'(z)\rvert(1-\lvert z\rvert^2)/(1-\lvert f(z)\rvert^2)\le1$.

## Convergencia uniforme de funciones analíticas (Weierstrass)

> **Imagínalo así.** En los reales, una sucesión de funciones lisas puede aproximar tan bien como se quiera una función con una esquina: los polinomios se acercan uniformemente a $\lvert x\rvert$ en $[-1,1]$ (teorema de aproximación de Weierstrass) y el límite no es derivable. En el plano complejo la rigidez de las secciones anteriores impide eso: si las holomorfas convergen bien, el límite hereda la holomorfía y las derivadas.

Una sucesión $f_n$ converge **uniformemente sobre compactos** (*locally uniformly*) en $\Omega$ si converge uniformemente en cada subconjunto compacto de $\Omega$. Es la noción natural: no pide uniformidad hasta el borde.

**Teorema 7.26** (Weierstrass). Sean $f_n$ holomorfas en $\Omega$ que convergen a $f$ uniformemente sobre compactos. Entonces $f$ es holomorfa en $\Omega$ y, para todo $k\ge1$, $f_n^{(k)}\to f^{(k)}$ uniformemente sobre compactos.

**Demostración · [Teorema 7.26](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-weierstrass).** *Holomorfa.* $f$ es continua por ser límite uniforme local de continuas. Si $T$ es un triángulo cerrado dentro de un disco $D\subset\Omega$, $\oint_{\partial T}f=\lim\oint_{\partial T}f_n=0$ por la convergencia uniforme en el compacto $\partial T$ y por Goursat para triángulos ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)). Por el teorema de Morera (cap. 6), $f$ es holomorfa en $D$, luego en $\Omega$.

*Derivadas.* Sea $K\subset\Omega$ compacto y $\rho>0$ con $\rho<\tfrac13d(K,\mathbb C\setminus\Omega)$. El conjunto $K'=\{w:d(w,K)\le2\rho\}$ es compacto y está en $\Omega$. Para $z\in K$ y $\gamma_z:\lvert w-z\rvert=2\rho$, que está en $K'$, la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) da

$$
\lvert f_n^{(k)}(z)-f^{(k)}(z)\rvert=\frac{k!}{2\pi}\Bigl\lvert\oint_{\gamma_z}\frac{f_n(w)-f(w)}{(w-z)^{k+1}}dw\Bigr\rvert\le\frac{k!}{(2\rho)^{k}}\max_{K'}\lvert f_n-f\rvert\to0,
$$

y la cota no depende de $z\in K$. $\blacksquare$

∎

**Ejemplo 7.27** (las sumas parciales de 1/(1 − z)). Sea $S_N(z)=\sum_{k=0}^Nz^k$. En $\overline D(0,\rho)$ con $\rho<1$, $\lvert S_N(z)-\frac1{1-z}\rvert=\frac{\lvert z\rvert^{N+1}}{\lvert1-z\rvert}\le\frac{\rho^{N+1}}{1-\rho}$, que baja a $0$: con $\rho=0{,}8$, vale $1{,}31$; $0{,}430$; $0{,}0461$ y $5{,}32\cdot10^{-4}$ con $N=5,10,20,40$. Por Weierstrass, $S_N'\to\frac1{(1-z)^2}$: en $z=0{,}5$, $S_N'(0{,}5)=3{,}5625$; $3{,}976562$ y $3{,}999958$ para $N=5,10,20$, hacia $4$. En todo $\mathbb D$ la convergencia **no** es uniforme: cerca de $1$, $\lvert z\rvert^{N+1}/\lvert1-z\rvert$ no está acotada.

*Diagrama: **Uniforme en un compacto, no en el disco.** Error $\lvert S_N(x)-1/(1-x)\rvert=x^{N+1}/(1-x)$ en escala logarítmica para $N=5,10,20,40$. En el compacto $[0;0{,}8]$ (sombreado) el error máximo baja de $1{,}31$ a $5{,}32\cdot10^{-4}$; en $[0;0{,}95]$ baja muy despacio, de $14{,}7$ a $2{,}44$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-9))

Dos usos inmediatos. Una serie de funciones holomorfas que converge uniformemente sobre compactos se **deriva término a término**, sin las condiciones extra del análisis real ([Sucesiones y series, cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html)). Y $\bar z$ no es límite uniforme de polinomios en ningún abierto: el límite sería holomorfo, y $\oint_{\lvert z\rvert=1}\bar z\,dz=2\pi i\ne0$ lo descarta por Morera. El teorema de Hurwitz (cap. 11) dice qué pasa con los ceros del límite.

*Diagrama: **Qué implica qué.** Arriba, el teorema de Cauchy en un disco y Morera (cap. 6). De Cauchy sale la fórmula integral. Rama azul: derivadas de todos los órdenes, Taylor (holomorfa es analítica), desigualdad de Cauchy, Liouville y teorema fundamental del álgebra. Rama verde: valor medio, módulo máximo, Schwarz y automorfismos del disco. Rama naranja: Morera y la fórmula dan Weierstrass.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-10))

> **En la práctica.** **Dónde vive todo esto.** La suma de la fórmula de Cauchy calcula derivadas de alto orden de funciones analíticas sin diferencias finitas (error geométrico y sin restar números casi iguales), y es la FFT de `numpy.fft.fft` sobre la función muestreada en un círculo: da los coeficientes de Taylor. La misma idea, con la resolvente $(zI-A)^{-1}$ en lugar de $1/(w-z)$, define $f(A)=\frac1{2\pi i}\oint f(z)(zI-A)^{-1}dz$, un método conocido para funciones de matrices como $e^A$. Las raíces de `numpy.roots` son $n$ por el teorema fundamental. En Lean, `mathlib` tiene `Differentiable.apply_eq_apply_of_bounded` (Liouville), `Complex.exists_root` (fundamental del álgebra) y `Complex.norm_le_norm_of_mapsTo_ball` (Schwarz).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Calcula $\oint_{\lvert z\rvert=2}\dfrac{e^z}{z-1}\,dz$ y $\oint_{\lvert z\rvert=1}\dfrac{\cos z}{z^3}\,dz$.

**Pista.** En cada una identifica $g$, el punto $a$ y $n$ de la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas); $a$ debe estar dentro del círculo.

**Solución.** En la primera, $g=e^z$, $a=1$ (dentro de $\lvert z\rvert=2$), $n=0$: $2\pi i\,e=17{,}0795\,i$. En la segunda, $g=\cos z$, $a=0$, $n=2$: $\frac{2\pi i}{2!}g''(0)=\pi i\cdot(-\cos0)=-\pi i$. (Se comprueba con el trapecio: $-3{,}141593\,i$.)

**Ejercicio 7.2** ★☆☆. Halla el radio de convergencia de la serie de Taylor de $\dfrac1{z^2-2z+2}$ centrada en $0$ y centrada en $1$, sin calcular coeficientes.

**Pista.** Las raíces del denominador son $1\pm i$; el radio es la distancia del centro a la singularidad más cercana.

**Solución.** En $0$: la distancia a $1\pm i$ es $\sqrt2=1{,}414214$. En $1$: la distancia a $1\pm i$ es $1$. En los dos casos, la función es holomorfa en el disco abierto de ese radio, y el corolario da que el radio no es mayor porque la función no está acotada cerca de $1\pm i$.

**Ejercicio 7.3** ★★☆. Prueba, con la fórmula del valor medio, que $\displaystyle\int_0^{2\pi}e^{\cos t}\cos(\operatorname{sen}t)\,dt=2\pi$.

**Pista.** Aplica [(7.8)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-media) a $f=e^z$ con $a=0$ y $r=1$, y toma la parte real.

**Solución.** $e^{e^{it}}=e^{\cos t+i\operatorname{sen}t}=e^{\cos t}\bigl(\cos(\operatorname{sen}t)+i\operatorname{sen}(\operatorname{sen}t)\bigr)$. La propiedad del valor medio da $1=f(0)=\frac1{2\pi}\int_0^{2\pi}e^{e^{it}}dt$. La parte real es $\int_0^{2\pi}e^{\cos t}\cos(\operatorname{sen}t)dt=2\pi$ (numéricamente, $6{,}283185$), y la imaginaria, $\int_0^{2\pi}e^{\cos t}\operatorname{sen}(\operatorname{sen}t)dt=0$.

**Ejercicio 7.4** ★★☆. Sea $f$ entera con $\lvert f(z)\rvert\le A+B\lvert z\rvert^k$ para todo $z$. Demuestra que $f$ es un polinomio de grado $\le k$.

**Pista.** Usa la desigualdad de Cauchy en $a=0$ para $n>k$ y haz $r\to\infty$; después el desarrollo de Taylor, que en una entera vale en todo $\mathbb C$.

**Solución.** Para $n>k$, [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) da $\lvert f^{(n)}(0)\rvert\le n!\,(A+Br^k)/r^n\to0$ cuando $r\to\infty$, porque $n>k$. Entonces $f^{(n)}(0)=0$ para $n>k$ y el desarrollo de Taylor, válido en todo $\mathbb C$ por ser $f$ entera, es un polinomio de grado $\le k$.

**Ejercicio 7.5** ★★☆. Sea $f$ entera con $\operatorname{Re}f(z)\ge0$ para todo $z$. Demuestra que $f$ es constante.

**Pista.** Mira $g=e^{-f}$ y calcula $\lvert g\rvert$.

**Solución.** $\lvert e^{-f}\rvert=e^{-\operatorname{Re}f}\le1$: $g$ es entera y acotada, luego constante por Liouville. Entonces $g'=-f'e^{-f}=0$ y, como $e^{-f}\ne0$, $f'=0$: $f$ es constante.

**Ejercicio 7.6** ★★☆. Halla el máximo de $\lvert z^2-1\rvert$ en el disco cerrado $\lvert z\rvert\le1$ y di en qué puntos se alcanza.

**Pista.** El máximo está en el borde: parametriza $z=e^{i\theta}$ y calcula $\lvert e^{2i\theta}-1\rvert$.

**Solución.** Por el módulo máximo, está en $\lvert z\rvert=1$. Allí, $\lvert e^{2i\theta}-1\rvert=2\lvert\operatorname{sen}\theta\rvert$, que vale $2$ en $\theta=\pm\pi/2$, es decir, en $z=\pm i$. El máximo es $2$. (En el interior, en $z=0$, $\lvert z^2-1\rvert=1$, y en $z=\pm1$ vale $0$.)

**Ejercicio 7.7** ★★★. Sea $f$ entera con $\lvert f(z)\rvert\le\lvert z\rvert$ para todo $z$. Demuestra que $f(z)=cz$ con $\lvert c\rvert\le1$.

**Pista.** $f(0)=0$; considera $g(z)=f(z)/z$, que es entera. ¿Está acotada?

**Solución.** De $\lvert f(0)\rvert\le0$, $f(0)=0$. Por Taylor, $g(z)=f(z)/z$ (con $g(0)=f'(0)$) es entera y $\lvert g\rvert\le1$ en $z\ne0$, luego en todo $\mathbb C$. Por Liouville $g\equiv c$, con $\lvert c\rvert\le1$, y $f(z)=cz$.

**Ejercicio 7.8** ★★★. Demuestra que $f(z)=\sum_{n\ge1}z^n/n^2$ es holomorfa en $\mathbb D$ y que $f'(z)=\sum_{n\ge1}z^{n-1}/n$ allí. ¿Qué pasa con la serie derivada en $z=1$?

**Pista.** Las sumas parciales son polinomios; en $\overline D(0,\rho)$ con $\rho<1$ usa el criterio $M$ de Weierstrass con $\rho^n/n^2$.

**Solución.** En $\overline D(0,\rho)$, $\lvert z^n/n^2\rvert\le\rho^n/n^2$, serie convergente: la convergencia es uniforme en cada disco cerrado de radio $\rho<1$, es decir, sobre compactos de $\mathbb D$. Por Weierstrass el límite es holomorfo y se deriva término a término, lo que da $\sum z^{n-1}/n$. En $z=1$ la serie original converge ($\sum1/n^2=\pi^2/6$) pero la derivada es la armónica $\sum1/n$, que diverge: Weierstrass no se extiende al borde.

## Con la IA

### Prompt para la IA: Ponme a prueba con Cauchy

```
Dame una integral de contorno de la forma $\oint_\gamma g(w)/(w-a)^{n+1}\,dw$ con un $\gamma$ que yo tenga que dibujar, y yo decidiré si $a$ está adentro, si $g$ es holomorfa y qué vale la integral. Corrige cada paso y, si me equivoco, dime cuál de las condiciones fallaba, sin darme el resultado.
```

### Prompt para la IA: Revisa mi demostración de Liouville

```
Te voy a pasar mi demostración de que una función entera y acotada es constante. Revisa que use la desigualdad de Cauchy con $n=1$, que diga por qué el $r$ se puede mandar al infinito y qué pasa si la cota depende de $r$. Señala el primer error sin darme la demostración.
```

## La idea clave

La fórmula integral de Cauchy expresa cada valor del interior de un disco como una integral de los valores del borde. Derivar bajo la integral da derivadas de todos los órdenes y el desarrollo de Taylor, así que holomorfa y analítica son lo mismo y el radio de convergencia es la distancia a la singularidad más cercana. Acotar la integral da la desigualdad de Cauchy y de ahí Liouville y el teorema fundamental del álgebra; promediar da el valor medio, el módulo máximo y Schwarz; y el límite uniforme de holomorfas es holomorfo. **Una función holomorfa queda determinada en el interior por sus valores en el borde.**

## Pruébate

### Pruébate

- **¿Qué dice la fórmula integral de Cauchy?**
  Respuesta: Que $f(z)=\frac1{2\pi i}\oint_\gamma\frac{f(w)}{w-z}dw$ para $z$ dentro de $\gamma$, con $f$ holomorfa en y dentro de $\gamma$.
- **¿Qué dice la desigualdad de Cauchy?**
  Respuesta: Que $\lvert f^{(n)}(a)\rvert\le n!\,M(r)/r^n$, con $M(r)$ el máximo de $\lvert f\rvert$ en el círculo de radio $r$ alrededor de $a$.
- **¿Cómo se deduce Liouville de la desigualdad de Cauchy?**
  Respuesta: Si $\lvert f\rvert\le M$ en todo el plano, $\lvert f'(a)\rvert\le M/r$ para todo $r$; con $r\to\infty$, $f'=0$.
- **¿Cómo prueba Liouville el teorema fundamental del álgebra?**
  Respuesta: Un polinomio sin raíces tendría $1/p$ entera y acotada (tiende a $0$ en el infinito), luego constante, lo que es absurdo.
- **¿Por qué $\lvert f\rvert$ no tiene máximos locales en el interior?**
  Respuesta: Porque $f(a)$ es el promedio de $f$ sobre los círculos alrededor de $a$, y un promedio no supera al mayor valor; la igualdad obliga a $\lvert f\rvert$ constante y luego a $f$ constante.
- **¿Qué afirma el lema de Schwarz?**
  Respuesta: Si $f$ lleva el disco en el disco con $f(0)=0$, entonces $\lvert f(z)\rvert\le\lvert z\rvert$ y $\lvert f'(0)\rvert\le1$, con igualdad solo si $f$ es una rotación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema pequeño de Picard y cómo generaliza el de Liouville?
   Pista: busca «little Picard theorem entire function omits two values».
2. ¿Qué es el núcleo de Poisson y cómo da una función armónica en el disco a partir de sus valores en el borde?
   Pista: busca «Poisson kernel harmonic function unit disc».
3. ¿Qué dice el teorema de Koebe sobre el tamaño de la imagen de una función inyectiva del disco?
   Pista: busca «Koebe quarter theorem univalent function».
4. ¿Qué dice el teorema de los tres círculos de Hadamard y cómo refina el módulo máximo?
   Pista: busca «Hadamard three-circle theorem».
5. ¿Qué es una familia normal de funciones holomorfas y qué dice el teorema de Montel?
   Pista: busca «Montel theorem normal family».

## Para saber más

### Para saber más

- [Cauchy's integral formula](https://en.wikipedia.org/wiki/Cauchy%27s_integral_formula) · la fórmula y sus derivadas, en inglés
- [Cauchy's estimate](https://en.wikipedia.org/wiki/Cauchy%27s_estimate) · la desigualdad de Cauchy, en inglés
- [Liouville's theorem (complex analysis)](https://en.wikipedia.org/wiki/Liouville%27s_theorem_%28complex_analysis%29) · el teorema y sus aplicaciones, en inglés
- [Fundamental theorem of algebra](https://en.wikipedia.org/wiki/Fundamental_theorem_of_algebra) · enunciado y demostraciones, en inglés
- [Maximum modulus principle](https://en.wikipedia.org/wiki/Maximum_modulus_principle) · el principio, el mínimo y variantes, en inglés
- [Schwarz lemma](https://en.wikipedia.org/wiki/Schwarz_lemma) · el lema y los automorfismos del disco, en inglés
- [Morera's theorem](https://en.wikipedia.org/wiki/Morera%27s_theorem) · la recíproca de Cauchy-Goursat, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · raíces de un polinomio como valores propios de la matriz compañera, en inglés
- [numpy.fft.fft](https://numpy.org/doc/stable/reference/generated/numpy.fft.fft.html) · la FFT, en inglés
- [Mathlib: teorema de Liouville](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Complex/Liouville.html) · el teorema formalizado en Lean, en inglés
