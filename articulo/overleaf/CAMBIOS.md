# Cambios en main.tex (versión corregida)

Cómo usar: sube el .zip a Overleaf (New Project > Upload Project) y compila con pdfLaTeX.
Lo que está en rojo con \pend{...} son datos que solo tiene el equipo. Cuando los completen, se
pueden quitar todas las marcas rojas a la vez con \renewcommand{\pend}[1]{#1}.
El anexo de justificación (justificacion.tex) se activa descomentando \input{justificacion}
al final de main.tex; no cuenta para las 6 páginas.

## 1. Errores de LaTeX que impedían compilar o daban advertencias
- Ecuación del virial: sobraba una llave `}`, por eso no compilaba.
- `\braket{m|\hat{H|n}}` corregido a ⟨m|Ĥ|n⟩.
- Diez `\label{fig:enter-label}` duplicados, ahora cada figura y tabla tiene su etiqueta y se cita con \ref.
- Nueve `\bibitem{disoluciones}` con la misma clave, ahora cada referencia tiene su clave y se cita con \cite.
- `&` sin escapar en la bibliografía (error de compilación en Overleaf).
- Nombres de figuras con espacios (`E_0 L0.png`) renombrados y movidos a figuras/.
- Se quitaron paquetes sin uso (lipsum, braket) y el \author/\title de la plantilla. Se añadieron T1, booktabs, longtable, caption.

## 2. Ortografía y estilo (crítica 4.3)
- Tildes: título, encabezado, "Análisis", "auditoría", "energía", "cuántico", etc.
- Erratas: sta→ésta, DIagnonalización, tambipen, aniquilización, cupantico, Faynman, oservables,
  supoisciones, Condifiones, despresiables, Marcov→Markov, Geminis→Gemini, ecuaci´on, EL.
- "tamaño de acierto" → "amplitud máxima del salto".
- "amplitud de oscilación" → dispersión σx = sqrt(⟨x²⟩), con valores.
- Se eliminó "excelente acuerdo" y toda afirmación sin criterio cuantitativo.

## 3. Contenido (críticas mayores del reporte)
- 3.1 Metropolis: ahora dice que un movimiento con ΔS>0 se acepta con probabilidad e^{-ΔS}
  (antes: "de lo contrario no se tendrá en cuenta"). Se explica el balance detallado y que h
  se congela antes de medir.
- 3.2 "Entropía" → "acción euclídea".
- 3.3 Notación unificada: g = λħ/(m²ω³), a = ωδτ, τ_k = kδτ, u_k = x_k/a, N_τ, ω (no w).
  Se elimina "ħ = c = 1". Acción reescalada y ΔS local numeradas. Prueba numérica de que la
  ΔS local es igual a la global (800 configuraciones, error 1e-14).
- 3.4 Periodicidad: Z = Tr e^{-βH}, densidad térmica, criterio βΔE ≥ 20, N_τ = int(250/a).
  Se corrige "condiciones periódicas entonces factores térmicos despreciables".
- 3.5 Virial: es una identidad exacta; lo que fallaba eran los momentos de Gemini.
  Se reescribió el punto 2 de la auditoría.
- 3.6 Densidades del primer excitado retiradas (la cadena muestrea |ψ0|²). De las figuras
  E_1 se conserva solo el correlador.
- 3.7 Correlador: ln C(nδτ) = ln A − δτ ΔE n, factor ln10 si se usa log10, A ≠ C(0),
  masa efectiva con arccosh. El ajuste 14.666 ± 0.000 se declara rechazado.
- 3.8 Límite continuo: nueva figura determinista que muestra por qué falla extrapolar desde a ≥ 0.10.
- 3.9 Tabla de Mittal (Termalizacion.png) pasa a tabla LaTeX con su fuente; tabla aparte con
  los parámetros propios. Se reconoce la aceptación 72–80 % fuera del 50–60 % declarado.
- 3.10 Se declara que uwerr subestima los errores (τ_int = 0.5); método Γ de Wolff.
- 3.11 DVR y GEVP declarados como "no ejecutados". Se elimina "coinciden a λ = 10^-6".
- 3.12 Tablas nuevas: referencias del continuo, de red, y corridas propias frente a la red.
- 3.13 Cita [10] sin entrada → referencia al código (identificador pendiente).
- 3.14 λ<0 reemplazado por doble pozo estable como trabajo futuro.
- Resumen y conclusiones reescritos con cifras. Declaración de uso de IA en el artículo.

## 4. Figuras
- Usadas: densidad_E0_red_continuo.png (antes "E_0 corr"), masa_efectiva_E1.png (antes "E1 coor"),
  E1_correlador_L0.png y E1_correlador_L1000.png (mitad izquierda de "E_1 L0" y "E_1 L1000"),
  referencias_deterministas.pdf (nueva, vectorial).
- Retiradas: Termalizacion.png (ahora tabla), "E_0 L0" y "E_0 L1000" (sus cifras van a la tabla 5),
  gemin.png y Geminis.png (resultados de Gemini rechazados; "Captura de pantalla..." era copia de E_0 L1000).

## 5. Pendientes del equipo (en rojo en el PDF)
1. Recalcular errores con método Γ o jackknife por bloques, incluidas las brechas.
2. Corridas MCMC con malla fina (a entre 0.01 y 0.04) y a acoplamiento débil.
3. Completar tabla 2: h, aceptación, N_therm, nº de medidas y semillas de cada corrida.
4. Brecha armónica: 0.985 (consola) o 0.982 (Anexo A).
5. Modelo y versión de Gemini y OpenAI; identificador del repositorio del código.
6. Exportar las figuras propias como vectoriales con barras de error.
