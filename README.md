<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LEC - Ingeniería y Construcción</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        /* Reset y tipografía */
        * {margin: 0; padding: 0; box-sizing: border-box;}
        body {font-family: 'Montserrat', sans-serif; color: #333; line-height: 1.6; scroll-behavior: smooth;}
        a {text-decoration: none; color: inherit;}
        img {max-width: 100%; display: block;}

        /* Header */
        header {
            position: relative;
            background: url('header-bg.jpg') center/cover no-repeat;
            color: white;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }
        header::after {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5);
        }
        header h1, header p {
            position: relative;
            z-index: 1;
        }
        header h1 {font-size: 3.2rem; margin-bottom: 20px;}
        header p {font-size: 1.3rem; max-width: 700px;}

        /* Nav */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(0, 64, 128, 0.95);
            display: flex;
            justify-content: center;
            z-index: 1000;
        }
        nav a {
            color: white;
            padding: 15px 25px;
            font-weight: 600;
            transition: background 0.3s;
        }
        nav a:hover {background: #005bb5;}

        /* Secciones */
        section {
            padding: 80px 20px;
            max-width: 1200px;
            margin: auto;
        }
        section h2 {
            font-size: 2.8rem;
            color: #004080;
            margin-bottom: 20px;
            text-align: center;
        }
        section p {text-align: center; max-width: 800px; margin: auto; margin-bottom: 40px;}

        /* Servicios con iconos */
        .services {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
        }
        .service {
            background: #f0f0f0;
            flex: 1 1 280px;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .service:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        .service i {
            font-size: 2.5rem;
            color: #0066cc;
            margin-bottom: 15px;
        }
        .service h3 {color: #0066cc; margin-bottom: 15px;}

        /* Contacto */
        .contact-form {
            max-width: 600px;
            margin: auto;
        }
        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border-radius: 8px;
            border: 1px solid #ccc;
        }
        .contact-form button {
            background: #004080;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: background 0.3s;
        }
        .contact-form button:hover {background: #0066cc;}

        /* Footer */
        footer {
            background: #004080;
            color: white;
            text-align: center;
            padding: 20px 0;
        }

        /* Animaciones */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 1s ease-out, transform 1s ease-out;
        }
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>

<nav>
    <a href="#inicio">Inicio</a>
    <a href="#quienes-somos">Quiénes Somos</a>
    <a href="#servicios">Servicios</a>
    <a href="#contacto">Contacto</a>
</nav>

<header id="inicio">
    <h1>LEC - Ingeniería y Construcción</h1>
    <p>Fundada por Juan Carlos Escobar, Julián Caviedes y Eduardo León de la Barra, ofrecemos soluciones innovadoras en ingeniería y supervisión de obras.</p>
</header>

<section id="quienes-somos" class="fade-in">
    <h2>Quiénes Somos</h2>
    <p>En LEC nos enfocamos en ofrecer servicios de construcción y supervisión con los más altos estándares de calidad y seguridad. Nuestro equipo combina experiencia, liderazgo y visión innovadora para cada proyecto.</p>
</section>

<section id="servicios" class="fade-in">
    <h2>Servicios</h2>
    <div class="services">
        <div class="service">
            <i class="fas fa-hard-hat"></i>
            <h3>Supervisión de Obras</h3>
            <p>Control y seguimiento de obras, garantizando calidad, eficiencia y cumplimiento normativo.</p>
        </div>
        <div class="service">
            <i class="fas fa-project-diagram"></i>
            <h3>Diseño Estructural</h3>
            <p>Proyectos de ingeniería estructural para edificios, asegurando seguridad y funcionalidad.</p>
        </div>
        <div class="service">
            <i class="fas fa-handshake"></i>
            <h3>Consultoría en Construcción</h3>
            <p>Asesoría especializada para optimizar costos, procesos y resultados en tus proyectos.</p>
        </div>
    </div>
</section>

<section id="contacto" class="fade-in">
    <h2>Contacto</h2>
    <p>¿Tienes un proyecto? Escríbenos y nuestro equipo te atenderá.</p>
    <form class="contact-form" onsubmit="alert('Mensaje enviado!'); return false;">
        <input type="text" placeholder="Nombre" required>
        <input type="email" placeholder="Correo electrónico" required>
        <textarea placeholder="Mensaje" rows="5" required></textarea>
        <button type="submit">Enviar</button>
    </form>
</section>

<footer>
    <p>© 2025 LEC - Todos los derechos reservados</p>
</footer>

<script>
    // Animaciones al hacer scroll
    const faders = document.querySelectorAll('.fade-in');
    const appearOptions = {threshold: 0.1};
    const appearOnScroll = new IntersectionObserver(function(entries, observer){
        entries.forEach(entry => {
            if(entry.isIntersecting){
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, appearOptions);

    faders.forEach(fader => {appearOnScroll.observe(fader);});
</script>

</body>
</html>
