# Réplica de OpenAI: Investigación

Github Pages url: https://marilopez-dev.github.io/OpenIA-TP-MarianaLopez/

Trabajo práctico de maquetación en HTML y CSS puro, basado en
[esta página de OpenAI](https://openai.com/es-419/solutions/use-case/research/).
Es un ejercicio académico, sin relación con OpenAI. Las imágenes y el logo pertenecen a OpenAI.

## Secciones

- Header
- Hero (con el banner de novedades)
- Encuentra la solución adecuada
- Footer (parte inferior)

## Estructura

```text
index.html
css/styles.css
img/
```

## Diseño responsive

Los estilos son mobile first y cubren de 320px a 2000px de ancho.

| Ancho mínimo | Cambio principal |
| --- | --- |
| Base | Una columna, menú desplegable |
| 600px | Botones del hero en fila |
| 768px | Títulos más grandes y banner en una línea |
| 1024px | Hero en dos columnas, tarjetas y footer en fila |
| 1200px | Navegación en línea dentro del header |
| 1400px | Título del hero en su tamaño máximo |

El menú mobile usa el atributo `popover` de HTML, sin JavaScript.
