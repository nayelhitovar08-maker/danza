<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Colombia Ritmo y Folklore | Danza Folclórica Colombiana</title>
    <meta name="description" content="Explora la riqueza cultural, historia y diversidad de la danza folclórica colombiana. Desde la Cumbia hasta el Sanjuanero.">
</head>
<body>

    <header>
        <div class="logo">
            <h1>Colombia Ritmo y Folklore</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#regiones">Danzas por Regiones</a></li>
                <li><a href="#historia">Historia e Impacto</a></li>
                <li><a href="#galeria">Galería Cultural</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <main>
        
        <section id="inicio">
            <div>
                <h2>El Corazón de un País Hecho Movimiento</h2>
                <p>La danza folclórica en Colombia es el resultado del mestizaje cultural indígena, africano y español. Cada coreografía cuenta una historia de libertad, romance, trabajo y celebración.</p>
                <a href="#regiones" role="button">Explorar las Danzas</a>
            </div>
        </section>

        <section id="regiones">
            <h2>Danzas Principales por Regiones</h2>
            <p>Descubre los ritmos que definen la identidad de nuestras regiones biogeográficas.</p>

            <div class="grid-regiones">
                <article class="danza-card">
                    <h3>La Cumbia (Región Caribe)</h3>
                    <figure>
                        <img src="https://via.placeholder.com/400x250" alt="Pareja bailando Cumbia con velas y trajes típicos blancos">
                        <figcaption>Cumbia: El cortejo y el sincretismo cultural.</figcaption>
                    </figure>
                    <p>Es la danza madre de Colombia. De origen africano e indígena, representa el cortejo de un hombre hacia una mujer. Ella, con un manojo de velas en la mano, frena la sensual insistencia de su pareja.</p>
                </article>

                <article class="danza-card">
                    <h3>El Bambuco y Sanjuanero (Región Andina)</h3>
                    <figure>
                        <img src="https://via.placeholder.com/400x250" alt="Bailarines ejecutando la coreografía del Sanjuanero Huilense">
                        <figcaption>Sanjuanero: Elegancia y coquetería andina.</figcaption>
                    </figure>
                    <p>Danzas campesinas caracterizadas por los pies cruzados, el rústico galanteo y el uso de pañuelos. El Sanjuanero destaca por sus ocho figuras coreográficas estrictas llenas de gracia y picardía.</p>
                </article>

                <article class="danza-card">
                    <h3>El Currulao (Región Pacífica)</h3>
                    <figure>
                        <img src="https://via.placeholder.com/400x250" alt="Bailarines afrocolombianos agitando pañuelos en el Currulao">
                        <figcaption>Currulao: Fuerza ancestral y herencia africana.</figcaption>
                    </figure>
                    <p>Una danza de corte sagrado y festivo impregnada de herencia africana. Al ritmo del bombo, las marimbas de chonta y los cununos, los bailarines ejecutan movimientos ágiles con giros y sutiles manejos de pañuelos.</p>
                </article>

                <article class="danza-card">
                    <h3>El Joropo (Región Orinoquía)</h3>
                    <figure>
                        <img src="https://via.placeholder.com/400x250" alt="Zapateo en el Joropo llanero">
                        <figcaption>Joropo: Fuerza, zapateo y destreza llanera.</figcaption>
                    </figure>
                    <p>El baile de los llanos orientales. Destaca por el vertiginoso zapateo del hombre y el escobillado de la mujer, simulando el galope del caballo y el temperamento recio de la vida llanera.</p>
                </article>
            </div>
        </section>

        <section id="historia">
            <h2>Historia, Vestuario e Instrumentación</h2>
            <div class="contenido-historia">
                <article>
                    <h3>El Valor del Vestuario</h3>
                    <p>Los trajes típicos son obras de arte vivas. Desde las amplias polleras de la Cumbia que emulan las olas del mar, hasta las faldas bordadas a mano del Sanjuanero que relatan la flora local; cada color y costura tiene un propósito narrativo.</p>
                </article>
                <article>
                    <h3>La Música de Fondo</h3>
                    <p>No hay danza sin su música. El folklore colombiano cobra vida gracias a instrumentos ancestrales como la gaita indígena, los tambores africanos (alegre, llamador y tambora) y el tiple andino.</p>
                </article>
            </div>
        </section>

        <section id="galeria">
            <h2>Galería de la Tradición</h2>
            <div class="galeria-contenedor">
                <img src="https://via.placeholder.com/300x200" alt="Primer plano de falda folclórica colorida en movimiento">
                <img src="https://via.placeholder.com/300x200" alt="Músico tocando tambor alegre en el Carnaval de Barranquilla">
                <img src="https://via.placeholder.com/300x200" alt="Pareja llanera posando en el atardecer">
                <img src="https://via.placeholder.com/300x200" alt="Sombrero vueltiao, símbolo artesanal de Colombia">
            </div>
        </section>

        <section id="contacto">
            <h2>¿Te apasiona el Folklore?</h2>
            <p>Déjanos tus datos si quieres recibir información sobre talleres de danza, festivales nacionales o material de investigación pedagógica.</p>
            
            <form action="#" method="POST">
                <label for="nombre">Nombre Completo:</label>
                <input type="text" id="nombre" name="nombre" required placeholder="Ej. María Camila">

                <label for="email">Correo Electrónico:</label>
                <input type="email" id="email" name="email" required placeholder="tuemail@analisis.com">

                <label for="interes">Danza de mayor interés:</label>
                <select id="interes" name="interes">
                    <option value="cumbia">Cumbia</option>
                    <option value="bambuco">Bambuco / Sanjuanero</option>
                    <option value="currulao">Currulao</option>
                    <option value="joropo">Joropo</option>
                    <option value="otro">Otras expresiones</option>
                </select>

                <label for="mensaje">Mensaje o Sugerencia:</label>
                <textarea id="mensaje" name="mensaje" rows="4" placeholder="Escribe tu mensaje aquí..."></textarea>

                <button type="submit">Enviar Solicitud</button>
            </form>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 Colombia Ritmo y Folklore. Diseñado para la preservación y divulgación de la identidad cultural colombiana.</p>
    </footer>

</body>
</html>
