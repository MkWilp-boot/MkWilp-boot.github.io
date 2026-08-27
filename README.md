<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>João Victor Fernandes — Desenvolvedor back-end</title>
<meta name="description" content="Desenvolvedor back-end em Osasco, SP. C#, .NET, GO, COBOL e microsserviços. Criador da linguagem de programação ORTH.">
<meta name="author" content="João Victor Fernandes">
<meta property="og:title" content="João Victor Fernandes — Desenvolvedor back-end">
<meta property="og:description" content="APIs, bibliotecas e arquiteturas de serviço. Stack moderna e sistemas legados críticos.">
<meta property="og:type" content="website">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@200;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#041C33;
  --ink-2:#0A3157;
  --steel:#0C447C;
  --steel-line:#185FA5;
  --sky:#378ADD;
  --sky-soft:#85B7EB;
  --ice:#E6F1FB;
  --page:#F4F8FC;
  --page-2:#E9F0F7;
  --teal:#1D9E75;
  --teal-deep:#0F6E56;
  --teal-soft:#5DCAA5;
  --teal-bg:#E1F5EE;
  --violet:#534AB7;
  --violet-deep:#26215C;
  --violet-soft:#AFA9EC;
  --violet-bg:#EEEDFE;
  --white:#FFFFFF;
  --sans:'IBM Plex Sans',system-ui,-apple-system,sans-serif;
  --mono:'IBM Plex Mono',ui-monospace,Menlo,monospace;
  --wrap:1080px;
  --pad:clamp(20px,5vw,64px);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  *,*::before,*::after{animation-duration:.001ms!important;transition-duration:.001ms!important}
}
body{
  margin:0;
  font-family:var(--sans);
  font-weight:400;
  font-size:16px;
  line-height:1.65;
  color:var(--ink);
  background:var(--page);
  -webkit-font-smoothing:antialiased;
}
a{color:inherit}
:focus-visible{outline:2px solid var(--teal);outline-offset:3px;border-radius:2px}
.wrap{max-width:var(--wrap);margin:0 auto;padding-left:var(--pad);padding-right:var(--pad)}
.skip{position:absolute;left:-9999px;top:0;background:var(--teal);color:var(--ink);padding:10px 16px;z-index:99}
.skip:focus{left:8px;top:8px}

.eyebrow{
  font-family:var(--mono);
  font-size:12px;
  letter-spacing:.08em;
  text-transform:uppercase;
  color:var(--teal-deep);
  margin:0 0 10px;
}
.eyebrow-light{color:var(--teal-soft)}
h1,h2,h3{margin:0;font-weight:500;letter-spacing:-.02em;line-height:1.2}
h2{font-size:clamp(24px,3.4vw,32px);margin-bottom:28px}
h3{font-size:17px}
p{margin:0}

/* ---------- topbar ---------- */
.topbar{
  position:sticky;top:0;z-index:20;
  background:rgba(4,28,51,.94);
  backdrop-filter:blur(8px);
  border-bottom:1px solid rgba(24,95,165,.5);
}
.topbar-inner{display:flex;align-items:center;justify-content:space-between;gap:16px;padding-top:14px;padding-bottom:14px}
.brand{font-family:var(--mono);font-size:14px;color:var(--ice);text-decoration:none;letter-spacing:.02em}
.brand span{color:var(--teal-soft)}
.nav{display:flex;gap:22px;font-size:13px}
.nav a{color:var(--sky-soft);text-decoration:none;transition:color .18s}
.nav a:hover{color:var(--teal-soft)}
@media(max-width:640px){.nav{display:none}}

/* ---------- hero ---------- */
.hero{background:var(--ink);color:var(--ice);padding:clamp(48px,9vw,96px) 0 clamp(44px,7vw,80px)}
.hero-grid{display:grid;grid-template-columns:minmax(0,1.75fr) minmax(0,1fr);gap:clamp(28px,5vw,56px);align-items:end}
@media(max-width:820px){.hero-grid{grid-template-columns:1fr;align-items:start}}
.hero h1{
  font-size:clamp(34px,6.4vw,60px);
  font-weight:200;
  letter-spacing:-.035em;
  margin-bottom:20px;
}
.hero h1 strong{font-weight:500;display:block}
.hero-lede{font-size:clamp(15px,1.9vw,18px);color:var(--sky-soft);max-width:52ch;font-weight:200;line-height:1.65}
.hero-lede b{color:var(--ice);font-weight:500}
.stack-line{font-family:var(--mono);font-size:13px;color:var(--teal-soft);letter-spacing:.04em;margin-bottom:22px}
.actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:30px}
.btn{
  font-family:var(--sans);font-size:14px;font-weight:500;
  padding:11px 20px;border-radius:2px;text-decoration:none;
  display:inline-flex;align-items:center;gap:8px;transition:background .18s,border-color .18s,color .18s;
}
.btn-solid{background:var(--teal);color:#04342C;border:1px solid var(--teal)}
.btn-solid:hover{background:var(--teal-soft);border-color:var(--teal-soft)}
.btn-line{border:1px solid var(--steel-line);color:var(--sky-soft);background:none}
.btn-line:hover{border-color:var(--sky);color:var(--ice)}
.facts{display:flex;flex-direction:column;gap:1px;background:rgba(24,95,165,.4);border:1px solid rgba(24,95,165,.4)}
.fact{background:var(--ink);padding:16px 18px}
.fact dt{font-family:var(--mono);font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:var(--sky-soft);margin:0 0 4px}
.fact dd{margin:0;font-size:20px;font-weight:500;color:var(--ice);letter-spacing:-.01em}
.fact dd small{display:block;font-size:12px;font-weight:400;color:var(--sky-soft);letter-spacing:0;margin-top:2px}

/* ---------- sections ---------- */
.band{padding:clamp(48px,7vw,84px) 0}
.band-page{background:var(--page)}
.band-alt{background:var(--page-2)}

/* stack */
.chips{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:22px}
.chip{font-family:var(--mono);font-size:13px;padding:6px 13px;background:var(--steel-line);color:var(--ice);border-radius:2px}
.grid-cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px}
.card{padding:16px 18px;border-radius:2px}
.card h3{font-family:var(--mono);font-size:12px;letter-spacing:.06em;text-transform:uppercase;font-weight:500;margin-bottom:8px}
.card p{font-size:14px;line-height:1.65}
.card-blue{background:var(--ice)}
.card-blue h3{color:var(--steel-line)}
.card-blue p{color:var(--ink)}
.card-violet{background:var(--violet-bg)}
.card-violet h3{color:var(--violet)}
.card-violet p{color:var(--violet-deep)}
.card-teal{background:var(--teal-bg)}
.card-teal h3{color:var(--teal-deep)}
.card-teal p{color:#04342C}

/* timeline */
.tl{list-style:none;margin:0;padding:0 0 0 26px;border-left:1px solid var(--sky-soft);display:flex;flex-direction:column;gap:34px}
.tl li{position:relative}
.tl li::before{
  content:"";position:absolute;left:-31px;top:7px;
  width:9px;height:9px;border-radius:50%;
  background:var(--sky);box-shadow:0 0 0 4px var(--page-2);
}
.tl li.now::before{background:var(--teal)}
.when{font-family:var(--mono);font-size:12px;color:var(--steel-line);letter-spacing:.03em;display:block;margin-bottom:5px}
.role{font-size:18px;font-weight:500;letter-spacing:-.015em;margin-bottom:3px}
.org{font-size:14px;color:var(--steel-line);margin-bottom:10px}
.tl p.detail{font-size:15px;color:var(--steel);max-width:64ch}

/* orth */
.orth{background:var(--violet-deep);color:var(--violet-bg);padding:clamp(48px,7vw,84px) 0}
.orth h2{color:var(--violet-bg)}
.orth-head{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:14px}
.orth-head h2{margin:0}
.tag{font-family:var(--mono);font-size:11px;letter-spacing:.06em;text-transform:uppercase;padding:4px 11px;background:var(--violet);color:var(--violet-bg);border-radius:2px}
.orth-lede{font-size:16px;color:var(--violet-soft);max-width:60ch;margin-bottom:30px;line-height:1.7}
.vm{
  border:1px solid rgba(127,119,221,.45);
  background:rgba(83,74,183,.16);
  padding:clamp(18px,3vw,26px);
  border-radius:2px;
}
.vm-label{font-family:var(--mono);font-size:11px;letter-spacing:.08em;text-transform:uppercase;color:var(--violet-soft);margin-bottom:12px}
.prog{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:24px}
.tok{
  font-family:var(--mono);font-size:16px;
  padding:6px 13px;border:1px solid rgba(175,169,236,.35);
  color:var(--violet-soft);border-radius:2px;
  transition:background .2s,color .2s,border-color .2s;
}
.tok.done{color:rgba(175,169,236,.45);border-color:rgba(175,169,236,.15)}
.tok.live{background:var(--teal);border-color:var(--teal);color:#04342C;font-weight:500}
.vm-body{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.15fr);gap:24px;align-items:end}
@media(max-width:700px){.vm-body{grid-template-columns:1fr;align-items:stretch}}
.stackbox{min-height:150px;display:flex;flex-direction:column-reverse;gap:5px;justify-content:flex-start}
.cell{
  font-family:var(--mono);font-size:15px;
  padding:9px 14px;background:var(--violet);color:#fff;
  border-radius:2px;text-align:center;
  animation:pop .22s ease-out;
}
@keyframes pop{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:none}}
.empty{font-family:var(--mono);font-size:13px;color:rgba(175,169,236,.5);padding:9px 0}
.note{font-size:14px;color:var(--violet-soft);line-height:1.6;min-height:44px;margin-bottom:14px}
.out{font-family:var(--mono);font-size:14px;color:var(--teal-soft);margin-bottom:18px;min-height:22px}
.vm-actions{display:flex;gap:8px;flex-wrap:wrap}
.vm-btn{
  font-family:var(--sans);font-size:13px;font-weight:500;
  padding:9px 16px;border-radius:2px;cursor:pointer;
  background:none;border:1px solid rgba(175,169,236,.5);color:var(--violet-bg);
  transition:background .18s,border-color .18s;
}
.vm-btn:hover{background:rgba(127,119,221,.25);border-color:var(--violet-soft)}
.vm-btn.primary{background:var(--teal);border-color:var(--teal);color:#04342C}
.vm-btn.primary:hover{background:var(--teal-soft);border-color:var(--teal-soft)}
.orth-tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:26px}
.orth-tags span{font-family:var(--mono);font-size:12px;padding:5px 12px;border:1px solid rgba(127,119,221,.5);color:var(--violet-soft);border-radius:2px}

/* formação */
.edu{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:14px;margin-bottom:44px}
.edu article{background:var(--ice);border-left:3px solid var(--steel-line);padding:16px 18px}
.edu article.past{border-left-color:var(--sky-soft)}
.edu h3{font-size:17px;margin:4px 0 4px}
.edu .org{margin:0}
.certs{display:flex;flex-direction:column;gap:10px}
.cert{background:var(--teal-bg);padding:15px 18px;border-radius:2px}
.cert-top{display:flex;justify-content:space-between;align-items:baseline;gap:14px;margin-bottom:5px}
.cert-top h3{font-size:16px;color:#04342C}
.cert-top span{font-family:var(--mono);font-size:12px;color:var(--teal-deep);white-space:nowrap}
.cert p{font-size:14px;color:var(--teal-deep);line-height:1.6}
.cert-other{background:var(--white);border:1px solid var(--sky-soft)}
.cert-other h3{color:var(--ink)}
.cert-other p{color:var(--steel-line)}

/* contato */
.contact{background:var(--ink);color:var(--ice);padding:clamp(44px,6vw,72px) 0 32px}
.contact h2{color:var(--ice);margin-bottom:14px}
.mailto{
  font-family:var(--mono);font-size:clamp(15px,2.6vw,24px);
  color:var(--teal-soft);text-decoration:none;
  border-bottom:1px solid rgba(93,202,165,.4);
  transition:border-color .18s;
}
.mailto:hover{border-bottom-color:var(--teal-soft)}
.links{display:flex;gap:24px;flex-wrap:wrap;margin-top:26px;font-size:14px}
.links a{color:var(--sky-soft);text-decoration:none;border-bottom:1px solid transparent;transition:color .18s,border-color .18s}
.links a:hover{color:var(--teal-soft);border-bottom-color:var(--teal-soft)}
footer{
  margin-top:44px;padding-top:20px;
  border-top:1px solid rgba(24,95,165,.4);
  font-family:var(--mono);font-size:12px;color:rgba(133,183,235,.7);
  display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap;
}
</style>
</head>
<body>

<a class="skip" href="#main">Pular para o conteúdo</a>

<header class="topbar">
  <div class="wrap topbar-inner">
    <a class="brand" href="#top">jvf<span>.</span></a>
    <nav class="nav" aria-label="Seções do site">
      <a href="#stack">Stack</a>
      <a href="#experiencia">Experiência</a>
      <a href="#orth">ORTH</a>
      <a href="#formacao">Formação</a>
      <a href="#contato">Contato</a>
    </nav>
  </div>
</header>

<main id="main">

<section class="hero" id="top">
  <div class="wrap hero-grid">
    <div>
      <p class="stack-line">C# · .NET · GO · COBOL · microsserviços</p>
      <h1>João Victor<strong>Fernandes</strong></h1>
      <p class="hero-lede">Desenvolvedor back-end em Osasco, SP. Construo <b>APIs, bibliotecas e arquiteturas de serviço</b> — e transito entre stack moderna e sistemas legados críticos sem trocar de cadeira.</p>
      <div class="actions">
        <a class="btn btn-solid" href="#orth">Ver a linguagem ORTH</a>
        <a class="btn btn-line" href="CV-Joao-Victor-Fernandes.pdf" download>Baixar currículo</a>
      </div>
    </div>
    <dl class="facts">
      <div class="fact">
        <dt>Experiência</dt>
        <dd>6 anos<small>em back-end, desde 2019</small></dd>
      </div>
      <div class="fact">
        <dt>Idiomas</dt>
        <dd>3<small>português nativo · inglês profissional · holandês básico</small></dd>
      </div>
      <div class="fact">
        <dt>Projeto autoral</dt>
        <dd>ORTH<small>linguagem concatenativa, stack-based</small></dd>
      </div>
    </dl>
  </div>
</section>

<section class="band band-page" id="stack">
  <div class="wrap">
    <p class="eyebrow">O que eu uso</p>
    <h2>Stack técnica</h2>

    <div class="chips">
      <span class="chip">C#</span><span class="chip">GO</span><span class="chip">COBOL</span>
      <span class="chip">C</span><span class="chip">SQL</span><span class="chip">JavaScript</span>
    </div>

    <div class="grid-cards">
      <article class="card card-blue">
        <h3>Frameworks</h3>
        <p>.NET Core · .NET Framework · Gin (GO) · WinForms</p>
      </article>
      <article class="card card-blue">
        <h3>Bancos de dados</h3>
        <p>Oracle · SQL Server · MySQL · SQLite</p>
      </article>
      <article class="card card-blue">
        <h3>Arquitetura</h3>
        <p>APIs REST · microsserviços · design de bibliotecas · aplicações CLI</p>
      </article>
      <article class="card card-violet">
        <h3>Baixo nível e legado</h3>
        <p>C++ · Assembly x86_64 · ColdFusion</p>
      </article>
      <article class="card card-violet">
        <h3>Funcional e JVM</h3>
        <p>Clojure · Scala · Java</p>
      </article>
      <article class="card card-teal">
        <h3>Práticas</h3>
        <p>Computação paralela · otimização de performance e memória · testes automatizados e de propriedades</p>
      </article>
    </div>
  </div>
</section>

<section class="band band-alt" id="experiencia">
  <div class="wrap">
    <p class="eyebrow">Do mais recente ao mais antigo</p>
    <h2>Experiência profissional</h2>

    <ol class="tl">
      <li class="now">
        <span class="when">set/2021 — atual · 5 anos</span>
        <p class="role">Desenvolvedor .NET Core &amp; .NET Framework</p>
        <p class="org">Envvio — Enhancing Web Vision · São Paulo, SP</p>
        <p class="detail">Desenvolvimento e manutenção de aplicações back-end. Projeto e implementação de APIs REST e integrações entre serviços, além de bibliotecas internas reutilizáveis pelas equipes de produto.</p>
      </li>
      <li>
        <span class="when">fev/2021 — set/2021 · 8 meses</span>
        <p class="role">Desenvolvedor júnior</p>
        <p class="org">AL Construções · Osasco, SP</p>
        <p class="detail">Rotinas back-end e suporte aos sistemas internos da empresa.</p>
      </li>
      <li>
        <span class="when">mar/2020 — fev/2021 · 1 ano</span>
        <p class="role">Desenvolvedor de software júnior</p>
        <p class="org">IT Power Software · Barueri, SP</p>
        <p class="detail">Funcionalidades back-end para sistemas de clientes, com manutenção e evolução de bases de código existentes.</p>
      </li>
    </ol>
  </div>
</section>

<section class="orth" id="orth">
  <div class="wrap">
    <p class="eyebrow eyebrow-light">Projeto autoral</p>
    <div class="orth-head">
      <h2>ORTH</h2>
      <span class="tag">em desenvolvimento</span>
    </div>
    <p class="orth-lede">Uma linguagem de programação concatenativa e stack-based, da qual sou criador e principal mantenedor. Não há variáveis nem parênteses: os valores entram numa pilha e os operadores consomem o topo. Rode o programa abaixo passo a passo.</p>

    <div class="vm">
      <p class="vm-label">programa</p>
      <div class="prog" id="prog" aria-label="Tokens do programa ORTH"></div>

      <div class="vm-body">
        <div>
          <p class="vm-label">pilha</p>
          <div class="stackbox" id="stackbox" role="status" aria-live="polite" aria-label="Estado da pilha"></div>
        </div>
        <div>
          <p class="note" id="note">Pilha vazia. Nenhum token executado.</p>
          <p class="out" id="out"></p>
          <div class="vm-actions">
            <button class="vm-btn primary" id="run" type="button">Executar</button>
            <button class="vm-btn" id="step" type="button">Passo</button>
            <button class="vm-btn" id="reset" type="button">Reiniciar</button>
          </div>
        </div>
      </div>
    </div>

    <div class="orth-tags">
      <span>design de linguagem</span>
      <span>parsing</span>
      <span>geração de código</span>
      <span>tooling</span>
    </div>
  </div>
</section>

<section class="band band-page" id="formacao">
  <div class="wrap">
    <p class="eyebrow">Formação e estudo contínuo</p>
    <h2>Escolaridade</h2>

    <div class="edu">
      <article>
        <span class="when">jun/2026 — dez/2029 · em andamento</span>
        <h3>Programação de Computadores</h3>
        <p class="org">Fatec Osasco · curso superior de tecnologia</p>
      </article>
      <article class="past">
        <span class="when">2017 — 2021 · concluído</span>
        <h3>Técnico em Tecnologia da Informação</h3>
        <p class="org">FITO — Fundação Instituto Tecnológico de Osasco</p>
      </article>
    </div>

    <h2>Certificações</h2>
    <div class="certs">
      <article class="cert">
        <div class="cert-top">
          <h3>Trilha COBOL — Alura</h3>
          <span>2026 · 3 cursos</span>
        </div>
        <p>Aplicações com dados · variáveis estruturais · decisões com EVALUATE. Trilha aplicada à manutenção e ao desenvolvimento de sistemas corporativos legados.</p>
      </article>
      <article class="cert">
        <div class="cert-top">
          <h3>Trilha Clojure — Alura</h3>
          <span>2023–2024 · 7 cursos</span>
        </div>
        <p>Do paradigma funcional a geradores e testes de propriedades, passando por coleções, mutabilidade com átomos e refs, records, protocols e schemas.</p>
      </article>
      <article class="cert">
        <div class="cert-top">
          <h3>C# e .NET — Alura</h3>
          <span>2024 · 2 cursos</span>
        </div>
        <p>Gerenciamento de memória para otimização de performance · paralelismo no mundo real.</p>
      </article>
      <article class="cert cert-other">
        <div class="cert-top">
          <h3>Outras</h3>
          <span>Rock the JVM · Alura</span>
        </div>
        <p>Scala &amp; Functional Programming Essentials · GO e Gin: criando API REST · JavaScript ES6 avançado · SQLite e instruções SQL.</p>
      </article>
    </div>
  </div>
</section>

</main>

<section class="contact" id="contato">
  <div class="wrap">
    <p class="eyebrow eyebrow-light">Contato</p>
    <h2>Vamos conversar</h2>
    <a class="mailto" href="mailto:joao.vic.fernandes@pm.me">joao.vic.fernandes@pm.me</a>
    <div class="links">
      <a href="https://www.linkedin.com/in/jo%C3%A3o-victor-fernandes/" rel="noopener">LinkedIn</a>
      <a href="https://github.com/SEU-USUARIO" rel="noopener">GitHub</a>
      <a href="https://github.com/SEU-USUARIO/orth" rel="noopener">Repositório do ORTH</a>
    </div>
    <footer>
      <span>Osasco, São Paulo, Brasil</span>
      <span>© 2026 João Victor Fernandes</span>
    </footer>
  </div>
</section>

<script>
(function(){
  var TOKENS=['2','3','+','4','*','.'];
  var STEPS=[
    {stack:['2'],note:'push 2 — o literal vai direto para o topo da pilha.',out:''},
    {stack:['2','3'],note:'push 3 — segundo literal empilhado acima do primeiro.',out:''},
    {stack:['5'],note:'+ desempilha 3 e 2, soma, e devolve 5 ao topo.',out:''},
    {stack:['5','4'],note:'push 4 — empilhado sobre o resultado anterior.',out:''},
    {stack:['20'],note:'* desempilha 4 e 5, multiplica, e devolve 20.',out:''},
    {stack:[],note:'. desempilha o topo e imprime na saída.',out:'saída → 20'}
  ];
  var progEl=document.getElementById('prog');
  var stackEl=document.getElementById('stackbox');
  var noteEl=document.getElementById('note');
  var outEl=document.getElementById('out');
  var runBtn=document.getElementById('run');
  var stepBtn=document.getElementById('step');
  var resetBtn=document.getElementById('reset');
  if(!progEl||!stackEl) return;

  var i=0,timer=null;
  var reduced=window.matchMedia&&window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  TOKENS.forEach(function(t){
    var s=document.createElement('span');
    s.className='tok';
    s.textContent=t;
    progEl.appendChild(s);
  });
  var toks=progEl.querySelectorAll('.tok');

  function paint(){
    for(var k=0;k<toks.length;k++){
      toks[k].className='tok'+(k<i-1?' done':'')+(k===i-1?' live':'');
    }
    var stack=i===0?[]:STEPS[i-1].stack;
    stackEl.innerHTML='';
    if(!stack.length){
      var e=document.createElement('p');
      e.className='empty';
      e.textContent='— vazia —';
      stackEl.appendChild(e);
    }else{
      stack.forEach(function(v){
        var c=document.createElement('div');
        c.className='cell';
        c.textContent=v;
        stackEl.appendChild(c);
      });
    }
    noteEl.textContent=i===0?'Pilha vazia. Nenhum token executado.':STEPS[i-1].note;
    outEl.textContent=i===0?'':STEPS[i-1].out;
  }

  function step(){
    if(i>=STEPS.length){stop();return false;}
    i++;paint();
    if(i>=STEPS.length){stop();}
    return true;
  }
  function stop(){
    if(timer){clearInterval(timer);timer=null;}
    runBtn.textContent='Executar';
  }
  function reset(){stop();i=0;paint();}

  runBtn.addEventListener('click',function(){
    if(timer){stop();return;}
    if(i>=STEPS.length) i=0;
    if(reduced){step();return;}
    runBtn.textContent='Pausar';
    step();
    timer=setInterval(step,1000);
  });
  stepBtn.addEventListener('click',function(){stop();if(i>=STEPS.length)i=0;step();});
  resetBtn.addEventListener('click',reset);

  paint();
})();
</script>

</body>
</html>
