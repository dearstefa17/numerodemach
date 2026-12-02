# Laboratorio Virtual: Número de Mach ($M$) y Propagación de Perturbaciones

Este proyecto contiene una simulación interactiva diseñada para la enseñanza de **Mecánica de Fluidos y Flujo Compresible**, enfocada en toda la información física que aporta el **Número de Mach ($M$)** y su relación directa con la propagación de perturbaciones acústicas (**propagación aguas arriba**, **frente estacionario** y **arrastre aguas abajo**).

---

## 🚀 ¿Cómo abrir la simulación?

No requiere instalar programas ni servidores:
1. Abre la carpeta `C:\Users\DIANA\Desktop\ANTIGRAVITY\numero_de_mach`.
2. Haz doble clic sobre cualquiera de los dos archivos:
   - **`numero_de_mach.html`**
   - **`index.html`**
3. Se abrirá directamente en tu navegador web (Chrome, Edge, Firefox, Brave, etc.).

---

## 🔬 Fundamento Físico y Matemático

### 1. Definición del Número de Mach
El **Número de Mach** es un número adimensional que compara la velocidad característica del flujo (o del cuerpo) $V$ con la velocidad local del sonido en el medio $c$:

$$M = \frac{V}{c}, \qquad c = \sqrt{\gamma R T}$$

donde $\gamma$ es la relación de calores específicos ($1.40$ para el aire), $R$ es la constante específica del gas y $T$ es la temperatura absoluta en kelvin.

Desde el punto de vista dinámico, su cuadrado representa la relación entre las **fuerzas de inercia** y las **fuerzas elásticas (de compresibilidad)** del fluido:

$$M^2 = \frac{\rho V^2}{\gamma p} \sim \frac{\text{Fuerzas de Inercia}}{\text{Fuerzas Elásticas}}$$

---

### 2. Propagación Aguas Arriba, Frente Estacionario y Arrastre Aguas Abajo

Cuando una fuente fija en un flujo de velocidad $V$ (de izquierda a derecha) emite un pulso de presión, el frente acústico se expande a velocidad $c$ respecto al fluido, produciendo dos velocidades características:

- **Frente aguas arriba:** $u_- = V - c = c(M - 1)$
- **Frente aguas abajo:** $u_+ = V + c = c(M + 1)$

Esto genera tres comportamientos físicos fundamentales que los estudiantes pueden seleccionar directamente en la simulación:

| Condición | Signo de $V - c$ | Comportamiento de Propagación | Consecuencia Física |
| :--- | :---: | :--- | :--- |
| **$M < 1$** ($V < c$) | $V - c < 0$ | **Propagación Aguas Arriba** | La perturbación remonta la corriente y avisa al fluido antes de llegar al obstáculo. Todo el dominio es influenciado (**EDP elíptica**). |
| **$M = 1$** ($V = c$) | $V - c = 0$ | **Frente Estacionario (Onda Sónica)** | El borde aguas arriba queda congelado en $x = x_0$. Los pulsos se acumulan formando la **barrera del sonido** ($\mu = 90^\circ$). |
| **$M > 1$** ($V > c$) | $V - c > 0$ | **Arrastre Aguas Abajo** | Ninguna señal logra avanzar contra el flujo. Toda perturbación queda confinada dentro del **Cono de Mach** (**EDP hiperbólica**), dejando una **Zona de Silencio** aguas arriba. |

---

### 3. Regímenes del Número de Mach Incluidos

| Régimen | Rango de $M$ | Compresibilidad | Geometría de Ondas | Ejemplos |
| :--- | :---: | :--- | :--- | :--- |
| **Fluido en reposo** | $M = 0$ | Nula | Ondas circulares concéntricas | Sonido en aire quieto |
| **Subsónico incompresible** | $0 < M < 0.3$ | Despreciable ($\Delta\rho/\rho < 5\%$) | Ondas casi concéntricas hacia aguas arriba | Autos, drones, tuberías |
| **Subsónico compresible** | $0.3 \le M < 0.8$ | Significativa ($\rho$ variable) | Frentes comprimidos al frente, aún aguas arriba | Aviones turbohélice, compresores |
| **Transónico / Sónico** | $0.8 \le M \le 1.2$ | Choques locales, divergencia de arrastre | Barrera plana normal en $M=1$ ($\mu=90^\circ$) | Aviones comerciales en crucero ($M\approx 0.85$) |
| **Supersónico** | $1.2 < M < 5.0$ | Ondas de choque oblicuas y expansión | Cono de Mach: $\sin\mu = \frac{1}{M}$ | Concorde ($M\approx 2$), cazas supersónicos |
| **Hipersónico** | $M \ge 5.0$ | Calentamiento extremo, disociación / plasma | Cono muy agudo ($\mu \le 11.5^\circ$) | Reentrada espacial, vehículos hipersónicos |

---

## 🕹️ Funcionalidades Interactivas para la Clase

1. **Selectores Dobles (por Propagación y por Régimen):**
   - Los alumnos pueden seleccionar directamente **Aguas Arriba ($M<1$)**, **Estacionario ($M=1$)** o **Arrastre Aguas Abajo ($M>1$)**, o bien cualquiera de los **6 regímenes de Mach** (o hacer clic en cualquier fila del cuadro sinóptico inferior).
2. **Dos Marcos de Referencia Intercambiables:**
   - **Túnel de Viento (Flujo $\to$):** Perturbación fija con el fluido moviéndose a velocidad $V$.
   - **Fuente Móvil ($\leftarrow$ Avión):** Fluido en reposo con el cuerpo desplazándose a velocidad $V$.
3. **Demostración Geométrica en Vivo del Cono de Mach:**
   - Superpone el triángulo rectángulo formado por el desplazamiento del centro ($V \cdot t$) y el radio de la onda sonora ($c \cdot t$), demostrando visualmente $\sin\mu = \frac{c t}{V t} = \frac{1}{M}$.
4. **Panel Auxiliar Dual (Canal 1D + Diagrama Espacio-Tiempo):**
   - Permite alternar entre la propagación 1D de los frentes $V-c$ y $V+c$ y el **diagrama espacio-tiempo $(x, t)$** con las rectas características $x = (V-c)t$ y $x = (V+c)t$.
5. **Propiedades del Gas y Relaciones Isentrópicas:**
   - Permite cambiar el gas (Aire, Helio, $\text{CO}_2$, Vapor de agua) y la temperatura $T$ para ver cómo cambia $c = \sqrt{\gamma R T}$ y las razones de estancamiento $T_0/T$, $p_0/p$ y $\rho_0/\rho$.
