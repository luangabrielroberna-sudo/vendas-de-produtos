# vendas-de-produtos
vendas de roduto para um salão de beleza 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Beleza Feminina | Loja de Produtos</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, sans-serif;
      background: #fff0f6;
      color: #4a154b;
    }
    header {
      background: linear-gradient(135deg, #ff8fc7, #ffb3d9);
      padding: 40px 20px;
      text-align: center;
      color: white;
    }
    header h1 {
      margin: 0;
      font-size: 2.5em;
    }
    header p {
      font-size: 1.1em;
      margin-top: 10px;
    }
    section {
      padding: 40px 20px;
      max-width: 1100px;
      margin: auto;
    }
    h2 {
      text-align: center;
      color: #b83280;
      margin-bottom: 30px;
    }
    .produtos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .produto {
      background: white;
      border-radius: 15px;
      padding: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      text-align: center;
    }
    .produto img {
      width: 100%;
      border-radius: 12px;
    }
    .produto h3 {
      margin: 15px 0 5px;
      color: #7a1f5c;
    }
    .produto p {
      font-size: 0.9em;
    }
    .produto span {
      display: block;
      margin: 10px 0;
      font-weight: bold;
      color: #d63384;
      font-size: 1.1em;
    }
    .produto a {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 18px;
      background: #25D366;
      color: white;
      text-decoration: none;
      border-radius: 25px;
      font-weight: bold;
    }
    .produto a:hover {
      opacity: 0.9;
    }
    .cta {
      background: #ffe0ef;
      border-radius: 20px;
      padding: 30px;
      text-align: center;
      margin-top: 40px;
    }
    .cta a {
      background: #ff4da6;
      color: white;
      padding: 15px 25px;
      border-radius: 30px;
      text-decoration: none;
      font-size: 1.1em;
      font-weight: bold;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #ffb3d9;
      color: white;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Beleza Feminina</h1>
    <p>Produtos profissionais para cuidar da sua beleza todos os dias</p>
  </header>

  <section>
    <h2>Produtos em Destaque</h2>
    <div class="produtos">

      <div class="produto">
        <img src="https://via.placeholder.com/300x200?text=Shampoo" alt="Shampoo" />
        <h3>Shampoo Profissional</h3>
        <p>Limpeza profunda e brilho intenso</p>
        <span>R$ 39,90</span>
        <a href="https://wa.me/5527997437945?text=Olá!%20Tenho%20interesse%20no%20Shampoo%20Profissional">Comprar no WhatsApp</a>
      </div>

      <div class="produto">
        <img src="https://via.placeholder.com/300x200?text=Condicionador" alt="Condicionador" />
        <h3>Condicionador Hidratante</h3>
        <p>Maciez e hidratação para todos os tipos de cabelo</p>
        <span>R$ 42,90</span>
        <a href="https://wa.me/5527997437945?text=Olá!%20Tenho%20interesse%20no%20Condicionador%20Hidratante">Comprar no WhatsApp</a>
      </div>

      <div class="produto">
        <img src="https://via.placeholder.com/300x200?text=Creme" alt="Creme" />
        <h3>Creme de Tratamento</h3>
        <p>Nutrição intensa e reconstrução capilar</p>
        <span>R$ 55,00</span>
        <a href="https://wa.me/5527997437945?text=Olá!%20Tenho%20interesse%20no%20Creme%20de%20Tratamento">Comprar no WhatsApp</a>
      </div>

    </div>

    <div class="cta">
      <h2>Quer comprar ou tirar dúvidas?</h2>
      <p>Fale comigo agora mesmo pelo WhatsApp 💕</p>
      <a href="https://wa.me/5527997437945">Chamar no WhatsApp</a>
    </div>
  </section>

  <footer>
    <p>© 2026 Beleza Feminina - Todos os direitos reservados</p>
  </footer>

</body>
</html>
