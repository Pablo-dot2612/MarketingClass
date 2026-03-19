<div style="max-width:700px;margin:auto;font-family:Arial;padding:20px;background:#ffffff;border-radius:10px;box-shadow:0 0 10px rgba(0,0,0,0.1);">

<h2>Generador de Estrategia de Marketing</h2>

<label>Empresa:</label>
<input type="text" id="empresa" style="width:100%;padding:8px;margin:10px 0;">

<label>Producto o servicio:</label>
<input type="text" id="producto" style="width:100%;padding:8px;margin:10px 0;">

<label>Público objetivo:</label>
<input type="text" id="publico" style="width:100%;padding:8px;margin:10px 0;">

<button id="btnGenerar" style="padding:10px 15px;background:#0073aa;color:white;border:none;border-radius:6px;cursor:pointer;">
Generar respuesta
</button>

<div id="resultado" style="margin-top:20px;white-space:pre-line;"></div>

</div>

<script>
document.addEventListener("DOMContentLoaded", function() {

  document.getElementById("btnGenerar").addEventListener("click", function() {

    let empresa = document.getElementById("empresa").value;
    let producto = document.getElementById("producto").value;
    let publico = document.getElementById("publico").value;

    let texto = `
1. Estrategias de Marketing

Marketing Tradicional:
${empresa} utiliza anuncios en televisión, vallas publicitarias y promociones en revistas para aumentar la visibilidad de sus ${producto}.

Marketing Digital:
La marca emplea redes sociales, publicidad en Google (SEM), marketing de contenidos y campañas de email marketing para llegar a su audiencia online. También utiliza comercio electrónico y anuncios display.

2. Canales de Comunicación y Plataformas

Canales Tradicionales:
Televisión, radio y prensa escrita.

Canales Digitales:
- Redes Sociales: Instagram, Facebook y YouTube
- SEO/SEM: Posicionamiento web y Google Ads
- Email Marketing: Envío de correos promocionales
- Publicidad Display: Anuncios en sitios web

3. Mensaje y Segmento de Mercado

Mensaje de Marca:
${empresa} transmite un mensaje basado en calidad, innovación y estilo de vida.

Segmento de Mercado:
Se dirige a ${publico}, interesados en ${producto}, con presencia activa en redes sociales.
    `;

    document.getElementById("resultado").innerText = texto;

  });

});
</script>
