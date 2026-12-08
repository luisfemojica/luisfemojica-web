# luisfemojica.com

Sitio web personal de Luis Fe Mojica - Desarrollador Full Stack

## 🚀 Tecnologías

- **Frontend:** HTML5, CSS3, JavaScript
- **Hosting:** AWS S3 + CloudFront
- **DNS:** Route 53
- **CI/CD:** GitHub Actions
- **Dominio:** luisfemojica.com

## 🌐 URLs

- **Producción:** https://luisfemojica.com
- **S3 Static Website:** http://luisfemojica.com.s3-website-us-east-1.amazonaws.com

## 📁 Estructura

```
├── index.html      # Página principal (URL canónica: https://luisfemojica.com/)
├── 404.html        # Página de error
├── robots.txt      # SEO robots
├── sitemap.xml     # Mapa del sitio
└── README.md       # Este archivo
```

## 🛠️ Desarrollo

```bash
# Clonar repositorio
git clone https://github.com/luisfemojica/luisfemojica-web.git
cd luisfemojica-web

# Hacer cambios y commit
git add .
git commit -m "Descripción de cambios"
git push origin main

# Subir a S3 (requiere AWS CLI configurado) solo los archivos del sitio
aws s3 cp index.html s3://luisfemojica.com/
aws s3 cp 404.html s3://luisfemojica.com/
aws s3 cp robots.txt s3://luisfemojica.com/
aws s3 cp sitemap.xml s3://luisfemojica.com/
aws s3 cp favicon.ico s3://luisfemojica.com/

# Invalidar la caché de CloudFront
aws cloudfront create-invalidation --distribution-id <ID> --paths "/*"
```

**No usar `aws s3 sync . --delete`**: el bucket guarda más cosas que este
repositorio y las borraría. Fuera de aquí viven `gallo-fighters/` (las páginas
de GALLO FIGHTERS, que pide Google Play y la verificación de OAuth; su fuente
está en el repo del juego, `tienda/web/gallo-fighters/`), `privacy.html` y
`terms.html` (dAnI Pipeline) y el `.txt` de verificación de TikTok.

## 📧 Contacto

- **Email:** contacto@luisfemojica.com
- **GitHub:** [@luisfemojica](https://github.com/luisfemojica)
- **Ubicación:** Jiutepec, Morelos, México

---

**Estado:** 🚀 En producción  
**Última actualización:** Agosto 2025
