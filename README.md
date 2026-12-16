# Oscilador anarmónico cuántico

Proyecto del curso *Investigación a la introducción teórica*, Departamento de Física, Universidad Nacional de Colombia (2026).

**Autores:** Nicolás Acero Vargas, Jhon Sebastian Palacio y Daniel Santiago Moreno.

## Descripción

El oscilador anarmónico cuántico, con potencial V(x) = ½ mω²x² + λx⁴, no tiene solución analítica exacta y es un banco de pruebas clásico para métodos no perturbativos. En este proyecto se estudia mediante la integral de camino en tiempo euclídeo discretizado, muestreada con el algoritmo de Metropolis (Monte Carlo por cadenas de Markov), para el acoplamiento adimensional g = λħ/(m²ω³) ∈ {0, 1, 50, 1000}.

A partir de las configuraciones se estiman la energía del estado fundamental, la brecha E₁ − E₀ (por correladores y masa efectiva) y la densidad de probabilidad |ψ₀(x)|². Como referencia independiente se usa la diagonalización del hamiltoniano por diferencias finitas.

Notación usada en el artículo: g = λħ/(m²ω³), a = ω δτ, u_k = x_k / a, N_τ número de puntos de la red temporal.

## Contenido

```
articulo/
  Oscilador_anarmonico_corregido.pdf      Versión corregida tras la evaluación de pares
  version_original_Trinomio_de_Oro.pdf    Versión enviada a evaluación
  overleaf/                               Fuente LaTeX lista para subir a Overleaf
    main.tex                              Artículo
    justificacion.tex                     Anexo de justificación de cambios
    CAMBIOS.md                            Lista de cambios frente a la versión evaluada
    figuras/                              Figuras del artículo
codigo/
  Osc_Anarmonico_Resultados.ipynb         Notebook con la simulación (Python/Cython) y los resultados
  verificaciones_a_mano_simulacion_Python.pdf  Desarrollo a mano de la acción discreta y del algoritmo
bitacoras/
  bitacora_fase1_capitulo.pdf             Bitácora de la fase 1
  bitacora_fase2.pdf                      Bitácora de la fase 2
anexos/
  Anexos_IA.pdf                           Metodología de trabajo con inteligencia artificial
  respuesta_pares.pdf                     Respuesta a la evaluación de pares
presentacion/
  exposicion_oscilador_anarmonico.pdf     Diapositivas de la exposición
referencias/
  README.md                               Bibliografía del artículo con DOI y enlaces a arXiv
```

## Cómo usar

**Artículo en Overleaf.** Comprime la carpeta `articulo/overleaf/` en un .zip y súbelo en Overleaf con *New Project → Upload Project*. El archivo principal es `main.tex`.

**Notebook.** Ábrelo en Jupyter o Google Colab. Requiere Python 3 con `numpy`, `matplotlib` y `Cython` (la primera celda ejecuta `%load_ext Cython`).

## Pendientes conocidos

Los puntos pendientes del artículo corregido requieren datos del equipo: errores con el método Γ, corridas MCMC con malla fina, parámetros por corrida, versiones de los modelos de IA usados y la diferencia en la brecha armónica (0.985 frente a 0.982).
