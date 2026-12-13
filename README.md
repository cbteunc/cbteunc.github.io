# Canasta Básica Total Estudiantil (CBTE)

Página web del proyecto CBTE, que estima cuánto cuesta estudiar. Está basada en el tema de Jekyll [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/).

🔗 https://cbteunc.github.io

## Actualización mensual

1. Editar los datos en `_data/cbte.yml`. Esto cambia automáticamente el inicio de la página. 
2. Agregar un post en `_posts/` (`AAAA-MM-DD-titulo.md`), con la misma estructura que los anteriores.
3. Completar el *front matter* del post. Con esos parámetros, los includes de la tabla y del botón del informe generan el contenido.

## Pie de página

El contenido del footer se edita en `_data/footer.yml`. Si querés cambiar textos, enlaces o contactos, hacelo ahí. En `_includes\footer\custom.html` están los logos y el botón de ir para arriba.

## Personalizaciones sobre el tema

- **CSS propio:** paleta de colores y detalles visuales de la página.
- **Includes:** `tabla-post` y `btn-informe`.
- **Layout `informes`:** muestra los posteos de forma más simple, con foco en el último.

## Ejecución local

Requiere Ruby y Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Luego abrir http://localhost:4000.

## Enlaces

- [Scraper de precios](https://github.com/cbteunc/cbte-scraper)
- Contacto: cbte.fcs.unc@gmail.com
