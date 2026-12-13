# Probador de textos con Angular

Aplicación de práctica para explorar cómo un *pipe* transforma el texto en una plantilla de Angular. Incluye cinco ejemplos de clase y un probador interactivo que permite comparar distintas formas de acortar una frase.

[Ver la pantalla completa](vista-previa.png) · [Consultar las adecuaciones](ADECUACIONES.md)

![Probador interactivo con controles de longitud y vista previa](adecuacion-preview.png)

## Prueba el mismo texto de dos maneras

Abre **Ir al probador interactivo**, escribe `Angular transforma textos`, fija el límite en **10** y elige puntos suspensivos.

| Respetar palabras completas | Resultado |
| --- | --- |
| Desactivado | `Angular tr...` |
| Activado | `Angular...` |

La terminación se agrega después del corte. Por eso el resultado puede superar el límite seleccionado. También puedes elegir una flecha, un carácter de elipsis o ninguna terminación.

El probador admite límites de 10 a 200 caracteres, muestra contadores en tiempo real y permite copiar el resultado o restablecer el ejemplo.

## Ejecutar en local

Usa Node.js 24.15.0 o una versión posterior de la rama 24 y npm. El proyecto declara npm 11.12.1 e incluye Angular CLI como dependencia de desarrollo.

```bash
git clone https://github.com/angelloencisoa-sys/angular-project-demo.git
cd angular-project-demo
npm ci
npm start
```

Abre [localhost:4200](http://localhost:4200) para ver la aplicación.

| Comando | Función |
| --- | --- |
| `npm test -- --watch=false` | Ejecuta las pruebas una vez con Angular CLI y Vitest. |
| `npm run build` | Genera la compilación en `dist/`. |

## Cómo funciona

El [pipe truncate](src/app/truncate-pipe.ts) recibe el límite, la opción de conservar palabras enteras y la terminación. Por ejemplo:

```html
{{ textoLargo | truncate:40:true:' →' }}
```

Los [ejemplos de clase](src/app/demo-pipes/demo-pipes.html) muestran cómo combinar esos parámetros. El [componente interactivo](src/app/text-playground/text-playground.ts) reutiliza el mismo pipe y contempla dos casos adicionales: textos que ya caben en el límite y palabras largas sin espacios donde cortar.
