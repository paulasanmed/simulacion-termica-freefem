# Simulación Térmica Transitoria y Análisis de Avería en FreeFEM++

Modelización numérica mediante el Método de los Elementos Finitos (FEM) de la evolución de temperatura en una pieza metálica con refrigeración interna y análisis del margen de seguridad térmica ante un fallo en el circuito refrigerante.

## Descripción del Modelo Físico
Se estudia la distribución de temperatura $u(x,y,t)$ en una sección circular ($R_0 = 5\text{ m}$) con:
* **Frontera exterior ($\Gamma_0$):** Temperatura fija a $15\,^\circ\text{C}$ (condición Dirichlet).
* **Conducto central ($\Gamma_1$, $R_1 = 2\text{ m}$):** Paso de fluido caliente a $200\,^\circ\text{C}$ con intercambio convectivo ($H_1 = 25$).
* **Sistema de refrigeración ($\Gamma_2$):** 8 canales circulares de radio $r = 0.5\text{ m}$ dispuestos simétricamente en $R_c = 3.5\text{ m}$ con líquido refrigerante a $15\,^\circ\text{C}$ ($H_2 = 25$ en régimen normal).

El comportamiento térmico se rige por la ecuación del calor parabólica con parámetros $C = 10$ y $K = 10$, partiendo de una temperatura inicial uniforme de $15\,^\circ\text{C}$.

## Método Numérico
* **Discretización espacial:** Elementos finitos continuos lineales a trozos ($P_1$) sobre una malla triangular de 4.118 elementos y 2.226 vértices.
* **Discretización temporal:** Esquema de Euler implícito con paso $\Delta t = 0.1\text{ s}$.

## Resultados Principales
1. **Régimen estacionario:** Partiendo de $15\,^\circ\text{C}$, la pieza alcanza el equilibrio térmico en torno a $t = 6.3\text{ s}$ con una temperatura máxima estabilizada de **$155.243\,^\circ\text{C}$** concentrada alrededor del conducto interior, mientras los 8 canales evacúan el flujo de calor hacia el exterior.
2. **Simulación de avería ($H_2: 25 \rightarrow 0.1$):** Al simular una pérdida brusca de capacidad refrigerante desde el estado estacionario, la pieza supera el umbral crítico de **$170\,^\circ\text{C}$ en $2.6\text{ s}$** ($u_{\max} = 170.036\,^\circ\text{C}$), estabilizándose finalmente en $171.638\,^\circ\text{C}$ a partir de $t = 12.4\text{ s}$.

## Estructura y Ejecución
* `ejercicio3b.edp`: Código fuente en FreeFEM++ (mallado, evolución normal, cálculo estacionario, vector flujo de calor y simulación de avería).
* `informe_simulacion_termica.pdf`: Memoria técnica con formulación variacional, demostración de existencia y unicidad (Lax-Milgram) y análisis de resultados.

Para ejecutar la simulación en local:
```bash
FreeFem++ ejercicio3b.edp
