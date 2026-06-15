<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Electivos en Diseño UCH — ¿Cómo elegir?</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- ENCABEZADO -->
  <header>
    <div class="header-eyebrow">Universidad de Chile · Carrera de Diseño</div>
    <h1>171 electivos.<br>¿Por dónde empezar?</h1>
    <p class="header-lead">
      La malla de Diseño UCH ofrece una de las ofertas electivas más amplias del país. 
      Pero más opciones no siempre facilitan la decisión. Esta página analiza cómo está 
      estructurada esa oferta —por mención, créditos y área temática— para ayudarte a 
      elegir con más consciencia.
    </p>
    <div class="header-meta">Dupla 3 · Diseño y Visualización de Información · 2025</div>
  </header>

  <main>

    <!-- SECCIÓN 1: ¿Cuántos electivos hay realmente? -->
    <section id="seccion-1">
      <div class="section-label">01 · La oferta</div>
      <h2>De 204 registros a 171 electivos únicos</h2>
      <p>
        El catálogo oficial registra 204 asignaturas electivas, pero tras eliminar 
        duplicados y entradas incompletas, el número real es <strong>171 electivos únicos</strong>. 
        Lejos de ser un dato menor, esta diferencia revela que la oferta es más difusa de 
        lo que aparenta: algunos ramos se repiten entre menciones, otros comparten 
        contenido bajo distintos nombres.
      </p>
      <p>
        La siguiente visualización muestra cómo se distribuyen esos 171 electivos 
        entre las dos menciones y la oferta compartida.
      </p>

      <!-- SVG 1: Desde RAWGraphs — distribución por mención -->
      <figure class="viz-container" id="viz-svg-1">
        <div class="viz-placeholder">
          <span class="placeholder-label">SVG 1 · RAWGraphs</span>
          <span class="placeholder-desc">Distribución de electivos por mención<br>(insertar SVG exportado desde RAWGraphs)</span>
        </div>
        <figcaption>
          De los 171 electivos únicos, 63 pertenecen a la mención I y S, 
          59 a V y M, y 49 son compartidos por ambas menciones.
        </figcaption>
      </figure>
    </section>

    <!-- SECCIÓN 2: El peso de los créditos -->
    <section id="seccion-2">
      <div class="section-label">02 · Los créditos</div>
      <h2>El 91% de los electivos vale 3 créditos</h2>
      <p>
        En términos de carga académica, la oferta es casi homogénea: 
        <strong>156 de los 171 electivos tienen 3 créditos</strong>, y solo 15 
        tienen 6. Esto significa que el peso diferenciador al escoger no está 
        en los créditos —que son casi siempre iguales— sino en el contenido 
        y la mención a la que pertenecen.
      </p>

      <!-- Chart.js 1: Barras por mención + créditos -->
      <figure class="viz-container" id="viz-chart-1">
        <canvas id="grafico-creditos"></canvas>
        <figcaption>
          Distribución de electivos de 3 y 6 créditos por mención. 
          La carga académica es casi uniforme en toda la oferta.
        </figcaption>
      </figure>
    </section>

    <!-- SECCIÓN 3: La paradoja de elegir -->
    <section id="seccion-3">
      <div class="section-label">03 · La paradoja</div>
      <h2>Más opciones, más difícil decidir</h2>
      <p>
        La psicología del consumidor ha documentado lo que se conoce como 
        <em>paradoja de la elección</em>: cuando hay demasiadas opciones disponibles, 
        las personas tienden a postergar o evitar la decisión. En el contexto 
        curricular, esto se traduce en electivos elegidos por descarte o por 
        recomendación informal, no por afinidad real con un perfil de egreso.
      </p>
      <p>
        Para contrarrestar esto, los 171 electivos pueden organizarse en 
        <strong>6 grandes áreas temáticas</strong> con lógica curricular clara. 
        La siguiente visualización muestra ese proceso de agrupación.
      </p>

      <!-- SVG 2: Desde RAWGraphs — proceso de agrupación 18→6→4 -->
      <figure class="viz-container" id="viz-svg-2">
        <div class="viz-placeholder">
          <span class="placeholder-label">SVG 2 · RAWGraphs</span>
          <span class="placeholder-desc">Proceso de reducción: 18 grupos → 6 grupos → 4 certificaciones<br>(insertar SVG exportado desde RAWGraphs)</span>
        </div>
        <figcaption>
          La reducción progresiva de agrupaciones busca hacer la oferta 
          legible sin sacrificar su diversidad.
        </figcaption>
      </figure>
    </section>

    <!-- SECCIÓN 4: Las 4 certificaciones -->
    <section id="seccion-4">
      <div class="section-label">04 · Las áreas</div>
      <h2>Cuatro grandes énfasis para orientar la elección</h2>
      <p>
        Al llevar las 6 áreas a su forma más sintética, emergen 
        <strong>4 certificaciones</strong> que agrupan los electivos según 
        el tipo de práctica diseñadora que desarrollan: comunicativa, 
        productiva, territorial y estratégica. Ninguna es exclusiva de 
        una mención: las 4 pueden complementar cualquier perfil.
      </p>

      <!-- Chart.js 2: Dona con las 4 certificaciones -->
      <figure class="viz-container" id="viz-chart-2">
        <canvas id="grafico-certificaciones"></canvas>
        <figcaption>
          Distribución de electivos según las cuatro áreas de énfasis propuestas. 
          Los electivos compartidos entre menciones refuerzan la transversalidad del catálogo.
        </figcaption>
      </figure>
    </section>

    <!-- SECCIÓN 5: Buscador y tabla -->
    <section id="seccion-5">
      <div class="section-label">05 · El catálogo</div>
      <h2>Explora los 171 electivos</h2>
      <p>
        Usa el buscador para filtrar por nombre, código o mención. 
        La tabla se actualiza en tiempo real.
      </p>

      <div class="buscador-container">
        <input 
          type="text" 
          id="buscador" 
          placeholder="Buscar electivo, código o mención…" 
          autocomplete="off"
        />
        <span id="resultado-count"></span>
      </div>

      <div class="tabla-wrapper">
        <table id="tabla-electivos">
          <thead>
            <tr>
              <th>Código</th>
              <th>Nombre</th>
              <th>Mención</th>
              <th>Créditos</th>
            </tr>
          </thead>
          <tbody id="tabla-body">
            <!-- Generado por script.js -->
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <footer>
    <p>Datos: Catálogo de asignaturas electivas · Carrera de Diseño, Universidad de Chile · 2024–2025</p>
    <p>Diseño y Visualización de Información · FAU UCH · Dupla 3</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="data.js"></script>
  <script src="script.js"></script>
</body>
</html>
