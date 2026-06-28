# oi-mari.github.io
Pagina de vendas

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Virtus Assistência Técnica | Refrigeração e Consertos</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* --- VARIÁVEIS DE CORES --- */
        :root {
            --azul-marinho: #0A2540;
            --azul-destaque: #0066cc;
            --cinza-escuro: #333333;
            --cinza-claro: #F4F6F8;
            --cinza-borda: #E1E4E6;
            --branco: #FFFFFF;
            --verde-whatsapp: #25D366;
            --insta-color: #E1306C;
        }

        /* --- CONFIGURAÇÕES GERAIS --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--cinza-claro);
            color: var(--cinza-escuro);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* --- CABEÇALHO --- */
        header {
            background-color: var(--azul-marinho);
            color: var(--branco);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo h1 {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--azul-destaque);
        }

        /* SAUDAÇÃO DINÂMICA VIA JS */
        #saudacao {
            font-size: 14px;
            background: rgba(255, 255, 255, 0.1);
            padding: 5px 12px;
            border-radius: 20px;
            font-weight: 500;
        }

        /* --- HERO SECTION (PROPAGANDA PRINCIPAL) --- */
        .hero {
            background: linear-gradient(rgba(10, 37, 64, 0.85), rgba(10, 37, 64, 0.95)), url('https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&q=80&w=1200') no-repeat center/cover;
            color: var(--branco);
            padding: 80px 0;
            text-align: center;
        }

        .hero h2 {
            font-size: 36px;
            margin-bottom: 20px;
            font-weight: 600;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 30px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            color: var(--cinza-claro);
        }

        /* --- BOTÕES E REDES SOCIAIS --- */
        .btn-whatsapp {
            display: inline-flex;
            align-items: center;
            background-color: var(--verde-whatsapp);
            color: var(--branco);
            padding: 15px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            font-size: 18px;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
            transition: transform 0.2s, background-color 0.2s;
        }

        .btn-whatsapp i {
            margin-right: 10px;
            font-size: 22px;
        }

        .btn-whatsapp:hover {
            transform: translateY(-2px);
            background-color: #20ba56;
        }

        .social-links {
            margin-top: 25px;
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .social-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.1);
            color: var(--branco);
            text-decoration: none;
            transition: 0.3s;
        }

        .social-icon.instagram:hover {
            background-color: var(--insta-color);
            color: var(--branco);
        }

        /* --- DIFERENCIAIS / SERVIÇOS --- */
        .servicos {
            padding: 60px 0;
            background-color: var(--branco);
        }

        .section-title {
            text-align: center;
            font-size: 28px;
            color: var(--azul-marinho);
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 3px;
            background-color: var(--azul-destaque);
            margin: 10px auto 0;
        }

        .grid-servicos {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .card-servico {
            background: var(--cinza-claro);
            padding: 30px;
            border-radius: 8px;
            text-align: center;
            border-bottom: 4px solid var(--cinza-borda);
            transition: 0.3s;
        }

        .card-servico:hover {
            transform: translateY(-5px);
            border-bottom-color: var(--azul-destaque);
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
        }

        .card-servico i {
            font-size: 40px;
            color: var(--azul-destaque);
            margin-bottom: 15px;
        }

        .card-servico h3 {
            margin-bottom: 10px;
            color: var(--azul-marinho);
        }

        /* --- ÁREA DE COMENTÁRIOS --- */
        .comentarios-section {
            padding: 60px 0;
            background-color: var(--cinza-claro);
        }

        .comentarios-wrapper {
            max-width: 700px;
            margin: 0 auto;
            background: var(--branco);
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .form-comentario {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-bottom: 30px;
        }

        .form-comentario input, .form-comentario textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--cinza-borda);
            border-radius: 4px;
            outline: none;
            font-size: 15px;
        }

        .form-comentario input:focus, .form-comentario textarea:focus {
            border-color: var(--azul-destaque);
        }

        .form-comentario button {
            background-color: var(--azul-marinho);
            color: var(--branco);
            border: none;
            padding: 12px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }

        .form-comentario button:hover {
            background-color: var(--azul-destaque);
        }

        .lista-comentarios {
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-height: 400px;
            overflow-y: auto;
            padding-right: 5px;
        }

        .comentario-item {
            background: var(--cinza-claro);
            padding: 15px;
            border-radius: 6px;
            border-left: 4px solid var(--azul-destaque);
        }

        .comentario-header {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            color: #666;
            margin-bottom: 5px;
            font-weight: bold;
        }

        /* --- RODAPÉ --- */
        footer {
            background-color: var(--azul-marinho);
            color: var(--branco);
            text-align: center;
            padding: 20px 0;
            font-size: 14px;
        }

        /* --- RESPONSIVIDADE --- */
        @media (max-width: 768px) {
            header .container {
                flex-direction: column;
                gap: 10px;
            }
            .hero h2 {
                font-size: 28px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <div class="logo">
                <h1>Virtus<span>.</span></h1>
            </div>
            <div id="saudacao"> Assistencia Tecnica de Refrigeração</div>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h2>Geladeira parou? Nós resolvemos com rapidez e segurança!</h2>
            <p>A <strong>Virtus Assistência Técnica</strong> é especialista em conserto de geladeiras, freezers e sistemas de refrigeração. Atendimento profissional com garantia e transparência que você merece.</p>
            
            <a href="https://wa.me/51999999999?text=Ol%C3%A1%2C%20gostaria de agendar uma visita técnica!" target="_blank" class="btn-whatsapp">
                <i class="fab fa-whatsapp"></i> Chamar no WhatsApp
            </a>

            <div class="social-links">
                <a href="https://www.instagram.com/virtus_assistencia?igsh=MTc2cjBwZ256NTVjaA==" target="_blank" class="social-icon instagram" title="Siga nosso Instagram">
                    <i class="fab fa-instagram"></i>
                </a>
            </div>
        </div>
    </section>

    <section class="servicos">
        <div class="container">
            <h2 class="section-title">Por que escolher a Virtus?</h2>
            <div class="grid-servicos">
                <div class="card-servico">
                    <i class="fas fa-tools"></i>
                    <h3>Conserto de Geladeiras</h3>
                    <p>Manutenção preventiva e corretiva de todas as marcas e modelos nacionais e importados.</p>
                </div>
                <div class="card-servico">
                    <i class="fas fa-snowflake"></i>
                    <h3>Carga de Gás e Limpeza</h3>
                    <p>Troca e recarga de gás refrigerante de forma segura, além de higienização completa.</p>
                </div>
                <div class="card-servico">
                    <i class="fas fa-shield-alt"></i>
                    <h3>Garantia e Confiança</h3>
                    <p>Serviços executados por técnicos experientes, utilizando peças de alta qualidade com garantia por escrito.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="comentarios-section">
        <div class="container">
            <h2 class="section-title">O que dizem nossos clientes</h2>
            <div class="comentarios-wrapper">
                
                <form class="form-comentario" id="comentarioForm">
                    <input type="text" id="nomeCliente" placeholder="Seu nome completo" required>
                    <textarea id="textoComentario" rows="3" placeholder="Conte como foi sua experiência com a Virtus..." required></textarea>
                    <button type="submit">Enviar Avaliação</button>
                </form>

                <div class="lista-comentarios" id="listaComentarios">
                    <div class="comentario-item">
                        <div class="comentario-header">
                            <span>Carlos Eduardo M.</span>
                            <span>Há 2 dias</span>
                        </div>
                        <p>Excelente atendimento! Minha geladeira Brastemp Frost Free voltou a funcionar perfeitamente no mesmo dia. Recomendo muito o trabalho da Virtus.</p>
                    </div>
                    <div class="comentario-item">
                        <div class="comentario-header">
                            <span>Mariana Silva</span>
                            <span>Há 1 semana</span>
                        </div>
                        <p>O técnico foi super educado, identificou o problema no motor rápido e o preço foi super justo. Transmitiram muita segurança!</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2026 Virtus Assistência Técnica. Todos os direitos reservados.</p>
            <p style="font-size: 12px; margin-top: 5px; color: #aaa;">Goiânia - GO e Região Metropolitana</p>
        </div>
    </footer>

    <script>
        // 1. SA
