<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sistema Imobiliário</title>

<style>
body { font-family: Arial; margin:0; background:#f1f5f9; }
header { background:#0f172a; color:#fff; padding:15px; text-align:center; }
.container { padding:20px; }

.card { background:#fff; padding:15px; border-radius:10px; margin-bottom:15px; }
button { padding:8px; margin:5px 0; width:100%; border:none; border-radius:6px; cursor:pointer; background:#2563eb; color:#fff; }
input { padding:8px; width:100%; margin:5px 0; border-radius:6px; border:1px solid #ccc; }

.grid { display:grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap:15px; }

.clienteCard { padding:15px; border-radius:10px; cursor:pointer; color:#fff; }
.verde { background:#16a34a; }
.amarelo { background:#eab308; color:#000; }
.vermelho { background:#dc2626; }

.barra { height:8px; background:#ddd; border-radius:10px; overflow:hidden; margin-top:10px; }
.progresso { height:100%; background:#0f172a; }

.pasta { padding:10px; background:#e2e8f0; margin:5px 0; cursor:pointer; border-radius:6px; }
.doc { display:flex; justify-content:space-between; padding:5px; border-bottom:1px solid #ddd; }
.ok { color:green; font-weight:bold; }
</style>
</head>

<body>
<header>🏢 Sistema Imobiliário</header>

<div class="container">

<div class="card">
<h3>Novo Cliente</h3>
<input id="nome" placeholder="Nome do cliente">
<button onclick="addCliente()">Cadastrar</button>
</div>

<div class="card">
<h3>Filtro</h3>
<input id="busca" placeholder="Buscar cliente" oninput="render()">
<button onclick="ordenar()">Mais atrasados</button>
<button onclick="filtrarIncompletos()">Incompletos</button>
<button onclick="limparFiltro()">Todos</button>
<button onclick="exportarPDF()">Exportar PDF</button>
</div>

<div class="card">
<h3>Clientes</h3>
<div id="lista" class="grid"></div>
</div>

<div class="card" id="detalhes" style="display:none">
<h3 id="titulo"></h3>
<div class="barra"><div id="barra" class="progresso"></div></div>

<div class="pasta" onclick="abrirPasta('imovel')">Imóvel</div>
<div class="pasta" onclick="abrirPasta('comprador')">Comprador</div>
<div class="pasta" onclick="abrirPasta('vendedor')">Vendedor</div>
<div class="pasta" onclick="abrirPasta('contrato')">Contrato</div>

<div id="conteudo"></div>
</div>

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
let banco = JSON.parse(localStorage.getItem('banco')) || { clientes: [] };
let atual = null;
let filtro = null;

function salvar(){ localStorage.setItem('banco', JSON.stringify(banco)); }

function addCliente(){
  if(!nome.value) return;
  banco.clientes.push({ nome:nome.value, docs:{} });
  nome.value = '';
  salvar(); render();
}

function calcularProgresso(cliente){
  let total=0, ok=0;
  for(let pasta in cliente.docs){
    for(let doc in cliente.docs[pasta]){
      total++;
      if(cliente.docs[pasta][doc]) ok++;
    }
  }
  return total===0?0:Math.round((ok/total)*100);
}

function corStatus(p){
  if(p===100) return 'verde';
  if(p>=50) return 'amarelo';
  return 'vermelho';
}

function render(){
  lista.innerHTML='';
  let listaClientes=[...banco.clientes];

  let termo = busca.value?.toLowerCase() || '';
  if(termo) listaClientes = listaClientes.filter(c=>c.nome.toLowerCase().includes(termo));

  if(filtro==='incompletos') listaClientes = listaClientes.filter(c=>calcularProgresso(c)<100);

  listaClientes.forEach((c,i)=>{
    let p = calcularProgresso(c);
    lista.innerHTML += `
      <div class="clienteCard ${corStatus(p)}" onclick="abrir(${i})">
        <strong>${c.nome}</strong><br>${p}%
        <div class="barra"><div class="progresso" style="width:${p}%"></div></div>
      </div>`;
  });
}

function ordenar(){
  banco.clientes.sort((a,b)=>calcularProgresso(a)-calcularProgresso(b));
  render();
}

function filtrarIncompletos(){ filtro='incompletos'; render(); }
function limparFiltro(){ filtro=null; render(); }

function abrir(i){
  atual=i;
  let c=banco.clientes[i];
  let p=calcularProgresso(c);
  titulo.innerText = c.nome + ' ('+p+'%)';
  barra.style.width = p+'%';
  detalhes.style.display='block';
  conteudo.innerHTML='';
}

function abrirPasta(tipo){
  if(tipo==='imovel'){
    conteudo.innerHTML = '<button onclick="docsImovel(\'novo\')">Novo</button><button onclick="docsImovel(\'usado\')">Usado</button>';
  }

  if(tipo==='vendedor'){
    conteudo.innerHTML = '<button onclick="docsVendedor(\'fisica\')">Pessoa Física</button><button onclick="docsVendedor(\'juridica\')">Pessoa Jurídica</button>';
  }

  if(tipo==='comprador'){
    renderDocs(['Documento de Identidade','Certidão de estado civil','Comprovante de renda','Formulário Ficha Cadastro assinado','Formulário Conta','Formulário Damp/Damp FGTS assinado','Formulário MO','Pesquisa Comprador'],'comprador');
  }

  if(tipo==='contrato'){
    renderDocs(['Contrato assinado'],'contrato');
  }
}

function docsImovel(tipo){
  let docs = tipo==='novo' ? ['Alvará','Habite-se','Matrícula Atualizada','RT','SCPO','Crea/Cau','RCPM','Pesquisa engenheiro'] : ['Matrícula Atualizada','IPTU'];
  renderDocs(docs,'imovel');
}

function docsVendedor(tipo){
  let docs = tipo==='fisica' ? ['Documento de Identidade','Certidão de estado civil','Formulário Ficha Cadastro','Formulário Conta','Comprovante endereço','Pesquisa Vendedor'] : ['Cartão CNPJ','Contrato Social','JUCESP','CRF','Pesquisa Sócio','Pesquisa CNPJ','Documento Sócio'];
  renderDocs(docs,'vendedor');
}

function renderDocs(listaDocs,pasta){
  let cliente=banco.clientes[atual];
  if(!cliente.docs[pasta]) cliente.docs[pasta]={};
  conteudo.innerHTML='';

  listaDocs.forEach(doc=>{
    let ok=cliente.docs[pasta][doc];
    conteudo.innerHTML += `
      <div class="doc">
        <span>${doc}</span>
        <span onclick="toggleDoc('${pasta}','${doc}')" class="${ok?'ok':''}">${ok?'✔':'❌'}</span>
      </div>`;
  });
}

function toggleDoc(pasta,doc){
  let c=banco.clientes[atual];
  if(!c.docs[pasta]) c.docs[pasta]={};
  c.docs[pasta][doc]=!c.docs[pasta][doc];
  salvar();
  abrir(atual);
  render();
}

function exportarPDF(){
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  let y=10;

  banco.clientes.forEach(c=>{
    let p=calcularProgresso(c);
    doc.text(c.nome+' - '+p+'%',10,y);
    y+=6;
    for(let pasta in c.docs){
      doc.text('- '+pasta,12,y);
      y+=5;
      for(let d in c.docs[pasta]){
        doc.text('   '+d+': '+(c.docs[pasta][d]?'OK':'Pendente'),14,y);
        y+=5;
      }
    }
    y+=5;
    if(y>280){ doc.addPage(); y=10; }
  });

  doc.save('relatorio.pdf');
}

render();
</script>

</body>
</html>
