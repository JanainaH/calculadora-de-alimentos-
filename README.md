# Calculadora-De-Alimentos-
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Janaina · Calculadora de Alimentos · Projeto Agrinho</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Poppins', 'Roboto', sans-serif;
        }

        body {
            background: linear-gradient(145deg, #eaf7e1 0%, #c8e6c9 100%);
            min-height: 100vh;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
        }

        /* Cabeçalho temático com nome Janaina */
        .header {
            text-align: center;
            margin-bottom: 2rem;
        }

        .header h1 {
            font-size: 2rem;
            color: #1b5e20;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .header h1 span {
            background: #f9a825;
            padding: 0 12px;
            border-radius: 60px;
            font-size: 1.8rem;
            color: #2e2c2a;
        }

        .sub {
            background: #f1f8e9;
            display: inline-block;
            padding: 0.5rem 1.2rem;
            border-radius: 40px;
            margin-top: 12px;
            font-weight: 500;
            color: #2e4d2b;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        }

        .assinatura {
            margin-top: 8px;
            font-size: 0.85rem;
            color: #558b2f;
            font-style: italic;
        }

        /* duas colunas principais */
        .calculadora-wrapper {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: center;
        }

        .card {
            background: white;
            border-radius: 32px;
            box-shadow: 0 20px 35px -12px rgba(0, 32, 0, 0.2);
            padding: 1.5rem;
            flex: 1;
            min-width: 280px;
            transition: 0.2s;
        }

        .card h2 {
            color: #2b5e2b;
            border-left: 6px solid #7cb342;
            padding-left: 1rem;
            margin-bottom: 1.2rem;
            font-size: 1.5rem;
        }

        /* formulário adicionar */
        .add-item {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .select-group {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: flex-end;
        }

        .field {
            flex: 2;
            min-width: 160px;
        }

        .field label {
            font-weight: 600;
            color: #33691e;
            font-size: 0.8rem;
            display: block;
            margin-bottom: 4px;
        }

        select, input {
            width: 100%;
            padding: 12px 14px;
            border-radius: 28px;
            border: 1px solid #c5e1a5;
            background: #fef9e6;
            font-size: 1rem;
            outline: none;
            transition: 0.2s;
        }

        select:focus, input:focus {
            border-color: #6aae3e;
            box-shadow: 0 0 0 2px #b9f6ca;
        }

        button {
            background: #558b2f;
            border: none;
            padding: 12px 20px;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            justify-content: center;
        }

        button:hover {
            background: #33691e;
            transform: scale(0.97);
        }

        .btn-secondary {
            background: #a1887f;
        }

        .btn-secondary:hover {
            background: #6d4c41;
        }

        /* tabela de itens */
        .lista-container {
            max-height: 320px;
            overflow-y: auto;
            margin: 1rem 0;
            border-radius: 24px;
            border: 1px solid #dcedbc;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            text-align: left;
            padding: 12px 8px;
            border-bottom: 1px solid #e0f2d1;
        }

        th {
            background: #dcedbc;
            color: #2c4722;
            position: sticky;
            top: 0;
        }

        .remove-btn {
            background: #ef9a9a;
            color: #b71c1c;
            border: none;
            border-radius: 40px;
            padding: 4px 12px;
            font-weight: bold;
            cursor: pointer;
        }

        .totals {
            background: #f9f7e1;
            padding: 1rem;
            border-radius: 28px;
            margin: 1.5rem 0 0.5rem;
        }

        .totals p {
            font-size: 1.1rem;
            margin: 8px 0;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            border-bottom: 1px dashed #bdbd90;
            padding: 4px 0;
        }

        .total-grande {
            font-size: 1.4rem;
            font-weight: bold;
            color: #2e6b2f;
        }

        .dica {
            background: #fff3e0;
            border-radius: 24px;
            padding: 1rem;
            margin-top: 1.5rem;
            border-left: 6px solid #f9a825;
        }

        .footer {
            text-align: center;
            margin-top: 2rem;
            font-size: 0.8rem;
            color: #336633;
        }

        @media (max-width: 780px) {
            body {
                padding: 1rem;
            }
            .card {
                padding: 1.2rem;
            }
            th, td {
                font-size: 0.75rem;
                padding: 8px 4px;
            }
        }
    </style>
</head>
<body>
<div class="container">
    <div class="header">
        <h1>
            🌾 Calculadora de Alimentos 
            <span>Agrinho</span>
        </h1>
        <div class="sub">🥕 Nutrição + Combate ao desperdício · Do campo à mesa</div>
        <div class="assinatura">✨ Projeto desenvolvido por <strong>Janaina</strong> ✨</div>
    </div>

    <div class="calculadora-wrapper">
        <!-- Painel esquerdo: adicionar alimentos -->
        <div class="card">
            <h2>📌 1. Adicionar alimento</h2>
            <div class="add-item">
                <div class="select-group">
                    <div class="field">
                        <label>🍎 Alimento:</label>
                        <select id="alimentoSelect">
                            <option value="">-- selecione --</option>
                        </select>
                    </div>
                    <div class="field">
                        <label>⚖️ Quantidade (g / ml):</label>
                        <input type="number" id="quantidade" placeholder="ex: 100" value="100" step="1">
                    </div>
                    <div style="flex:0.5; min-width:100px;">
                        <button id="btnAdicionar">➕ Adicionar</button>
                    </div>
                </div>
            </div>

            <h2>📋 Lista de consumo - Janaina</h2>
            <div class="lista-container">
                <table id="tabelaItens">
                    <thead>
                        <tr><th>Alimento</th><th>Quantidade</th><th>Calorias</th><th>Prot (g)</th><th>Carb (g)</th><th>Gord (g)</th><th></th></tr>
                    </thead>
                    <tbody id="corpoTabela">
                        <tr><td colspan="7" style="text-align:center;">Nenhum item adicionado</td></tr>
                    </tbody>
                </table>
            </div>

            <div style="display: flex; gap: 1rem; justify-content: flex-end;">
                <button id="btnLimpar" class="btn-secondary">🗑️ Limpar todos</button>
            </div>

            <div class="totals">
                <p><strong>🔢 Totais da refeição/dia</strong></p>
                <p><span>🔥 Calorias:</span> <span id="totalCalorias" class="total-grande">0</span> <span>kcal</span></p>
                <p><span>🍗 Proteínas:</span> <span id="totalProteinas">0</span> g</p>
                <p><span>🍚 Carboidratos:</span> <span id="totalCarboidratos">0</span> g</p>
                <p><span>🧈 Gorduras:</span> <span id="totalGorduras">0</span> g</p>
            </div>
        </div>

        <!-- Painel direito: dicas agrinho + reaproveitamento -->
        <div class="card">
            <h2>🌱 Dica Agrinho - por Janaina</h2>
            <div class="dica" id="dicaBox">
                <p>✨ <strong>Inspiração sustentável</strong><br>
                Aproveite talos, cascas e sementes! Exemplo: casca de banana vira farinha, talos de couve fazem refogado nutritivo.<br>
                <span id="dicaDinamica">➕ Adicione alimentos para ver sugestões de aproveitamento.</span>
                </p>
            </div>
            <div style="margin-top: 1rem; background: #e8f0e3; border-radius: 28px; padding: 1rem;">
                <h3 style="color:#2b5e2b;">🥗 Por que calcular?</h3>
                <p style="font-size: 0.9rem;">Conhecer os nutrientes ajuda a planejar refeições equilibradas e reduzir sobras. No campo, valorizamos cada colheita! Com esta calculadora você simula combinações e evita desperdício.</p>
                <p style="margin-top: 10px; font-size: 0.85rem; text-align: right;">🌻 <strong>Janaina</strong> - Programação & Sustentabilidade</p>
            </div>
        </div>
    </div>
    <div class="footer">
        🌻 Projeto Agrinho - Programação & Sustentabilidade | Alimentos com base na Tabela TACO (aproximada)<br>
        Desenvolvido com 💚 por Janaina
    </div>
</div>

<script>
    // ======================= BASE DE DADOS DE ALIMENTOS (por 100g) =====================
    // valores médios de calorias, proteínas, carboidratos, gorduras
    const alimentosDB = [
        { id: "arroz", nome: "Arroz branco cozido", cal: 128, prot: 2.5, carb: 28.1, gord: 0.2, dica: "Aproveite sobras de arroz fazendo bolinhos ou arroz de couve-flor." },
        { id: "feijao", nome: "Feijão carioca cozido", cal: 77, prot: 5.1, carb: 13.6, gord: 0.5, dica: "Casca do feijão rica em fibras; use o caldo para sopas." },
        { id: "frango", nome: "Peito de frango grelhado", cal: 165, prot: 31, carb: 0, gord: 3.6, dica: "Carcaça do frango faz caldo nutritivo para legumes." },
        { id: "batata", nome: "Batata inglesa cozida", cal: 86, prot: 1.8, carb: 20, gord: 0.1, dica: "Cascas lavadas viram chips assados ou adubo." },
        { id: "brocolis", nome: "Brócolis cozido", cal: 34, prot: 2.8, carb: 6.6, gord: 0.4, dica: "Talos crocantes: use em saladas ou refogados." },
        { id: "banana", nome: "Banana prata", cal: 98, prot: 1.3, carb: 25, gord: 0.2, dica: "Casca de banana amacia carnes e vira farinha rica em magnésio." },
        { id: "maca", nome: "Maçã com casca", cal: 52, prot: 0.3, carb: 14, gord: 0.2, dica: "Cascas cristalizadas ou chá de casca de maçã." },
        { id: "ovo", nome: "Ovo cozido", cal: 155, prot: 13, carb: 1.1, gord: 11, dica: "Casca de ovo triturada como fertilizante natural." },
        { id: "carne", nome: "Carne moída magra", cal: 192, prot: 26, carb: 0, gord: 10, dica: "Aproveite ossos para caldos ricos em colágeno." },
        { id: "cenoura", nome: "Cenoura crua", cal: 41, prot: 0.9, carb: 9.6, gord: 0.2, dica: "Casca e pontas da cenoura vão para caldos e farofa." },
        { id: "abobora", nome: "Abóbora cabotian", cal: 40, prot: 1.1, carb: 10.5, gord: 0.1, dica: "Sementes torradas são petiscos ricos em zinco." },
        { id: "leite", nome: "Leite integral", cal: 64, prot: 3.3, carb: 4.7, gord: 3.6, dica: "Embalagem longa vida: recicle, soro do leite use no preparo de pães." }
    ];

    // popular o select
    const selectAlimento = document.getElementById('alimentoSelect');
    alimentosDB.forEach(al => {
        const option = document.createElement('option');
        option.value = al.id;
        option.textContent = `${al.nome} (${al.cal} kcal/100g)`;
        selectAlimento.appendChild(option);
    });

    // Array para armazenar itens adicionados
    let itensConsumo = [];

    // Referências DOM
    const corpoTabela = document.getElementById('corpoTabela');
    const totalCaloriasSpan = document.getElementById('totalCalorias');
    const totalProteinasSpan = document.getElementById('totalProteinas');
    const totalCarboidratosSpan = document.getElementById('totalCarboidratos');
    const totalGordurasSpan = document.getElementById('totalGorduras');
    const dicaDinamicaSpan = document.getElementById('dicaDinamica');
    const btnAdicionar = document.getElementById('btnAdicionar');
    const btnLimpar = document.getElementById('btnLimpar');
    const quantidadeInput = document.getElementById('quantidade');

    // Função para atualizar tabela + totais + dica sustentável
    function atualizarInterface() {
        corpoTabela.innerHTML = '';
        if (itensConsumo.length === 0) {
            corpoTabela.innerHTML = '<tr><td colspan="7" style="text-align:center;">Nenhum item adicionado</td></tr>';
            totalCaloriasSpan.innerText = '0';
            totalProteinasSpan.innerText = '0';
            totalCarboidratosSpan.innerText = '0';
            totalGordurasSpan.innerText = '0';
            dicaDinamicaSpan.innerHTML = '➕ Adicione alimentos para ver sugestões de aproveitamento.';
            return;
        }

        let somaCal = 0, somaProt = 0, somaCarb = 0, somaGord = 0;
        let dicasSet = new Set();

        for (let i = 0; i < itensConsumo.length; i++) {
            const item = itensConsumo[i];
            const peso = item.quantidade;
            const fator = peso / 100;
            const calItem = item.calPor100 * fator;
            const protItem = item.protPor100 * fator;
            const carbItem = item.carbPor100 * fator;
            const gordItem = item.gordPor100 * fator;

            somaCal += calItem;
            somaProt += protItem;
            somaCarb += carbItem;
            somaGord += gordItem;

            dicasSet.add(item.dicaOriginal);

            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td>${item.nome}</td>
                <td>${peso.toFixed(0)}g</td>
                <td>${calItem.toFixed(1)}</td>
                <td>${protItem.toFixed(1)}</td>
                <td>${carbItem.toFixed(1)}</td>
                <td>${gordItem.toFixed(1)}</td>
                <td><button class="remove-btn" data-index="${i}">❌</button></td>
            `;
            corpoTabela.appendChild(tr);
        }

        totalCaloriasSpan.innerText = somaCal.toFixed(1);
        totalProteinasSpan.innerText = somaProt.toFixed(1);
        totalCarboidratosSpan.innerText = somaCarb.toFixed(1);
        totalGordurasSpan.innerText = somaGord.toFixed(1);

        let dicasTexto = '';
        if (dicasSet.size > 0) {
            dicasTexto = Array.from(dicasSet).slice(0, 3).join(' · ');
            dicasTexto = `💡 Dicas de aproveitamento: ${dicasTexto}`;
        } else {
            dicasTexto = '🍃 Evite desperdício: armazene alimentos corretamente e use partes não convencionais.';
        }

        if (somaCarb > 50 && somaProt < 20) {
            dicasTexto += ' 🌽 Refeição rica em carboidratos! Combine com folhas verdes para mais fibras.';
        }
        if (somaGord > 30) {
            dicasTexto += ' 🥑 Gorduras equilibradas: ótimo para energia, mas lembre-se de variar.';
        }
        dicaDinamicaSpan.innerHTML = dicasTexto;

        document.querySelectorAll('.remove-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const idx = parseInt(btn.getAttribute('data-index'));
                if (!isNaN(idx)) {
                    itensConsumo.splice(idx, 1);
                    atualizarInterface();
                }
            });
        });
    }

    function adicionarItem() {
        const selectedId = selectAlimento.value;
        if (!selectedId) {
            alert('Por favor, selecione um alimento da lista!');
            return;
        }
        let quantidade = parseFloat(quantidadeInput.value);
        if (isNaN(quantidade) || quantidade <= 0) {
            alert('Digite uma quantidade válida (maior que 0 gramas)');
            return;
        }
        if (quantidade > 5000) {
            if(!confirm('Quantidade muito alta. Deseja continuar assim?')) return;
        }

        const alimento = alimentosDB.find(al => al.id === selectedId);
        if (!alimento) return;

        const novoItem = {
            id: alimento.id,
            nome: alimento.nome,
            quantidade: quantidade,
            calPor100: alimento.cal,
            protPor100: alimento.prot,
            carbPor100: alimento.carb,
            gordPor100: alimento.gord,
            dicaOriginal: alimento.dica
        };
        itensConsumo.push(novoItem);
        atualizarInterface();
        const listaDiv = document.querySelector('.lista-container');
        if(listaDiv) listaDiv.scrollTop = listaDiv.scrollHeight;
        quantidadeInput.value = '100';
    }

    function limparTudo() {
        if (itensConsumo.length > 0 && confirm('Remover todos os alimentos da lista?')) {
            itensConsumo = [];
            atualizarInterface();
        } else if (itensConsumo.length === 0) {
            alert('Nenhum item para remover.');
        }
    }

    btnAdicionar.addEventListener('click', adicionarItem);
    btnLimpar.addEventListener('click', limparTudo);
    quantidadeInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') adicionarItem();
    });

    // Exemplo inicial com arroz e feijão
    function carregarExemploInicial() {
        const exemploArroz = {
            id: "arroz", nome: "Arroz branco cozido", quantidade: 150,
            calPor100: 128, protPor100: 2.5, carbPor100: 28.1, gordPor100: 0.2,
            dicaOriginal: alimentosDB.find(a=>a.id==="arroz").dica
        };
        const exemploFeijao = {
            id: "feijao", nome: "Feijão carioca cozido", quantidade: 80,
            calPor100: 77, protPor100: 5.1, carbPor100: 13.6, gordPor100: 0.5,
            dicaOriginal: alimentosDB.find(a=>a.id==="feijao").dica
        };
        itensConsumo.push(exemploArroz, exemploFeijao);
        atualizarInterface();
    }
    carregarExemploInicial();
</script>
</body>
</html>
