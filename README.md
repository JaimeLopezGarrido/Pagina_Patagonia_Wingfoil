# Patagonia Wingfoil

Landing page oficial de **Patagonia Wingfoil**, la escuela de wingfoil de Gerónimo Rendón en el Complejo Petunia (Av. Ezequiel Bustillo 13500, San Carlos de Bariloche).

Web estática de una sola página, pensada para ser rápida, visual y orientada a la reserva directa por WhatsApp. Muestra las clases embarcadas y sus tarifas, el alquiler de equipos, la ubicación, los equipos KT Surfing, quién es el fundador y el Instagram de la escuela.

Publicada en [patagoniawingfoil.com](https://patagoniawingfoil.com) con GitHub Pages.

## Características principales

* **Identidad de marca:** paleta petróleo (`#004454`) y crema (`#F5ECDC`) del logo, con lima de acento; títulos en `Saira` itálica y texto en `Inter`.
* **Diseño responsive:** versión de celular propia (portada con el logo debajo de la foto, tarjetas de clases y equipos de a dos).
* **Movimiento:** zoom lento y parallax en la portada, cinta animada, aparición de elementos al hacer scroll, separadores con parallax y galerías que se deslizan. Respeta `prefers-reduced-motion`.
* **Reserva rápida:** cada pack abre WhatsApp con un mensaje ya escrito; botón flotante de WhatsApp.
* **Ubicación:** mapa de Google embebido que abre Google Maps con el Complejo Petunia.
* **SEO y redes:** meta description, Open Graph con imagen propia (`img/og.jpg`) y datos estructurados `schema.org`.

## Estructura

```
index.html      página completa (HTML + CSS + JS, sin frameworks)
img/            fotos optimizadas en WebP, logos, favicon e imagen para compartir
img/equipos/    fotos de producto KT por modelo
CNAME           dominio patagoniawingfoil.com
```

## Uso local

1. Cloná el repositorio:
   ```bash
   git clone https://github.com/JaimeLopezGarrido/Pagina_Patagonia_Wingfoil.git
   cd Pagina_Patagonia_Wingfoil
   ```
2. Levantá un servidor local y abrí `http://localhost:8731`:
   ```bash
   python3 -m http.server 8731
   ```

Fotos de acción: [@leocasanovaph](https://www.instagram.com/leocasanovaph/).
