hidex.html
construcoeseacabamentos
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Construção &amp; Reformas — Obras e Acabamentos no ABCD e Litoral</title>
  <meta name="description" content="Construção, reformas e acabamentos no ABCD Paulista e Litoral, com orçamento e orientação técnica gratuitos e parcelamento no cartão de crédito." />
  <meta name="theme-color" content="#0F172A" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="Construção" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;600&family=Outfit:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F8FAFC;
      --surface: #FFFFFF;
      --surface-muted: #F1F5F9;
      --ink: #0F172A;
      --ink-soft: #475569;
      --border: #E2E8F0;
      --amber: #B45309;
      --amber-bright: #D97706;
      --emerald: #047857;
      --emerald-hover: #065F46;
      --radius: 14px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif; color: var(--ink); background: var(--bg); }
    body { margin: 0; padding-bottom: 76px; line-height: 1.6; -webkit-font-smoothing: antialiased; }
    h1, h2, h3, h4, .display { font-family: 'Outfit', system-ui, sans-serif; letter-spacing: -0.02em; margin: 0; }
    .mono { font-family: 'JetBrains Mono', ui-monospace, monospace; font-variant-numeric: tabular-nums; }
    a { color: inherit; text-decoration: none; }
    button, input, select, textarea { font: inherit; }
    .container { max-width: 1200px; margin: 0 auto; padding: 0 16px; }
    @media (min-width: 768px) {
      body { padding-bottom: 0; }
      .container { padding: 0 28px; }
    }

    /* Header */
    header { background: rgba(255,255,255,0.96); border-bottom: 1px solid var(--border); backdrop-filter: blur(8px); }
    @media (min-width: 768px) { header { position: sticky; top: 0; z-index: 30; } }
    .topbar { display: flex; align-items: center; justify-content: space-between; gap: 24px; padding: 14px 0; }
    .brand { font-family: 'Outfit', sans-serif; font-weight: 700; font-size: 1.15rem; white-space: nowrap; }
    .nav-links { display: none; gap: 24px; font-size: 0.9rem; font-weight: 500; color: var(--ink-soft); }
    .nav-links a { white-space: nowrap; }
    .nav-links a:hover { color: var(--ink); text-decoration: underline; text-underline-offset: 6px; }
    @media (min-width: 768px) { .nav-links { display: flex; } }

    /* Buttons */
    .btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 44px; padding: 10px 18px; border-radius: 10px; font-size: 0.88rem; font-weight: 600; border: 1px solid transparent; cursor: pointer; white-space: nowrap; transition: background .15s, border-color .15s; }
    .btn-dark { background: var(--ink); color: #fff; }
    .btn-dark:hover { background: #1E293B; }
    .btn-wa { background: var(--emerald); color: #fff; }
    .btn-wa:hover { background: var(--emerald-hover); }
    .btn-outline { background: #fff; color: var(--ink); border-color: #CBD5E1; }
    .btn-outline:hover { background: var(--surface-muted); }

    /* Hero */
    .hero { background: #fff; border-bottom: 1px solid var(--border); padding: 36px 0 44px; }
    .hero-grid { display: grid; gap: 28px; align-items: stretch; }
    @media (min-width: 960px) { .hero-grid { grid-template-columns: 1.15fr 0.85fr; gap: 40px; } }
    .kicker { font-size: 0.82rem; font-weight: 600; color: var(--amber); margin: 0; }
    .hero h1 { font-size: clamp(2rem, 4vw, 3.2rem); line-height: 1.08; margin-top: 10px; text-wrap: balance; }
    .hero p.lead { color: var(--ink-soft); font-size: 1.04rem; margin: 16px 0 0; max-width: 58ch; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 24px; }
    .slogan-box { background: var(--ink); color: #F8FAFC; border-radius: 16px; padding: 28px; display: flex; flex-direction: column; justify-content: space-between; gap: 20px; }
    .slogan-box blockquote { margin: 0; font-family: 'Outfit', sans-serif; font-size: 1.35rem; line-height: 1.3; font-weight: 600; }
    .slogan-meta { border-top: 1px solid #334155; padding-top: 16px; font-size: 0.88rem; color: #CBD5E1; display: grid; gap: 8px; }

    /* Pillars */
    .pillars { display: grid; gap: 14px; margin-top: 32px; padding-top: 28px; border-top: 1px solid var(--border); grid-template-columns: 1fr; }
    @media (min-width: 640px) { .pillars { grid-template-columns: repeat(2, 1fr); } }
    @media (min-width: 1024px) { .pillars { grid-template-columns: repeat(4, 1fr); } }
    .pillar { background: var(--bg); border: 1px solid var(--border); border-radius: 12px; padding: 18px; }
    .pillar h2 { font-size: 0.95rem; margin-bottom: 6px; }
    .pillar p { margin: 0; font-size: 0.84rem; color: var(--ink-soft); }

    /* Sections */
    section.pad { padding: 52px 0; }
    .section-head { display: flex; flex-direction: column; gap: 16px; margin-bottom: 28px; }
    @media (min-width: 900px) { .section-head { flex-direction: row; align-items: flex-end; justify-content: space-between; } }
    .section-head h2 { font-size: clamp(1.6rem, 3vw, 2.15rem); margin-top: 6px; }
    .section-head p.sub { margin: 8px 0 0; color: var(--ink-soft); max-width: 60ch; font-size: 0.96rem; }

    /* Tabs */
    .tabs { display: flex; flex-wrap: wrap; gap: 6px; background: #fff; border: 1px solid var(--border); border-radius: 12px; padding: 6px; }
    .tab-btn { min-height: 44px; padding: 8px 14px; border-radius: 8px; border: 0; background: transparent; color: var(--ink-soft); font-size: 0.86rem; font-weight: 600; cursor: pointer; white-space: nowrap; }
    .tab-btn.active { background: var(--ink); color: #fff; }

    /* Services Grid */
    .grid-3 { display: grid; gap: 20px; grid-template-columns: 1fr; }
    @media (min-width: 720px) { .grid-3 { grid-template-columns: repeat(2, 1fr); } }
    @media (min-width: 1040px) { .grid-3 { grid-template-columns: repeat(3, 1fr); } }
    .card { background: #fff; border: 1px solid var(--border); border-radius: 16px; padding: 22px; display: flex; flex-direction: column; justify-content: space-between; gap: 16px; }
    .card-meta { font-size: 0.8rem; color: var(--ink-soft); display: flex; gap: 8px; align-items: center; }
    .card-code { color: var(--amber); font-weight: 600; }
    .card h3 { font-size: 1.15rem; margin-top: 6px; }
    .card p { font-size: 0.9rem; color: var(--ink-soft); margin: 8px 0 0; }
    .card ul { margin: 14px 0 0; padding: 14px 0 0; border-top: 1px solid var(--surface-muted); list-style: none; display: grid; gap: 6px; font-size: 0.83rem; color: #334155; }

    /* Regions */
    .band-white { background: #fff; border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
    .split-2 { display: grid; gap: 28px; align-items: start; }
    @media (min-width: 960px) { .split-2 { grid-template-columns: 1fr 1.15fr; } }
    .cities-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-top: 14px; }
    @media (min-width: 640px) { .cities-grid { grid-template-columns: repeat(3, 1fr); } }
    .city-item { background: #fff; border: 1px solid var(--border); border-radius: 10px; padding: 10px 12px; font-size: 0.88rem; font-weight: 500; }

    /* Accordion & Simulator */
    .accordion { background: #fff; border: 1px solid var(--border); border-radius: 16px; overflow: hidden; }
    .acc-item + .acc-item { border-top: 1px solid var(--border); }
    .acc-btn { width: 100%; text-align: left; background: #fff; border: 0; padding: 18px 20px; min-height: 56px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; gap: 16px; font-weight: 600; color: var(--ink); }
    .acc-btn:hover { background: var(--bg); }
    .acc-body { padding: 0 20px 18px; font-size: 0.9rem; color: var(--ink-soft); border-top: 1px solid var(--surface-muted); background: var(--bg); }
    .sim-box { background: #fff; border: 1px solid var(--border); border-radius: 16px; padding: 24px; }
    .sim-result { background: var(--ink); color: #fff; border-radius: 12px; padding: 16px; margin-top: 16px; }
    .sim-price { color: #FBBF24; font-size: 1.45rem; font-weight: 600; }

    /* Form */
    .quote-band { background: #F1F5F9; border-top: 1px solid var(--border); }
    .form-card { background: #fff; border: 1px solid var(--border); border-radius: 16px; padding: 24px; }
    .field-grid { display: grid; gap: 14px; }
    @media (min-width: 640px) { .field-grid.cols-2 { grid-template-columns: 1fr 1fr; } .field-grid.cols-3 { grid-template-columns: 1fr 1fr 1fr; } }
    label.lbl { display: block; font-size: 0.86rem; font-weight: 600; margin-bottom: 6px; color: #1E293B; }
    input.inp, select.inp, textarea.inp { width: 100%; min-height: 44px; padding: 10px 12px; border: 1px solid #CBD5E1; border-radius: 10px; background: #fff; font-size: 0.92rem; }
    .service-picks { display: grid; gap: 8px; grid-template-columns: 1fr; margin-top: 8px; }
    @media (min-width: 640px) { .service-picks { grid-template-columns: 1fr 1fr; } }
    .pick-btn { min-height: 44px; text-align: left; padding: 8px 12px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg); font-size: 0.82rem; font-weight: 500; cursor: pointer; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .pick-btn.selected { background: var(--ink); color: #fff; border-color: var(--ink); }
    .preview-card { background: var(--ink); color: #F8FAFC; border-radius: 16px; padding: 24px; }
    .preview-pre { background: #020617; border: 1px solid #1E293B; border-radius: 12px; padding: 14px; white-space: pre-wrap; font-size: 0.82rem; line-height: 1.55; color: #E2E8F0; margin: 16px 0; }
    .alert-err { background: #FEF2F2; color: #991B1B; padding: 10px 14px; border-radius: 10px; font-size: 0.86rem; font-weight: 600; margin-top: 12px; display: none; }
    .alert-ok { background: #ECFDF5; color: #065F46; padding: 10px 14px; border-radius: 10px; font-size: 0.86rem; font-weight: 600; margin-top: 12px; display: none; }

    /* Footer & Mobile Bottom Bar */
    footer { background: #fff; border-top: 1px solid var(--border); padding: 36px 0; font-size: 0.88rem; color: var(--ink-soft); }
    .mobile-bar { position: fixed; bottom: 0; left: 0; right: 0; z-index: 40; height: 64px; background: rgba(255,255,255,0.97); border-top: 1px solid var(--border); display: grid; grid-template-columns: repeat(4, 1fr); align-items: center; backdrop-filter: blur(8px); }
    .mobile-bar a { display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 44px; font-size: 0.72rem; font-weight: 600; color: #334155; }
    .mobile-bar a.wa-tab { color: var(--emerald); }
    .desk-wa { display: none; }
    @media (min-width: 768px) {
      .mobile-bar { display: none; }
      .desk-wa { position: fixed; bottom: 24px; right: 24px; z-index: 40; display: inline-flex; box-shadow: 0 10px 25px rgba(15,23,42,0.2); border-radius: 999px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container topbar">
      <a href="#inicio" class="brand">Construção &amp; Reformas</a>
      <nav class="nav-links" aria-label="Navegação principal">
        <a href="#servicos">Serviços</a>
        <a href="#regioes">ABCD e Litoral</a>
        <a href="#orientacao">Orientação Técnica</a>
        <a href="#orcamento">Orçamento Grátis</a>
      </nav>
      <a class="btn btn-wa" href="https://api.whatsapp.com/send?text=Ol%C3%A1!%20Gostaria%20de%20solicitar%20um%20or%C3%A7amento%20e%20orienta%C3%A7%C3%A3o%20t%C3%A9cnica%20gratuita%20com%20a%20Constru%C3%A7%C3%A3o%20%26%20Reformas." target="_blank" rel="noopener noreferrer">
        Falar no WhatsApp
      </a>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section id="inicio" class="hero">
      <div class="container">
        <div class="hero-grid">
          <div>
            <p class="kicker">ABCD Paulista e Litoral · Orçamento e orientação técnica gratuitos</p>
            <h1>Do alicerce ao acabamento fino: sua obra com rigor técnico, prazo real e zero surpresas.</h1>
            <p class="lead">
              Executamos construção civil, reformas completas, porcelanato, drywall, pintura, elétrica e hidráulica com atendimento dedicado no ABCD e no Litoral — e você ainda pode parcelar no cartão de crédito em até 12x.
            </p>
            <div class="hero-actions">
              <a href="#orcamento" class="btn btn-dark">Pedir Orçamento Gratuito</a>
              <a href="https://api.whatsapp.com/send?text=Ol%C3%A1!%20Quero%20fazer%20um%20or%C3%A7amento%20gratuito%20com%20a%20Constru%C3%A7%C3%A3o%20%26%20Reformas." target="_blank" rel="noopener noreferrer" class="btn btn-wa">Chamar no WhatsApp</a>
            </div>
          </div>

          <aside class="slogan-box">
            <div>
              <p class="kicker" style="color:#FBBF24;">Slogan &amp; Compromisso</p>
              <blockquote style="margin-top:10px;">
                “Construir e reformar bem é unir técnica de obra, acabamento limpo e respeito ao seu orçamento.”
              </blockquote>
            </div>
            <div class="slogan-meta">
              <div>· Orçamentos e orientações técnicas 100% gratuitos</div>
              <div>· Atendimento presencial no ABCD Paulista e Litoral</div>
              <div>· Parcelamento facilitado no cartão de crédito em até 12x</div>
            </div>
          </aside>
        </div>

        <div class="pillars">
          <div class="pillar">
            <h2>Orçamento e Orientação Gratuita</h2>
            <p>Visita técnica e avaliação de materiais sem custo antes de fechar sua obra.</p>
          </div>
          <div class="pillar">
            <h2>ABCD Paulista e Litoral</h2>
            <p>Equipe atuando nas 7 cidades do ABCD, Baixada Santista e Litoral Sul.</p>
          </div>
          <div class="pillar">
            <h2>Parcelado no Cartão de Crédito</h2>
            <p>Possibilidade de parcelamento em até 12x no cartão ou pagamento por etapas.</p>
          </div>
          <div class="pillar">
            <h2>Da Fundação ao Acabamento</h2>
            <p>Alvenaria, impermeabilização, porcelanato, gesso, pintura, elétrica e hidráulica.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Serviços -->
    <section id="servicos" class="pad">
      <div class="container">
        <div class="section-head">
          <div>
            <p class="kicker">Catálogo completo de execução</p>
            <h2>Serviços de construção, reformas e acabamentos</h2>
            <p class="sub">Filtre por especialidade e selecione os serviços que deseja incluir no seu orçamento técnico gratuito.</p>
          </div>
          <div class="tabs" id="service-tabs" role="tablist">
            <button type="button" class="tab-btn active" data-cat="todos">Todos os Serviços</button>
            <button type="button" class="tab-btn" data-cat="construcao">Construção</button>
            <button type="button" class="tab-btn" data-cat="reformas">Reformas</button>
            <button type="button" class="tab-btn" data-cat="acabamentos">Acabamentos</button>
            <button type="button" class="tab-btn" data-cat="instalacoes">Instalações</button>
          </div>
        </div>
        <div id="services-grid" class="grid-3"></div>
      </div>
    </section>

    <!-- Regiões ABCD e Litoral -->
    <section id="regioes" class="pad band-white">
      <div class="container split-2">
        <div>
          <p class="kicker">Cobertura regional dedicada</p>
          <h2 style="font-size:clamp(1.6rem,3vw,2.15rem); margin-top:6px;">Atendemos toda a região do ABCD Paulista e Litoral</h2>
          <p style="color:var(--ink-soft); margin-top:12px;">
            Cada região exige cuidados técnicos específicos. No Litoral, priorizamos impermeabilização e proteção contra maresia; no ABCD, organizamos logística ágil para casas, sobrados e apartamentos em condomínio.
          </p>
          <div class="tabs" style="display:inline-flex; margin-top:16px;">
            <button type="button" class="tab-btn active" data-region="abcd">Região do ABCD</button>
            <button type="button" class="tab-btn" data-region="litoral">Litoral Paulista</button>
          </div>
        </div>
        <div id="region-panel" class="card" style="background:var(--bg);"></div>
      </div>
    </section>

    <!-- Orientação Técnica + Simulador Cartão -->
    <section id="orientacao" class="pad">
      <div class="container split-2">
        <div>
          <p class="kicker">Orientação técnica gratuita pré-obra</p>
          <h2 style="font-size:clamp(1.6rem,3vw,2.15rem); margin-top:6px;">Decisões técnicas certas evitam retrabalho</h2>
          <p style="color:var(--ink-soft); margin-top:8px;">Consulte orientações práticas antes de iniciar sua obra ou reforma.</p>
          <div id="guides-accordion" class="accordion" style="margin-top:20px;"></div>
        </div>

        <div class="sim-box">
          <p class="kicker">Facilidade de pagamento</p>
          <h3 style="font-size:1.35rem; margin-top:4px;">Parcelamento no cartão de crédito</h3>
          <p style="font-size:0.9rem; color:var(--ink-soft); margin-top:8px;">
            Aceitamos parcelamento no cartão de crédito em até 12x, além de cronograma por etapas via PIX ou transferência bancária.
          </p>
          <div style="margin-top:18px;">
            <div style="display:flex; justify-content:space-between; font-size:0.9rem; font-weight:600;">
              <label for="sim-range">Valor de referência da obra</label>
              <span id="sim-amount-label" class="mono">R$ 12.000,00</span>
            </div>
            <input id="sim-range" type="range" min="2000" max="80000" step="1000" value="12000" style="width:100%; margin-top:10px; accent-color:#B45309;" />
          </div>
          <div style="margin-top:14px;">
            <span style="display:block; font-size:0.86rem; font-weight:600; margin-bottom:8px;">Parcelas no cartão</span>
            <div style="display:grid; grid-template-columns:repeat(4,1fr); gap:8px;" id="sim-installments">
              <button type="button" class="tab-btn" style="border:1px solid var(--border);" data-inst="3">3x</button>
              <button type="button" class="tab-btn" style="border:1px solid var(--border);" data-inst="6">6x</button>
              <button type="button" class="tab-btn" style="border:1px solid var(--border);" data-inst="10">10x</button>
              <button type="button" class="tab-btn active" style="border:1px solid var(--border);" data-inst="12">12x</button>
            </div>
          </div>
          <div class="sim-result">
            <div style="font-size:0.78rem; color:#CBD5E1;" id="sim-sub">Simulação em 12x no cartão</div>
            <div class="sim-price mono" id="sim-installment-val">12x de R$ 1.000,00</div>
            <p style="margin:8px 0 0; font-size:0.76rem; color:#CBD5E1;">
              Simulação ilustrativa para planejamento. As condições finais são confirmadas no orçamento gratuito.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Formulário de Orçamento + WhatsApp -->
    <section id="orcamento" class="pad quote-band">
      <div class="container split-2">
        <form id="quote-form" class="form-card" novalidate>
          <p class="kicker">Atendimento sem compromisso · ABCD e Litoral</p>
          <h2 style="font-size:1.55rem; margin-top:4px;">Solicitar orçamento e orientação técnica gratuita</h2>
          <p style="font-size:0.9rem; color:var(--ink-soft); margin-top:6px;">Preencha os dados para gerar seu resumo técnico e enviar direto pelo WhatsApp.</p>

          <div class="field-grid cols-2" style="margin-top:18px;">
            <div>
              <label class="lbl" for="q-name">Seu nome *</label>
              <input class="inp" id="q-name" type="text" placeholder="Ex.: Carlos Eduardo" />
            </div>
            <div>
              <label class="lbl" for="q-phone">WhatsApp com DDD *</label>
              <input class="inp" id="q-phone" type="tel" placeholder="(11) 99999-9999" />
            </div>
          </div>

          <div class="field-grid cols-3" style="margin-top:14px;">
            <div>
              <label class="lbl" for="q-city">Cidade (ABCD / Litoral)</label>
              <select class="inp" id="q-city"></select>
            </div>
            <div>
              <label class="lbl" for="q-type">Tipo de imóvel</label>
              <select class="inp" id="q-type">
                <option>Casa térrea / Sobrado</option>
                <option>Apartamento</option>
                <option>Sala ou Loja Comercial</option>
                <option>Condomínio / Área Comum</option>
              </select>
            </div>
            <div>
              <label class="lbl" for="q-area">Área aproximada (m²)</label>
              <input class="inp mono" id="q-area" type="text" inputmode="numeric" placeholder="Ex.: 65" />
            </div>
          </div>

          <div style="margin-top:16px;">
            <span class="lbl">Selecione os serviços desejados</span>
            <div id="quote-services" class="service-picks"></div>
          </div>

          <div style="margin-top:16px;">
            <label class="lbl" for="q-payment">Forma de pagamento desejada</label>
            <select class="inp" id="q-payment">
              <option>Cartão de Crédito (parcelado em até 12x)</option>
              <option>Entrada em PIX + saldo parcelado no Cartão</option>
              <option>Pagamento por etapas concluídas (PIX / Transferência)</option>
            </select>
          </div>

          <div style="margin-top:16px;">
            <label class="lbl" for="q-notes">Detalhes da obra ou dúvida técnica</label>
            <textarea class="inp" id="q-notes" rows="3" placeholder="Ex.: Troca de piso por porcelanato, pintura completa e impermeabilização de sacada..."></textarea>
          </div>

          <div id="q-err" class="alert-err" role="alert"></div>
          <div id="q-ok" class="alert-ok" role="status">Resumo validado! Toque em Enviar pelo WhatsApp para iniciar seu atendimento.</div>

          <div style="display:flex; flex-wrap:wrap; gap:10px; margin-top:18px;">
            <button type="submit" class="btn btn-dark" style="flex:1;">Validar Resumo</button>
            <a id="q-wa-btn" href="#" target="_blank" rel="noopener noreferrer" class="btn btn-wa" style="flex:1;">Enviar pelo WhatsApp</a>
          </div>
        </form>

        <aside class="preview-card">
          <p class="kicker" style="color:#FBBF24;">Prévia do atendimento técnico</p>
          <h3 style="font-size:1.25rem; margin-top:4px;">Resumo pronto para envio</h3>
          <pre id="q-preview" class="preview-pre"></pre>
          <div style="display:grid; gap:10px;">
            <a id="q-wa-btn-2" href="#" target="_blank" rel="noopener noreferrer" class="btn btn-wa" style="width:100%;">Abrir conversa no WhatsApp</a>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
              <button type="button" id="copy-btn" class="btn btn-outline" style="background:#1E293B; color:#fff; border-color:#334155;">Copiar texto</button>
              <a id="mailto-btn" href="mailto:sag.construcoeseacabamentos@gmail.com" class="btn btn-outline" style="background:#1E293B; color:#fff; border-color:#334155;">Enviar por E-mail</a>
            </div>
          </div>
          <div style="margin-top:20px; border-top:1px solid #1E293B; padding-top:16px; font-size:0.82rem; color:#CBD5E1;">
            <strong style="color:#fff;">Incluso gratuitamente:</strong><br />
            · Visita técnica no ABCD Paulista ou Litoral<br />
            · Orientação sobre materiais e impermeabilização<br />
            · Proposta com opção de cartão em até 12x
          </div>
        </aside>
      </div>
    </section>
  </main>

  <footer>
    <div class="container" style="display:flex; flex-wrap:wrap; justify-content:space-between; gap:16px; align-items:center;">
      <div>
        <strong style="color:var(--ink); font-size:1.05rem;">Construção &amp; Reformas</strong><br />
        <span>Construção, reformas e acabamentos · ABCD Paulista e Litoral · Parcelamento no cartão de crédito</span><br />
        <span>E-mail: <a href="mailto:sag.construcoeseacabamentos@gmail.com" style="text-decoration:underline;">sag.construcoeseacabamentos@gmail.com</a></span>
      </div>
      <a class="btn btn-wa" href="https://wa.me/5511999597593?text=Ol%C3%A1%20Gostaria%20de%20solicitarum%20or%C3%A7amento%20gratuito." target="_blank" rel="noopener noreferrer">WhatsApp</a>
    </div>
  </footer>

  <!-- Botão flutuante Desktop -->
  <a class="btn btn-wa desk-wa" desk-wa"href=https://wa.me/5511999597593?text=Ol%C3%A1%2c%20Gostaria%20de%20solicitar%20um%20or%C3%A7amento." target=" rel="_blank" rel="noopener noreferrer">

  <!-- Barra fixa Mobile -->
  <nav class="mobile-bar" aria-label="Navegação rápida no celular">
    <a href="#inicio">Início</a>
    <a href="#servicos">Serviços</a>
    <a href="#orcamento" style="color:var(--amber);">Orçamento</a>
    <a href="https://wa.me/5511999597593&text=Ol%C3%A1%2c%20Gostaria%20de%20solicitar%20um%20or%C3%A7amento."target="_blank" rel="noopener noreferre" style=color:#25D366;font:bold;">whatsApp</a>%20gratuito." target="_blank" rel="noopener noreferrer" class="wa-tab">WhatsApp</a>
  </nav>

  <script>
    const SERVICES = [
      { id: 'fundacao', code: '01', cat: 'construcao', catLabel: 'Construção', dur: '15 a 45 dias', title: 'Fundação, Radier e Estrutura', desc: 'Sapatas, vigas baldrame, pilares, vigas e lajes treliçadas ou maciças com rigor geométrico.', items: ['Nivelamento a laser do terreno', 'Armação em aço CA-50/CA-60', 'Concretagem e cura controlada'] },
      { id: 'alvenaria', code: '02', cat: 'construcao', catLabel: 'Construção', dur: '10 a 30 dias', title: 'Alvenaria Estrutural e de Vedação', desc: 'Levantamento de paredes em bloco cerâmico ou concreto com prumo, esquadro e vergas reforçadas.', items: ['Impermeabilização das primeiras fiadas', 'Vergas e contravergas em vãos', 'Chapisco e emboço desempenado'] },
      { id: 'telhados', code: '03', cat: 'construcao', catLabel: 'Construção', dur: '12 a 35 dias', title: 'Ampliações, Edículas e Telhados', desc: 'Segundo pavimento, áreas gourmet, varandas cobertas e telhados termoacústicos ou coloniais.', items: ['Estrutura de madeira ou perfil metálico', 'Rufos, calhas e pingadeiras', 'Integração com a construção atual'] },
      { id: 'reforma', code: '04', cat: 'reformas', catLabel: 'Reformas', dur: '20 a 60 dias', title: 'Reforma Residencial e Comercial', desc: 'Renovação integral de casas, apartamentos e lojas com demolição controlada e cronograma único.', items: ['Proteção de áreas comuns', 'Integração de ambientes', 'Adequação às regras de condomínio'] },
      { id: 'impermeab', code: '05', cat: 'reformas', catLabel: 'Reformas', dur: '3 a 10 dias', title: 'Impermeabilização e Umidade', desc: 'Tratamento contra infiltrações em lajes, banheiros, sacadas e áreas sujeitas à maresia.', items: ['Manta asfáltica e teste de 72h', 'Argamassa polimérica flexível', 'Recuperação de reboco estufado'] },
      { id: 'fachadas', code: '06', cat: 'reformas', catLabel: 'Reformas', dur: '7 a 20 dias', title: 'Retrofit de Fachadas e Muros', desc: 'Modernização externa com alinhamento de reboco, pedras naturais, grafiato e pintura elastomérica.', items: ['Lavagem técnica de fachada', 'Selador e acabamento hidrofugante', 'Portões e iluminação externa'] },
      { id: 'porcelanato', code: '07', cat: 'acabamentos', catLabel: 'Acabamentos', dur: '5 a 18 dias', title: 'Porcelanato e Grandes Formatos', desc: 'Assentamento de porcelanato, cerâmica e mármore com dupla colagem, niveladores e corte em 45°.', items: ['Dupla colagem em grandes peças', 'Rejuntamento epóxi ou acrílico', 'Caimento exato para ralos'] },
      { id: 'drywall', code: '08', cat: 'acabamentos', catLabel: 'Acabamentos', dur: '3 a 12 dias', title: 'Drywall, Forros e Sancas LED', desc: 'Divisórias em gesso acartonado, forro tabicado, cortineiros e isolamento acústico.', items: ['Chapas ST, RU e RF', 'Reforço para TVs e armários', 'Recortes para perfis de LED'] },
      { id: 'pintura', code: '09', cat: 'acabamentos', catLabel: 'Acabamentos', dur: '4 a 15 dias', title: 'Pintura Fina e Efeitos Especiais', desc: 'Massa corrida ou acrílica, lixamento controlado, tintas premium, cimento queimado e texturas.', items: ['Proteção total de pisos e móveis', 'Correção de trincas com tela', 'Verniz e esmalte em portas'] },
      { id: 'pedras', code: '10', cat: 'acabamentos', catLabel: 'Acabamentos', dur: '2 a 6 dias', title: 'Bancadas, Louças e Metais', desc: 'Chumbamento de pias em granito ou quartzo, instalação de vasos, duchas, registros e cubas.', items: ['Fixação reforçada e vedação', 'Nivelamento de cubas esculpidas', 'Teste de pressão em todos os pontos'] },
      { id: 'eletrica', code: '11', cat: 'instalacoes', catLabel: 'Instalações', dur: '4 a 14 dias', title: 'Elétrica Residencial (NBR 5410)', desc: 'Cabeamento dimensionado, quadros com disjuntores DR/DPS e circuitos para ar-condicionado.', items: ['Circuitos separados por carga', 'Identificação de disjuntores', 'Tomadas, interruptores e luminárias'] },
      { id: 'hidraulica', code: '12', cat: 'instalacoes', catLabel: 'Instalações', dur: '4 a 14 dias', title: 'Hidráulica, Água Quente e Esgoto', desc: 'Redes em PVC, PPR ou cobre para água fria, quente, drenagem pluvial e ramais de esgoto.', items: ['Troca de tubos antigos galvanizados', 'Pressurizadores e caixas d’água', 'Teste hidrostático antes do fechamento'] }
    ];

    const REGIONS = {
      abcd: {
        title: 'Região do ABCD Paulista',
        sub: 'Atendimento diário para residências, condomínios e pontos comerciais',
        window: 'Visita técnica gratuita em até 48h',
        diff: 'Experiência em adequação às normas de condomínios e execução de obras residenciais completas.',
        cities: ['Santo André', 'São Bernardo do Campo', 'São Caetano do Sul', 'Diadema', 'Mauá', 'Ribeirão Pires', 'Rio Grande da Serra']
      },
      litoral: {
        title: 'Litoral Paulista e Baixada Santista',
        sub: 'Obras preparadas contra maresia, umidade costeira e alto tráfego',
        window: 'Agenda semanal dedicada no Litoral',
        diff: 'Uso específico de argamassas AC-III, impermeabilização reforçada, proteção anticorrosiva e tintas elastoméricas.',
        cities: ['Santos', 'São Vicente', 'Praia Grande', 'Guarujá', 'Cubatão', 'Bertioga', 'Mongaguá', 'Itanhaém']
      }
    };

    const GUIDES = [
      { n: '01', topic: 'Impermeabilização e Litoral', q: 'Como evitar bolhas na pintura, estufamento de piso e ferrugem perto da praia?', a: 'No Litoral, a combinação de umidade e salinidade exige barreira impermeável antes do acabamento. Utilize massa acrílica, selador hidrofugante e argamassa AC-III para porcelanatos.' },
      { n: '02', topic: 'Revestimentos e Pisos', q: 'Qual a diferença prática entre porcelanato polido, acetinado e piso vinílico?', a: 'O porcelanato acetinado garante mais aderência em cozinhas, banheiros e áreas externas; o polido valoriza salas secas. O vinílico oferece conforto acústico sobre contrapiso bem nivelado.' },
      { n: '03', topic: 'Condomínios no ABCD', q: 'O que organizar antes de reformar um apartamento em condomínio?', a: 'Ajudamos você a estruturar o escopo técnico (alvenaria, pisos, elétrica e descarte de entulho) de acordo com as exigências do condomínio e horários permitidos.' },
      { n: '04', topic: 'Segurança Elétrica', q: 'Quando atualizar o quadro de disjuntores durante a reforma?', a: 'Instalações antigas não suportam cooktop, forno elétrico e ar-condicionado juntos. Adequamos o quadro à NBR 5410 com proteção DR e DPS.' }
    ];

    let selectedServices = new Set(['reforma']);
    let currentCat = 'todos';
    let currentRegion = 'abcd';
    let simAmount = 12000;
    let simInst = 12;

    const brl = (v) => v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

    function renderServices() {
      const grid = document.getElementById('services-grid');
      const list = currentCat === 'todos' ? SERVICES : SERVICES.filter(s => s.cat === currentCat);
      grid.innerHTML = list.map(s => {
        const added = selectedServices.has(s.id);
        return `
          <article class="card">
            <div>
              <div class="card-meta">
                <span class="card-code mono">${s.code}.</span>
                <span>${s.catLabel}</span><span>·</span><span>${s.dur}</span>
              </div>
              <h3>${s.title}</h3>
              <p>${s.desc}</p>
              <ul>${s.items.map(i => `<li>✓ ${i}</li>`).join('')}</ul>
            </div>
            <button type="button" class="btn ${added ? 'btn-dark' : 'btn-outline'}" onclick="selectForQuote('${s.id}')">
              ${added ? 'Adicionado ao orçamento' : 'Solicitar orçamento deste serviço'}
            </button>
          </article>`;
      }).join('');
    }

    function renderRegion() {
      const r = REGIONS[currentRegion];
      document.getElementById('region-panel').innerHTML = `
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; gap:8px; border-bottom:1px solid var(--border); padding-bottom:12px;">
          <div>
            <h3 style="font-size:1.2rem;">${r.title}</h3>
            <p style="margin:4px 0 0; font-size:0.86rem; color:var(--ink-soft);">${r.sub}</p>
          </div>
          <span style="font-size:0.8rem; font-weight:700; color:var(--amber);">${r.window}</span>
        </div>
        <div class="cities-grid">${r.cities.map(c => `<div class="city-item">${c}</div>`).join('')}</div>
        <div style="margin-top:16px; background:#fff; border:1px solid var(--border); border-radius:12px; padding:14px; font-size:0.86rem; color:var(--ink-soft);">
          <strong style="color:var(--ink); display:block; margin-bottom:4px;">Diferencial técnico na região</strong>${r.diff}
        </div>`;
    }

    function renderGuides() {
      const root = document.getElementById('guides-accordion');
      root.innerHTML = GUIDES.map((g, idx) => `
        <div class="acc-item">
          <button type="button" class="acc-btn" onclick="toggleGuide(${idx})">
            <span><span class="mono" style="color:var(--amber); margin-right:6px;">${g.n}.</span>${g.q}</span>
            <span>+</span>
          </button>
          <div class="acc-body" id="guide-body-${idx}" style="display:${idx === 0 ? 'block' : 'none'}; padding-top:12px;">${g.a}</div>
        </div>`).join('');
    }

    window.toggleGuide = (idx) => {
      GUIDES.forEach((_, i) => {
        const el = document.getElementById('guide-body-' + i);
        if (el) el.style.display = (i === idx && el.style.display === 'none') ? 'block' : 'none';
      });
    };

    function renderSimulator() {
      document.getElementById('sim-amount-label').textContent = brl(simAmount);
      document.getElementById('sim-sub').textContent = `Simulação em ${simInst}x no cartão`;
      document.getElementById('sim-installment-val').textContent = `${simInst}x de ${brl(simAmount / simInst)}`;
    }

    function renderQuotePicks() {
      const box = document.getElementById('quote-services');
      box.innerHTML = SERVICES.map(s => {
        const sel = selectedServices.has(s.id);
        return `<button type="button" class="pick-btn ${sel ? 'selected' : ''}" onclick="toggleQuoteService('${s.id}')">
          <span>${s.code}. ${s.title}</span><span>${sel ? '✓' : '+'}</span>
        </button>`;
      }).join('');
    }

    function updatePreview() {
      const name = document.getElementById('q-name').value.trim() || 'Não informado';
      const phone = document.getElementById('q-phone').value.trim() || 'Não informado';
      const city = document.getElementById('q-city').value;
      const type = document.getElementById('q-type').value;
      const area = document.getElementById('q-area').value.trim();
      const payment = document.getElementById('q-payment').value;
      const notes = document.getElementById('q-notes').value.trim();
      const picked = SERVICES.filter(s => selectedServices.has(s.id)).map(s => s.title);

      const msg = [
        'Olá! Gostaria de solicitar um orçamento e orientação técnica gratuita com a Construção & Reformas.',
        '',
        `Nome: ${name}`,
        `WhatsApp / Telefone: ${phone}`,
        `Região / Cidade: ${city}`,
        `Tipo de imóvel: ${type}`,
        area ? `Área aproximada: ${area} m²` : null,
        `Serviços de interesse: ${picked.length ? picked.join(', ') : 'Avaliação geral'}`,
        `Preferência de pagamento: ${payment}`,
        notes ? `Detalhes do projeto: ${notes}` : null
      ].filter(Boolean).join('\n');

      document.getElementById('q-preview').textContent = msg;
      const waHref = 'https://api.whatsapp.com/send?text=' + encodeURIComponent(msg);
      document.getElementById('q-wa-btn').href = waHref;
      document.getElementById('q-wa-btn-2').href = waHref;
      document.getElementById('mailto-btn').href = 'mailto:sag.construcoeseacabamentos@gmail.com?subject=' +
        encodeURIComponent('Orçamento Gratuito - ' + city) + '&body=' + encodeURIComponent(msg);
    }

    window.toggleQuoteService = (id) => {
      if (selectedServices.has(id)) selectedServices.delete(id); else selectedServices.add(id);
      renderQuotePicks();
      renderServices();
      updatePreview();
    };

    window.selectForQuote = (id) => {
      selectedServices.add(id);
      renderQuotePicks();
      renderServices();
      updatePreview();
      document.getElementById('orcamento').scrollIntoView({ behavior: 'smooth' });
    };

    // Init
    const citySel = document.getElementById('q-city');
    [...REGIONS.abcd.cities.map(c => c + ' (ABCD)'), ...REGIONS.litoral.cities.map(c => c + ' (Litoral)')].forEach(c => {
      const opt = document.createElement('option'); opt.textContent = c; citySel.appendChild(opt);
    });

    document.querySelectorAll('#service-tabs .tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#service-tabs .tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentCat = btn.dataset.cat;
        renderServices();
      });
    });

    document.querySelectorAll('[data-region]').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('[data-region]').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentRegion = btn.dataset.region;
        renderRegion();
      });
    });

    document.getElementById('sim-range').addEventListener('input', (e) => {
      simAmount = Number(e.target.value);
      renderSimulator();
    });

    document.querySelectorAll('#sim-installments .tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#sim-installments .tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        simInst = Number(btn.dataset.inst);
        renderSimulator();
      });
    });

    ['q-name', 'q-phone', 'q-city', 'q-type', 'q-area', 'q-payment', 'q-notes'].forEach(id => {
      document.getElementById(id).addEventListener('input', updatePreview);
      document.getElementById(id).addEventListener('change', updatePreview);
    });

    document.getElementById('quote-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const err = document.getElementById('q-err');
      const ok = document.getElementById('q-ok');
      const name = document.getElementById('q-name').value.trim();
      const digits = document.getElementById('q-phone').value.replace(/\D/g, '');
      if (name.length < 2) {
        err.textContent = 'Por favor, informe seu nome.'; err.style.display = 'block'; ok.style.display = 'none'; return;
      }
      if (digits.length < 10) {
        err.textContent = 'Informe um WhatsApp ou telefone válido com DDD.'; err.style.display = 'block'; ok.style.display = 'none'; return;
      }
      err.style.display = 'none'; ok.style.display = 'block';
    });

    document.getElementById('copy-btn').addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(document.getElementById('q-preview').textContent);
        document.getElementById('copy-btn').textContent = 'Copiado!';
        setTimeout(() => document.getElementById('copy-btn').textContent = 'Copiar texto', 2000);
      } catch {}
    });

    renderServices();
    renderRegion();
    renderGuides();
    renderSimulator();
    renderQuotePicks();
    updatePreview();
  </script>
</body>
</html>
