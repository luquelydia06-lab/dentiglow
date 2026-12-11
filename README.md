[index.html](https://github.com/user-attachments/files/36213187/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DentiGlow | Cuidado Dental Moderno</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a href="#inicio" class="brand" aria-label="Inicio de DentiGlow">
        <img src="img/logo-dentiglow.png" alt="Logotipo de DentiGlow con un diente y una pompa rosa" class="brand-logo">
        <span class="brand-name">DentiGlow</span>
      </a>

      <nav class="main-nav" aria-label="Navegación principal">
        <ul>
          <li><a href="#producto">Producto</a></li>
          <li><a href="#video">Vídeo</a></li>
          <li><a href="#audio">Audio</a></li>
          <li><a href="#contacto">Contacto</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="inicio">
    <!-- Portada / Hero -->
    <section class="hero">
      <div class="container hero-content">
        <span class="badge">Higiene bucodental portátil</span>
        <h1>Cuidado Dental Moderno</h1>
        <p class="hero-text">
          Chicle blanqueador de acción rápida y uso cotidiano pensado para mantener una sonrisa limpia,
          fresca y brillante en cualquier momento: antes de una reunión, una entrevista o entre clases.
        </p>
        <a href="#producto" class="btn-cta">Descubre DentiGlow</a>
      </div>
    </section>

    <!-- Sección Producto -->
    <section id="producto" class="section">
      <div class="container">
        <h2>Producto</h2>
        <p class="section-intro">
          Una solución práctica y actual diseñada especialmente para jóvenes y adultos jóvenes (16–30 años)
          que buscan frescor inmediato y cuidado estético sin complicaciones.
        </p>

        <div class="cards-grid">
          <article class="card">
            <h3>Acción rápida y frescor</h3>
            <p>
              Formato cómodo para llevar siempre contigo y refrescar el aliento al instante en el día a día.
            </p>
          </article>

          <article class="card">
            <h3>Estética y confianza</h3>
            <p>
              Pensado para acompañarte en momentos clave como entrevistas de trabajo, encuentros sociales o jornadas intensas.
            </p>
          </article>

          <article class="card">
            <h3>Identidad fresca</h3>
            <p>
              Combina la limpieza del azul dental con el dinamismo del rosa chicle en una propuesta cercana y moderna.
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- Sección Vídeo -->
    <section id="video" class="section section-alt">
      <div class="container">
        <h2>Vídeo promocional</h2>
        <p class="section-intro">
          Mira cómo DentiGlow acompaña una situación cotidiana de prisas antes de una entrevista de trabajo.
        </p>

        <div class="media-box">
          <video controls preload="metadata" poster="img/logo-dentiglow.png">
            <source src="video/video-dentiglow.mp4" type="video/mp4">
            Tu navegador no soporta la reproducción de vídeo en HTML5.
          </video>
        </div>
      </div>
    </section>

    <!-- Sección Audio -->
    <section id="audio" class="section">
      <div class="container">
        <h2>Audio de marca</h2>
        <p class="section-intro">
          Escucha la pieza sonora asociada a la campaña de DentiGlow cuando tú decidas reproducirla.
        </p>

        <div class="media-box audio-box">
          <audio controls preload="metadata">
            <source src="audio/audio-dentiglow.mp3" type="audio/mpeg">
            Tu navegador no soporta la reproducción de audio en HTML5.
          </audio>
        </div>
      </div>
    </section>

    <!-- Sección Contacto -->
    <section id="contacto" class="section section-alt">
      <div class="container contact-box">
        <h2>Contacto</h2>
        <p>
          ¿Quieres saber más sobre el concepto DentiGlow o colaborar en este proyecto académico?
        </p>
        <form class="contact-form" action="#" method="post">
          <div class="form-group">
            <label for="nombre">Nombre o alias</label>
            <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required>
          </div>
          <div class="form-group">
            <label for="mensaje">Mensaje</label>
            <textarea id="mensaje" name="mensaje" rows="4" placeholder="Escribe tu consulta sobre DentiGlow..." required></textarea>
          </div>
          <button type="submit" class="btn-submit">Enviar mensaje</button>
        </form>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <div>
        <strong>DentiGlow</strong> — Cuidado Dental Moderno. Proyecto académico de Marketing Digital (marca conceptual/ficticia).
      </div>
      <nav aria-label="Enlaces rápidos del pie de página" class="footer-links">
        <a href="#producto">Producto</a>
        <a href="#video">Vídeo</a>
        <a href="#audio">Audio</a>
        <a href="#contacto">Contacto</a>
      </nav>
    </div>
  </footer>
</body>
</html>
