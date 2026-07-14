# Neque - Assets

Imagenes publicas de producto, servidas gratis por el CDN de jsDelivr.

- `catalogo/` - 40 WebP optimizados (~160 KB c/u). Esto es lo que sirve la tienda.

URL publica de cualquier imagen:

```
https://cdn.jsdelivr.net/gh/minorinzzz/neque-assets@main/catalogo/<public-id>.webp
```

Ejemplo:
https://cdn.jsdelivr.net/gh/minorinzzz/neque-assets@main/catalogo/hoodie-guinda-hombre-1.webp

Los public-id son los mismos de `config/disciplina_fotos.php` en el backend.

Los JPG originales (masters, ~860 KB c/u) NO estan aqui: viven en
`storage/app/disciplina-finales` del backend, fuera de git.
