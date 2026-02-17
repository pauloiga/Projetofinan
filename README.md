<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Banco Ultra PRO Platinum - Family & Business</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* RESET E VARIÁVEIS */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root { 
            --cor-primaria: #8A05BE; 
            --cor-primaria-light: #B84AE8;
            --cor-primaria-dark: #5A037E;
            --cor-destaque: #FF6B6B;
            --bg: #f5f6f7; 
            --texto: #333333;
            --texto-claro: #666666;
            --texto-input: #000000;
            --sucesso: #2ecc71;
            --perigo: #e74c3c;
            --aviso: #f39c12;
            --info: #3498db;
            --card-bg: #ffffff;
            --input-bg: #f8f9fa;
            --input-border: #e0e0e0;
            --placeholder: #999999;
            --transicao: all 0.3s ease;
        }
        
        body { 
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; 
            background: var(--bg); 
            color: var(--texto); 
            padding-bottom: 90px;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* TELA DE LOGIN */
        #tela-login { 
            position: fixed; 
            inset: 0; 
            background: linear-gradient(135deg, var(--cor-primaria), var(--cor-primaria-dark)); 
            z-index: 2000; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            padding: 20px; 
        }
        
        .login-box { 
            background: #ffffff;
            padding: 40px 30px; 
            border-radius: 30px; 
            width: 100%; 
            max-width: 380px; 
            box-shadow: 0 20px 40px rgba(0,0,0,0.3); 
            text-align: center;
            animation: surgir 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }
        
        @keyframes surgir {
            0% { opacity: 0; transform: translateY(30px) scale(0.9); }
            100% { opacity: 1; transform: translateY(0) scale(1); }
        }
        
        .logo-login {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--cor-primaria), var(--cor-primaria-light));
            margin: -70px auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 4px solid white;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
            font-size: 50px;
        }

        /* APP LAYOUT */
        #app { 
            display: none;
        }
        
        .tab-bar { 
            position: fixed; 
            bottom: 20px; 
            left: 20px;
            right: 20px;
            width: auto; 
            background: #ffffff;
            display: flex; 
            justify-content: space-around; 
            padding: 8px; 
            border-radius: 35px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15); 
            z-index: 1000; 
            border: 1px solid rgba(0,0,0,0.1);
        }
        
        .tab-item { 
            border: none; 
            background: none; 
            color: #888; 
            font-size: 11px; 
            display: flex; 
            flex-direction: column; 
            align-items: center; 
            cursor: pointer;
            padding: 8px 12px;
            border-radius: 30px;
            transition: var(--transicao);
            flex: 1;
        }
        
        .tab-item.active { 
            background: var(--cor-primaria);
            color: white !important; 
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(138, 5, 190, 0.4);
        }

        .container { 
            padding: 20px; 
            max-width: 500px; 
            margin: 0 auto; 
        }
        
        .card { 
            background: #ffffff; 
            padding: 20px; 
            border-radius: 25px; 
            margin-bottom: 20px; 
            box-shadow: 0 8px 20px rgba(0,0,0,0.06); 
            border: 1px solid rgba(0,0,0,0.05);
        }
        
        .secao { 
            display: none; 
        }
        
        .secao.active { 
            display: block; 
        }

        /* FORMULÁRIOS */
        input, select, textarea { 
            width: 100%; 
            padding: 14px; 
            margin: 8px 0 15px;
            border-radius: 12px; 
            border: 2px solid var(--input-border); 
            font-size: 15px; 
            outline: none; 
            background: var(--input-bg);
            color: var(--texto-input) !important;
        }
        
        input:focus, select:focus {
            border-color: var(--cor-primaria);
            background: #ffffff;
        }
        
        button { 
            background: var(--cor-primaria); 
            color: #ffffff !important; 
            border: none; 
            font-weight: bold; 
            cursor: pointer; 
            transition: var(--transicao);
            padding: 14px 20px;
            border-radius: 12px;
            font-size: 15px;
            width: 100%;
            margin: 5px 0;
        }
        
        button.small {
            padding: 8px 12px;
            font-size: 13px;
            width: auto;
            margin: 2px;
        }
        
        button.secondary {
            background: #e0e0e0;
            color: var(--texto) !important;
        }
        
        button.danger {
            background: var(--perigo);
        }
        
        button.success {
            background: var(--sucesso);
        }

        /* BADGES */
        .badge {
            display: inline-block;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: bold;
            margin: 2px;
        }
        
        .badge.usuario { background: #e3f2fd; color: #1976d2; }
        .badge.categoria { background: #f3e5f5; color: var(--cor-primaria); }
        .badge.subcategoria { background: #e8f5e8; color: #2e7d32; }
        .badge.conta { background: #fff3e0; color: #f57c00; }
        .badge.cartao { background: #ffebee; color: #c62828; }

        /* USUÁRIOS */
        .seletores-usuario {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 15px;
        }
        
        .usuario-tag {
            padding: 8px 16px;
            border-radius: 30px;
            background: #f0f0f0;
            color: var(--texto);
            cursor: pointer;
            transition: var(--transicao);
            flex: 1;
            text-align: center;
            font-weight: bold;
            font-size: 13px;
        }
        
        .usuario-tag.active {
            background: var(--cor-primaria);
            color: white;
        }

        /* CONTA BANCÁRIA */
        .conta-info {
            background: linear-gradient(135deg, var(--cor-primaria), var(--cor-primaria-dark));
            color: white;
        }
        
        .saldo-principal {
            font-size: 32px;
            font-weight: bold;
            margin: 15px 0;
        }
        
        .especial-info {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 10px;
            margin-top: 15px;
            padding: 15px;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
        }
        
        .progresso-especial {
            height: 8px;
            background: rgba(255,255,255,0.2);
            border-radius: 4px;
            margin: 10px 0;
            overflow: hidden;
        }
        
        .progresso-especial .barra {
            height: 100%;
            background: #ffd700;
            transition: width 0.3s ease;
        }

        /* CATEGORIAS */
        .categoria-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 12px;
            cursor: pointer;
            margin-bottom: 5px;
        }
        
        .subcategoria-list {
            margin-left: 20px;
            padding-left: 15px;
            border-left: 2px dashed var(--cor-primaria);
            margin-bottom: 10px;
        }
        
        .subcategoria-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            margin: 5px 0;
            background: #f8f9fa;
            border-radius: 10px;
        }

        /* LEMBRETES */
        .lembrete-item {
            display: flex;
            align-items: center;
            padding: 15px;
            margin: 10px 0;
            border-radius: 12px;
            background: #f8f9fa;
            border-left: 5px solid transparent;
        }
        
        .lembrete-item.pendente { border-left-color: var(--aviso); }
        .lembrete-item.pago { border-left-color: var(--sucesso); opacity: 0.7; }
        .lembrete-item.atrasado { border-left-color: var(--perigo); background: #ffebee; }

        /* TRANSAÇÕES */
        .transacao-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin: 8px 0;
            background: #f8f9fa;
            border-radius: 12px;
            border-left: 5px solid;
        }
        
        .transacao-item.entrada { border-left-color: var(--sucesso); }
        .transacao-item.saida { border-left-color: var(--perigo); }
        
        .transacao-info { flex: 1; }
        .transacao-valor { font-weight: bold; font-size: 16px; }
        
        .tags-container {
            display: flex;
            flex-wrap: wrap;
            gap: 4px;
            margin: 5px 0;
        }

        /* TOAST */
        .toast {
            position: fixed;
            bottom: 100px;
            left: 20px;
            right: 20px;
            background: rgba(0,0,0,0.8);
            color: white;
            padding: 15px;
            border-radius: 12px;
            text-align: center;
            z-index: 3000;
            animation: slideUp 0.3s ease;
            max-width: 400px;
            margin: 0 auto;
        }

        @keyframes slideUp {
            from { transform: translateY(100px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        /* GRÁFICO */
        canvas {
            max-height: 250px;
            margin: 15px 0;
        }

        /* UTILITÁRIOS */
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .text-right { text-align: right; }
        .text-center { text-align: center; }
        .mt-10 { margin-top: 10px; }
        .mb-10 { margin-bottom: 10px; }
    </style>
</head>
<body>

<!-- TELA DE LOGIN -->
<div id="tela-login">
    <div class="login-box">
        <div class="logo-login">💰</div>
        <h2 style="color: var(--cor-primaria);">Ultra PRO</h2>
        <p style="color: var(--texto-claro); margin-bottom: 20px;">Family & Business Edition</p>

        <input type="text" id="user-input" placeholder="Usuário" value="admin">
        <input type="password" id="pass-input" placeholder="Senha" value="admin123">
        
        <div class="seletores-usuario">
            <div class="usuario-tag active" onclick="setModoLogin('familiar')">👨‍👩‍👧‍👦 Familiar</div>
            <div class="usuario-tag" onclick="setModoLogin('empresa')">🏢 Empresa</div>
        </div>
        
        <button onclick="logar()">Entrar</button>
        <button onclick="criarUsuario()" class="secondary">Cadastrar</button>
        
        <div style="display: flex; justify-content: space-between; margin-top: 15px;">
            <span style="font-size:12px; color:var(--cor-primaria); cursor:pointer" onclick="verDica()">🔑 Esqueceu a senha?</span>
            <span style="font-size:12px; color:var(--texto-claro); cursor:pointer" onclick="mostrarInfo()">ℹ️ Sobre</span>
        </div>
    </div>
</div>

<!-- APP PRINCIPAL -->
<div id="app">
    <!-- HOME -->
    <div id="aba-home" class="secao active">
        <div class="container">
            <!-- Usuários -->
            <div class="card">
                <div class="seletores-usuario" id="seletores-usuario-home"></div>
            </div>
            
            <!-- Conta -->
            <div class="card conta-info" id="card-conta">
                <div style="display: flex; justify-content: space-between;">
                    <span class="badge conta" id="nome-conta">Conta Principal</span>
                    <button class="small secondary" onclick="mudarAba('contas', document.querySelectorAll('.tab-item')[3])">⚙️ Ajustar</button>
                </div>
                
                <div class="saldo-principal" id="saldo-disponivel">R$ 0,00</div>
                
                <div class="especial-info">
                    <div class="text-center">
                        <div style="font-size: 11px;">Limite</div>
                        <div style="font-weight: bold;" id="limite-especial">R$ 0</div>
                    </div>
                    <div class="text-center">
                        <div style="font-size: 11px;">Utilizado</div>
                        <div style="font-weight: bold;" id="especial-utilizado">R$ 0</div>
                    </div>
                    <div class="text-center">
                        <div style="font-size: 11px;">Disponível</div>
                        <div style="font-weight: bold;" id="especial-disponivel">R$ 0</div>
                    </div>
                </div>
                
                <div class="progresso-especial">
                    <div class="barra" id="progresso-especial" style="width: 0%"></div>
                </div>
                
                <div style="background: rgba(255,255,255,0.1); padding: 12px; border-radius: 10px; font-size: 13px;">
                    <span>📅 Impacto próximo mês: </span>
                    <span id="impacto-proximo-mes">R$ 0,00</span>
                </div>
            </div>
            
            <!-- Resumo do Mês -->
            <div class="card">
                <div style="display: flex; justify-content: space-between; margin-bottom: 15px;">
                    <h3>📊 Resumo</h3>
                    <input type="month" id="filtroMes" onchange="atualizarHome()" style="width: 140px; margin:0;">
                </div>
                
                <div class="grid-2">
                    <div class="text-center" style="background: #e8f5e8; padding: 15px; border-radius: 12px;">
                        <div style="font-size: 12px; color: #2e7d32;">ENTRADAS</div>
                        <div style="font-size: 20px; font-weight: bold; color: #2e7d32;" id="total-entradas">R$ 0</div>
                    </div>
                    <div class="text-center" style="background: #ffebee; padding: 15px; border-radius: 12px;">
                        <div style="font-size: 12px; color: #c62828;">SAÍDAS</div>
                        <div style="font-size: 20px; font-weight: bold; color: #c62828;" id="total-saidas">R$ 0</div>
                    </div>
                </div>
                
                <div class="text-center mt-10">
                    <span style="font-size: 14px;">Saldo: </span>
                    <span style="font-size: 24px; font-weight: bold;" id="saldo-mes">R$ 0</span>
                </div>
            </div>
            
            <!-- Gráfico -->
            <div class="card">
                <h3>📈 Gastos por Categoria</h3>
                <canvas id="grafico-categorias"></canvas>
                <div id="lista-categorias-detalhada" class="mt-10"></div>
            </div>
            
            <!-- Lembretes -->
            <div class="card">
                <div style="display: flex; justify-content: space-between;">
                    <h3>⏰ Lembretes</h3>
                    <button class="small info" onclick="mudarAba('lembretes', document.querySelectorAll('.tab-item')[4])">Gerenciar</button>
                </div>
                <div id="lista-lembretes-home"></div>
            </div>
            
            <!-- Últimas Transações -->
            <div class="card">
                <h3>📜 Últimas Transações</h3>
                <div id="lista-transacoes-home"></div>
            </div>
        </div>
    </div>

    <!-- LANÇAR -->
    <div id="aba-add" class="secao">
        <div class="container">
            <div class="card">
                <h3>➕ Nova Transação</h3>
                
                <label>👤 Responsável</label>
                <select id="usuario-transacao"></select>
                
                <div class="grid-2">
                    <button class="success" onclick="setTipoTransacao('entrada')" id="btn-tipo-entrada">💰 Entrada</button>
                    <button class="secondary" onclick="setTipoTransacao('saida')" id="btn-tipo-saida">💸 Saída</button>
                </div>
                
                <label>Descrição</label>
                <input id="desc-transacao" placeholder="Ex: Salário, Compras...">
                
                <label>Valor (R$)</label>
                <input id="valor-transacao" type="number" step="0.01" placeholder="0,00">
                
                <div class="grid-2">
                    <div>
                        <label>Categoria</label>
                        <select id="categoria-transacao" onchange="atualizarSubcategorias()"></select>
                    </div>
                    <div>
                        <label>Subcategoria</label>
                        <select id="subcategoria-transacao"></select>
                    </div>
                </div>
                
                <div class="grid-2">
                    <div>
                        <label>Conta</label>
                        <select id="conta-transacao"></select>
                    </div>
                    <div>
                        <label>Data</label>
                        <input type="date" id="data-transacao">
                    </div>
                </div>
                
                <div id="opcoes-saida" style="display: none;">
                    <label>📦 Parcelas</label>
                    <input type="number" id="parcelas-transacao" value="1" min="1" max="48">
                    
                    <label>🔄 Fixo?</label>
                    <select id="fixo-transacao">
                        <option value="false">Não</option>
                        <option value="true">Sim</option>
                    </select>
                </div>
                
                <button onclick="salvarTransacao()">Salvar Transação</button>
            </div>
            
            <!-- Calculadora -->
            <div class="card">
                <h3>🧮 Calculadora</h3>
                <input type="text" id="calc-input" placeholder="Ex: 100 + 50" oninput="calcularExpressao()">
                
                <div class="grid-2" style="margin: 10px 0;">
                    <button class="secondary" onclick="addToCalc('7')">7</button>
                    <button class="secondary" onclick="addToCalc('8')">8</button>
                    <button class="secondary" onclick="addToCalc('9')">9</button>
                    <button class="secondary" onclick="addToCalc('+')">+</button>
                    <button class="secondary" onclick="addToCalc('4')">4</button>
                    <button class="secondary" onclick="addToCalc('5')">5</button>
                    <button class="secondary" onclick="addToCalc('6')">6</button>
                    <button class="secondary" onclick="addToCalc('-')">-</button>
                    <button class="secondary" onclick="addToCalc('1')">1</button>
                    <button class="secondary" onclick="addToCalc('2')">2</button>
                    <button class="secondary" onclick="addToCalc('3')">3</button>
                    <button class="secondary" onclick="addToCalc('*')">*</button>
                    <button class="secondary" onclick="addToCalc('0')">0</button>
                    <button class="secondary" onclick="addToCalc('.')">.</button>
                    <button class="secondary" onclick="calcularExpressao()">=</button>
                    <button class="secondary" onclick="addToCalc('/')">/</button>
                </div>
                
                <div style="background: #f0f0f0; padding: 15px; border-radius: 12px; text-align: center;">
                    <span style="font-size: 20px;">R$ <span id="calc-res">0.00</span></span>
                </div>
                
                <button onclick="usarCalculadora()" class="secondary mt-10">Usar na Transação</button>
                <button onclick="limparCalculadora()" class="secondary">Limpar</button>
            </div>
        </div>
    </div>

    <!-- CATEGORIAS -->
    <div id="aba-categorias" class="secao">
        <div class="container">
            <div class="card">
                <h3>📁 Categorias</h3>
                
                <label>Nova Categoria</label>
                <input id="nova-categoria" placeholder="Ex: Alimentação">
                <button onclick="adicionarCategoria()">Adicionar</button>
                
                <div id="lista-categorias" class="mt-10"></div>
            </div>
            
            <div class="card">
                <h3>👥 Usuários</h3>
                
                <label>Novo Usuário</label>
                <input id="novo-usuario" placeholder="Nome">
                <select id="tipo-novo-usuario">
                    <option value="membro">Membro</option>
                    <option value="admin">Administrador</option>
                </select>
                <button onclick="adicionarUsuario()">Adicionar</button>
                
                <div id="lista-usuarios" class="mt-10"></div>
            </div>
        </div>
    </div>

    <!-- CONTAS -->
    <div id="aba-contas" class="secao">
        <div class="container">
            <div class="card">
                <h3>🏦 Conta Bancária</h3>
                
                <label>Saldo Disponível</label>
                <input type="number" id="saldo-conta" step="0.01" value="5000">
                
                <label>Limite Especial</label>
                <input type="number" id="limite-especial-input" step="0.01" value="1000">
                
                <label>Especial Utilizado</label>
                <input type="number" id="especial-utilizado-input" step="0.01" value="0" readonly>
                
                <button onclick="salvarConfiguracoesConta()">Salvar</button>
            </div>
            
            <div class="card">
                <h3>💳 Cartões</h3>
                
                <label>Novo Cartão</label>
                <input id="novo-cartao" placeholder="Nome">
                <div class="grid-2">
                    <input type="number" id="dia-fechamento" placeholder="Dia fechamento" min="1" max="31">
                    <input type="number" id="limite-cartao" placeholder="Limite">
                </div>
                <button onclick="adicionarCartao()">Adicionar</button>
                
                <div id="lista-cartoes" class="mt-10"></div>
            </div>
        </div>
    </div>

    <!-- LEMBRETES -->
    <div id="aba-lembretes" class="secao">
        <div class="container">
            <div class="card">
                <h3>⏰ Lembretes</h3>
                
                <label>Descrição</label>
                <input id="lembrete-desc" placeholder="Ex: Conta de Luz">
                
                <div class="grid-2">
                    <div>
                        <label>Valor</label>
                        <input id="lembrete-valor" type="number" step="0.01">
                    </div>
                    <div>
                        <label>Dia do Mês</label>
                        <input type="number" id="lembrete-dia" min="1" max="31">
                    </div>
                </div>
                
                <div class="grid-2">
                    <div>
                        <label>Tipo</label>
                        <select id="lembrete-tipo">
                            <option value="conta">Pagar</option>
                            <option value="receber">Receber</option>
                        </select>
                    </div>
                    <div>
                        <label>Categoria</label>
                        <select id="lembrete-categoria"></select>
                    </div>
                </div>
                
                <label>Responsável</label>
                <select id="lembrete-responsavel"></select>
                
                <button onclick="adicionarLembrete()">Adicionar Lembrete</button>
                
                <div id="lista-lembretes" class="mt-10"></div>
            </div>
        </div>
    </div>

    <!-- RELATÓRIOS -->
    <div id="aba-relatorios" class="secao">
        <div class="container">
            <div class="card">
                <h3>📊 Relatórios</h3>
                
                <div class="grid-2">
                    <button class="secondary" onclick="gerarRelatorio('usuario')">Por Usuário</button>
                    <button class="secondary" onclick="gerarRelatorio('categoria')">Por Categoria</button>
                    <button class="secondary" onclick="gerarRelatorio('subcategoria')">Por Subcategoria</button>
                    <button class="secondary" onclick="exportarDados()">📥 Exportar</button>
                </div>
                
                <div id="relatorio-resultado" class="mt-10"></div>
            </div>
        </div>
    </div>

    <!-- MENU -->
    <nav class="tab-bar">
        <button class="tab-item active" onclick="mudarAba('home', this)">🏠<br>Início</button>
        <button class="tab-item" onclick="mudarAba('add', this)">➕<br>Lançar</button>
        <button class="tab-item" onclick="mudarAba('categorias', this)">📁<br>Cat</button>
        <button class="tab-item" onclick="mudarAba('contas', this)">🏦<br>Contas</button>
        <button class="tab-item" onclick="mudarAba('lembretes', this)">⏰<br>Lemb</button>
        <button class="tab-item" onclick="mudarAba('relatorios', this)">📊<br>Relat</button>
    </nav>
</div>

<!-- TOAST -->
<div id="toast" class="toast" style="display: none;"></div>

<script>
// ==================== VARIÁVEIS GLOBAIS ====================
let userAtivo = "admin";
let modoApp = "familiar";
let usuarios = [];
let categorias = [];
let subcategorias = {};
let transacoes = [];
let cartoes = [];
let lembretes = [];
let chartInstance = null;

let contaBancaria = {
    saldo: 5000,
    limiteEspecial: 1000,
    especialUtilizado: 0
};

// ==================== FUNÇÕES UTILITÁRIAS ====================
function mostrarToast(msg, tipo = 'success') {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.style.backgroundColor = tipo === 'success' ? '#2ecc71' : tipo === 'error' ? '#e74c3c' : '#f39c12';
    toast.style.display = 'block';
    setTimeout(() => toast.style.display = 'none', 3000);
}

function formatarMoeda(valor) {
    return 'R$ ' + valor.toFixed(2).replace('.', ',');
}

function gerarId() {
    return Date.now() + '-' + Math.random().toString(36).substr(2, 9);
}

// ==================== LOGIN ====================
function setModoLogin(modo) {
    modoApp = modo;
    document.querySelectorAll('#tela-login .usuario-tag').forEach(el => el.classList.remove('active'));
    event.target.classList.add('active');
}

function logar() {
    const user = document.getElementById('user-input').value;
    const pass = document.getElementById('pass-input').value;
    
    if (pass === 'admin123') {
        userAtivo = user || 'admin';
        document.getElementById('tela-login').style.display = 'none';
        document.getElementById('app').style.display = 'block';
        inicializarDados();
        atualizarTudo();
        mostrarToast(`Bem-vindo, ${userAtivo}!`);
    } else {
        mostrarToast('Senha incorreta! Use admin123', 'error');
    }
}

function criarUsuario() {
    mostrarToast('Use a senha: admin123', 'info');
}

function verDica() {
    mostrarToast('Dica: A senha é admin123', 'info');
}

function mostrarInfo() {
    alert('Banco Ultra PRO Platinum - Family & Business Edition\n\nVersão 2.0\n\nGerencie suas finanças com múltiplos usuários, categorias, subcategorias e controle de conta bancária!');
}

// ==================== INICIALIZAÇÃO ====================
function inicializarDados() {
    // Usuários padrão
    if (usuarios.length === 0) {
        if (modoApp === 'familiar') {
            usuarios = [
                { id: gerarId(), nome: 'João', tipo: 'admin' },
                { id: gerarId(), nome: 'Maria', tipo: 'membro' }
            ];
        } else {
            usuarios = [
                { id: gerarId(), nome: 'Diretoria', tipo: 'admin' },
                { id: gerarId(), nome: 'Financeiro', tipo: 'admin' },
                { id: gerarId(), nome: 'Vendas', tipo: 'membro' }
            ];
        }
    }
    
    // Categorias padrão
    if (categorias.length === 0) {
        const catAlim = { id: gerarId(), nome: 'Alimentação' };
        const catTrans = { id: gerarId(), nome: 'Transporte' };
        const catMoradia = { id: gerarId(), nome: 'Moradia' };
        
        categorias = [catAlim, catTrans, catMoradia];
        
        subcategorias[catAlim.id] = [
            { id: gerarId(), nome: 'Supermercado' },
            { id: gerarId(), nome: 'Restaurantes' }
        ];
        
        subcategorias[catTrans.id] = [
            { id: gerarId(), nome: 'Combustível' },
            { id: gerarId(), nome: 'Uber' }
        ];
        
        subcategorias[catMoradia.id] = [
            { id: gerarId(), nome: 'Aluguel' },
            { id: gerarId(), nome: 'Contas' }
        ];
    }
    
    // Cartões padrão
    if (cartoes.length === 0) {
        cartoes = [
            { id: gerarId(), nome: 'Visa', fechamento: 10, limite: 5000 },
            { id: gerarId(), nome: 'Mastercard', fechamento: 5, limite: 3000 }
        ];
    }
    
    // Lembretes padrão
    if (lembretes.length === 0 && usuarios[0]) {
        lembretes = [
            { id: gerarId(), desc: 'Conta de Luz', valor: 150, dia: 10, tipo: 'conta', categoriaId: categorias[2]?.id, responsavelId: usuarios[0].id, status: 'pendente' },
            { id: gerarId(), desc: 'Salário', valor: 5000, dia: 5, tipo: 'receber', categoriaId: 'salario', responsavelId: usuarios[0].id, status: 'pendente' }
        ];
    }
    
    // Transações de exemplo
    if (transacoes.length === 0 && usuarios[0]) {
        const hoje = new Date();
        const mesAtual = hoje.toISOString().slice(0,7);
        
        transacoes = [
            { id: gerarId(), tipo: 'entrada', usuarioId: usuarios[0].id, desc: 'Salário', valor: 5000, data: mesAtual + '-05', categoriaId: 'salario', conta: 'Dinheiro' },
            { id: gerarId(), tipo: 'saida', usuarioId: usuarios[0].id, desc: 'Supermercado', valor: 350, data: mesAtual + '-10', categoriaId: categorias[0]?.id, subcategoriaId: subcategorias[categorias[0]?.id]?.[0]?.id, conta: 'Dinheiro' },
            { id: gerarId(), tipo: 'saida', usuarioId: usuarios[1]?.id || usuarios[0].id, desc: 'Aluguel', valor: 1200, data: mesAtual + '-08', categoriaId: categorias[2]?.id, subcategoriaId: subcategorias[categorias[2]?.id]?.[0]?.id, conta: 'Visa' }
        ];
    }
}

// ==================== ATUALIZAÇÃO DE INTERFACE ====================
function atualizarTudo() {
    atualizarSeletoresUsuarios();
    atualizarSeletoresCategorias();
    atualizarSeletoresContas();
    atualizarHome();
    atualizarCategoriasLista();
    atualizarUsuariosLista();
    atualizarCartoesLista();
    atualizarLembretes();
}

function atualizarSeletoresUsuarios() {
    const selects = ['usuario-transacao', 'lembrete-responsavel'];
    const homeContainer = document.getElementById('seletores-usuario-home');
    
    selects.forEach(id => {
        const select = document.getElementById(id);
        if (select) {
            select.innerHTML = usuarios.map(u => `<option value="${u.id}">${u.nome} (${u.tipo})</option>`).join('');
        }
    });
    
    if (homeContainer) {
        homeContainer.innerHTML = usuarios.map(u => `
            <div class="usuario-tag" onclick="filtrarPorUsuario('${u.id}')">
                ${u.nome}
            </div>
        `).join('');
    }
}

function atualizarSeletoresCategorias() {
    const catSelect = document.getElementById('categoria-transacao');
    const lembreteCat = document.getElementById('lembrete-categoria');
    const options = categorias.map(c => `<option value="${c.id}">${c.nome}</option>`).join('');
    
    if (catSelect) {
        catSelect.innerHTML = '<option value="">Selecione</option>' + options;
        catSelect.value = categorias[0]?.id || '';
        atualizarSubcategorias();
    }
    
    if (lembreteCat) {
        lembreteCat.innerHTML = options;
    }
}

function atualizarSubcategorias() {
    const catSelect = document.getElementById('categoria-transacao');
    const subSelect = document.getElementById('subcategoria-transacao');
    
    if (catSelect && subSelect) {
        const catId = catSelect.value;
        const subs = subcategorias[catId] || [];
        subSelect.innerHTML = '<option value="">Geral</option>' + 
            subs.map(s => `<option value="${s.id}">${s.nome}</option>`).join('');
    }
}

function atualizarSeletoresContas() {
    const contaSelect = document.getElementById('conta-transacao');
    if (contaSelect) {
        const opcoes = ['Dinheiro', 'Pix', ...cartoes.map(c => c.nome)];
        contaSelect.innerHTML = opcoes.map(o => `<option value="${o}">${o}</option>`).join('');
    }
}

// ==================== HOME ====================
function atualizarHome() {
    const mesFiltro = document.getElementById('filtroMes')?.value || new Date().toISOString().slice(0,7);
    
    // Atualizar conta
    document.getElementById('saldo-disponivel').textContent = formatarMoeda(contaBancaria.saldo);
    document.getElementById('limite-especial').textContent = formatarMoeda(contaBancaria.limiteEspecial);
    document.getElementById('especial-utilizado').textContent = formatarMoeda(contaBancaria.especialUtilizado);
    document.getElementById('especial-disponivel').textContent = formatarMoeda(contaBancaria.limiteEspecial - contaBancaria.especialUtilizado);
    
    const percentual = (contaBancaria.especialUtilizado / contaBancaria.limiteEspecial) * 100 || 0;
    document.getElementById('progresso-especial').style.width = percentual + '%';
    
    // Calcular impacto próximo mês
    const impacto = transacoes.filter(t => t.fixo && t.tipo === 'saida').reduce((acc, t) => acc + t.valor, 0);
    document.getElementById('impacto-proximo-mes').textContent = formatarMoeda(impacto);
    
    // Filtrar transações do mês
    const transacoesMes = transacoes.filter(t => t.data.startsWith(mesFiltro));
    
    let totalEntradas = 0, totalSaidas = 0;
    const gastosPorCategoria = {};
    
    transacoesMes.forEach(t => {
        if (t.tipo === 'entrada') totalEntradas += t.valor;
        else {
            totalSaidas += t.valor;
            const categoria = categorias.find(c => c.id === t.categoriaId);
            if (categoria) {
                gastosPorCategoria[categoria.nome] = (gastosPorCategoria[categoria.nome] || 0) + t.valor;
            }
        }
    });
    
    document.getElementById('total-entradas').textContent = formatarMoeda(totalEntradas);
    document.getElementById('total-saidas').textContent = formatarMoeda(totalSaidas);
    document.getElementById('saldo-mes').textContent = formatarMoeda(totalEntradas - totalSaidas);
    
    // Gráfico
    const ctx = document.getElementById('grafico-categorias');
    if (ctx) {
        if (chartInstance) chartInstance.destroy();
        
        if (Object.keys(gastosPorCategoria).length > 0) {
            chartInstance = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: Object.keys(gastosPorCategoria),
                    datasets: [{
                        data: Object.values(gastosPorCategoria),
                        backgroundColor: ['#8A05BE', '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4']
                    }]
                },
                options: {
                    responsive: true,
                    plugins: { legend: { position: 'bottom' } }
                }
            });
        }
    }
    
    // Lista detalhada de categorias
    const detalhes = document.getElementById('lista-categorias-detalhada');
    if (detalhes) {
        detalhes.innerHTML = Object.entries(gastosPorCategoria).map(([cat, valor]) => `
            <div class="mt-5">
                <div style="display: flex; justify-content: space-between;">
                    <span>${cat}</span>
                    <span>${formatarMoeda(valor)}</span>
                </div>
                <div style="height: 5px; background: #f0f0f0; border-radius: 5px;">
                    <div style="height: 100%; width: ${totalSaidas ? (valor/totalSaidas*100) : 0}%; background: var(--cor-primaria); border-radius: 5px;"></div>
                </div>
            </div>
        `).join('');
    }
    
    // Lista de transações
    const listaTransacoes = document.getElementById('lista-transacoes-home');
    if (listaTransacoes) {
        const recentes = transacoes.sort((a,b) => b.data.localeCompare(a.data)).slice(0, 5);
        
        listaTransacoes.innerHTML = recentes.map(t => {
            const usuario = usuarios.find(u => u.id === t.usuarioId);
            const categoria = categorias.find(c => c.id === t.categoriaId);
            
            return `
                <div class="transacao-item ${t.tipo}">
                    <div class="transacao-info">
                        <div><strong>${t.desc}</strong></div>
                        <div class="tags-container">
                            <span class="badge usuario">${usuario?.nome || ''}</span>
                            <span class="badge categoria">${categoria?.nome || t.categoriaId}</span>
                        </div>
                        <div style="font-size: 11px;">${new Date(t.data + 'T00:00:00').toLocaleDateString('pt-BR')}</div>
                    </div>
                    <div class="transacao-valor" style="color: ${t.tipo === 'entrada' ? '#2ecc71' : '#e74c3c'}">
                        ${t.tipo === 'entrada' ? '+' : '-'} ${formatarMoeda(t.valor)}
                    </div>
                </div>
            `;
        }).join('') || '<p class="text-center">Nenhuma transação</p>';
    }
    
    // Lembretes
    const listaLembretes = document.getElementById('lista-lembretes-home');
    if (listaLembretes) {
        const hoje = new Date().getDate();
        const lembretesAtivos = lembretes.filter(l => l.status !== 'pago').slice(0, 3);
        
        listaLembretes.innerHTML = lembretesAtivos.map(l => {
            const statusClass = l.status === 'pago' ? 'pago' : (l.dia < hoje ? 'atrasado' : 'pendente');
            
            return `
                <div class="lembrete-item ${statusClass}">
                    <div style="flex:1">
                        <strong>${l.desc}</strong>
                        <div style="font-size: 12px;">Dia ${l.dia} • ${formatarMoeda(l.valor)}</div>
                    </div>
                    <button class="small success" onclick="marcarLembretePago('${l.id}')">✓</button>
                </div>
            `;
        }).join('') || '<p class="text-center">Sem lembretes</p>';
    }
}

function filtrarPorUsuario(usuarioId) {
    mostrarToast(`Filtrando por usuário`, 'info');
}

// ==================== TRANSAÇÕES ====================
function setTipoTransacao(tipo) {
    document.getElementById('btn-tipo-entrada').className = tipo === 'entrada' ? 'success' : 'secondary';
    document.getElementById('btn-tipo-saida').className = tipo === 'saida' ? 'success' : 'secondary';
    document.getElementById('opcoes-saida').style.display = tipo === 'saida' ? 'block' : 'none';
}

function salvarTransacao() {
    const tipo = document.getElementById('btn-tipo-entrada').className.includes('success') ? 'entrada' : 'saida';
    const usuarioId = document.getElementById('usuario-transacao').value;
    const desc = document.getElementById('desc-transacao').value;
    const valor = parseFloat(document.getElementById('valor-transacao').value);
    const data = document.getElementById('data-transacao').value;
    const categoriaId = document.getElementById('categoria-transacao').value;
    const subcategoriaId = document.getElementById('subcategoria-transacao').value;
    const conta = document.getElementById('conta-transacao').value;
    const parcelas = tipo === 'saida' ? parseInt(document.getElementById('parcelas-transacao').value) || 1 : 1;
    const fixo = tipo === 'saida' ? document.getElementById('fixo-transacao').value === 'true' : false;

    if (!desc || !valor || !data || !categoriaId) {
        mostrarToast('Preencha todos os campos!', 'error');
        return;
    }

    for (let i = 0; i < parcelas; i++) {
        const dataParcela = new Date(data + 'T00:00:00');
        dataParcela.setMonth(dataParcela.getMonth() + i);
        
        transacoes.push({
            id: gerarId(),
            tipo,
            usuarioId,
            desc: parcelas > 1 ? `${desc} (${i+1}/${parcelas})` : desc,
            valor: valor / parcelas,
            data: dataParcela.toISOString().split('T')[0],
            categoriaId,
            subcategoriaId: subcategoriaId || null,
            conta,
            fixo
        });
    }

    // Atualizar saldo
    if (tipo === 'entrada') {
        contaBancaria.saldo += valor;
    } else {
        if (contaBancaria.saldo >= valor) {
            contaBancaria.saldo -= valor;
        } else {
            const restante = valor - contaBancaria.saldo;
            contaBancaria.saldo = 0;
            contaBancaria.especialUtilizado = Math.min(contaBancaria.especialUtilizado + restante, contaBancaria.limiteEspecial);
        }
    }

    mostrarToast('Transação salva!');
    document.getElementById('desc-transacao').value = '';
    document.getElementById('valor-transacao').value = '';
    document.getElementById('data-transacao').value = new Date().toISOString().split('T')[0];
    atualizarHome();
}

// ==================== CATEGORIAS ====================
function adicionarCategoria() {
    const nome = document.getElementById('nova-categoria').value.trim();
    if (!nome) return;
    
    const nova = { id: gerarId(), nome };
    categorias.push(nova);
    subcategorias[nova.id] = [];
    
    document.getElementById('nova-categoria').value = '';
    atualizarCategoriasLista();
    atualizarSeletoresCategorias();
    mostrarToast('Categoria adicionada!');
}

function adicionarSubcategoria(catId) {
    const nome = prompt('Nome da subcategoria:');
    if (!nome) return;
    
    if (!subcategorias[catId]) subcategorias[catId] = [];
    subcategorias[catId].push({ id: gerarId(), nome });
    
    atualizarCategoriasLista();
    mostrarToast('Subcategoria adicionada!');
}

function removerCategoria(id) {
    if (confirm('Remover categoria e subcategorias?')) {
        categorias = categorias.filter(c => c.id !== id);
        delete subcategorias[id];
        atualizarCategoriasLista();
        atualizarSeletoresCategorias();
        mostrarToast('Categoria removida!');
    }
}

function removerSubcategoria(catId, subId) {
    if (subcategorias[catId]) {
        subcategorias[catId] = subcategorias[catId].filter(s => s.id !== subId);
        atualizarCategoriasLista();
        mostrarToast('Subcategoria removida!');
    }
}

function atualizarCategoriasLista() {
    const container = document.getElementById('lista-categorias');
    if (!container) return;
    
    container.innerHTML = categorias.map(cat => `
        <div class="categoria-container">
            <div class="categoria-header" onclick="toggleSubcategoriasVisiveis('${cat.id}')">
                <span><strong>${cat.nome}</strong></span>
                <div>
                    <button class="small secondary" onclick="event.stopPropagation(); adicionarSubcategoria('${cat.id}')">+ Sub</button>
                    <button class="small danger" onclick="event.stopPropagation(); removerCategoria('${cat.id}')">🗑️</button>
                </div>
            </div>
            <div id="sub-${cat.id}" class="subcategoria-list" style="display: none;">
                ${(subcategorias[cat.id] || []).map(sub => `
                    <div class="subcategoria-item">
                        <span>${sub.nome}</span>
                        <button class="small danger" onclick="removerSubcategoria('${cat.id}', '${sub.id}')">🗑️</button>
                    </div>
                `).join('')}
            </div>
        </div>
    `).join('');
}

function toggleSubcategoriasVisiveis(catId) {
    const el = document.getElementById(`sub-${catId}`);
    if (el) el.style.display = el.style.display === 'none' ? 'block' : 'none';
}

// ==================== USUÁRIOS ====================
function adicionarUsuario() {
    const nome = document.getElementById('novo-usuario').value.trim();
    const tipo = document.getElementById('tipo-novo-usuario').value;
    
    if (!nome) return;
    
    usuarios.push({ id: gerarId(), nome, tipo });
    document.getElementById('novo-usuario').value = '';
    atualizarUsuariosLista();
    atualizarSeletoresUsuarios();
    mostrarToast('Usuário adicionado!');
}

function removerUsuario(id) {
    if (usuarios.length > 1 && confirm('Remover usuário?')) {
        usuarios = usuarios.filter(u => u.id !== id);
        atualizarUsuariosLista();
        atualizarSeletoresUsuarios();
        mostrarToast('Usuário removido!');
    }
}

function atualizarUsuariosLista() {
    const container = document.getElementById('lista-usuarios');
    if (!container) return;
    
    container.innerHTML = usuarios.map(u => `
        <div class="usuario-tag" style="display: flex; justify-content: space-between; margin: 5px 0;">
            <span>${u.nome} (${u.tipo})</span>
            <button class="small danger" onclick="removerUsuario('${u.id}')">🗑️</button>
        </div>
    `).join('');
}

// ==================== CARTÕES ====================
function adicionarCartao() {
    const nome = document.getElementById('novo-cartao').value.trim();
    const fechamento = parseInt(document.getElementById('dia-fechamento').value);
    const limite = parseFloat(document.getElementById('limite-cartao').value);
    
    if (!nome || !fechamento || !limite) return;
    
    cartoes.push({ id: gerarId(), nome, fechamento, limite });
    document.getElementById('novo-cartao').value = '';
    document.getElementById('dia-fechamento').value = '';
    document.getElementById('limite-cartao').value = '';
    atualizarCartoesLista();
    atualizarSeletoresContas();
    mostrarToast('Cartão adicionado!');
}

function removerCartao(id) {
    cartoes = cartoes.filter(c => c.id !== id);
    atualizarCartoesLista();
    atualizarSeletoresContas();
    mostrarToast('Cartão removido!');
}

function atualizarCartoesLista() {
    const container = document.getElementById('lista-cartoes');
    if (!container) return;
    
    container.innerHTML = cartoes.map(c => `
        <div style="background: #f8f9fa; padding: 12px; border-radius: 12px; margin: 8px 0;">
            <div style="display: flex; justify-content: space-between;">
                <strong>${c.nome}</strong>
                <span>Limite: ${formatarMoeda(c.limite)}</span>
            </div>
            <div style="font-size: 12px;">Fechamento: dia ${c.fechamento}</div>
            <button class="small danger" onclick="removerCartao('${c.id}')">Remover</button>
        </div>
    `).join('');
}

// ==================== CONTA ====================
function salvarConfiguracoesConta() {
    contaBancaria.saldo = parseFloat(document.getElementById('saldo-conta').value) || 0;
    contaBancaria.limiteEspecial = parseFloat(document.getElementById('limite-especial-input').value) || 0;
    
    mostrarToast('Configurações salvas!');
    atualizarHome();
}

// ==================== LEMBRETES ====================
function adicionarLembrete() {
    const desc = document.getElementById('lembrete-desc').value;
    const valor = parseFloat(document.getElementById('lembrete-valor').value);
    const dia = parseInt(document.getElementById('lembrete-dia').value);
    const tipo = document.getElementById('lembrete-tipo').value;
    const categoriaId = document.getElementById('lembrete-categoria').value;
    const responsavelId = document.getElementById('lembrete-responsavel').value;
    
    if (!desc || !valor || !dia || !categoriaId || !responsavelId) {
        mostrarToast('Preencha todos os campos!', 'error');
        return;
    }
    
    lembretes.push({
        id: gerarId(),
        desc,
        valor,
        dia,
        tipo,
        categoriaId,
        responsavelId,
        status: 'pendente'
    });
    
    document.getElementById('lembrete-desc').value = '';
    document.getElementById('lembrete-valor').value = '';
    document.getElementById('lembrete-dia').value = '';
    
    atualizarLembretes();
    mostrarToast('Lembrete adicionado!');
}

function marcarLembretePago(id) {
    const lembrete = lembretes.find(l => l.id === id);
    if (lembrete) {
        lembrete.status = 'pago';
        
        const hoje = new Date().toISOString().split('T')[0];
        transacoes.push({
            id: gerarId(),
            tipo: lembrete.tipo === 'conta' ? 'saida' : 'entrada',
            usuarioId: lembrete.responsavelId,
            desc: lembrete.desc,
            valor: lembrete.valor,
            data: hoje,
            categoriaId: lembrete.categoriaId,
            conta: 'Dinheiro'
        });
        
        atualizarLembretes();
        atualizarHome();
        mostrarToast('Lembrete marcado como pago!');
    }
}

function removerLembrete(id) {
    lembretes = lembretes.filter(l => l.id !== id);
    atualizarLembretes();
    mostrarToast('Lembrete removido!');
}

function atualizarLembretes() {
    const container = document.getElementById('lista-lembretes');
    if (!container) return;
    
    const hoje = new Date().getDate();
    
    container.innerHTML = lembretes.map(l => {
        const categoria = categorias.find(c => c.id === l.categoriaId);
        const responsavel = usuarios.find(u => u.id === l.responsavelId);
        const statusClass = l.status === 'pago' ? 'pago' : (l.dia < hoje ? 'atrasado' : 'pendente');
        
        return `
            <div class="lembrete-item ${statusClass}">
                <div style="flex:1">
                    <strong>${l.desc}</strong>
                    <div style="font-size: 12px;">
                        Dia ${l.dia} • ${formatarMoeda(l.valor)} • ${categoria?.nome || ''}
                    </div>
                    <div style="font-size: 11px;">Responsável: ${responsavel?.nome || ''}</div>
                </div>
                <div>
                    <button class="small success" onclick="marcarLembretePago('${l.id}')">✓</button>
                    <button class="small danger" onclick="removerLembrete('${l.id}')">🗑️</button>
                </div>
            </div>
        `;
    }).join('') || '<p class="text-center">Sem lembretes</p>';
}

// ==================== CALCULADORA ====================
function addToCalc(val) {
    document.getElementById('calc-input').value += val;
    calcularExpressao();
}

function calcularExpressao() {
    try {
        const exp = document.getElementById('calc-input').value.replace(/[^-()\d/*+.]/g, '');
        if (exp) {
            const res = eval(exp);
            document.getElementById('calc-res').textContent = res.toFixed(2);
        }
    } catch {
        document.getElementById('calc-res').textContent = '0.00';
    }
}

function usarCalculadora() {
    const valor = document.getElementById('calc-res').textContent;
    document.getElementById('valor-transacao').value = valor;
    mostrarToast('Valor aplicado!');
}

function limparCalculadora() {
    document.getElementById('calc-input').value = '';
    document.getElementById('calc-res').textContent = '0.00';
}

// ==================== RELATÓRIOS ====================
function gerarRelatorio(tipo) {
    const container = document.getElementById('relatorio-resultado');
    let html = '<h4>📊 Relatório</h4>';
    
    if (tipo === 'usuario') {
        const dados = {};
        transacoes.filter(t => t.tipo === 'saida').forEach(t => {
            dados[t.usuarioId] = (dados[t.usuarioId] || 0) + t.valor;
        });
        
        html += Object.entries(dados).map(([id, valor]) => {
            const usuario = usuarios.find(u => u.id === id);
            return `<p>${usuario?.nome || id}: ${formatarMoeda(valor)}</p>`;
        }).join('');
    }
    
    if (tipo === 'categoria') {
        const dados = {};
        transacoes.filter(t => t.tipo === 'saida').forEach(t => {
            const cat = categorias.find(c => c.id === t.categoriaId);
            dados[cat?.nome || t.categoriaId] = (dados[cat?.nome || t.categoriaId] || 0) + t.valor;
        });
        
        html += Object.entries(dados).map(([cat, valor]) => 
            `<p>${cat}: ${formatarMoeda(valor)}</p>`
        ).join('');
    }
    
    if (tipo === 'subcategoria') {
        const dados = {};
        transacoes.filter(t => t.tipo === 'saida' && t.subcategoriaId).forEach(t => {
            const cat = categorias.find(c => c.id === t.categoriaId);
            const sub = subcategorias[t.categoriaId]?.find(s => s.id === t.subcategoriaId);
            if (sub) {
                dados[sub.nome] = (dados[sub.nome] || 0) + t.valor;
            }
        });
        
        html += Object.entries(dados).map(([sub, valor]) => 
            `<p>${sub}: ${formatarMoeda(valor)}</p>`
        ).join('');
    }
    
    container.innerHTML = html;
}

function exportarDados() {
    const dados = {
        usuarios,
        categorias,
        subcategorias,
        transacoes,
        cartoes,
        lembretes,
        contaBancaria,
        exportadoEm: new Date().toISOString()
    };
    
    const blob = new Blob([JSON.stringify(dados, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `ultrapro_backup_${new Date().toISOString().slice(0,10)}.json`;
    a.click();
    
    mostrarToast('Dados exportados!');
}

// ==================== UTILITÁRIOS ====================
function mudarAba(aba, elemento) {
    document.querySelectorAll('.secao').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.tab-item').forEach(t => t.classList.remove('active'));
    document.getElementById('aba-' + aba).classList.add('active');
    elemento.classList.add('active');
    
    // Atualizar conteúdo ao mudar de aba
    if (aba === 'home') atualizarHome();
    if (aba === 'categorias') atualizarCategoriasLista();
    if (aba === 'lembretes') atualizarLembretes();
}

// ==================== INICIALIZAÇÃO ====================
document.addEventListener('DOMContentLoaded', function() {
    document.getElementById('filtroMes').value = new Date().toISOString().slice(0,7);
    document.getElementById('data-transacao').value = new Date().toISOString().split('T')[0];
    
    // Valores iniciais dos inputs
    document.getElementById('saldo-conta').value = contaBancaria.saldo;
    document.getElementById('limite-especial-input').value = contaBancaria.limiteEspecial;
    document.getElementById('especial-utilizado-input').value = contaBancaria.especialUtilizado;
});
</script>
</body>
</html>
