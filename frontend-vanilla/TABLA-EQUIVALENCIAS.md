# Tabla de Equivalencias: CSS Puro vs. Tailwind CSS

Esta tabla documenta la migración de las 10 clases principales del sistema de diseño (Momento 3) hacia las utilidades de Tailwind CSS (Momento 4).

| # | Componente / Clase CSS | Equivalente en Tailwind CSS | Descripción |
| :--- | :--- | :--- | :--- |
| 1 | `.encabezado` | `bg-primario text-white p-4 flex justify-between items-center` | Contenedor del header con color de fondo, texto blanco, padding y alineación. |
| 2 | `.menu a` | `block px-3 py-2 rounded-md hover:bg-primario-oscuro` | Enlaces del menú con padding, bordes redondeados y estado hover. |
| 3 | `.contenido` | `w-full max-w-7xl mx-auto p-4 md:p-8` | Contenedor principal centrado, con ancho máximo y padding adaptativo. |
| 4 | `.pie` | `bg-primario text-white text-sm p-4 text-center` | Footer con fondo, texto pequeño, padding y centrado. |
| 5 | `.btn-primario` | `bg-primario text-white px-6 py-2 rounded-radio font-semibold hover:bg-primario-oscuro` | Botón principal con color, padding, texto y efecto hover. |
| 6 | `.campo` | `flex flex-col gap-1` | Contenedor de formulario con dirección de columna y espacio entre elementos. |
| 7 | `.campo label` | `font-semibold text-sm` | Etiqueta de campo con negrita y tamaño de texto pequeño. |
| 8 | `select, input` | `w-full p-2 border border-borde rounded-radio bg-superficie` | Campos de entrada con ancho completo, padding, borde y bordes redondeados. |
| 9 | `.celda-horario.libre` | `bg-libre text-libre-texto p-2 min-h-[3rem] flex items-center justify-center` | Celda de la grilla con color verde, padding, altura mínima y centrado. |
| 10 | `.grilla-semanal` | `grid grid-cols-[4rem_repeat(6,1fr)] gap-[2px] bg-borde border-2 border-borde rounded-radio` | La grilla semanal completa usando CSS Grid de Tailwind. |