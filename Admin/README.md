# Garage Evil – Prototipo del panel administrativo

Prototipo web para la gestión de un taller de motocicletas. Incluye las páginas de **Citas** y **Clientes**, con menú lateral, tarjetas de indicadores, tablas con datos y formularios desplegables.
## 3. Qué hace cada parte del CSS

El archivo `styles.css` define la identidad visual:

- **Variables de marca** (`:root`): `--garage-morado`, `--garage-morado-oscuro`, `--garage-morado-claro`, `--garage-negro`, `--garage-superficie`, `--garage-borde` y `--sidebar-ancho`.
- **`.btn-garage`**: botón morado de la marca (se usa junto a `btn`).
- **`.sidebar` y `.contenido`**: menú lateral fijo en pantallas grandes y desplazamiento del contenido para que no quede debajo del menú.
- **`.tarjeta-kpi` e `.icono-kpi`**: tarjetas de indicadores con borde morado y efecto al pasar el mouse.
- **`.avatar`**: círculo con las iniciales del cliente o del usuario.
- **`.text-garage`**: texto en morado claro.
- **Estilos de Bootstrap personalizados**: foco de los campos, casillas, paginación y `list-group` en morado.
## 4. Estructura de cada página

1. **Menú lateral** (`<aside class="sidebar offcanvas-lg">`): logo, usuario y enlaces a todas las secciones. En el celular se abre con el botón de hamburguesa.
2. **Encabezado**: título de la página y botón desplegable para agendar una cita o agregar un cliente.
3. **Tarjetas de indicadores**: cuatro `tarjeta-kpi` con los totales.
4. **Contenido propio de la página**: en citas, la lista de citas de hoy y las barras de resumen por estado.
5. **Tabla de datos**: dentro de `table-responsive` para que se desplace en el celular.
6. **Ventana de confirmación**: modal que aparece al pulsar el botón de eliminar.

## 5. Pasos que se siguieron

1. **Definir la marca en CSS:** colores morados, fondo oscuro y las clases propias (`btn-garage`, `tarjeta-kpi`, `avatar`, `sidebar`).
2. **Armar el menú lateral:** con enlaces a las nueve secciones, el usuario y el botón de cerrar sesión. Se resalta la sección activa con la clase `active`.
3. **Crear las tarjetas de indicadores:** con `row`, `col-6 col-xl-3` y `tarjeta-kpi`, para que se acomoden de dos en dos en el celular y de cuatro en cuatro en pantalla grande.
4. **Escribir las tablas con los datos:** cada registro es una fila `<tr>` con sus celdas `<td>` dentro del `<tbody>`. Los estados llevan una insignia de color (`badge text-bg-success`, `text-bg-warning`, etc.).
5. **Hacer el formulario desplegable:** con un `dropdown` de Bootstrap. Contiene campos con el atributo `required`, de modo que el navegador avisa si falta alguno.
6. **Agregar las acciones de cada fila:** un botón de editar (enlace a la página de edición) y uno de eliminar (abre la ventana de confirmación).
7. **Repetir la estructura en clientes:** misma plantilla, con otros datos, columnas e indicadores.

Ejemplo de cómo se escribe una fila de la tabla:

```html
<!--permite desplazar la tabla en el celular-->
<div class="table-responsive">
    <table class="table table-dark table-hover align-middle mb-0">
        <thead>
            <tr><th>Cliente</th><th>Documento</th><th>Teléfono</th><th>Estado</th></tr>
        </thead>
        <!--cuerpo de la tabla-->
        <tbody>
            <tr><td>Carlos Morales</td><td>1012345678</td><td>3001234567</td>
            <td><span class="badge text-bg-success">Activo</span></td></tr>
        </tbody>
    </table>
</div>
```
## . Cómo usarlo

1. Copia las carpetas `css` y `html` con la estructura de la sección 1.
2. Abre cualquiera de los archivos HTML en el navegador con doble clic, o con la extensión *Live Server* de VS Code.

### Cómo agregar o cambiar datos

- **Agregar un registro:** copia una fila `<tr>...</tr>` del `<tbody>`, pégala debajo y cambia el texto.
- **Cambiar el estado:** cambia la clase de la insignia (`text-bg-success`, `text-bg-warning`, `text-bg-info`, `text-bg-primary`, `text-bg-danger`, `text-bg-secondary`) y el texto.
- **Actualizar los indicadores:** edita a mano los números de las tarjetas y de las barras de resumen.
- **Opciones de las listas desplegables** (servicios, mecánicos, horas): están en las etiquetas `<option>` del formulario.


## . Limitaciones

- Al no haber JavaScript propio, los datos son fijos: agregar o borrar registros se hace editando el HTML.
- Los indicadores y las barras no se recalculan solos si cambias las filas.
- No hay filtros de búsqueda ni panel de detalle por cliente.
- Los formularios usan `action="#"`, así que no guardan nada. Para eso hace falta un servidor o una base de datos.
- Los botones de editar apuntan a `editar-cita.html` y `editar-cliente.html`, que aún no existen.
- El enlace del menú `sub_cateogorias.html` conserva la ortografía original; revisa si el archivo se llama `sub_categorias.html`.
- Las demás páginas del menú (motocicletas, servicios, categorías, repuestos, reportes, login) todavía no están hechas.

