---
titulo: "Integración compleja y el teorema de Cauchy"
curso: "Variable compleja"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integración compleja y el teorema de Cauchy

*Hasta aquí las funciones holomorfas se derivaban. Ahora se integran, y aparece el primer milagro del curso: la integral de una función holomorfa sobre un camino cerrado es cero, y la de 1/z da 2πi sin importar el camino. Este capítulo define la integral sobre un camino y prueba que no depende de cómo se parametrice, la acota con la estimación ML (*ML estimate*: el valor de la integral no pasa del producto M·L, el máximo de |f| por la longitud del camino), demuestra por completo el teorema de Goursat (la integral sobre el borde de un rectángulo es cero), deduce de él el teorema de Cauchy en un disco y la existencia de primitiva, prueba el recíproco de Morera y define el índice (el número de vueltas) de una curva alrededor de un punto, con la prueba de que es un entero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los [capítulos anteriores](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) se derivó en $\mathbb C$ ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) y se construyeron las funciones elementales. Falta lo que en el cálculo real se da por hecho: integrar. Aquí cambia el paisaje. En $\mathbb R$ se integra sobre un intervalo; en $\mathbb C$ se integra sobre un **camino** del plano, y el resultado puede depender del camino. Que *no* dependa, para las funciones holomorfas, es el teorema central del curso. El coloreado de dominio sigue como hilo ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio)): el tono es el argumento y el brillo el módulo.

## La integral compleja y su invariancia frente a la parametrización

> **Imagínalo así.** Camina por el plano con viento. En cada punto $z$ el viento es un número complejo $f(z)$: su módulo es la fuerza y su argumento, la dirección. Cada paso $\Delta z$ también es un número complejo, y el producto $f(z)\,\Delta z$ **gira y estira** el paso según el viento. Sumar esos productos a lo largo del recorrido es la integral. A diferencia de la integral real, el recorrido importa: dos caminos entre los mismos puntos pueden ver vientos distintos.

**Definición 6.1** (camino y curva cerrada). Un **camino** (*path*) es una función $\gamma:[a,b]\to\mathbb C$ continua y de clase $C^1$ a trozos (hay una partición finita de $[a,b]$ donde $\gamma$ es $C^1$ en cada pedazo, con derivadas laterales). Su **traza** (*trace*) $\gamma^*=\gamma([a,b])$ es la imagen. Es una **curva cerrada** (*closed curve*) si $\gamma(a)=\gamma(b)$. Su **longitud** (*length*) es $L(\gamma)=\int_a^b|\gamma'(t)|\,dt$.

**Definición 6.2** (integral sobre un camino). Si $f$ es continua en $\gamma^*$, la **integral de contorno** (*contour integral*) de $f$ sobre $\gamma$ es

$$
\int_\gamma f(z)\,dz=\int_a^b f(\gamma(t))\,\gamma'(t)\,dt ,\tag{6.1}
$$

una integral real de una función con valores complejos (parte real y parte imaginaria por separado). Cuando $\gamma$ es cerrada se escribe $\oint_\gamma f\,dz$.

La receta tiene cuatro pasos (figura siguiente): parametrizar, derivar, sustituir e integrar en la recta real. Por dentro es el límite de las sumas $\sum f(\xi_k)(z_k-z_{k-1})$ con puntos $z_k=\gamma(t_k)$ cada vez más juntos, que convergen por la continuidad uniforme de $f\circ\gamma$ y la derivabilidad de $\gamma$.

*Diagrama: **La integral compleja.** A la izquierda, un camino $\gamma$ con puntos $z_0,\dots,z_n$, las cuerdas $\Delta z_k=z_k-z_{k-1}$ como flechas y un punto $\xi_k$ del arco; abajo, la suma $\sum f(\xi_k)\Delta z_k\to\int_\gamma f\,dz$. A la derecha, la receta de cuatro pasos para calcularla: parametrizar, derivar, sustituir e integrar en $t$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-1))

Una integral que depende de cómo se *recorre* el camino sería inútil. Pero solo depende del camino como curva orientada.

**Proposición 6.3** (propiedades de la integral). Para $f,g$ continuas en la traza: (i) es lineal, $\int_\gamma(\alpha f+\beta g)\,dz=\alpha\int_\gamma f\,dz+\beta\int_\gamma g\,dz$; (ii) si $\gamma$ se divide en $\gamma_1$ y $\gamma_2$ (el final de uno es el inicio del otro), $\int_\gamma=\int_{\gamma_1}+\int_{\gamma_2}$; (iii) **invariancia**: si $\varphi:[c,d]\to[a,b]$ es $C^1$, creciente, con $\varphi(c)=a$ y $\varphi(d)=b$, y $\tilde\gamma=\gamma\circ\varphi$, entonces $\int_{\tilde\gamma}f\,dz=\int_\gamma f\,dz$; (iv) el camino inverso $\gamma^-(t)=\gamma(a+b-t)$ cumple $\int_{\gamma^-}f\,dz=-\int_\gamma f\,dz$.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-propiedades).** (i) y (ii) son la linealidad y la aditividad de la integral real. (iii) Por la regla de la cadena, $\tilde\gamma'(s)=\gamma'(\varphi(s))\,\varphi'(s)$, y con el cambio de variable $t=\varphi(s)$,

$$
\int_{\tilde\gamma}f\,dz=\int_c^d f(\gamma(\varphi(s)))\,\gamma'(\varphi(s))\,\varphi'(s)\,ds=\int_a^b f(\gamma(t))\,\gamma'(t)\,dt .
$$

(iv) Aquí $\gamma^-(t)=\gamma(\psi(t))$ con $\psi(t)=a+b-t$ decreciente, $\psi'=-1$: el mismo cambio de variable da un signo menos al invertir los límites de integración. $\blacksquare$

∎

*Diagrama: **Invariancia frente a la parametrización.** Dos intervalos de parámetro, $s\in[c,d]$ y $t\in[a,b]$, unidos por una $\varphi$ creciente y de clase $C^1$, recorren el mismo arco con $\tilde\gamma=\gamma\circ\varphi$. La integral vale lo mismo en las dos, por el cambio de variable; al invertir el sentido cambia de signo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-2))

El teorema fundamental del cálculo sigue valiendo, con una condición.

**Proposición 6.4** (teorema fundamental para integrales de contorno). Si $F$ es holomorfa en un abierto $\Omega$, $F'=f$ es continua en $\Omega$ y $\gamma$ es un camino en $\Omega$, entonces $\int_\gamma f\,dz=F(\gamma(b))-F(\gamma(a))$. En particular, si $\gamma$ es cerrado, $\oint_\gamma f\,dz=0$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental).** En cada trozo $C^1$ de $\gamma$, la regla de la cadena da $\frac{d}{dt}F(\gamma(t))=F'(\gamma(t))\gamma'(t)=f(\gamma(t))\gamma'(t)$. Se aplica el teorema fundamental del cálculo a la parte real y a la parte imaginaria de $t\mapsto F(\gamma(t))$ en cada trozo, y se suman los trozos: los valores en los extremos intermedios se cancelan. $\blacksquare$

∎

Una función con **primitiva** (*antiderivative*) $F$ tiene integrales que solo ven los extremos. Ese es el caso de las potencias: $z^n$ con $n\ne-1$ tiene la primitiva $z^{n+1}/(n+1)$ en todo $\mathbb C$ (o en $\mathbb C\setminus\{0\}$ si $n<0$). Y las funciones que *no* tienen primitiva delatan la dependencia del camino.

**Observación 6.5** (La galería). Tres piezas de la galería trabajan en este capítulo: $1/z$, el polo simple del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html); $\bar z$, el contraejemplo del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) que no es holomorfa en ningún punto; y $e^z$, entera, que entró en los caps. [4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y [5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html).

**Ejemplo 6.6** (∫ z̄ dz de 0 a 1 + i por tres caminos). Por la diagonal, $z=(1+i)t$, $\bar z\,dz=(1-i)(1+i)t\,dt=2t\,dt$ e $\int_0^1 2t\,dt=1$. Por $0\to1\to1+i$: el tramo horizontal da $\int_0^1x\,dx=\tfrac12$ y el vertical, con $z=1+is$, $\bar z\,dz=(1-is)\,i\,ds$, da $\tfrac12+i$; total $1+i$. Por $0\to i\to1+i$: el vertical da $\tfrac12$ y el horizontal, $\int_0^1(x-i)\,dx=\tfrac12-i$; total $1-i$. Tres valores distintos con los mismos extremos: $\bar z$ no tiene primitiva.

*Diagrama: **$\int\bar z\,dz$ depende del camino.** Tres caminos de $0$ a $1+i$ (la diagonal, $0\to1\to1+i$ y $0\to i\to1+i$) con sus integrales $1$, $1+i$ y $1-i$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-3))

## Integral respecto de la longitud de arco y la estimación ML

Para medir *cuánto* puede valer una integral sin calcularla (la **estimación ML**) basta una segunda integral, la de la **longitud de arco** (*arc length*): $\int_\gamma f\,|dz|=\int_a^b f(\gamma(t))\,|\gamma'(t)|\,dt$. Con $f=1$ da $L(\gamma)$. Igual que antes, no cambia al reparametrizar (cambio de variable) y tampoco al invertir el sentido, porque $|\gamma'|\ge0$ no cambia de signo.

**Lema 6.7** (el módulo de una integral). Si $g:[a,b]\to\mathbb C$ es continua a trozos, $\bigl|\int_a^b g\,dt\bigr|\le\int_a^b|g|\,dt$.

**Demostración · [Lema 6.7](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-modulo).** Sea $I=\int g\,dt$. Si $I=0$ no hay nada. Si no, $I=|I|e^{i\alpha}$ y $|I|=e^{-i\alpha}I=\int e^{-i\alpha}g\,dt$, que es real, así que es igual a su parte real $\int\operatorname{Re}(e^{-i\alpha}g)\,dt\le\int|g|\,dt$, porque $\operatorname{Re}w\le|w|$. $\blacksquare$

∎

**Teorema 6.8** (estimación ML). Si $f$ es continua en $\gamma^*$ y $|f(z)|\le M$ para todo $z\in\gamma^*$, entonces

$$
\Bigl|\int_\gamma f\,dz\Bigr|\le\int_\gamma|f|\,|dz|\le M\,L(\gamma) .\tag{6.2}
$$

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-ml).** Por el [Lema 6.7](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-modulo), $\bigl|\int_a^bf(\gamma(t))\gamma'(t)\,dt\bigr|\le\int_a^b|f(\gamma(t))|\,|\gamma'(t)|\,dt$, que es $\int_\gamma|f|\,|dz|$, y como $|f(\gamma(t))|\le M$, esa integral es a lo más $M\int_a^b|\gamma'|=ML$. $\blacksquare$

∎

La cota no es un cálculo, pero con ella solo se prueba que una integral tiende a cero. Es la herramienta del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) para despreciar arcos.

**Observación 6.9** (La galería). $1/(1+z^2)$ entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) por sus polos en $\pm i$, que limitan el radio de su serie; aquí se integra sobre arcos y vuelve en el cap. 10.

> **Laboratorio interactivo: Elige un contorno y mira la longitud L, el máximo M de |f| y la cota ML comparada con la integral real**
>
> Elige una función y un contorno, un semicírculo o una circunferencia de radio $R$, y mueve $R$ (arrastra el contorno o usa el deslizador). La lectura da $L$, $M$ y el producto $ML$ al lado de $\lvert\int f\,dz\rvert$. Con $1/(1+z^2)$ y el semicírculo, $R=2,5,10$ dan cotas $2{,}094395$; $0{,}654498$; $0{,}317333$ contra valores reales $0{,}927295$; $0{,}394791$; $0{,}199337$. Prueba también $1/z$ y $\bar z$ en el arco: ahí la cota es exacta. ¿Qué pasa con la circunferencia completa?
>
> Arrastra el contorno con el ratón o el dedo (la distancia al origen fija R) o usa el deslizador. Con 1/(1 + z²) y el semicírculo, prueba R = 2, 5 y 10, y compara con 1/z y con z̄: en esas dos la cota es exacta.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-1

**Ejemplo 6.10** (el arco de 1/(1 + z²)). Sea $C_R$ el semicírculo superior $z=Re^{i\theta}$, $0\le\theta\le\pi$, con $R>1$. Ahí $\lvert1+z^2\rvert\ge\lvert z\rvert^2-1=R^2-1$, de modo que $\lvert f\rvert\le M=1/(R^2-1)$, y $L=\pi R$. Entonces

$$
\Bigl|\int_{C_R}\frac{dz}{1+z^2}\Bigr|\le\frac{\pi R}{R^2-1}\xrightarrow[R\to\infty]{}0 ,\tag{6.3}
$$

con cotas $2{,}094395$; $0{,}654498$ y $0{,}317333$ en $R=2,5,10$ y valores reales $0{,}927295$; $0{,}394791$ y $0{,}199337$. La cota decrece como $\pi/R$ y la integral también: es todo lo que se necesita para calcular, en el cap. 10, $\int_{\mathbb R}dx/(1+x^2)=\pi$.

*Diagrama: **La estimación ML.** El semicírculo $C_R$ con los polos en $\pm i$, la cota $\lvert f\rvert\le1/(R^2-1)$ y $L=\pi R$. A la derecha, barras con la cota ML y el valor real para $R=2,5,10$: las dos bajan a $0$ cuando $R$ crece, y la cota nunca queda por debajo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-4))

## Integrales que dependen del camino: ∮ dz/z

**Proposición 6.11** (integrales de potencias sobre un círculo). Sea $C_r$ la circunferencia $\lvert z-a\rvert=r$ recorrida una vez en sentido antihorario y $n\in\mathbb Z$. Entonces

$$
\oint_{C_r}(z-a)^n\,dz=\begin{cases}2\pi i&n=-1,\\0&n\ne-1,\end{cases}\tag{6.4}
$$

para todo $r>0$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo).** Con $z=a+re^{i\theta}$, $0\le\theta\le2\pi$, se tiene $dz=ire^{i\theta}d\theta$ y $(z-a)^n\,dz=ir^{n+1}e^{i(n+1)\theta}d\theta$. Si $n=-1$ queda $i\,d\theta$ y la integral es $2\pi i$. Si $n\ne-1$, $\int_0^{2\pi}e^{i(n+1)\theta}d\theta=\bigl[e^{i(n+1)\theta}/(i(n+1))\bigr]_0^{2\pi}=0$. $\blacksquare$

∎

Con $n\ge0$ el resultado ya lo daba la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) (hay primitiva). Lo nuevo es $n=-1$: $\oint dz/z=2\pi i$ para *todos* los radios, y eso excluye una primitiva.

*Diagrama: **$\oint dz/z$ sobre la circunferencia unidad.** El coloreado de dominio de $1/z$ en $[-2,2]^2$ (el polo en $0$ se reconoce porque los colores giran en sentido horario), con la circunferencia $\lvert z\rvert=1$ en sentido antihorario. A la derecha, la cuenta: $dz/z=i\,d\theta$ e integral $2\pi i$, la parte real $\oint d\ln\lvert z\rvert=0$ y la imaginaria $\oint d\arg z=2\pi$. Abajo, la rueda de colores con $\arg=0$ marcado ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-5))

**Corolario 6.12** (1/z no tiene primitiva). No existe una función holomorfa $F$ en un abierto que contenga una circunferencia centrada en $0$ con $F'(z)=1/z$. En particular, no la hay en $\mathbb C\setminus\{0\}$.

**Demostración · [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva).** Con una primitiva, la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) daría $\oint_{C_r}dz/z=0$, y la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo) dice que vale $2\pi i$. $\blacksquare$

∎

Con $\bar z$ ocurre otra cosa: $\oint_{C_r}\bar z\,dz=\int_0^{2\pi}re^{-i\theta}\,ire^{i\theta}d\theta=2\pi i\,r^2$, que depende del radio y no se anula aunque no haya ninguna singularidad dentro. Nada de eso puede pasar con una holomorfa, y el motivo es el teorema de Goursat más adelante.

**Ejemplo 6.13** (∮ dz/z con el centro desplazado). Sea $C$ la circunferencia $\lvert z-c\rvert=r$, antihoraria. Si $\lvert c\rvert<r$, el $0$ queda dentro: $C$ se deforma hasta la circunferencia de centro $0$ sin cruzar el $0$, y $\oint_C dz/z=2\pi i$. Con $c=\tfrac12$ y $r=1$ vale $2\pi i$. Si $\lvert c\rvert>r$, el $0$ queda fuera, $1/z$ es holomorfa en un disco que contiene a $C$ y la integral es $0$: con $c=2$ y $r=1$ vale $0$. Cuando $\lvert c\rvert=r$ la curva pasa por el $0$ y la integral no está definida. Lo que decide no es el centro ni el radio, sino si el $0$ queda adentro.

**Observación 6.14** (La galería). En el laboratorio de abajo aparece $1/(z(z-2))$, con polos en $0$ y $2$ (se descompone en fracciones simples con el método del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html); su integral vale $\pi i(n_2-n_0)$ con $n_0$ y $n_2$ los índices de la curva, y se calcula en el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html)).

El laboratorio siguiente muestra el **principio de deformación** (*deformation principle*): si una curva cerrada se deforma de forma continua en otra sin cruzar ninguna singularidad de $f$ ni salir de su dominio, la integral no cambia. Aquí se ve en casos concretos; el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) lo demuestra con el índice, en el teorema de Cauchy homológico.

> **Laboratorio interactivo: Deforma un contorno cerrado arrastrando sus puntos y mira la integral quedarse fija mientras no cruce una singularidad**
>
> Arrastra los ocho puntos del contorno, o muévelo y escálalo con los deslizadores. Con $1/z$ (la función inicial) la integral vale $2\pi i\approx6{,}283185\,i$ para cualquier forma, mientras el $0$ siga adentro; sácalo y baja a $0$. Prueba $e^z$ (siempre $0$), $1/(z(z-2))$ (cambia según rodees $0$, $2$ o ambos) y $\bar z$, que cambia con la forma.
>
> Arrastra los puntos del contorno (o usa los deslizadores). Con 1/z, estira el contorno todo lo que quieras sin tocar el 0: la integral no se mueve. Después cruza el 0 y mira el salto de 2πi. Con z̄ la integral sí cambia con la forma.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-2

### Práctica (en la terminal): Integrales sobre circunferencias con NumPy

Vas a integrar numéricamente $\oint f\,dz$ sobre circunferencias de varios radios, parametrizando $z=re^{i\theta}$, para $e^z$, $1/z$, $1/z^2$ y el contraejemplo $\bar z$. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `integrales_circulo.py` y ejecútalo con `python integrales_circulo.py`.

```
"""Integra numéricamente ∮ f(z) dz sobre circunferencias |z| = r con z = r e^{iθ}.

Con z = r e^{iθ}, dz = i r e^{iθ} dθ, y la integral es ∫₀^{2π} f(z(θ)) · i r e^{iθ} dθ.
Como el integrando es periódico, la regla del trapecio (una suma simple) converge muy rápido.

Uso: python integrales_circulo.py
"""
import numpy as np
import matplotlib.pyplot as plt

N = 2000                                   # puntos de la regla del trapecio
theta = np.linspace(0, 2 * np.pi, N, endpoint=False)
dtheta = 2 * np.pi / N

def integral_circulo(f, r, centro=0.0):
    """∮ f(z) dz sobre la circunferencia de centro `centro` y radio r, antihoraria."""
    z = centro + r * np.exp(1j * theta)
    dz = 1j * r * np.exp(1j * theta)       # dz/dθ
    return np.sum(f(z) * dz) * dtheta

funciones = {
    "e^z": np.exp,
    "1/z": lambda z: 1 / z,
    "1/z^2": lambda z: 1 / z**2,
    "conj(z)": np.conj,                    # el contraejemplo: no es holomorfa
}

print("f          r      integral de f dz")
for nombre, f in funciones.items():
    for r in (0.5, 1.0, 2.0):
        v = np.round(integral_circulo(f, r), 6) + 0   # el + 0 quita los ceros con signo
        print(f"{nombre:<9} {r:4.1f}   {v.real:+.6f} {v.imag:+.6f}i")

print()
print("1/(z - 2) sobre |z| = r (r = 1 no encierra el 2, r = 3 si)")
for r in (1.0, 3.0):
    v = np.round(integral_circulo(lambda z: 1 / (z - 2), r), 6) + 0
    print(f"r = {r:3.1f}   {v.real:+.6f} {v.imag:+.6f}i")
print(f"2*pi*i = {2 * np.pi:.6f}i")

radios = np.linspace(0.2, 3, 60)
for nombre, f in funciones.items():
    plt.plot(radios, [abs(integral_circulo(f, r)) for r in radios], label=nombre)
plt.xlabel("radio r")
plt.ylabel("|∮ f dz|")
plt.title("Solo 1/z da 2π, y para todo r; conj(z) da 2π r²")
plt.legend()
plt.savefig("integrales_circulo.png")
plt.show()
```

2. Mira la salida de texto. En esta máquina fue:

```
f          r      integral de f dz
e^z        0.5   +0.000000 +0.000000i
e^z        1.0   +0.000000 +0.000000i
e^z        2.0   +0.000000 +0.000000i
1/z        0.5   +0.000000 +6.283185i
1/z        1.0   +0.000000 +6.283185i
1/z        2.0   +0.000000 +6.283185i
1/z^2      0.5   +0.000000 +0.000000i
1/z^2      1.0   +0.000000 +0.000000i
1/z^2      2.0   +0.000000 +0.000000i
conj(z)    0.5   +0.000000 +1.570796i
conj(z)    1.0   +0.000000 +6.283185i
conj(z)    2.0   +0.000000 +25.132741i

1/(z - 2) sobre |z| = r (r = 1 no encierra el 2, r = 3 si)
r = 1.0   +0.000000 +0.000000i
r = 3.0   +0.000000 +6.283185i
2*pi*i = 6.283185i
```

**Qué observar:** solo $1/z$ da algo distinto de cero entre las holomorfas, $2\pi i=6{,}283185\,i$, y lo da con los tres radios. $1/z^2$ también tiene un polo en $0$ y da $0$, porque su «residuo» (*residue*: el coeficiente de $1/z$ en su desarrollo cerca del polo, que se estudia en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)) es nulo y tiene primitiva $-1/z$. $\bar z$ da $2\pi i\,r^2$ ($1{,}570796$; $6{,}283185$; $25{,}132741$ en $r=0{,}5;1;2$), distinto en cada radio. $1/(z-2)$ da $0$ si la circunferencia deja afuera al $2$ ($r=1$) y $2\pi i$ si lo encierra ($r=3$): lo que cuenta es qué singularidades quedan dentro.

3. Cambia el centro: en la llamada de `1 / z` pon `integral_circulo(lambda z: 1 / z, 2.0, centro=1.0)` y vuelve a correrlo. Da $2\pi i$ porque el $0$ sigue adentro; con `r = 0.5` da $0$, porque lo deja afuera. Prueba también `centro=0.5, r=1.0` (da $2\pi i$) y `centro=2.0, r=1.0` (da $0$).

## El teorema de Cauchy para un rectángulo (Goursat), con demostración

La pregunta ahora es cuándo la integral sobre un camino cerrado es cero. Si $f'$ es continua, la respuesta cabe en tres líneas con el **teorema de Green** (*Green's theorem*, de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html)): con $f=u+iv$ y $dz=dx+i\,dy$,

$$
\oint_{\partial R}f\,dz=\oint_{\partial R}(u\,dx-v\,dy)+i\oint_{\partial R}(v\,dx+u\,dy)=\iint_R(-v_x-u_y)\,dA+i\iint_R(u_x-v_y)\,dA=0
$$

por Cauchy-Riemann ($u_x=v_y$ y $u_y=-v_x$). Pero Green pide derivadas parciales continuas, y ese es justo un resultado que se probará *después*, con este teorema (en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) toda holomorfa resulta infinitamente derivable). Sería circular. La prueba de Goursat usa solo la existencia de $f'$.

**Teorema 6.15** (teorema de Goursat). Sea $f$ holomorfa en un abierto $\Omega$ y $R\subset\Omega$ un rectángulo cerrado de lados paralelos a los ejes (con todo su interior). Entonces $\oint_{\partial R}f\,dz=0$, con $\partial R$ recorrido una vez en sentido antihorario.

La idea es el método de la bisección: si la integral no fuera cero, cada subdivisión del rectángulo conservaría una fracción de ella, y en el límite el rectángulo se achica a un punto donde $f$ es casi lineal, y una función lineal tiene integral cero. Las dos figuras siguientes muestran la subdivisión y el esquema completo.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat).** Escribe $I(R)=\oint_{\partial R}f\,dz$, sea $R_0=R$, $d$ su diámetro y $p$ su perímetro.

*Paso 1: subdividir.* Los puntos medios de los lados parten $R_0$ en cuatro rectángulos iguales $R^{(1)},\dots,R^{(4)}$, recorridos en sentido antihorario. Cada lado interior se recorre dos veces, en sentidos opuestos, así que se cancela en la suma y $I(R_0)=\sum_jI(R^{(j)})$. Si los cuatro cumplieran $\lvert I(R^{(j)})\rvert<\lvert I(R_0)\rvert/4$, la suma sería menor que $\lvert I(R_0)\rvert$: absurdo. Existe $R_1$ entre ellos con $\lvert I(R_1)\rvert\ge\lvert I(R_0)\rvert/4$.

*Paso 2: repetir.* Con $R_1$ se hace lo mismo, y así se obtiene $R_0\supset R_1\supset R_2\supset\cdots$ con

$$
\lvert I(R_n)\rvert\ge4^{-n}\lvert I(R_0)\rvert,\qquad\operatorname{diam}R_n=d_n=2^{-n}d,\qquad\text{perímetro}\ p_n=2^{-n}p .\tag{6.5}
$$

*Paso 3: un punto común.* Los $R_n$ son compactos, no vacíos y anidados, con diámetro que tiende a $0$: por el teorema de la intersección de Cantor (*Cantor's intersection theorem*: compactos no vacíos y anidados tienen un punto común; de [Topología](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)) su intersección es un solo punto $z_0\in R_0\subset\Omega$.

*Paso 4: aquí entra la hipótesis.* Como $f$ es derivable en $z_0$, dado $\varepsilon>0$ existe $\delta>0$ tal que

$$
\lvert f(z)-f(z_0)-f'(z_0)(z-z_0)\rvert\le\varepsilon\lvert z-z_0\rvert\quad\text{si }\lvert z-z_0\rvert<\delta .\tag{6.6}
$$

Elige $n$ con $d_n<\delta$, de modo que $R_n\subset D(z_0,\delta)$.

*Paso 5: la parte lineal no aporta.* El polinomio $g(z)=f(z_0)+f'(z_0)(z-z_0)$ tiene primitiva, así que $\oint_{\partial R_n}g\,dz=0$ por la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental). Entonces $I(R_n)=\oint_{\partial R_n}(f-g)\,dz$ y por la estimación ML, como $\lvert z-z_0\rvert\le d_n$ en $R_n$,

$$
\lvert I(R_n)\rvert\le\varepsilon\,d_n\cdot p_n=\varepsilon\,4^{-n}\,d\,p .
$$

*Paso 6: combinar.* Con [(6.5)](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#eq:vc06-goursat-cadena), $\lvert I(R_0)\rvert\le4^n\lvert I(R_n)\rvert\le\varepsilon\,d\,p$. Como $\varepsilon>0$ es arbitrario, $I(R_0)=0$. $\blacksquare$

∎

*Diagrama: **La subdivisión de Goursat.** A la izquierda, un rectángulo dividido en cuatro con cada uno recorrido en sentido antihorario: los lados del medio se recorren dos veces, una en cada sentido, y se cancelan. A la derecha, la sucesión anidada $R_0\supset R_1\supset R_2\supset R_3$ que se encoge hacia $z_0$, con $\lvert\oint_{\partial R_n}\rvert\ge4^{-n}\lvert\oint_{\partial R_0}\rvert$ y diámetro y perímetro que se reducen a la mitad en cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-6))

*Diagrama: **Diagrama de flujo de la demostración de Goursat.** Ocho pasos en columna: la integral $I_0$; dividir en cuatro y elegir el de mayor módulo; repetir para tener $\lvert I(R_n)\rvert\ge4^{-n}\lvert I_0\rvert$; el punto común $z_0$ (compacidad); la derivabilidad en $z_0$ (la hipótesis); la parte lineal con integral cero; la cota $\lvert I(R_n)\rvert\le\varepsilon_nd_np_n$; y la conclusión $I_0=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-7))

> **Laboratorio interactivo: Goursat paso a paso: divide el rectángulo en cuatro, quédate con el de mayor integral y mira encogerse hasta un punto**
>
> Elige $f$ y pulsa «Dividir»: el laboratorio calcula $\oint$ sobre el borde de los cuatro subrectángulos de $R_0=[-1,1]\times[-0{,}6,0{,}6]$ y se queda con el de mayor módulo (si empatan, con el que contiene a $z^*$). La tabla da $4^n\lvert I_n\rvert$, $\varepsilon_n$ y la cota $\varepsilon_nd\,p$ de la demostración. Compara $z^2$ con $\bar z$: ¿qué hace $\varepsilon_n$ en cada una?
>
> Cada pulsación divide el rectángulo actual en cuatro, calcula la integral sobre el borde de cada uno y se queda con el de mayor módulo (si empatan, con el que contiene a z*, que puedes mover). Compara una holomorfa con z̄.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-3

El capítulo 7 necesita dos variantes. Una cambia el rectángulo por un triángulo; la otra deja que $f$ falle en un punto.

**Teorema 6.16** (Goursat para triángulos). Sea $f$ holomorfa en un abierto $\Omega$ y $T\subset\Omega$ un triángulo cerrado (con su interior). Entonces $\oint_{\partial T}f\,dz=0$.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo).** Es la misma prueba con otra subdivisión. Los segmentos entre los puntos medios de los lados parten $T$ en cuatro triángulos semejantes a $T$ con razón $\tfrac12$; los lados interiores se recorren dos veces en sentidos opuestos, así que $I(T)=\sum_jI(T^{(j)})$ y alguno cumple $\lvert I\rvert\ge\lvert I(T)\rvert/4$. Repetido, da triángulos compactos anidados $T_n$ con $\lvert I(T_n)\rvert\ge4^{-n}\lvert I(T)\rvert$, diámetro $2^{-n}d$, perímetro $2^{-n}p$ y un punto común $z_0$. Los pasos 4 a 6 solo usan que $\lvert z-z_0\rvert\le d_n$ en $T_n$ y que su borde mide $p_n$: la parte lineal tiene primitiva y ML da $\lvert I(T_n)\rvert\le\varepsilon d_np_n$. Así $I(T)=0$. $\blacksquare$

∎

**Teorema 6.17** (Goursat con un punto excepcional). Sea $f$ continua en un abierto $\Omega$ y holomorfa en $\Omega\setminus\{w\}$. Entonces $\oint_{\partial R}f\,dz=0$ para todo rectángulo cerrado $R\subset\Omega$ y $\oint_{\partial T}f\,dz=0$ para todo triángulo cerrado $T\subset\Omega$.

**Demostración · [Teorema 6.17](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-excepcion).** Si $w$ no está en la figura, es Goursat. Si está, basta el caso en que es un vértice: rectas por $w$ paralelas a los ejes parten un rectángulo en a lo más cuatro con un vértice en $w$, y los segmentos de $w$ a los vértices parten un triángulo en a lo más tres; los lados comunes se cancelan. Sea $Q_\varepsilon$ el cuadrado de lado $\varepsilon$ (o el triángulo semejante de razón $\varepsilon$) con vértice en $w$. El resto de la figura se parte en dos rectángulos (o dos triángulos) que no contienen a $w$, con integral $0$ por Goursat, y los lados comunes con $Q_\varepsilon$ se cancelan: la integral sobre el borde es la de $\partial Q_\varepsilon$. Como $f$ es continua en un compacto, $\lvert f\rvert\le M$, y por ML $\lvert\oint_{\partial Q_\varepsilon}f\,dz\rvert\le M\,L(\partial Q_\varepsilon)\to0$ cuando $\varepsilon\to0$. $\blacksquare$

∎

## El teorema de Cauchy en un disco y la existencia de primitiva

Con Goursat se construye la primitiva, y de ella sale todo lo demás.

**Teorema 6.18** (teorema de Cauchy en un disco). Sea $f$ holomorfa en un disco abierto $D=D(a,\rho)$. Entonces $f$ tiene una primitiva $F$ holomorfa en $D$, y $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $D$.

**Demostración · [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco).** Escribe $a=x_0+iy_0$ y $z=x+iy\in D$. El punto $x+iy_0$ está en $D$ porque $\lvert x-x_0\rvert\le\lvert z-a\rvert<\rho$. Define

$$
F(z)=\int_{[a,\,x+iy_0]}f\,dw+\int_{[x+iy_0,\,z]}f\,dw ,\tag{6.7}
$$

la integral por el camino horizontal y luego vertical (figura siguiente).

*Derivada en $y$.* La primera integral no depende de $y$ y la segunda es $\int_{y_0}^{y}f(x+is)\,i\,ds$. Por el teorema fundamental del cálculo, $\partial F/\partial y=i f(z)$, continua.

*Derivada en $x$.* El rectángulo de vértices $a$, $x+iy_0$, $z$, $x_0+iy$ está contenido en $D$: cada uno de sus puntos $p$ cumple $\lvert\operatorname{Re}p-x_0\rvert\le\lvert x-x_0\rvert$ y $\lvert\operatorname{Im}p-y_0\rvert\le\lvert y-y_0\rvert$, luego $\lvert p-a\rvert\le\lvert z-a\rvert<\rho$. Por Goursat la integral sobre su borde es $0$ (si es degenerado, es trivial), así que la integral por el camino «horizontal y vertical» es igual a la del camino «vertical y horizontal»:

$$
F(z)=\int_{[a,\,x_0+iy]}f\,dw+\int_{[x_0+iy,\,z]}f\,dw .
$$

Ahora la primera integral no depende de $x$ y la segunda es $\int_{x_0}^{x}f(s+iy)\,ds$, de modo que $\partial F/\partial x=f(z)$.

Las dos parciales son continuas y cumplen $F_y=iF_x$, que son las ecuaciones de Cauchy-Riemann; por el criterio de suficiencia del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html), $F$ es holomorfa y $F'=F_x=f$. Para el camino cerrado, la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) da $0$. $\blacksquare$

∎

*Diagrama: **La primitiva en un disco.** Desde el centro $a$ hasta $z$ hay dos caminos con un solo giro: horizontal y luego vertical, o vertical y luego horizontal. El rectángulo que forman está en el disco y tiene integral $0$ por Goursat, así que las dos integrales coinciden. Variando $y$ en la primera se ve $F_y=if$; variando $x$ en la segunda, $F_x=f$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-8))

**Observación 6.19** (Cauchy en un disco con un punto excepcional). Si $f$ es continua en $D$ y holomorfa en $D\setminus\{w\}$, la demostración anterior vale sin cambios: solo usó que $f$ es continua y que $\oint_{\partial R}f\,dz=0$ para los rectángulos $R\subset D$, y eso lo da el [Teorema 6.17](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-excepcion). Entonces $f$ tiene una primitiva holomorfa en $D$ y $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $D$. El [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) lo usa para la fórmula integral y el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) para las singularidades evitables.

Un matiz sobre el alcance: el disco solo se usó para que los rectángulos de la demostración no salgan de la región. En una región cualquiera el mismo argumento da primitivas *locales* (cada punto tiene un disco en su dominio), y por eso $1/z$ las tiene en cada disco que no contiene el $0$ y no tiene una global: la obstrucción es la forma de la región, no la función. El [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) mide esa forma con los índices de la última sección.

> **Laboratorio interactivo: Recorre triángulos en una función continua que elijas y mira si todas las integrales dan cero: el teorema de Morera**
>
> Elige una función continua y arrastra los vértices de un triángulo, o pulsa «Probar 300 triángulos al azar» para lanzar muchos a la vez. La lectura da $\oint f\,dz$ sobre el borde, el conteo de triángulos con integral nula y el mayor valor absoluto. Prueba $z^2$, $e^z$, $\operatorname{sen}z$ y también $\bar z$, $\lvert z\rvert^2$, $\operatorname{Re}z$ y $\lvert z\rvert$: ¿para cuáles de ellas ningún triángulo rompe el cero?
>
> Arrastra los vértices del triángulo. La lectura da ∮ f dz sobre su borde. «Probar 300 triángulos» lanza triángulos al azar en el disco |z| ≤ 1,4: ¿alguno rompe el cero?
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-4

## El teorema de Morera

La [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco) dice que holomorfa implica integrales nulas. El recíproco es el **teorema de Morera** (*Morera's theorem*) y da un criterio de holomorfía sin derivar nada.

**Teorema 6.20** (teorema de Morera). Sea $f$ continua en un abierto $\Omega$ y supón que $\oint_{\partial T}f\,dz=0$ para todo triángulo cerrado $T\subset\Omega$ (con su interior). Entonces $f$ es holomorfa en $\Omega$.

**Demostración · [Teorema 6.20](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-morera).** Basta probarlo en un disco $D\subset\Omega$ con centro $a$, porque ser holomorfa es una propiedad local. Define $F(z)=\int_{[a,z]}f\,dw$ para $z\in D$. Si $z$ y $z+h$ están en $D$, el triángulo de vértices $a$, $z$, $z+h$ está en $D$ (el disco es convexo), y la hipótesis da $\int_{[a,z]}+\int_{[z,z+h]}+\int_{[z+h,a]}=0$, es decir

$$
F(z+h)-F(z)=\int_{[z,z+h]}f\,dw .
$$

Como $\int_{[z,z+h]}dw=h$,

$$
\frac{F(z+h)-F(z)}h-f(z)=\frac1h\int_{[z,z+h]}\bigl(f(w)-f(z)\bigr)\,dw ,\tag{6.8}
$$

y por la estimación ML el módulo del lado derecho es a lo más $\sup_{w\in[z,z+h]}\lvert f(w)-f(z)\rvert$, que tiende a $0$ con $h$ por la continuidad de $f$. Entonces $F'=f$ en $D$. Así $F$ es holomorfa, y su derivada $f=F'$ también lo es, por el resultado del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) según el cual toda derivada de una holomorfa es holomorfa. Ese resultado se prueba a partir de la fórmula integral de Cauchy, que solo usa el teorema de Cauchy en un disco: no hay círculo vicioso. $\blacksquare$

∎

*Diagrama: **Qué implica qué.** Goursat da la primitiva en un disco y, con ella, integrales nulas sobre todo camino cerrado, en particular sobre todo triángulo. Morera recorre la flecha inversa: integrales nulas sobre triángulos para una $f$ continua dan primitiva local, y entonces $f=F'$ es holomorfa (cap. 7). Abajo, los límites ($1/z$ sin primitiva, $\bar z$ continua con integral $2i\cdot$área) y lo que sigue: fórmula integral, Taylor, Liouville.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-9))

Las hipótesis cuentan. $\bar z$ es continua pero $\oint_{\partial T}\bar z\,dz=2i\cdot\operatorname{Área}(T)\ne0$, y el laboratorio lo muestra con $\lvert z\rvert^2$ y $\operatorname{Re}z$. En cambio $1/z$ **sí** cumple la hipótesis en $\mathbb C\setminus\{0\}$: todo triángulo contenido en ese abierto, es decir, que no contiene al $0$, tiene integral nula por Goursat, y Morera dice que $1/z$ es holomorfa allí, que es verdad. Los triángulos que rodean al $0$ no están en el abierto, y por eso $\oint_{\lvert z\rvert=1}dz/z=2\pi i$ no contradice a Morera: la circunferencia no es un triángulo y el disco que encierra no cabe en $\mathbb C\setminus\{0\}$. Morera da primitivas locales, no globales.

**Ejemplo 6.21** (Morera con una integral que depende de z). Sea $F(z)=\int_0^1e^{zt}\,dt$. Es continua en $\mathbb C$: el integrando es continuo en $(z,t)$ y está acotado en los compactos. Para un triángulo cerrado $T$, por Fubini, $\oint_{\partial T}F\,dz=\int_0^1\bigl(\oint_{\partial T}e^{zt}\,dz\bigr)dt=0$, porque $z\mapsto e^{zt}$ es entera y vale Goursat para cada $t$. Por Morera, $F$ es entera, sin haber derivado nada. Su valor es $(e^z-1)/z$ si $z\ne0$ y $1$ si $z=0$.

Una aplicación más es el límite de holomorfas (ejercicio 7).

## El índice de un punto respecto de una curva

Para decir cuántas veces una curva «rodea» a un punto se usa la misma integral que dio $2\pi i$.

**Definición 6.22** (índice de una curva). Sea $\gamma$ una curva cerrada y $a\notin\gamma^*$. El **índice** o **número de vueltas** (*winding number*) de $\gamma$ respecto de $a$ es

$$
n(\gamma,a)=\frac1{2\pi i}\oint_\gamma\frac{dz}{z-a} .\tag{6.9}
$$

Por la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo), una circunferencia recorrida una vez en sentido antihorario tiene índice $1$ respecto de su centro, y recorrida $k$ veces, $k$ (la integral es $k\cdot2\pi i$).

**Teorema 6.23** (el índice es un entero). Sea $\gamma:[\alpha,\beta]\to\mathbb C$ una curva cerrada. Entonces: (a) $n(\gamma,a)\in\mathbb Z$ para todo $a\notin\gamma^*$; (b) $n(\gamma,\cdot)$ es constante en cada componente conexa de $\mathbb C\setminus\gamma^*$; (c) $n(\gamma,a)=0$ en la componente no acotada.

**Demostración · [Teorema 6.23](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-indice-entero).** (a) Sea $h(t)=\int_\alpha^t\frac{\gamma'(s)}{\gamma(s)-a}\,ds$, continua y derivable salvo en finitos puntos, con $h'=\gamma'/(\gamma-a)$. La función $g(t)=e^{-h(t)}(\gamma(t)-a)$ es continua y, salvo en finitos puntos, $g'=e^{-h}\bigl(-h'(\gamma-a)+\gamma'\bigr)=0$. Una función continua con derivada nula salvo en finitos puntos es constante (se aplica el teorema fundamental del cálculo en cada trozo), luego $g(\beta)=g(\alpha)$: $e^{-h(\beta)}(\gamma(\beta)-a)=\gamma(\alpha)-a$. Como $\gamma(\beta)=\gamma(\alpha)\ne a$, queda $e^{h(\beta)}=1$, es decir $h(\beta)\in2\pi i\mathbb Z$, y $n(\gamma,a)=h(\beta)/2\pi i\in\mathbb Z$.

(b) Sea $a_0\notin\gamma^*$ y $\delta=\operatorname{dist}(a_0,\gamma^*)>0$. Si $\lvert a-a_0\rvert<\delta/2$, para $z\in\gamma^*$ se tiene $\lvert z-a\rvert>\delta/2$ y

$$
\Bigl|\frac1{z-a}-\frac1{z-a_0}\Bigr|=\frac{\lvert a-a_0\rvert}{\lvert z-a\rvert\lvert z-a_0\rvert}\le\frac{2\lvert a-a_0\rvert}{\delta^2}.
$$

Por la estimación ML, $\lvert n(\gamma,a)-n(\gamma,a_0)\rvert\le\frac{L(\gamma)}{2\pi}\cdot\frac{2\lvert a-a_0\rvert}{\delta^2}\to0$: el índice es continuo. Una función continua con valores enteros es constante en cada conjunto conexo por caminos (por el teorema del valor intermedio a lo largo de un camino), y las componentes de un abierto lo son.

(c) Sea $\gamma^*\subset D(0,\rho)$. Si $\lvert a\rvert>\rho+L(\gamma)/2\pi$, entonces $\lvert z-a\rvert\ge\lvert a\rvert-\rho$ en $\gamma^*$ y, por ML, $\lvert n(\gamma,a)\rvert\le L(\gamma)/\bigl(2\pi(\lvert a\rvert-\rho)\bigr)<1$; siendo un entero, es $0$. Esos $a$ forman parte de la componente no acotada, porque $\{\lvert a\rvert>\rho\}$ es conexo y no toca a $\gamma^*$. $\blacksquare$

∎

Hay una lectura geométrica. La parte real de $h(\beta)$ es $\ln\lvert\gamma(\beta)-a\rvert-\ln\lvert\gamma(\alpha)-a\rvert=0$, así que lo que queda es la parte imaginaria: el **cambio total del argumento** de $\gamma(t)-a$ dividido entre $2\pi$. El índice cuenta las vueltas que da el vector que va de $a$ a la curva. Para una curva simple (sin autointersecciones) el teorema de la curva de Jordan (*Jordan curve theorem*: una curva cerrada simple separa el plano en un interior y un exterior), que se enuncia sin demostrar, dice que el índice vale $\pm1$ adentro y $0$ afuera.

*Diagrama: **El índice de un caracol.** Una curva con un lazo interior, orientada en sentido antihorario: el exterior tiene índice $0$, la zona entre los lazos $1$ y el lazo interior $2$. A la derecha, el método del rayo: desde $a$ se traza un rayo y se cuentan los cruces con la curva, $+1$ hacia arriba y $-1$ hacia abajo; aquí dos cruces hacia arriba dan $n=2$. Abajo, las tres propiedades del teorema.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-10))

El **método del rayo** cuenta el índice sin integrar. Desde $a$ se traza un rayo horizontal hacia la derecha que no pase por un vértice de la curva ni la roce. Cada cruce suma $+1$ si la curva lo atraviesa hacia arriba (en sentido antihorario alrededor de $a$) y $-1$ si hacia abajo; el total es $n(\gamma,a)$. Funciona porque el argumento de $\gamma(t)-a$ pasa por $0$ módulo $2\pi$ justo cuando la curva cruza el rayo, y el cambio total del argumento, dividido entre $2\pi$, es el número neto de esos cruces.

> **Laboratorio interactivo: El índice: dibuja una curva enredada y mira el número de vueltas alrededor de cada punto del plano**
>
> Elige una curva (un caracol, dos vueltas, una figura de ocho, un pentagrama) o dibuja la tuya, y arrastra el punto $a$. El plano se colorea por el índice: azul si es positivo, naranja si es negativo, más oscuro cuanto mayor es su módulo. La lectura compara el conteo con la integral numérica $\oint dz/(z-a)=2\pi i\,n$. Invierte el sentido y mira cambiar todos los signos.
>
> Arrastra el punto negro a (o usa los deslizadores) y mira cómo el índice cambia solo al cruzar la curva. Pulsa «Dibujar» y traza con el dedo o el ratón una curva enredada: se cierra sola al soltar.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-5

> **En la práctica.** **Dónde vive todo esto hoy.** Las integrales de contorno se calculan con arreglos de `numpy` de tipo `complex128`: parametrizar es crear el arreglo `z`, derivar es multiplicar por `1j * r * exp(1j * theta)` y integrar es una suma ponderada; en circunferencias y funciones analíticas la regla del trapecio converge geométricamente, un hecho que prueba el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) y que es la base de los métodos numéricos de Cauchy (derivadas y funciones de matrices por integrales de contorno). `scipy.integrate.quad` integra funciones reales, así que con complejos hay que separar parte real e imaginaria; `mpmath.quad` acepta una lista de puntos complejos e integra por los segmentos que los unen. Con SymPy se comprueba una primitiva derivando. Y los asistentes de demostración (*proof assistants*, programas que comprueban demostraciones paso a paso) formalizan este capítulo: en la biblioteca `mathlib` de Lean la integral sobre una circunferencia es `circleIntegral` (con la notación `∮ z in C(c, R), f z`), `circleIntegral.integral_sub_inv_of_mem_ball` es $\oint dz/(z-w)=2\pi i$ y `Complex.integral_boundary_rect_eq_zero_of_differentiableOn` es el teorema de Goursat para rectángulos.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $\int_\gamma z^2\,dz$ con $\gamma(t)=t+it^2$, $0\le t\le1$, y comprueba que coincide con la integral por el segmento recto de $0$ a $1+i$.

**Pista.** $z^2$ tiene primitiva $z^3/3$: solo cuentan los extremos $0$ y $\gamma(1)=1+i$.

**Solución.** Por la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental), el valor es $\tfrac13(1+i)^3-0=\tfrac13(1+i)(2i)=\tfrac13(-2+2i)=-0{,}666667+0{,}666667\,i$. Por el segmento, $z=(1+i)t$ y $z^2dz=(1+i)^3t^2dt$, con integral $(1+i)^3/3$: el mismo número.

**Ejercicio 6.2** ★☆☆. Acota con ML la integral $\oint_{\lvert z\rvert=3}\dfrac{dz}{z^2-1}$.

**Pista.** En $\lvert z\rvert=3$ se cumple $\lvert z^2-1\rvert\ge\lvert z\rvert^2-1$.

**Solución.** $\lvert z^2-1\rvert\ge9-1=8$, así que $M=1/8$; $L=6\pi$. La cota es $6\pi/8=3\pi/4=2{,}356194$. (La integral vale en realidad $0$, como se verá con residuos en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html).)

**Ejercicio 6.3** ★☆☆. Calcula $\oint_{\lvert z-1\rvert=r}\dfrac{dz}{z}$ para $r=\tfrac12$ y para $r=2$.

**Pista.** ¿Está el $0$ dentro de la circunferencia? Dentro, la curva rodea el $0$ una vez.

**Solución.** El centro es $1$. Para $r=\tfrac12$ el $0$ queda afuera (está a distancia $1$ del centro), $1/z$ es holomorfa en un disco que contiene la circunferencia y la integral es $0$ por el [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco). Para $r=2$ el $0$ queda adentro: el índice es $1$ y la integral es $2\pi i$.

**Ejercicio 6.4** ★★☆. Prueba que si $f$ es continua en $\Omega$ y tiene primitiva ahí, entonces $\oint_\gamma f\,dz=0$ para todo camino cerrado de $\Omega$. Deduce que $1/z$ no tiene primitiva en el anillo $\tfrac12<\lvert z\rvert<2$.

**Pista.** Es la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental). Para el anillo, integra sobre la circunferencia unidad.

**Solución.** Si $F'=f$, entonces $\oint_\gamma f\,dz=F(\gamma(b))-F(\gamma(a))=0$ porque los extremos coinciden. En el anillo, la circunferencia unidad $\lvert z\rvert=1$ está contenida y $\oint dz/z=2\pi i\ne0$ por la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo): no hay primitiva.

**Ejercicio 6.5** ★★☆. Calcula $\oint_{\partial T}\lvert z\rvert^2\,dz$ para el triángulo $T$ de vértices $0$, $1$, $i$ y concluye que $\lvert z\rvert^2$ no es holomorfa.

**Pista.** Tres lados: $[0,1]$, $[1,i]$ e $[i,0]$. En el segundo, $z=1+t(i-1)$ y $\lvert z\rvert^2=1-2t+2t^2$.

**Solución.** En $[0,1]$: $\int_0^1x^2\,dx=\tfrac13$. En $[1,i]$: $(i-1)\int_0^1(1-2t+2t^2)\,dt=\tfrac23(i-1)$. En $[i,0]$, $z=i(1-t)$, $dz=-i\,dt$: $-i\int_0^1(1-t)^2\,dt=-\tfrac i3$. Suma: $\tfrac13-\tfrac23+\tfrac23i-\tfrac13i=\tfrac{-1+i}3\ne0$. Si $\lvert z\rvert^2$ fuera holomorfa, el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo) daría $0$: no lo es.

**Ejercicio 6.6** ★★☆. Calcula $n(\gamma,0)$ y $n(\gamma,2)$ para $\gamma(t)=e^{2it}$, $0\le t\le3\pi$. Después prueba que, si $a$ está a distancia al menos $d$ de $\gamma^*$, entonces $\lvert n(\gamma,a)\rvert\le L(\gamma)/(2\pi d)$.

**Pista.** La curva da tres vueltas a la circunferencia unidad. La cota es una estimación ML de $\oint dz/(z-a)$.

**Solución.** En $[0,3\pi]$ el argumento crece $6\pi$, luego $n(\gamma,0)=3$ (también, $\oint_\gamma dz/z=\int_0^{3\pi}2i\,dt=6\pi i$). El punto $2$ está fuera del disco unidad, en la componente no acotada: $n(\gamma,2)=0$. Para la cota, $\lvert1/(z-a)\rvert\le1/d$ en $\gamma^*$, y ML da $\lvert\oint dz/(z-a)\rvert\le L/d$; se divide entre $2\pi$.

**Ejercicio 6.7** ★★☆. Usa Morera para probar que si $f_n$ son holomorfas en $\Omega$ y $f_n\to f$ uniformemente en $\Omega$, entonces $f$ es holomorfa.

**Pista.** $f$ es continua (límite uniforme de continuas). Para un triángulo $T\subset\Omega$, $\oint_{\partial T}f_n\,dz=0$; pasa al límite con ML.

**Solución.** El límite uniforme de funciones continuas es continuo. Para un triángulo cerrado $T\subset\Omega$ con perímetro $p$, $\lvert\oint_{\partial T}f\,dz\rvert=\lvert\oint_{\partial T}(f-f_n)\,dz\rvert\le p\,\sup\lvert f-f_n\rvert\to0$, porque $\oint_{\partial T}f_n\,dz=0$ por el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo). Así $\oint_{\partial T}f\,dz=0$ para todo $T$ y por Morera $f$ es holomorfa. (Es el teorema de Weierstrass del cap. 7.)

**Ejercicio 6.8** ★★☆. Comprueba por cálculo directo que $\oint_{\partial T}\bar z\,dz=2i\cdot\operatorname{Área}(T)$ para el triángulo de vértices $0$, $1$, $i$.

**Pista.** Tres lados: $[0,1]$, $[1,i]$ e $[i,0]$. En el segundo, $z=1+t(i-1)$.

**Solución.** En $[0,1]$: $\int_0^1x\,dx=\tfrac12$. En $[1,i]$, $z=1+t(i-1)$ y $\bar z\,dz=(1-t-it)(-1+i)\,dt=\bigl((-1+2t)+i\bigr)dt$, con integral $i$. En $[i,0]$, $z=i(1-t)$ y $\bar z\,dz=-(1-t)\,dt$, con integral $-\tfrac12$. Suma: $\tfrac12+i-\tfrac12=i=2i\cdot\tfrac12$, y el área es $\tfrac12$.

**Ejercicio 6.9** ★★★. Prueba que $F(z)=\int_0^1\cos(zt)\,dt$ es entera, con Morera y Fubini como en el ejemplo [Ejemplo 6.21](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-morera-ejemplo), y calcula $F(z)$.

**Pista.** Para cada $t$, $z\mapsto\cos(zt)$ es entera. La integral en $t$ se calcula con la primitiva $\operatorname{sen}(zt)/z$.

**Solución.** $F$ es continua porque el integrando lo es en $(z,t)$ y está acotado en los compactos. Para un triángulo $T$, $\oint_{\partial T}F\,dz=\int_0^1\oint_{\partial T}\cos(zt)\,dz\,dt=0$ por Fubini y el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo); por Morera $F$ es entera. Para $z\ne0$, $F(z)=\bigl[\operatorname{sen}(zt)/z\bigr]_0^1=\operatorname{sen}z/z$, y $F(0)=1$.

**Ejercicio 6.10** ★★★. Prueba que no existe una función continua $L$ en $\mathbb C\setminus\{0\}$ con $e^{L(z)}=z$ (una rama continua del logaritmo).

**Pista.** Supón que existe y prueba que $L'=1/z$; luego usa el [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva).

**Solución.** Si $L$ existe, para $z,w\ne0$ con $u=L(w)$, $v=L(z)$: $\dfrac{L(w)-L(z)}{w-z}=\dfrac{u-v}{e^u-e^v}$. Cuando $w\to z$, $u\to v$ por la continuidad de $L$, y $u\ne v$ (porque $e^u\ne e^v$), así que el cociente tiende a $1/(e^v)'=1/e^v=1/z$. Entonces $L$ es una primitiva de $1/z$ en $\mathbb C\setminus\{0\}$, lo que contradice el [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva). Esa es la razón de los cortes de rama del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html).

## Con la IA

### Prompt para la IA: Ponme a prueba con Goursat

```
Te voy a explicar con mis palabras la demostración del teorema de Goursat. Detén cada paso y pregúntame de dónde sale: el factor $1/4$ de la subdivisión, por qué los lados interiores se cancelan, dónde entra la compacidad y dónde la derivabilidad en un punto. Si me salto un paso, dímelo sin darme la demostración.
```

### Prompt para la IA: Inventa integrales sobre contornos

```
Dame cinco integrales $\oint_\gamma f\,dz$ con $f$ y $\gamma$ distintas (algunas con la función holomorfa en todo el disco, otras con un polo adentro, otras con $\bar z$) y yo diré cuáles dan cero y por qué, y cuáles no. Revisa mi razonamiento y pídeme el valor cuando no sea cero.
```

## La idea clave

La integral compleja suma $f(z)\,dz$ a lo largo de un camino, y su valor solo depende de la parametrización a través de su orientación. Con $1/z$ la integral sobre una circunferencia da $2\pi i$ para todo radio (no hay primitiva) y con $\bar z$ depende del camino; para una holomorfa, Goursat, por bisección, anula la integral sobre un rectángulo, y de ahí sale la primitiva en un disco y el teorema de Cauchy. Morera es la recíproca, y el índice mide cuántas vueltas da una curva alrededor de un punto. **La integral de una función holomorfa sobre un camino cerrado es cero si dentro no hay singularidades.**

## Pruébate

### Pruébate

- **¿Por qué la integral de contorno no depende de la parametrización?**
  Respuesta: Porque si $\tilde\gamma=\gamma\circ\varphi$ con $\varphi$ creciente y $C^1$, la regla de la cadena y el cambio de variable $t=\varphi(s)$ devuelven la misma integral; solo cambia de signo si se invierte el sentido.
- **¿Qué dice la estimación ML y para qué sirve?**
  Respuesta: Que $\lvert\int_\gamma f\,dz\rvert\le M\,L(\gamma)$ si $\lvert f\rvert\le M$ en $\gamma^*$; sirve para probar que integrales tienden a cero, como las de los arcos grandes.
- **¿Por qué $1/z$ no tiene primitiva en $\mathbb C\setminus\{0\}$?**
  Respuesta: Porque $\oint_{\lvert z\rvert=r}dz/z=2\pi i\ne0$, y con primitiva toda integral sobre una curva cerrada sería $0$.
- **¿Qué se necesita de $f$ en el teorema de Goursat y qué no?**
  Respuesta: Basta que sea derivable en cada punto del rectángulo; no se pide que $f'$ sea continua, y por eso no es circular con el cap. 7.
- **¿Qué afirma Morera y cómo se usa?**
  Respuesta: Que una función continua con integral nula sobre todo triángulo es holomorfa; sirve, por ejemplo, para probar que un límite uniforme de holomorfas es holomorfa.
- **¿Por qué el índice es un entero?**
  Respuesta: Porque $e^{-h}(\gamma-a)$ es constante, con $h=\int\gamma'/(\gamma-a)$, y como $\gamma$ es cerrada queda $e^{h(\beta)}=1$, es decir $h(\beta)\in2\pi i\mathbb Z$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la demostración del teorema de la curva de Jordan es tan difícil, aun para curvas muy sencillas, y qué caminos existen para probarlo?
   Pista: busca «Jordan curve theorem proof».
2. ¿Cómo se define la integral $\int f\,d\gamma$ para caminos que solo son continuos y de variación acotada (integral de Riemann-Stieltjes)?
   Pista: busca «Riemann-Stieltjes integral rectifiable curve».
3. ¿Qué es una forma diferencial cerrada y una exacta, y qué mide la cohomología de de Rham de $\mathbb C\setminus\{0\}$?
   Pista: busca «de Rham cohomology punctured plane».
4. ¿Qué reglas de relleno (*fill rules*) usan SVG (*Scalable Vector Graphics*, gráficos vectoriales) y Canvas, y cómo se relacionan con el índice de una curva?
   Pista: busca «SVG fill-rule nonzero evenodd winding number».
5. ¿Por qué la regla del trapecio converge tan rápido para funciones periódicas y analíticas?
   Pista: busca «trapezoidal rule periodic analytic functions exponential convergence».

## Para saber más

### Para saber más

- [Cauchy's integral theorem](https://en.wikipedia.org/wiki/Cauchy%27s_integral_theorem) · el teorema de Cauchy, la versión de Goursat y sus variantes, en inglés
- [Contour integration](https://en.wikipedia.org/wiki/Contour_integration) · integrales de contorno, parametrización y la estimación ML, en inglés
- [Morera's theorem](https://en.wikipedia.org/wiki/Morera%27s_theorem) · el recíproco del teorema de Cauchy y sus usos, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · el índice de una curva, en inglés
- [Jordan curve theorem](https://en.wikipedia.org/wiki/Jordan_curve_theorem) · la curva cerrada simple y su interior, en inglés
- [Line integral](https://en.wikipedia.org/wiki/Line_integral) · integrales de línea y su relación con el teorema de Green, en inglés
- [mpmath: numerical integration](https://mpmath.org/doc/current/calculus/integration.html) · quad con puntos complejos, en inglés
- [numpy.trapezoid](https://numpy.org/doc/stable/reference/generated/numpy.trapezoid.html) · la regla del trapecio en NumPy, en inglés
- [mathlib: circle integrals](https://leanprover-community.github.io/mathlib4_docs/Mathlib/MeasureTheory/Integral/CircleIntegral.html) · la integral sobre circunferencias formalizada en Lean, en inglés
