<!DOCTYPE html>
<html lang="pt-BR" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<title>Mestre IA — Construção Civil | Adriano Trindade</title>
<script src="[https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2](https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2)"></script>
<script type="importmap">
{
  "imports": {
    "three": "[https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js](https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js)",
    "three/addons/": "[https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/](https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/)"
  }
}
</script>
<style>
:root{--bg:#e9edf2;--card:#fff;--card2:#f3f5f8;--tx:#14181e;--mu:#525d6b;--bd:#cdd5df;--ac:#e08600;--ac2:#b86b00;--ac-tx:#111316;--ok:#157347;--er:#b91c1c;--erbg:#fee2e2;--grid-line:rgba(20,24,30,.055)}
[data-theme="dark"]{--bg:#111418;--card:#1a1f26;--card2:#222831;--tx:#f0f3f7;--mu:#98a4b3;--bd:#313944;--ac:#f59e0b;--ac2:#d97706;--ac-tx:#111418;--ok:#4ade80;--er:#f87171;--erbg:#3b1616;--grid-line:rgba(245,158,11,.05)}
*{box-sizing:border-box}
body{margin:0;color:var(--tx);background-color:var(--bg);background-image:linear-gradient(var(--grid-line) 1px,transparent 1px),linear-gradient(90deg,var(--grid-line) 1px,transparent 1px);background-size:28px 28px;font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;min-height:100vh}
.hazard-bar{height:7px;width:100%;background:repeating-linear-gradient(-45deg,#f59e0b 0 14px,#14181e 14px 28px)}
header{background:#15191f;color:#fff;padding:12px 20px;display:flex;align-items:center;gap:14px;flex-wrap:wrap;border-bottom:2px solid #2b323c}
.brand{display:flex;align-items:center;gap:10px;font-weight:900;font-size:19px;letter-spacing:.3px}
.brand small{display:block;font-size:11px;font-weight:600;color:#98a4b3;letter-spacing:.6px;text-transform:uppercase;margin-top:-2px}
.brand span{color:#f59e0b}
nav{display:flex;gap:6px;align-items:center;margin-left:auto;flex-wrap:wrap}
nav button{background:rgba(255,255,255,.04);border:1px solid #353e4b;color:#eef1f5;padding:9px 13px;border-radius:8px;cursor:pointer;font:inherit;font-size:13px;font-weight:700;min-height:40px}
nav button.on{background:#f59e0b;border-color:#f59e0b;color:#111418}
nav button:hover:not(.on){border-color:#f59e0b;color:#f59e0b}
nav button.logout-btn{border-color:#7f1d1d;color:#fca5a5}
nav button.logout-btn:hover{background:#7f1d1d;color:#fff;border-color:#7f1d1d}

/* Tela de Login */
#v-login{min-height:100vh;display:flex;flex-direction:column}
.login-wrap{flex:1;display:flex;align-items:center;justify-content:center;padding:24px 16px}
.login-card{width:100%;max-width:420px;background:var(--card);border:1px solid var(--bd);border-top:4px solid var(--ac);border-radius:14px;padding:28px 24px;box-shadow:0 12px 32px rgba(0,0,0,.32)}
.login-head{display:flex;align-items:center;gap:12px;margin-bottom:6px}
.login-head h1{margin:0;font-size:22px;font-weight:900;letter-spacing:.3px}
.login-head h1 span{color:var(--ac)}
.pw-wrap{position:relative}
.pw-wrap input{padding-right:48px}
.pw-toggle{position:absolute;right:6px;top:50%;transform:translateY(-50%);background:none;border:0;color:var(--mu);cursor:pointer;font-size:18px;width:36px;height:36px;border-radius:6px;display:flex;align-items:center;justify-content:center}
.pw-toggle:hover{color:var(--ac);background:rgba(245,158,11,.1)}
.remember-row{display:flex;align-items:flex-start;gap:9px;margin:14px 0 18px;cursor:pointer;user-select:none}
.remember-row input{width:18px;height:18px;min-height:18px;margin-top:2px;accent-color:var(--ac);cursor:pointer}
.remember-row span{font-size:13px;font-weight:600;color:var(--tx);line-height:1.35}
.remember-row small{display:block;font-weight:400;color:var(--mu);font-size:12px}

main{max-width:1220px;margin:18px auto;padding:0 16px 48px}
.welcome-banner{background:linear-gradient(135deg,#1d232b 0%,#262d36 100%);border:1px solid #3a424e;border-left:5px solid #f59e0b;color:#fff;border-radius:12px;padding:14px 18px;margin-bottom:16px;display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;box-shadow:0 4px 16px rgba(0,0,0,.18)}
.welcome-banner .hi{font-size:19px;font-weight:800;letter-spacing:.2px}
.welcome-banner .sub{font-size:13px;color:#cbd5e1}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:20px;margin-bottom:16px;box-shadow:0 2px 10px rgba(0,0,0,.08)}
.card-accent{border-top:3px solid var(--ac)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px 20px}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.full{grid-column:1/-1}
@media(max-width:780px){.grid,.grid-3{grid-template-columns:1fr}header{padding:12px 14px}nav{margin-left:0;width:100%}nav button{flex:1 1 auto;text-align:center}}
h2{margin:0 0 12px;font-size:18px;display:flex;align-items:center;gap:8px}
h3{margin:0 0 10px;font-size:15px;color:var(--ac);text-transform:uppercase;letter-spacing:.4px}
label{display:block;font-weight:700;font-size:13px;margin-bottom:5px}
input,textarea,select{width:100%;padding:11px 12px;border:1px solid var(--bd);border-radius:8px;background:var(--card2);color:var(--tx);font:inherit;min-height:44px}
input:focus,textarea:focus,select:focus{outline:2px solid var(--ac)}
.btn{background:var(--ac);color:var(--ac-tx);border:0;padding:11px 18px;border-radius:8px;font:inherit;font-weight:800;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:6px;min-height:44px}
.btn:hover{background:var(--ac2);color:#fff}
.btn.sec{background:var(--card2);color:var(--tx);border:1px solid var(--bd);font-weight:700}
.btn.sec:hover{border-color:var(--ac);color:var(--ac)}
.btn.sec.active{background:var(--ac);color:#111418;border-color:var(--ac)}
.btn.danger{background:var(--er);color:#fff}
.btn:disabled{opacity:.45;cursor:not-allowed}
.mu{color:var(--mu);font-size:13px}
.err{background:var(--erbg);color:var(--er);padding:10px 12px;border-radius:8px;margin-top:10px;font-weight:700;font-size:14px}
.okm{color:var(--ok);font-weight:700;margin-top:10px}
.hide{display:none!important}
.dropzone{border:2px dashed var(--bd);border-radius:12px;padding:22px;text-align:center;background:var(--card2);cursor:pointer;transition:border-color .2s}
.dropzone:hover{border-color:var(--ac)}
.file-list{display:flex;flex-direction:column;gap:8px;margin-top:12px}
.file-item{display:flex;align-items:center;justify-content:space-between;gap:10px;background:var(--card2);border:1px solid var(--bd);padding:9px 12px;border-radius:8px;font-size:13px}
.file-item button{background:none;border:0;color:var(--er);font-weight:900;cursor:pointer;font-size:18px}
.rec-bar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-top:12px}
.rec-dot{width:10px;height:10px;border-radius:50%;background:var(--er);animation:pulse 1s infinite}
@keyframes pulse{50%{opacity:.25}}
.viewer-wrap{position:relative;width:100%;height:460px;border-radius:10px;overflow:hidden;border:1px solid var(--bd);background:#1b222c;margin-top:10px}
.viewer-wrap.fullscreen{position:fixed;inset:0;width:100vw;height:100vh;z-index:900;border-radius:0;margin:0;border:0}
.viewer-wrap canvas{display:block;width:100%!important;height:100%!important;touch-action:none}
.viewer-toolbar{display:flex;gap:6px;flex-wrap:wrap;align-items:center;margin-top:8px}
.viewer-toolbar .btn{padding:7px 12px;min-height:36px;font-size:12px}
.viewer-hint{position:absolute;bottom:10px;left:12px;background:rgba(15,18,24,.78);color:#e2e8f0;font-size:12px;padding:5px 10px;border-radius:6px;pointer-events:none;border:1px solid rgba(255,255,255,.12)}
.viewer-exit-fs{display:none;position:absolute;top:12px;right:12px;z-index:5}
.viewer-wrap.fullscreen .viewer-exit-fs{display:inline-flex}
.legend-3d{display:flex;gap:12px;flex-wrap:wrap;font-size:12px;color:var(--mu);margin-top:8px}
.legend-3d span{display:inline-flex;align-items:center;gap:5px}
.sw{width:12px;height:12px;border-radius:3px;display:inline-block}
.kpi{background:var(--card2);border:1px solid var(--bd);border-radius:10px;padding:14px;text-align:center}
.kpi .lbl{font-size:11px;color:var(--mu);text-transform:uppercase;letter-spacing:.5px;font-weight:700}
.kpi .val{font-size:22px;font-weight:900;margin-top:4px}
.kpi.hl{border:2px solid var(--ac)}.kpi.hl .val{color:var(--ac)}
.tw{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:13px}
th,td{padding:9px 10px;border-bottom:1px solid var(--bd);text-align:left;vertical-align:top}
th{color:var(--mu);font-weight:700;white-space:nowrap}
.tag{display:inline-block;padding:2px 8px;border-radius:6px;font-size:11px;font-weight:700;background:var(--card2);border:1px solid var(--bd)}
.tag.alta{color:var(--ok);border-color:var(--ok)}.tag.media{color:var(--ac);border-color:var(--ac)}.tag.est{color:var(--er);border-color:var(--er)}
ul.clean{margin:6px 0 0;padding-left:18px}ul.clean li{margin-bottom:4px}
.chat-box{max-height:420px;overflow-y:auto;display:flex;flex-direction:column;gap:10px;padding:12px;background:var(--card2);border:1px solid var(--bd);border-radius:10px;margin-bottom:12px}
.msg{max-width:86%;padding:10px 14px;border-radius:10px;font-size:14px;line-height:1.45;word-wrap:break-word}
.msg.user{align-self:flex-end;background:var(--ac);color:#111418;font-weight:600}
.msg.model{align-self:flex-start;background:var(--card);border:1px solid var(--bd);color:var(--tx)}
.chat-input-row{display:flex;gap:8px;align-items:flex-end}
.chat-input-row textarea{min-height:48px;max-height:130px;resize:vertical}
@media print{
  body{background:#fff!important;color:#000!important;background-image:none!important}
  #v-login,.hazard-bar,header,.welcome-banner,.no-print,#v-novo,#v-planta3d,#v-config,#chat-card{display:none!important}
  main{max-width:100%;margin:0;padding:0}
  .card{border:1px solid #bbb;box-shadow:none;break-inside:avoid}
  .kpi,.kpi.hl{border:1px solid #aaa;background:#f5f5f5!important}
  .kpi .val,.kpi.hl .val,h3{color:#000!important}
}
</style>
</head>
<body>

<!-- TELA DE LOGIN -->
<section id="v-login">
  <div class="hazard-bar"></div>
  <div class="login-wrap">
    <div class="login-card">
      <div class="login-head">
        <svg width="38" height="38" viewBox="0 0 40 40" fill="none" aria-hidden="true">
          <path d="M8 24C8 15.7 13.4 9 20 9C26.6 9 32 15.7 32 24H8Z" fill="#f59e0b"/>
          <rect x="17" y="7" width="6" height="17" rx="2" fill="#d97706"/>
          <rect x="5" y="24" width="30" height="4.5" rx="2" fill="#fbbf24"/>
        </svg>
        <div>
          <h1>Mestre <span>IA</span></h1>
          <div class="mu" style="font-size:12px">Acesso restrito • Adriano Trindade</div>
        </div>
      </div>

      <div id="login-cfg-warn" class="err hide" style="margin-bottom:14px"></div>

      <form id="login-form" style="margin-top:16px">
        <div style="margin-bottom:12px">
          <label for="l-user">Login</label>
          <input id="l-user" name="username" autocomplete="username" placeholder="Digite seu login" required>
        </div>

        <div>
          <label for="l-pass">Senha</label>
          <div class="pw-wrap">
            <input id="l-pass" name="password" type="password" autocomplete="current-password" placeholder="Digite sua senha" required>
            <button type="button" class="pw-toggle" id="btn-toggle-pw" title="Mostrar ou ocultar senha">👁️</button>
          </div>
        </div>

        <label class="remember-row" for="l-remember">
          <input type="checkbox" id="l-remember" checked>
          <span>
            Lembrar login nesta máquina
            <small>Entrar direto nos próximos acessos sem pedir senha (até clicar em Sair).</small>
          </span>
        </label>

        <button type="submit" class="btn" id="btn-login" style="width:100%">🔐 Entrar no Sistema</button>
        <div id="l-err"></div>
      </form>
    </div>
  </div>
</section>

<!-- PAINEL PRINCIPAL -->
<div id="app" class="hide">
  <div class="hazard-bar"></div>
  <header>
    <div class="brand">
      <svg width="32" height="32" viewBox="0 0 40 40" fill="none" aria-hidden="true">
        <path d="M8 24C8 15.7 13.4 9 20 9C26.6 9 32 15.7 32 24H8Z" fill="#f59e0b"/>
        <rect x="17" y="7" width="6" height="17" rx="2" fill="#d97706"/>
        <rect x="5" y="24" width="30" height="4.5" rx="2" fill="#fbbf24"/>
      </svg>
      <div>Mestre <span>IA</span><small>Obras • Orçamentos • 3D</small></div>
    </div>
    <nav>
      <button id="t-novo" class="on">Novo Orçamento</button>
      <button id="t-orc">Orçamento &amp; Chat</button>
      <button id="t-planta3d">Planta 2D → 3D</button>
      <button id="t-config">Preços &amp; Histórico</button>
      <button id="t-theme" title="Alternar Modo Concreto / Modo Sol">☀️</button>
      <button id="t-logout" class="logout-btn" title="Encerrar sessão">Sair</button>
    </nav>
  </header>

  <main>
    <div class="welcome-banner">
      <div>
        <div class="hi">👷 Bem-vindo, Adriano Trindade</div>
        <div class="sub">Central de leitura de projetos, orçamentos por áudio/print e visualização de planta em 3D.</div>
      </div>
      <div style="font-size:12px;color:#fbbf24;font-weight:700" id="today-date"></div>
    </div>

    <!-- ABA 1: NOVO ORÇAMENTO -->
    <section id="v-novo">
      <div class="card card-accent">
        <h2>📐 Novo Orçamento / Análise de Projeto</h2>
        <p class="mu" style="margin-top:-6px">Anexe plantas baixas (PDF ou imagem), prints de WhatsApp, fotos da obra e/ou áudios — a IA lê tudo, calcula valores, prazo, ferramentas e monta a planta 3D quando houver medidas.</p>

        <div class="grid" style="margin-top:16px">
          <div><label>Cliente ou obra (opcional)</label><input id="n-cliente" placeholder="Ex: Reforma Cozinha — Sr. João"></div>
          <div><label>Observações extras (opcional)</label><input id="n-obs" placeholder="Ex: Só mão de obra / incluir retirada de entulho"></div>
        </div>

        <div style="margin-top:16px">
          <div class="dropzone" onclick="$('n-files').click()">
            <strong>📎 Toque para anexar arquivos da obra</strong>
            <div class="mu" style="margin-top:4px">PDF de planta, fotos, prints de conversas ou áudios (.ogg, .opus, .mp3, .m4a, .wav)</div>
          </div>
          <input type="file" id="n-files" class="hide" multiple accept=".pdf,image/*,audio/*,.opus,.ogg,.m4a,.mp3,.wav">

          <div class="rec-bar">
            <button type="button" class="btn sec" id="btn-rec">🎙️ Gravar áudio agora</button>
            <span id="rec-status" class="mu hide"><span class="rec-dot" style="display:inline-block;margin-right:6px"></span>Gravando: <b id="rec-timer">00:00</b></span>
          </div>
          <div id="file-list" class="file-list"></div>
        </div>

        <div style="margin-top:20px;display:flex;gap:12px;align-items:center;flex-wrap:wrap">
          <button class="btn" id="btn-gerar">⚙️ Analisar e Gerar Orçamento</button>
          <span id="gen-status" class="mu"></span>
        </div>
        <div id="n-err"></div>
      </div>
    </section>

    <!-- ABA 2: ORÇAMENTO + 3D + CHAT -->
    <section id="v-orc" class="hide">
      <div id="orc-empty" class="card">
        <p class="mu" style="margin:0">Nenhum orçamento selecionado. Crie um na aba <strong>Novo Orçamento</strong> ou abra um salvo em <strong>Preços &amp; Histórico</strong>.</p>
      </div>

      <div id="orc-view" class="hide">
        <div class="card card-accent">
          <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap">
            <div>
              <h2 id="o-titulo" style="margin-bottom:4px"></h2>
              <div class="mu" id="o-meta"></div>
            </div>
            <div class="no-print" style="display:flex;gap:8px;flex-wrap:wrap">
              <select id="o-status" style="width:auto;min-height:40px;padding:6px 10px">
                <option value="Rascunho">Rascunho</option>
                <option value="Enviado">Enviado</option>
                <option value="Aprovado">Aprovado</option>
                <option value="Recusado">Recusado</option>
              </select>
              <button class="btn sec" id="btn-wpp">📲 Copiar WhatsApp</button>
              <button class="btn sec" id="btn-print">🖨️ Imprimir / PDF</button>
            </div>
          </div>

          <p id="o-resumo" style="margin:14px 0"></p>
          <div class="grid-3">
            <div class="kpi hl"><div class="lbl">Só Mão de Obra</div><div class="val" id="o-mo">R$ 0</div></div>
            <div class="kpi"><div class="lbl">Pacote c/ Material (est.)</div><div class="val" id="o-total">R$ 0</div></div>
            <div class="kpi"><div class="lbl">Prazo Estimado</div><div class="val" id="o-prazo">—</div></div>
          </div>
          <div class="mu" id="o-prazo-obs" style="margin-top:8px"></div>
        </div>

        <div class="card no-print" id="o-3d-card">
          <h3>🧊 Visualização 3D da Planta (Conceitual)</h3>
          <p class="mu" id="o-3d-obs" style="margin-top:-4px"></p>
          <div class="viewer-toolbar">
            <button class="btn sec" data-v3d="iso" data-target="o">Isométrica</button>
            <button class="btn sec" data-v3d="top" data-target="o">Topo (2D)</button>
            <button class="btn sec" data-v3d="front" data-target="o">Frontal</button>
            <button class="btn sec active" id="o-cut-btn">Corte 1,25m</button>
            <button class="btn sec" id="o-xray-btn">Raio-X</button>
            <button class="btn sec" data-v3d="fs" data-target="o">Tela cheia</button>
          </div>
          <div class="viewer-wrap" id="o-3d-box">
            <button class="btn sec viewer-exit-fs" data-v3d="exitfs" data-target="o">✕ Sair tela cheia</button>
            <div class="viewer-hint">Arraste para girar • Role/pinça para zoom • Botão direito para mover</div>
          </div>
          <div class="legend-3d">
            <span><i class="sw" style="background:#cbd5e1"></i>Parede</span>
            <span><i class="sw" style="background:#b45309"></i>Porta</span>
            <span><i class="sw" style="background:#38bdf8"></i>Janela</span>
            <span>Visualização ilustrativa para facilitar leitura da obra.</span>
          </div>
        </div>

        <div class="grid">
          <div class="card"><h3>💰 Composição Financeira</h3><div id="o-financeiro" class="tw"></div><p class="mu" id="o-criterios" style="margin-top:10px;margin-bottom:0"></p></div>
          <div class="card"><h3>📏 Medidas e Dados Extraídos</h3><div id="o-medicoes" class="tw"></div></div>
        </div>
        <div class="card"><h3>📅 Etapas e Tempo de Execução</h3><div id="o-etapas" class="tw"></div></div>
        <div class="grid">
          <div class="card"><h3>🧱 Materiais Estimados (c/ perda)</h3><div id="o-materiais" class="tw"></div></div>
          <div class="card"><h3>🛠️ Ferramentas e EPIs Necessários</h3><div id="o-ferramentas" class="tw"></div></div>
        </div>
        <div class="grid">
          <div class="card"><h3>⚠️ Alertas e Premissas</h3><ul id="o-alertas" class="clean"></ul></div>
          <div class="card"><h3>❓ Perguntas p/ Confirmar c/ Cliente</h3><ul id="o-perguntas" class="clean"></ul></div>
        </div>
        <div class="card no-print"><h3>📲 Texto Pronto para WhatsApp</h3><textarea id="o-wpp-txt" rows="7"></textarea></div>

        <div class="card no-print" id="chat-card">
          <h3>💬 Chat Técnico sobre este Serviço</h3>
          <p class="mu" style="margin-top:-4px">Tire dúvidas sobre medidas da planta, trocas de material, prazo ou peça ajustes no orçamento.</p>
          <div id="chat-box" class="chat-box"></div>
          <div class="chat-input-row">
            <textarea id="chat-in" placeholder="Ex: Se trocar porcelanato por vinílico, quanto muda no prazo e no valor?"></textarea>
            <button class="btn" id="btn-chat-send">Enviar</button>
          </div>
          <label style="display:flex;align-items:center;gap:8px;margin-top:8px;font-weight:400;font-size:13px;cursor:pointer">
            <input type="checkbox" id="chat-reattach" style="width:auto;min-height:auto">
            Reenviar anexos originais nesta pergunta (útil para checar um detalhe direto na planta/áudio)
          </label>
          <div id="chat-err"></div>
        </div>
      </div>
    </section>

    <!-- ABA 3: CONVERSOR DEDICADO PLANTA 2D -> 3D -->
    <section id="v-planta3d" class="hide">
      <div class="card card-accent">
        <h2>🧊 Conversor Planta Baixa 2D → 3D</h2>
        <p class="mu" style="margin-top:-6px">Envie uma planta baixa em PDF ou imagem (ou descreva medidas de cômodos) para gerar um modelo 3D navegável — apenas para facilitar a visualização da obra.</p>

        <div class="grid" style="margin-top:12px">
          <div>
            <div class="dropzone" onclick="$('p3d-file').click()" style="padding:14px">
              <strong>📎 Anexar Planta 2D (PDF / Imagem)</strong>
              <div class="mu" id="p3d-file-name">Nenhum arquivo selecionado</div>
            </div>
            <input type="file" id="p3d-file" class="hide" accept=".pdf,image/*">
          </div>
          <div>
            <label>Medidas ou notas complementares (opcional)</label>
            <textarea id="p3d-notes" rows="3" placeholder="Ex: Pé-direito 2,80m. Parede externa de 18cm."></textarea>
          </div>
        </div>

        <div style="margin-top:14px;display:flex;gap:10px;flex-wrap:wrap;align-items:center">
          <button class="btn" id="btn-gen-3d">🧊 Gerar Maquete 3D</button>
          <button class="btn sec" id="btn-demo-3d">🏠 Carregar Planta Exemplo (Teste)</button>
          <span class="mu" id="p3d-status"></span>
        </div>
        <div id="p3d-err"></div>

        <div id="p3d-result" class="hide" style="margin-top:18px">
          <h3 id="p3d-title" style="margin-bottom:4px"></h3>
          <p class="mu" id="p3d-obs" style="margin-top:0"></p>
          <div class="viewer-toolbar">
            <button class="btn sec" data-v3d="iso" data-target="s">Isométrica</button>
            <button class="btn sec" data-v3d="top" data-target="s">Topo (2D)</button>
            <button class="btn sec" data-v3d="front" data-target="s">Frontal</button>
            <button class="btn sec active" id="s-cut-btn">Corte 1,25m</button>
            <button class="btn sec" id="s-xray-btn">Raio-X</button>
            <button class="btn sec" data-v3d="fs" data-target="s">Tela cheia</button>
          </div>
          <div class="viewer-wrap" id="s-3d-box">
            <button class="btn sec viewer-exit-fs" data-v3d="exitfs" data-target="s">✕ Sair tela cheia</button>
            <div class="viewer-hint">Arraste para girar • Role/pinça para zoom • Botão direito para mover</div>
          </div>
          <div class="legend-3d">
            <span><i class="sw" style="background:#cbd5e1"></i>Parede</span>
            <span><i class="sw" style="background:#b45309"></i>Porta</span>
            <span><i class="sw" style="background:#38bdf8"></i>Janela</span>
            <span id="p3d-dims"></span>
          </div>
        </div>
      </div>
    </section>

    <!-- ABA 4: TABELA DE PREÇOS & HISTÓRICO -->
    <section id="v-config" class="hide">
      <div class="card card-accent">
        <h2>📋 Histórico de Orçamentos Salvos</h2>
        <div id="hist-list" class="tw"><span class="mu">Carregando...</span></div>
      </div>

      <div class="card">
        <h2>💲 Tabela de Preços de Referência (R$)</h2>
        <p class="mu" style="margin-top:-6px">A IA usa exatamente esses valores como base de mão de obra, perda e margem.</p>
        <div class="grid-3">
          <div><label>Diária Pedreiro</label><input type="number" step="1" id="p-diaria-ped"></div>
          <div><label>Diária Servente</label><input type="number" step="1" id="p-diaria-serv"></div>
          <div><label>Alvenaria (m²)</label><input type="number" step="1" id="p-alv"></div>
          <div><label>Reboco (m²)</label><input type="number" step="1" id="p-reb"></div>
          <div><label>Contrapiso (m²)</label><input type="number" step="1" id="p-con"></div>
          <div><label>Porcelanato (m²)</label><input type="number" step="1" id="p-porc"></div>
          <div><label>Cerâmica comum (m²)</label><input type="number" step="1" id="p-cer"></div>
          <div><label>Pintura (m²)</label><input type="number" step="1" id="p-pint"></div>
          <div><label>Perda material (%)</label><input type="number" step="1" id="p-perda"></div>
          <div><label>Margem imprevisto (%)</label><input type="number" step="1" id="p-margem"></div>
          <div style="grid-column:span 2"><label>Cidade de referência</label><input id="p-cidade"></div>
          <div class="full"><label>Observações padrão das propostas</label><textarea id="p-obs" rows="2"></textarea></div>
        </div>
        <button class="btn" id="btn-save-precos" style="margin-top:14px">Salvar Tabela de Preços</button>
        <div id="p-msg"></div>
      </div>
    </section>
  </main>
</div>

<!-- MOTOR 3D (THREE.JS) -->
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const ROOM_COLORS = { sala:0xd6c7a9, cozinha:0x94b5b0, quarto:0xc2b8d6, banheiro:0x7cb9cc, area:0x94a3b8, garagem:0x6b7280, corredor:0xb8b2a6, outro:0xa1a1aa };

function makeLabelSprite(title, areaTxt) {
  const c = document.createElement('canvas'); c.width = 512; c.height = 160;
  const ctx = c.getContext('2d');
  ctx.fillStyle = 'rgba(17,20,24,0.82)'; ctx.strokeStyle = 'rgba(245,158,11,0.9)'; ctx.lineWidth = 4;
  ctx.beginPath(); ctx.roundRect(12, 16, 488, 128, 22); ctx.fill(); ctx.stroke();
  ctx.fillStyle = '#fff'; ctx.font = 'bold 42px system-ui,sans-serif'; ctx.textAlign = 'center';
  ctx.fillText(String(title || '').slice(0, 20), 256, 72);
  ctx.fillStyle = '#fbbf24'; ctx.font = 'bold 34px system-ui,sans-serif';
  ctx.fillText(areaTxt, 256, 120);
  const tex = new THREE.CanvasTexture(c); tex.colorSpace = THREE.SRGBColorSpace;
  const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false }));
  sp.scale.set(2.4, 0.75, 1); sp.renderOrder = 10; return sp;
}

class FloorplanViewer {
  constructor(container) {
    this.container = container; this.cutMode = true; this.xray = false; this.model = null;
    this.center = { x: 0, z: 0, size: 10 };
    this.scene = new THREE.Scene(); this.scene.background = new THREE.Color(0x1b222c);
    this.camera = new THREE.PerspectiveCamera(45, 1, 0.1, 200);
    this.renderer = new THREE.WebGLRenderer({ antialias: true });
    this.renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    this.container.appendChild(this.renderer.domElement);
    this.controls = new OrbitControls(this.camera, this.renderer.domElement);
    this.controls.enableDamping = true; this.controls.dampingFactor = 0.08;
    this.controls.maxPolarAngle = Math.PI / 2 - 0.04;
    const hemi = new THREE.HemisphereLight(0xf8fafc, 0x334155, 1.15);
    const dir = new THREE.DirectionalLight(0xffffff, 1.1); dir.position.set(16, 26, 18);
    const fill = new THREE.DirectionalLight(0xfde68a, 0.35); fill.position.set(-14, 10, -14);
    this.scene.add(hemi, dir, fill);
    this.root = new THREE.Group(); this.scene.add(this.root);
    this.ro = new ResizeObserver(() => this.resize()); this.ro.observe(container);
    this.resize(); this.animate = this.animate.bind(this); this.raf = requestAnimationFrame(this.animate);
  }
  resize() {
    const w = this.container.clientWidth || 300, h = this.container.clientHeight || 300;
    this.camera.aspect = w / h; this.camera.updateProjectionMatrix(); this.renderer.setSize(w, h, false);
  }
  animate() { this.raf = requestAnimationFrame(this.animate); this.controls.update(); this.renderer.render(this.scene, this.camera); }
  clearRoot() {
    while (this.root.children.length) {
      const obj = this.root.children.pop();
      obj.traverse?.(n => {
        n.geometry?.dispose?.();
        if (n.material) (Array.isArray(n.material) ? n.material : [n.material]).forEach(m => { m.map?.dispose?.(); m.dispose?.(); });
      });
    }
  }
  setModel(model, resetCam = true) {
    this.model = model; this.clearRoot(); if (!model) return;
    const rooms = Array.isArray(model.comodos) ? model.comodos : [];
    const walls = Array.isArray(model.paredes) ? model.paredes : [];
    const wTotal = Number(model.largura_total_m) || 10, dTotal = Number(model.profundidade_total_m) || 10;
    let minX = Infinity, maxX = -Infinity, minZ = Infinity, maxZ = -Infinity;
    rooms.forEach(r => {
      const rx = Number(r.x) || 0, rz = Number(r.z) || 0, rw = Number(r.largura_m) || 0, rd = Number(r.profundidade_m) || 0;
      minX = Math.min(minX, rx - rw/2); maxX = Math.max(maxX, rx + rw/2);
      minZ = Math.min(minZ, rz - rd/2); maxZ = Math.max(maxZ, rz + rd/2);
    });
    walls.forEach(w => {
      minX = Math.min(minX, Number(w.x1)||0, Number(w.x2)||0); maxX = Math.max(maxX, Number(w.x1)||0, Number(w.x2)||0);
      minZ = Math.min(minZ, Number(w.z1)||0, Number(w.z2)||0); maxZ = Math.max(maxZ, Number(w.z1)||0, Number(w.z2)||0);
    });
    if (!isFinite(minX)) { minX = 0; maxX = wTotal; minZ = 0; maxZ = dTotal; }
    const cx = (minX + maxX) / 2, cz = (minZ + maxZ) / 2;
    this.center = { x: 0, z: 0, size: Math.max(maxX - minX, maxZ - minZ, 6) };
    const gs = Math.ceil(this.center.size * 1.8);
    const grid = new THREE.GridHelper(gs, gs, 0xf59e0b, 0x334155); grid.position.y = -0.08; this.root.add(grid);
    const slab = new THREE.Mesh(new THREE.BoxGeometry((maxX-minX)+0.6, 0.08, (maxZ-minZ)+0.6), new THREE.MeshStandardMaterial({ color:0x374151, roughness:0.9 }));
    slab.position.set(0, -0.04, 0); this.root.add(slab);

    rooms.forEach(r => {
      const rw = Math.max(0.2, Number(r.largura_m)||1), rd = Math.max(0.2, Number(r.profundidade_m)||1);
      const tk = String(r.tipo || 'outro').toLowerCase();
      const col = ROOM_COLORS[Object.keys(ROOM_COLORS).find(k => tk.includes(k))] || ROOM_COLORS.outro;
      const fl = new THREE.Mesh(new THREE.BoxGeometry(rw, 0.03, rd), new THREE.MeshStandardMaterial({ color:col, roughness:0.75 }));
      fl.position.set((Number(r.x)||0)-cx, 0.015, (Number(r.z)||0)-cz); this.root.add(fl);
      const lbl = makeLabelSprite(r.nome || 'Ambiente', `${(Number(r.area_m2)||rw*rd).toFixed(1)} m²`);
      lbl.position.set((Number(r.x)||0)-cx, this.cutMode ? 1.55 : 0.7, (Number(r.z)||0)-cz); this.root.add(lbl);
    });

    const extMat = new THREE.MeshStandardMaterial({ color:0xe2e8f0, roughness:0.85, transparent:this.xray, opacity:this.xray ? 0.35 : 1 });
    const intMat = new THREE.MeshStandardMaterial({ color:0xcbd5e1, roughness:0.88, transparent:this.xray, opacity:this.xray ? 0.32 : 1 });
    const edgeMat = new THREE.LineBasicMaterial({ color:0x0f172a, transparent:true, opacity:0.45 });
    const doorMat = new THREE.MeshStandardMaterial({ color:0xb45309, roughness:0.55, transparent:true, opacity:0.92 });
    const glassMat = new THREE.MeshStandardMaterial({ color:0x38bdf8, roughness:0.15, metalness:0.25, transparent:true, opacity:0.55 });
    const frameMat = new THREE.MeshStandardMaterial({ color:0x1e293b, roughness:0.5 });

    const addBox = (parent, w, h, d, px, py, pz, mat, edges = false) => {
      if (w < 0.01 || h < 0.01 || d < 0.01) return;
      const g = new THREE.BoxGeometry(w, h, d), m = new THREE.Mesh(g, mat);
      m.position.set(px, py, pz); parent.add(m);
      if (edges) { const ls = new THREE.LineSegments(new THREE.EdgesGeometry(g), edgeMat); ls.position.set(px, py, pz); parent.add(ls); }
    };

    walls.forEach(w => {
      const x1 = (Number(w.x1)||0)-cx, z1 = (Number(w.z1)||0)-cz, x2 = (Number(w.x2)||0)-cx, z2 = (Number(w.z2)||0)-cz;
      const dx = x2-x1, dz = z2-z1, len = Math.hypot(dx, dz); if (len < 0.05) return;
      const rawH = Number(w.altura_m) || Number(model.pe_direito_padrao_m) || 2.8;
      const wallH = this.cutMode ? Math.min(rawH, 1.25) : rawH;
      const t = Math.max(0.08, Math.min(0.45, Number(w.espessura_m) || 0.15));
      const mat = String(w.tipo || '').toLowerCase().includes('ext') ? extMat : intMat;
      const grp = new THREE.Group(); grp.position.set(x1, 0, z1); grp.rotation.y = -Math.atan2(dz, dx);
      const ops = (Array.isArray(w.aberturas) ? w.aberturas : []).map(o => ({
        tipo: String(o.tipo || 'porta').toLowerCase(),
        d: Math.max(0, Number(o.distancia_inicio_m)||0),
        larg: Math.max(0.3, Number(o.largura_m)||0.8),
        alt: Math.max(0.2, Number(o.altura_m) || (String(o.tipo || '').includes('jan') ? 1.2 : 2.1)),
        peit: Math.max(0, Number(o.peitoril_m)||0)
      })).sort((a, b) => a.d - b.d);

      let cursor = 0;
      for (const op of ops) {
        const s = Math.max(cursor, Math.min(len, op.d)), e = Math.max(s, Math.min(len, s + op.larg));
        if (s - cursor > 0.02) addBox(grp, s-cursor, wallH, t, cursor+(s-cursor)/2, wallH/2, 0, mat, true);
        const ow = e - s;
        if (ow > 0.05) {
          const sill = Math.min(wallH, op.peit), top = Math.min(wallH, op.peit + op.alt);
          if (sill > 0.02) addBox(grp, ow, sill, t, s+ow/2, sill/2, 0, mat, true);
          if (wallH - top > 0.02) addBox(grp, ow, wallH-top, t, s+ow/2, top+(wallH-top)/2, 0, mat, true);
          if (op.tipo.includes('jan') && top - sill > 0.02) {
            addBox(grp, ow, top-sill, t*0.22, s+ow/2, sill+(top-sill)/2, 0, glassMat);
            addBox(grp, ow, 0.05, t*1.05, s+ow/2, sill+0.025, 0, frameMat);
            if (!this.cutMode || op.peit + op.alt <= wallH) addBox(grp, ow, 0.05, t*1.05, s+ow/2, top-0.025, 0, frameMat);
          } else if (op.tipo.includes('porta') && top - sill > 0.02) {
            addBox(grp, ow*0.94, top-sill, 0.045, s+ow/2, sill+(top-sill)/2, 0, doorMat);
            addBox(grp, 0.05, top-sill, t*1.06, s+0.025, sill+(top-sill)/2, 0, frameMat);
            addBox(grp, 0.05, top-sill, t*1.06, e-0.025, sill+(top-sill)/2, 0, frameMat);
          }
        }
        cursor = e;
      }
      if (len - cursor > 0.02) addBox(grp, len-cursor, wallH, t, cursor+(len-cursor)/2, wallH/2, 0, mat, true);
      this.root.add(grp);
    });
    if (resetCam) this.setView('iso');
  }
  setView(mode) {
    const s = this.center.size || 10;
    this.controls.target.set(0, this.cutMode ? 0.4 : 1.0, 0);
    if (mode === 'top') this.camera.position.set(0, s*1.65, 0.01);
    else if (mode === 'front') this.camera.position.set(0, s*0.35, s*1.55);
    else this.camera.position.set(s*0.95, s*0.92, s*1.05);
    this.controls.update();
  }
  toggleCut() { this.cutMode = !this.cutMode; if (this.model) this.setModel(this.model, false); return this.cutMode; }
  toggleXray() { this.xray = !this.xray; if (this.model) this.setModel(this.model, false); return this.xray; }
}

const viewers = {};
function ensure(key, el) { if (!viewers[key]) viewers[key] = new FloorplanViewer(el); viewers[key].resize(); return viewers[key]; }
window.Planta3D = {
  render(k, el, m) { ensure(k, el).setModel(m, true); },
  setView(k, mode) { viewers[k]?.setView(mode); },
  toggleCut(k) { return viewers[k]?.toggleCut(); },
  toggleXray(k) { return viewers[k]?.toggleXray(); },
  resize(k) { viewers[k]?.resize(); }
};
</script>

<!-- LÓGICA PRINCIPAL DO APP (LOGIN VIA SUPABASE AUTH + LEMBRAR SESSÃO) -->
<script>
// =====================================================
// 1. CONFIRA A URL (já preenchida pelo ID do seu vídeo)
// 2. COLE A CHAVE sb_publishable_... (NUNCA sb_secret_...)
// =====================================================
const SUPABASE_URL = '[https://zgrsuoptyvjtdcjpzqrt.supabase.co](https://zgrsuoptyvjtdcjpzqrt.supabase.co)';
const SUPABASE_PUBLISHABLE_KEY = 'https://zqmxoptytvckjsjsrprt.supabase.co';

// Mapeia "Trindade 2026" para a conta interna no Supabase Auth (nenhuma senha fica no HTML)
const LOGIN_ALIAS = {
  'trindade 2026': 'trindade2026@mestreia.app',
  'trindade2026': 'trindade2026@mestreia.app',
  'trindade2026@mestreia.app': 'trindade2026@mestreia.app'
};
const REMEMBER_KEY = 'mestre_remember_login';
const LAST_LOGIN_KEY = 'mestre_last_login';

const authStorage = {
  getItem(key) {
    return localStorage.getItem(key) ?? sessionStorage.getItem(key);
  },
  setItem(key, value) {
    if (localStorage.getItem(REMEMBER_KEY) === '1') {
      localStorage.setItem(key, value);
      sessionStorage.removeItem(key);
    } else {
      sessionStorage.setItem(key, value);
      localStorage.removeItem(key);
    }
  },
  removeItem(key) {
    localStorage.removeItem(key);
    sessionStorage.removeItem(key);
  }
};

const CLEAN_URL = SUPABASE_URL.trim().replace(/\/rest\/v1\/?$/i, '').replace(/\/+$/, '');
const CLEAN_KEY = SUPABASE_PUBLISHABLE_KEY.trim();
const IS_SECRET_KEY = CLEAN_KEY.startsWith('sb_secret_');
const CONFIGURED =
  !IS_SECRET_KEY &&
  /^https:\/\/[a-z0-9-]+\.supabase\.co$/i.test(CLEAN_URL) &&
  (CLEAN_KEY.startsWith('sb_publishable_') || CLEAN_KEY.startsWith('eyJ')) &&
  !CLEAN_KEY.includes('COLE_AQUI');

const db = CONFIGURED
  ? supabase.createClient(CLEAN_URL, CLEAN_KEY, {
      auth: {
        storage: authStorage,
        persistSession: true,
        autoRefreshToken: true,
        detectSessionInUrl: false
      }
    })
  : null;

const $ = id => document.getElementById(id);
const esc = s => String(s ?? '').replace(/[&<>"]/g, c => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;' }[c]));
const brl = n => (Number(n) || 0).toLocaleString('pt-BR', { style:'currency', currency:'BRL' });

let currentUser = null, selectedFiles = [], p3dFile = null, currentOrc = null;
let mediaRecorder = null, recChunks = [], recTimerInt = null, recSeconds = 0;

function requireDb() {
  if (IS_SECRET_KEY) throw new Error('Você colou a chave SECRET (sb_secret_...). Troque pela chave PUBLISHABLE (sb_publishable_...) no index.html.');
  if (!db) throw new Error('Cole sua chave sb_publishable_... e confira a SUPABASE_URL no arquivo index.html.');
  return db;
}

function resolveLoginEmail(raw) {
  const norm = String(raw || '').trim().toLowerCase().replace(/\s+/g, ' ');
  if (LOGIN_ALIAS[norm]) return LOGIN_ALIAS[norm];
  if (norm.includes('@')) return norm;
  return '';
}

function enterApp(user) {
  if (currentUser?.id === user.id && !$('app').classList.contains('hide')) return;
  currentUser = user;
  $('v-login').classList.add('hide');
  $('app').classList.remove('hide');
  $('l-err').innerHTML = '';
  $('l-pass').value = '';
  loadHistorico();
  loadPrecos();
}

function showLogin() {
  currentUser = null;
  currentOrc = null;
  $('app').classList.add('hide');
  $('v-login').classList.remove('hide');
  $('orc-view').classList.add('hide');
  $('orc-empty').classList.remove('hide');
  const savedLogin = localStorage.getItem(LAST_LOGIN_KEY);
  if (savedLogin && !$('l-user').value) $('l-user').value = savedLogin;
  $('l-remember').checked = localStorage.getItem(REMEMBER_KEY) !== '0';
}

$('today-date').textContent = new Date().toLocaleDateString('pt-BR', { weekday:'long', day:'2-digit', month:'long', year:'numeric' });

if (IS_SECRET_KEY) {
  $('login-cfg-warn').textContent = '⚠️ ERRO DE SEGURANÇA: você colou a chave SECRET (sb_secret_...). Troque imediatamente pela chave PUBLISHABLE (sb_publishable_...) no index.html.';
  $('login-cfg-warn').classList.remove('hide');
} else if (!CONFIGURED) {
  $('login-cfg-warn').textContent = '⚠️ Falta colar sua chave sb_publishable_... em SUPABASE_PUBLISHABLE_KEY no arquivo index.html.';
  $('login-cfg-warn').classList.remove('hide');
}

function setTheme(t) {
  document.documentElement.setAttribute('data-theme', t);
  localStorage.setItem('mestre_theme', t);
  $('t-theme').textContent = t === 'dark' ? '☀️' : '🌙';
}
setTheme(localStorage.getItem('mestre_theme') || 'dark');
$('t-theme').onclick = () => setTheme(document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark');

$('btn-toggle-pw').onclick = () => {
  const show = $('l-pass').type === 'password';
  $('l-pass').type = show ? 'text' : 'password';
  $('btn-toggle-pw').textContent = show ? '🙈' : '👁️';
};

$('login-form').onsubmit = async e => {
  e.preventDefault();
  $('l-err').innerHTML = '';
  try {
    const client = requireDb();
    const rawLogin = $('l-user').value.trim();
    const email = resolveLoginEmail(rawLogin);
    const password = $('l-pass').value;
    if (!email || !password) {
      $('l-err').innerHTML = '<div class="err">Login ou senha inválidos.</div>';
      return;
    }

    const remember = $('l-remember').checked;
    localStorage.setItem(REMEMBER_KEY, remember ? '1' : '0');
    if (remember) localStorage.setItem(LAST_LOGIN_KEY, rawLogin);
    else localStorage.removeItem(LAST_LOGIN_KEY);

    $('btn-login').disabled = true;
    $('btn-login').textContent = 'Entrando...';

    const { data, error } = await client.auth.signInWithPassword({ email, password });
    if (error) {
      const msg = error.message.toLowerCase().includes('invalid')
        ? 'Login ou senha incorretos.'
        : error.message;
      throw new Error(msg);
    }
    enterApp(data.user);
  } catch (err) {
    $('l-err').innerHTML = `<div class="err">${esc(err.message)}</div>`;
  }
  $('btn-login').disabled = false;
  $('btn-login').textContent = '🔐 Entrar no Sistema';
};

$('t-logout').onclick = async () => {
  if (!db) { showLogin(); return; }
  await db.auth.signOut();
  showLogin();
};

function showTab(tab) {
  ['novo','orc','planta3d','config'].forEach(k => {
    $('v-' + k).classList.toggle('hide', k !== tab);
    $('t-' + k).classList.toggle('on', k === tab);
  });
  if (tab === 'config' && currentUser) { loadHistorico(); loadPrecos(); }
  if (tab === 'orc') setTimeout(() => window.Planta3D?.resize('o'), 60);
  if (tab === 'planta3d') setTimeout(() => window.Planta3D?.resize('s'), 60);
}
['novo','orc','planta3d','config'].forEach(k => $('t-' + k).onclick = () => showTab(k));

document.querySelectorAll('[data-v3d]').forEach(btn => {
  btn.onclick = () => {
    const t = btn.dataset.target, a = btn.dataset.v3d, box = $(t === 'o' ? 'o-3d-box' : 's-3d-box');
    if (a === 'fs') { box.classList.add('fullscreen'); setTimeout(() => window.Planta3D?.resize(t), 60); }
    else if (a === 'exitfs') { box.classList.remove('fullscreen'); setTimeout(() => window.Planta3D?.resize(t), 60); }
    else window.Planta3D?.setView(t, a);
  };
});
$('o-cut-btn').onclick = () => { const on = Boolean(window.Planta3D?.toggleCut('o')); $('o-cut-btn').classList.toggle('active', on); $('o-cut-btn').textContent = on ? 'Corte 1,25m' : 'Parede inteira'; };
$('o-xray-btn').onclick = () => $('o-xray-btn').classList.toggle('active', Boolean(window.Planta3D?.toggleXray('o')));
$('s-cut-btn').onclick = () => { const on = Boolean(window.Planta3D?.toggleCut('s')); $('s-cut-btn').classList.toggle('active', on); $('s-cut-btn').textContent = on ? 'Corte 1,25m' : 'Parede inteira'; };
$('s-xray-btn').onclick = () => $('s-xray-btn').classList.toggle('active', Boolean(window.Planta3D?.toggleXray('s')));

async function invokeFn(body) {
  const client = requireDb();
  const { data: { session } } = await client.auth.getSession();
  if (!session?.access_token) {
    showLogin();
    throw new Error('Sua sessão expirou. Faça login novamente.');
  }
  const { data, error } = await client.functions.invoke('analisar-obra', {
    body,
    headers: { Authorization: `Bearer ${session.access_token}` }
  });
  if (error) {
    let msg = error.message || 'Falha ao chamar o servidor.';
    try { const ctx = await error.context?.json?.(); if (ctx?.error) msg = ctx.error; } catch {}
    throw new Error(msg);
  }
  if (data?.error) throw new Error(data.error);
  return data;
}

window.addEventListener('DOMContentLoaded', async () => {
  showLogin();
  if (!db) return;
  db.auth.onAuthStateChange((event, session) => {
    if (event === 'SIGNED_OUT') showLogin();
    else if (session?.user) enterApp(session.user);
  });
  const { data: { session } } = await db.auth.getSession();
  if (session?.user) enterApp(session.user);
});

$('n-files').onchange = e => {
  for (const f of Array.from(e.target.files)) selectedFiles.push(f);
  e.target.value = ''; renderFiles();
};
function renderFiles() {
  $('file-list').innerHTML = selectedFiles.map((f, i) => `
    <div class="file-item">
      <span>${esc(f.name)} <span class="mu">(${(f.size / 1024 / 1024).toFixed(2)} MB)</span></span>
      <button type="button" onclick="rmFile(${i})">×</button>
    </div>`).join('');
}
window.rmFile = i => { selectedFiles.splice(i, 1); renderFiles(); };

$('btn-rec').onclick = async () => {
  if (mediaRecorder && mediaRecorder.state === 'recording') { mediaRecorder.stop(); return; }
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    const mime = MediaRecorder.isTypeSupported('audio/webm') ? 'audio/webm'
      : MediaRecorder.isTypeSupported('audio/mp4') ? 'audio/mp4' : '';
    mediaRecorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);
    recChunks = [];
    mediaRecorder.ondataavailable = ev => { if (ev.data.size > 0) recChunks.push(ev.data); };
    mediaRecorder.onstop = () => {
      stream.getTracks().forEach(t => t.stop());
      clearInterval(recTimerInt);
      $('rec-status').classList.add('hide');
      $('btn-rec').textContent = '🎙️ Gravar áudio agora';
      const finalMime = mediaRecorder.mimeType || mime || 'audio/webm';
      const ext = finalMime.includes('mp4') ? 'm4a' : (finalMime.includes('ogg') ? 'ogg' : 'webm');
      const blob = new Blob(recChunks, { type: finalMime });
      selectedFiles.push(new File([blob], `audio_${Date.now()}.${ext}`, { type: finalMime }));
      renderFiles();
    };
    mediaRecorder.start();
    recSeconds = 0; $('rec-timer').textContent = '00:00';
    $('rec-status').classList.remove('hide');
    $('btn-rec').textContent = '⏹️ Parar gravação';
    recTimerInt = setInterval(() => {
      recSeconds++;
      $('rec-timer').textContent = `${String(Math.floor(recSeconds / 60)).padStart(2,'0')}:${String(recSeconds % 60).padStart(2,'0')}`;
    }, 1000);
  } catch (err) {
    $('n-err').innerHTML = `<div class="err">Erro no microfone: ${esc(err.message)}</div>`;
  }
};

async function uploadList(files) {
  const client = requireDb();
  if (!currentUser?.id) throw new Error('Faça login antes de enviar arquivos.');
  const uploaded = [], batchId = Date.now();
  const mimeMap = { opus:'audio/ogg', ogg:'audio/ogg', mp3:'audio/mp3', m4a:'audio/mp4', wav:'audio/wav', webm:'audio/webm', pdf:'application/pdf', jpg:'image/jpeg', jpeg:'image/jpeg', png:'image/png', webp:'image/webp' };
  for (let i = 0; i < files.length; i++) {
    const f = files[i];
    const safeName = f.name.replace(/[^a-zA-Z0-9._-]/g, '_');
    const path = `${currentUser.id}/${batchId}_${i}_${safeName}`;
    const ext = f.name.split('.').pop().toLowerCase();
    const mime = (f.type && f.type !== 'application/octet-stream') ? f.type : (mimeMap[ext] || 'application/octet-stream');
    const { error } = await client.storage.from('obras-arquivos').upload(path, f, { contentType: mime });
    if (error) throw error;
    uploaded.push({ path, name: f.name, mime });
  }
  return uploaded;
}

$('btn-gerar').onclick = async () => {
  $('n-err').innerHTML = '';
  const prompt_extra = $('n-obs').value.trim(), cliente_nome = $('n-cliente').value.trim();
  if (!selectedFiles.length && !prompt_extra) {
    $('n-err').innerHTML = '<div class="err">Anexe pelo menos um projeto, print ou áudio (ou descreva o serviço).</div>'; return;
  }
  $('btn-gerar').disabled = true; $('gen-status').textContent = 'Enviando arquivos...';
  try {
    const uploaded = await uploadList(selectedFiles);
    $('gen-status').textContent = 'IA lendo projeto, calculando orçamento e montando o 3D...';
    const data = await invokeFn({ action:'gerar_orcamento', arquivos:uploaded, cliente_nome, prompt_extra });
    selectedFiles = []; renderFiles(); $('n-cliente').value = ''; $('n-obs').value = ''; $('gen-status').textContent = '';
    showTab('orc'); await openOrcamento(data.orcamento);
  } catch (e) {
    $('gen-status').textContent = '';
    $('n-err').innerHTML = `<div class="err">Erro: ${esc(e.message)}</div>`;
  }
  $('btn-gerar').disabled = false;
};

$('p3d-file').onchange = e => {
  p3dFile = e.target.files[0] || null;
  $('p3d-file-name').textContent = p3dFile ? `${p3dFile.name} (${(p3dFile.size/1024/1024).toFixed(2)} MB)` : 'Nenhum arquivo selecionado';
};

function showStandalone3D(m) {
  if (!m?.disponivel) {
    $('p3d-err').innerHTML = `<div class="err">${esc(m?.observacao || 'Não foi possível extrair paredes e cômodos desta imagem.')}</div>`; return;
  }
  $('p3d-result').classList.remove('hide');
  $('p3d-title').textContent = m.titulo || 'Maquete 3D da Planta';
  $('p3d-obs').textContent = m.observacao || 'Representação conceitual para visualização.';
  $('p3d-dims').textContent = `Dimensões aprox.: ${m.largura_total_m} m × ${m.profundidade_total_m} m • Pé-direito: ${m.pe_direito_padrao_m} m`;
  window.Planta3D?.render('s', $('s-3d-box'), m);
}

$('btn-gen-3d').onclick = async () => {
  $('p3d-err').innerHTML = '';
  const notes = $('p3d-notes').value.trim();
  if (!p3dFile && !notes) { $('p3d-err').innerHTML = '<div class="err">Selecione uma planta 2D ou informe as medidas.</div>'; return; }
  $('btn-gen-3d').disabled = true; $('p3d-status').textContent = 'Convertendo planta 2D para maquete 3D...';
  try {
    const uploaded = p3dFile ? await uploadList([p3dFile]) : [];
    const data = await invokeFn({ action:'gerar_3d', arquivos:uploaded, prompt_extra:notes });
    $('p3d-status').textContent = ''; showStandalone3D(data.modelo_3d);
  } catch (e) {
    $('p3d-status').textContent = '';
    $('p3d-err').innerHTML = `<div class="err">Erro: ${esc(e.message)}</div>`;
  }
  $('btn-gen-3d').disabled = false;
};

$('btn-demo-3d').onclick = () => {
  $('p3d-err').innerHTML = '';
  showStandalone3D({
    disponivel:true, titulo:'Exemplo Demonstrativo — Casa 2 Dormitórios (63 m²)',
    largura_total_m:9, profundidade_total_m:7, pe_direito_padrao_m:2.8, escala_aproximada:'Demonstrativa',
    observacao:'Planta de exemplo para testar giro, zoom, corte das paredes e modo raio-X.',
    comodos:[
      { nome:'Sala / Jantar', tipo:'sala', x:2.5, z:2.0, largura_m:5.0, profundidade_m:4.0, area_m2:20.0 },
      { nome:'Cozinha', tipo:'cozinha', x:2.5, z:5.5, largura_m:5.0, profundidade_m:3.0, area_m2:15.0 },
      { nome:'Quarto 1', tipo:'quarto', x:7.0, z:1.75, largura_m:4.0, profundidade_m:3.5, area_m2:14.0 },
      { nome:'Banheiro', tipo:'banheiro', x:7.0, z:4.5, largura_m:4.0, profundidade_m:2.0, area_m2:8.0 },
      { nome:'Área Serviço', tipo:'area', x:7.0, z:6.25, largura_m:4.0, profundidade_m:1.5, area_m2:6.0 }
    ],
    paredes:[
      { x1:0, z1:0, x2:9, z2:0, altura_m:2.8, espessura_m:0.18, tipo:'externa', aberturas:[
        { tipo:'janela', distancia_inicio_m:1.2, largura_m:1.8, altura_m:1.2, peitoril_m:1.0 },
        { tipo:'janela', distancia_inicio_m:6.2, largura_m:1.4, altura_m:1.2, peitoril_m:1.0 }
      ]},
      { x1:9, z1:0, x2:9, z2:7, altura_m:2.8, espessura_m:0.18, tipo:'externa', aberturas:[
        { tipo:'janela', distancia_inicio_m:4.1, largura_m:0.8, altura_m:0.6, peitoril_m:1.6 }
      ]},
      { x1:0, z1:7, x2:9, z2:7, altura_m:2.8, espessura_m:0.18, tipo:'externa', aberturas:[
        { tipo:'janela', distancia_inicio_m:1.6, largura_m:1.5, altura_m:1.1, peitoril_m:1.0 },
        { tipo:'porta', distancia_inicio_m:6.4, largura_m:0.8, altura_m:2.1, peitoril_m:0 }
      ]},
      { x1:0, z1:0, x2:0, z2:7, altura_m:2.8, espessura_m:0.18, tipo:'externa', aberturas:[
        { tipo:'porta', distancia_inicio_m:1.4, largura_m:0.9, altura_m:2.1, peitoril_m:0 }
      ]},
      { x1:5, z1:0, x2:5, z2:7, altura_m:2.8, espessura_m:0.14, tipo:'interna', aberturas:[
        { tipo:'porta', distancia_inicio_m:2.2, largura_m:0.8, altura_m:2.1, peitoril_m:0 },
        { tipo:'porta', distancia_inicio_m:4.0, largura_m:0.7, altura_m:2.1, peitoril_m:0 },
        { tipo:'porta', distancia_inicio_m:5.8, largura_m:0.8, altura_m:2.1, peitoril_m:0 }
      ]},
      { x1:0, z1:4, x2:5, z2:4, altura_m:1.1, espessura_m:0.15, tipo:'meia_parede', aberturas:[] },
      { x1:5, z1:3.5, x2:9, z2:3.5, altura_m:2.8, espessura_m:0.14, tipo:'interna', aberturas:[] },
      { x1:5, z1:5.5, x2:9, z2:5.5, altura_m:2.8, espessura_m:0.14, tipo:'interna', aberturas:[] }
    ]
  });
};

async function openOrcamento(orc) {
  currentOrc = orc; const r = orc.resultado_json || {};
  $('orc-empty').classList.add('hide'); $('orc-view').classList.remove('hide');
  $('o-titulo').textContent = r.titulo_servico || orc.titulo;
  $('o-meta').textContent = `${orc.cliente_nome ? 'Cliente: ' + orc.cliente_nome + ' | ' : ''}${new Date(orc.criado_em).toLocaleString('pt-BR')} | ${(orc.arquivos || []).length} anexo(s)`;
  $('o-status').value = orc.status || 'Rascunho';
  $('o-resumo').textContent = r.resumo_escopo || '';

  const f = r.composicao_financeira || {}, p = r.tempo_total_estimado || {};
  $('o-mo').textContent = brl(f.total_so_mao_de_obra_brl);
  $('o-total').textContent = brl(f.total_com_material_brl);
  $('o-prazo').textContent = p.dias_uteis_min ? `${p.dias_uteis_min}–${p.dias_uteis_max} dias` : '—';
  $('o-prazo-obs').textContent = p.observacao_prazo || '';

  if (r.modelo_3d?.disponivel) {
    $('o-3d-card').classList.remove('hide');
    $('o-3d-obs').textContent = r.modelo_3d.observacao || 'Representação conceitual da planta baixa.';
    setTimeout(() => window.Planta3D?.render('o', $('o-3d-box'), r.modelo_3d), 80);
  } else $('o-3d-card').classList.add('hide');

  $('o-financeiro').innerHTML = `<table>
    <tr><td>Mão de obra</td><td style="text-align:right"><b>${brl(f.mao_de_obra_brl)}</b></td></tr>
    <tr><td>Locação / equipamentos</td><td style="text-align:right">${brl(f.equipamentos_locacao_brl)}</td></tr>
    <tr><td>Margem de imprevisto</td><td style="text-align:right">${brl(f.margem_imprevisto_brl)}</td></tr>
    <tr><td><b>Total (só mão de obra)</b></td><td style="text-align:right"><b>${brl(f.total_so_mao_de_obra_brl)}</b></td></tr>
    <tr><td>Materiais estimados</td><td style="text-align:right">${brl(f.materiais_estimados_brl)}</td></tr>
    <tr><td><b>Total (com material)</b></td><td style="text-align:right"><b>${brl(f.total_com_material_brl)}</b></td></tr>
  </table>`;
  $('o-criterios').textContent = f.criterios_calculo || '';

  $('o-medicoes').innerHTML = `<table><thead><tr><th>Item</th><th>Medida</th><th>Origem</th><th>Conf.</th></tr></thead><tbody>` +
    (r.medicoes_extraidas || []).map(m => {
      const c = (m.confianca || '').toLowerCase();
      const cls = c.includes('alta') ? 'alta' : (c.includes('méd') || c.includes('med') ? 'media' : 'est');
      return `<tr><td>${esc(m.item)}</td><td>${esc(m.medida)} ${esc(m.unidade)}</td><td>${esc(m.origem)}</td><td><span class="tag ${cls}">${esc(m.confianca)}</span></td></tr>`;
    }).join('') + `</tbody></table>`;

  $('o-etapas').innerHTML = `<table><thead><tr><th>Etapa</th><th>Descrição</th><th>Dias</th><th>Equipe</th></tr></thead><tbody>` +
    (r.etapas_execucao || []).map(e => `<tr><td><b>${esc(e.etapa)}</b></td><td>${esc(e.descricao)}</td><td>${esc(e.dias_estimados)}</td><td>${esc(e.equipe)}</td></tr>`).join('') + `</tbody></table>`;

  $('o-materiais').innerHTML = `<table><thead><tr><th>Material</th><th>Qtd</th><th>Obs.</th></tr></thead><tbody>` +
    (r.materiais_estimados || []).map(m => `<tr><td>${esc(m.item)}</td><td style="white-space:nowrap"><b>${esc(m.quantidade)}</b> ${esc(m.unidade)}</td><td class="mu">${esc(m.observacao)}</td></tr>`).join('') + `</tbody></table>`;

  $('o-ferramentas').innerHTML = `<table><thead><tr><th>Categoria</th><th>Item</th><th>Uso</th></tr></thead><tbody>` +
    (r.ferramentas_e_epis || []).map(t => `<tr><td><span class="tag">${esc(t.categoria)}</span></td><td><b>${esc(t.item)}</b></td><td class="mu">${esc(t.motivo)}</td></tr>`).join('') + `</tbody></table>`;

  $('o-alertas').innerHTML = (r.alertas_e_premissas || []).map(a => `<li>${esc(a)}</li>`).join('') || '<li class="mu">Nenhum alerta.</li>';
  $('o-perguntas').innerHTML = (r.perguntas_para_cliente || []).map(q => `<li>${esc(q)}</li>`).join('') || '<li class="mu">Nenhuma pergunta pendente.</li>';
  $('o-wpp-txt').value = r.texto_proposta_whatsapp || '';

  await loadChat(orc.id);
}

$('o-status').onchange = async () => {
  if (!currentOrc) return;
  try {
    const { error } = await requireDb().from('orcamentos').update({ status:$('o-status').value }).eq('id', currentOrc.id);
    if (error) throw error;
    currentOrc.status = $('o-status').value;
  } catch (e) { $('chat-err').innerHTML = `<div class="err">Erro ao atualizar status: ${esc(e.message)}</div>`; }
};
$('btn-wpp').onclick = async () => {
  await navigator.clipboard.writeText($('o-wpp-txt').value);
  $('btn-wpp').textContent = '✓ Copiado!';
  setTimeout(() => $('btn-wpp').textContent = '📲 Copiar WhatsApp', 2000);
};
$('btn-print').onclick = () => window.print();

function renderMd(raw) { return esc(raw).replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>'); }
async function loadChat(orcId) {
  const { data, error } = await requireDb().from('chat_mensagens').select('role, conteudo').eq('orcamento_id', orcId).order('criado_em', { ascending:true });
  if (error) { $('chat-err').innerHTML = `<div class="err">Erro ao carregar chat: ${esc(error.message)}</div>`; return; }
  $('chat-box').innerHTML = (data || []).map(m => `<div class="msg ${m.role}">${renderMd(m.conteudo)}</div>`).join('');
  $('chat-box').scrollTop = $('chat-box').scrollHeight;
}
$('btn-chat-send').onclick = async () => {
  if (!currentOrc) return;
  const msg = $('chat-in').value.trim(); if (!msg) return;
  $('chat-err').innerHTML = ''; $('btn-chat-send').disabled = true; $('chat-in').value = '';
  $('chat-box').innerHTML += `<div class="msg user">${renderMd(msg)}</div><div class="msg model mu" id="typing-ind">Analisando...</div>`;
  $('chat-box').scrollTop = $('chat-box').scrollHeight;
  try {
    await invokeFn({ action:'chat', orcamento_id:currentOrc.id, mensagem:msg, incluir_anexos:$('chat-reattach').checked });
    $('chat-reattach').checked = false;
    await loadChat(currentOrc.id);
  } catch (e) {
    $('typing-ind')?.remove();
    $('chat-err').innerHTML = `<div class="err">Erro no chat: ${esc(e.message)}</div>`;
  }
  $('btn-chat-send').disabled = false;
};
$('chat-in').onkeydown = e => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); $('btn-chat-send').click(); } };

async function loadHistorico() {
  if (!currentUser?.id) return;
  try {
    const { data, error } = await requireDb().from('orcamentos').select('*').order('criado_em', { ascending:false });
    if (error) throw error;
    if (!data || !data.length) { $('hist-list').innerHTML = '<span class="mu">Nenhum orçamento salvo ainda.</span>'; return; }
    window._hist = data;
    $('hist-list').innerHTML = `<table><thead><tr><th>Data</th><th>Obra / Serviço</th><th>Cliente</th><th>Status</th><th>3D</th><th>Só MO</th><th>Ações</th></tr></thead><tbody>` +
      data.map((o, i) => `<tr>
        <td style="white-space:nowrap">${new Date(o.criado_em).toLocaleDateString('pt-BR')}</td>
        <td><b>${esc(o.titulo)}</b></td>
        <td>${esc(o.cliente_nome || '—')}</td>
        <td><span class="tag">${esc(o.status)}</span></td>
        <td>${o.resultado_json?.modelo_3d?.disponivel ? '🧊' : '—'}</td>
        <td style="white-space:nowrap">${brl(o.resultado_json?.composicao_financeira?.total_so_mao_de_obra_brl)}</td>
        <td style="white-space:nowrap">
          <button class="btn sec" style="padding:5px 10px;font-size:12px;min-height:34px" onclick="showTab('orc');openOrcamento(window._hist[${i}])">Abrir</button>
          <button class="btn danger" style="padding:5px 9px;font-size:12px;min-height:34px" onclick="delOrc('${o.id}')">🗑️</button>
        </td>
      </tr>`).join('') + `</tbody></table>`;
  } catch (e) {
    $('hist-list').innerHTML = `<div class="err">Erro ao carregar histórico: ${esc(e.message)}</div>`;
  }
}
window.delOrc = async id => {
  if (!confirm('Apagar este orçamento e o chat vinculado?')) return;
  try {
    const { error } = await requireDb().from('orcamentos').delete().eq('id', id);
    if (error) throw error;
    if (currentOrc?.id === id) { currentOrc = null; $('orc-view').classList.add('hide'); $('orc-empty').classList.remove('hide'); }
    loadHistorico();
  } catch (e) { $('hist-list').innerHTML = `<div class="err">Erro ao apagar: ${esc(e.message)}</div>`; }
};

const PRICE_MAP = {
  'p-diaria-ped':['diaria_pedreiro',350], 'p-diaria-serv':['diaria_servente',160],
  'p-alv':['m2_alvenaria',95], 'p-reb':['m2_reboco',48],
  'p-con':['m2_contrapiso',45], 'p-porc':['m2_porcelanato',85],
  'p-cer':['m2_ceramica',60], 'p-pint':['m2_pintura',35],
  'p-perda':['perda_padrao_pct',12], 'p-margem':['margem_imprevisto_pct',10],
  'p-cidade':['cidade_referencia','Londrina - PR'],
  'p-obs':['observacoes_padrao','Valores sujeitos a vistoria presencial. Materiais por conta do cliente, salvo acordo em contrário.']
};
async function loadPrecos() {
  if (!currentUser?.id) return;
  try {
    const { data, error } = await requireDb().from('parametros_precos').select('*').eq('user_id', currentUser.id).maybeSingle();
    if (error) throw error;
    for (const [id, [col, def]] of Object.entries(PRICE_MAP)) {
      $(id).value = data && data[col] !== null && data[col] !== undefined ? data[col] : def;
    }
  } catch (e) {
    $('p-msg').innerHTML = `<div class="err">Erro ao carregar preços: ${esc(e.message)}</div>`;
  }
}
$('btn-save-precos').onclick = async () => {
  if (!currentUser?.id) return;
  try {
    const payload = { user_id:currentUser.id, atualizado_em:new Date().toISOString() };
    for (const [id, [col]] of Object.entries(PRICE_MAP)) {
      payload[col] = (id === 'p-cidade' || id === 'p-obs') ? $(id).value.trim() : Number($(id).value);
    }
    const { error } = await requireDb().from('parametros_precos').upsert(payload, { onConflict:'user_id' });
    if (error) throw error;
    $('p-msg').innerHTML = '<div class="okm">✓ Tabela salva! Os próximos orçamentos e o chat já usarão esses valores.</div>';
    setTimeout(() => $('p-msg').innerHTML = '', 3500);
  } catch (e) {
    $('p-msg').innerHTML = `<div class="err">${esc(e.message)}</div>`;
  }
};
</script>
</body>
</html>
