<h1 align="center">Vendemos mais. Sobra menos. Por quê?</h1>

<p align="center">
  <b>Diagnóstico de rentabilidade de uma rede de três restaurantes</b><br>
  Da planilha bagunçada à decisão: análise completa, painel interativo e apresentação para os sócios.
</p>

<p align="center">
  <a href="https://fabiodevsp.github.io/analise-rentabilidade-restaurantes/dashboard.html"><img src="https://img.shields.io/badge/▶_Abrir_o_dashboard-5CF2B5?style=for-the-badge&labelColor=070A12" alt="Abrir o dashboard"></a>
  <a href="https://fabiodevsp.github.io/analise-rentabilidade-restaurantes/apresentacao.html"><img src="https://img.shields.io/badge/▶_Abrir_a_apresentação-9B8CFF?style=for-the-badge&labelColor=070A12" alt="Abrir a apresentação"></a>
  <a href="analise_rentabilidade.ipynb"><img src="https://img.shields.io/badge/Ver_a_análise_no_Jupyter-FFB86B?style=for-the-badge&labelColor=070A12" alt="Ver a análise"></a>
</p>

<p align="center">🇧🇷 Português · <a href="#-english-summary">🇺🇸 English summary</a></p>

<p align="center"><img src="imagens/dashboard-abertura.jpg" alt="Dashboard: resultado da rede, o prato de R$ 100 e a comanda de um pedido" width="100%"></p>

---

## O problema

O estudo de caso parte de uma situação que muito empresário vive. O dono de uma rede com três unidades diz:

> *"As vendas aumentaram, mas o dinheiro que sobra no fim do mês está diminuindo. Meu contador me entrega os demonstrativos, mas eu não consigo entender onde está o problema."*

No cenário, ele suspeitava de três coisas (ingredientes, aplicativos de delivery e folha de pagamento), tinha comprovantes faltando, havia trocado fornecedores e precisava apresentar tudo aos sócios. Sem conhecimento técnico, ele precisava de algo que conseguisse **entender e usar para decidir**.

## O que a análise descobriu

| | jan–nov 2025 | jan–nov 2026 |
|---|---:|---:|
| Receita | R$ 2,99 mi | **R$ 3,69 mi** (+23,4%) |
| Resultado | −R$ 527 mil | **−R$ 763 mil** |
| Gasto a cada R$ 100 vendidos | R$ 117,62 | **R$ 120,68** |

**A causa:** em janeiro de 2026 cinco coisas mudaram ao mesmo tempo. O cardápio subiu **4%**, mas a comida subiu **14%** (Costela +27%), a folha **12%**, o desconto no aplicativo foi de **2,5% para 12%** e a comissão de **21% para 29%**. Cada real a mais vendido trouxe mais de um real a mais de custo.

**O delivery:** vendeu **38% mais pratos** e deixou **29% menos dinheiro**. De cada R$ 100 vendidos no app sobravam R$ 39,36; hoje sobram R$ 19,49 (no salão sobram R$ 54,40).

**O plano de 3 meses:** três ações que dependem da própria direção somam **+R$ 23,3 mil por mês** (+R$ 69,9 mil no trimestre).

<p align="center"><img src="imagens/apresentacao-prato.jpg" alt="Apresentação: o prato de R$ 100, cada porção é um custo e o que transborda é o prejuízo" width="100%"></p>

## As 11 perguntas respondidas

**As 6 perguntas iniciais do dono**
1. Por que estou vendendo mais e lucrando menos?
2. Qual unidade tem o melhor e o pior desempenho, considerando tamanho, lugares e equipe?
3. Quais produtos realmente dão dinheiro?
4. Onde estou gastando mais do que deveria?
5. O delivery está sendo vantajoso?
6. O que fazer para aumentar a rentabilidade nos próximos três meses?

**As 5 perguntas extras dos sócios** (cada uma tem uma tela própria na apresentação)

| Pergunta | Resposta curta |
|---|---|
| Se subirmos os preços 15,5% e perdermos 10% dos clientes, o prejuízo some? | **Não.** Cai de −R$ 69,3 mil para −R$ 42,0 mil por mês. Zerar exigiria +32,3% (ou +22,4% somando as 3 ações). |
| A unidade com pior resultado: fechar ou recuperar? | **Recuperar, com prazo e meta.** É a casa que mais sobra de cada venda; o problema é vender pouco para o tamanho da equipe. Fechá-la deixaria a rede ainda em −R$ 44,2 mil por mês. |
| Os R$ 958,6 mil sem comprovante são dinheiro perdido? | **Não, é falta de documento.** Os 63 lançamentos saíram do banco com o mesmo valor do controle; R$ 852 mil (89%) batem centavo a centavo com outra planilha. |
| Quais as três primeiras decisões amanhã? | Desconto do app de 12% para 2,5% · negociar a comissão para 21% · reajuste **prato a prato** (Costela +22%, demais +9,6%). Juntas: de −R$ 69,3 mil para −R$ 8,6 mil por mês. |
| Desistir da quarta unidade? | **Adiar, não desistir.** Hoje uma casa precisa vender R$ 179 mil por mês para se pagar; a melhor vende R$ 124 mil. Depois das 3 decisões a meta cai para R$ 139 mil. |

<p align="center"><img src="imagens/apresentacao-simulador.jpg" alt="Simulador ao vivo da pergunta sobre preço e perda de clientes" width="49%"> <img src="imagens/apresentacao-decisoes.jpg" alt="As três decisões de amanhã, com o ganho de cada uma" width="49%"></p>

## O que o cliente recebe

- **Dashboard interativo** (um arquivo HTML que abre em qualquer navegador, sem login): filtros por unidade, canal e prato; o "prato de R$ 100" mostrando para onde vai cada real; comparação justa entre unidades de tamanhos diferentes; **simulador** de preço, desconto, comissão e perda de clientes; tabela que copia direto para o Excel.
- **Apresentação para os sócios** (15 telas): uma ideia por tela, uma tela por pergunta, com simulador ao vivo na reunião.
- **Análise completa no Jupyter**: cada passo explicado em português, sem jargão, uma pergunta de cada vez.

## Por que dá para confiar nos números

O ponto mais importante de uma análise financeira não é o gráfico bonito: é **o empresário poder confiar no que está vendo**.

- **Tudo conferido entre fontes:** 7 cruzamentos entre contador, vendas, aplicativos, banco, folha, compras e estoque batem nas **69 de 69** combinações unidade × mês. 483 de 498 saídas do banco conferem com o controle interno, e os 12 comprovantes em PDF foram lidos e conferidos.
- **Painel, apresentação e análise dizem a mesma coisa:** ao abrir, o painel refaz **23 contas-chave** e compara com os valores gravados pela análise. Resultado: **23 de 23 ao centavo**.
- **Fato, projeção e hipótese separados:** cada bloco traz um selo. *Fato* está nas planilhas; *Projeção* é uma conta "e se"; *Hipótese* é explicação possível ou dado que falta.
- **Nada deduzido:** meses sem registro de perda ficaram como "não informado", não viraram zero nem média. Uma venda repetida foi retirada, com prova no demonstrativo.
- **Falha administrativa não é irregularidade:** lançamentos *sem comprovante* (o dinheiro saiu para quem o controle diz) ficaram separados das saídas de *origem não identificada* (15 transferências que não constam no controle), sem acusar ninguém sem evidência.
- **Dados sensíveis protegidos:** nenhum CPF, dado bancário, chave Pix ou dado de funcionário aparece em nenhuma peça.

## Como foi feito

`Python` · `pandas` · `matplotlib` · `Jupyter` · `HTML/CSS/JavaScript` sem bibliotecas externas

O método: entender a pergunta de negócio → conferir a leitura de cada arquivo → limpar e cruzar as fontes → responder uma pergunta por vez, revisando cada resultado antes de concluir → transformar em painel e apresentação na linguagem de quem decide. Feito com apoio de IA (Claude Code), com regras de verificação e as decisões revisadas por mim.

**Para rodar a análise na sua máquina:**

```bash
pip install -r requirements.txt
jupyter lab analise_rentabilidade.ipynb
```

O notebook roda do início ao fim com os dados da pasta [`dados/`](dados/) e gera `saidas/dados_painel.json`, o mesmo arquivo que alimenta o painel e a apresentação.

## Sobre os dados

Estudo de caso com dados simulados de uma rede de três restaurantes (vendas, delivery, despesas, extratos, folha, estoque, compras e comprovantes), com os mesmos problemas de uma operação real: comprovantes faltando, venda duplicada, meses sem registro e fontes que precisam ser conciliadas. As unidades aparecem como Unidade A, B e C.

---

## 🇺🇸 English summary

**"Sales are up, but less money is left at the end of the month. Why?"** A case study (simulated data) of a
three-unit restaurant chain: I reconciled sales, delivery apps, expenses, bank statements, payroll and
inventory, found where the money was going and answered the owner's and partners' 11 questions.

- **Root cause:** in January 2026 menu prices rose 4%, while food cost rose 14%, payroll 12%, the delivery-app
  discount went from 2.5% to 12% and the app commission from 21% to 29%. Revenue grew 23.4%, yet the loss widened
  from −R$ 527k to −R$ 763k (Jan–Nov).
- **Delivery:** 38% more dishes sold, 29% less money left.
- **3-month plan:** three actions within management's control add **+R$ 23.3k per month**.
- **Trust:** 7 cross-source reconciliations match in 69 of 69 unit-months; the dashboard re-computes 23 key
  figures and checks them against the notebook (**23 of 23 to the cent**); every block is labeled as *fact*,
  *projection* or *hypothesis*; missing data stays "not reported", never guessed.
- **Deliverables:** an interactive dashboard with a what-if simulator, a 15-slide partner deck and a
  reproducible Jupyter notebook. → [Live demo](https://fabiodevsp.github.io/analise-rentabilidade-restaurantes/)

Stack: Python · pandas · matplotlib · Jupyter · plain HTML/CSS/JavaScript. Built with AI assistance (Claude Code),
with verification rules and human review. *Dashboards and deck are in Portuguese; an English version can be produced on request.*

**Contact:** WhatsApp **+55 11 99420-2038** · fabio_lopes19@hotmail.com

---

## Quer algo assim para a sua empresa?

Transformo as planilhas do seu negócio em respostas claras: **onde o dinheiro está indo, o que fazer e quanto cada decisão vale**, com painel e apresentação prontos para a reunião.

<p>
  <a href="https://wa.me/5511994202038"><img src="https://img.shields.io/badge/WhatsApp-(11)_99420--2038-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="mailto:fabio_lopes19@hotmail.com"><img src="https://img.shields.io/badge/E--mail-fabio__lopes19@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="E-mail"></a>
</p>

**Fabio Lopes** · [github.com/fabiodevsp](https://github.com/fabiodevsp)
