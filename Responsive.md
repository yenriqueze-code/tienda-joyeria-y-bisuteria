/* ===========================
   RESPONSIVE DESIGN - KS Cosméticos
   Adaptado del ejemplo TechStore a las
   clases reales del proyecto: .header,
   .navbar, .hero, .novedades-title,
   .productos, .producto, .footer
   =========================== */

/* ===== MOBILE FIRST (< 768px) ===== */

/* Reset para móviles */
body {
    overflow-x: hidden;
}

* {
    box-sizing: border-box;
}

/* Header en móviles */
.header {
    padding: 1rem 0;
}

.header img {
    width: 160px;
    height: auto;
}

/* Navbar vertical en móviles */
.navbar {
    flex-direction: column;
    gap: 0.3rem !important;
    padding: 12px 0;
}

.navbar a {
    display: block;
    width: 100%;
    padding: 0.7rem;
    text-align: center;
    font-size: 0.9rem;
}

/* Hero en móviles */
.hero {
    padding: 40px 1rem;
}

.hero h1 {
    font-size: 1.8rem;
}

.hero p {
    font-size: 0.95rem;
}

.novedades-title {
    font-size: 12px;
    letter-spacing: 2px;
}

/* Catálogo en una sola columna */
.productos {
    flex-direction: column !important;
    align-items: center;
    gap: 1.2rem !important;
    padding: 1rem !important;
    margin: 0 auto 40px auto !important;
}

.producto {
    width: 100% !important;
    max-width: 320px;
    height: auto !important;
}

/* Imágenes fluidas dentro de la tarjeta */
.producto img {
    width: 100%;
    height: 200px;
    border-radius: 8px;
}

/* Ajustes de fuentes en móviles */
.producto h3 {
    font-size: 1.05rem;
}

.producto p {
    font-size: 0.85rem;
}

.producto .precio {
    font-size: 0.95rem;
    padding: 6px 12px !important;
}

/* Botón agregar en móviles */
.producto .btn-agregar {
    width: 100% !important;
    padding: 10px !important;
    font-size: 0.85rem;
}

/* Footer en móviles */
.footer {
    padding: 1rem !important;
    font-size: 0.75rem;
}

/* ===== TABLETS (768px - 1023px) ===== */
@media (min-width: 768px) and (max-width: 1023px) {

    .header img {
        width: 210px;
    }

    .navbar {
        flex-direction: row !important;
        gap: 1.5rem !important;
    }

    .navbar a {
        display: inline-block;
        width: auto;
        padding: 8px 12px;
    }

    /* Hero tablet */
    .hero {
        padding: 50px 1.5rem;
    }

    .hero h1 {
        font-size: 2.2rem;
    }

    .hero p {
        font-size: 1rem;
    }

    /* 2 columnas de productos */
    .productos {
        flex-direction: row !important;
        flex-wrap: wrap;
        gap: 1.8rem !important;
        padding: 1.5rem !important;
    }

    .producto {
        width: 46% !important;
        max-width: none;
    }

    /* Ajustes en fuentes */
    .producto h3 {
        font-size: 1.15rem;
    }

    .producto p {
        font-size: 0.9rem;
    }

    .producto .precio {
        font-size: 1rem;
    }
}

/* ===== DESKTOP (1024px+) ===== */
@media (min-width: 1024px) {

    .header img {
        width: 260px;
    }

    .header {
        padding: 1.3rem 0;
    }

    .navbar {
        gap: 2rem !important;
    }

    .navbar a {
        padding: 10px 18px;
        font-size: 0.95rem;
    }

    /* Hero desktop */
    .hero {
        padding: 70px 2rem;
    }

    .hero h1 {
        font-size: 2.8rem;
    }

    .hero p {
        font-size: 1.1rem;
    }

    /* Catálogo en fila, como el diseño original */
    .productos {
        flex-direction: row !important;
        flex-wrap: wrap;
        gap: 24px !important;
        padding: 30px !important;
    }

    .producto {
        width: 230px !important;
        height: 340px !important;
    }

    .producto .btn-agregar:hover {
        background-color: #7e0b0b;
        color: #ffffff;
        transform: translateY(-2px);
    }
}

/* ===== Ajustes Generales ===== */

/* Asegurar que las imágenes no causen scroll horizontal */
img {
    max-width: 100%;
    height: auto;
    display: block;
}

/* Transiciones suaves */
a, button, .producto {
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Focus styles para accesibilidad */
button:focus,
a:focus {
    outline: 2px solid #E6007E;
    outline-offset: 2px;
}

.btn-agregar:active {
    transform: scale(0.98);
}

/* Smooth scroll behavior */
html {
    scroll-behavior: smooth;
}
