# PataFunds: arrecadação inteligente para animais, com custo próximo de zero

**Links:** App: https://citleticia504-dev.github.io/patafunds/ · Código: https://github.com/citleticia504-dev/patafunds · Vídeo (3 min): [LINK DO YOUTUBE] · Notebook: anexado em Project Files

## 1. Problema e ideia

Protetores e pequenos abrigos criam campanhas sem saber se a meta é realista, o que melhorar na página e quem convidar a doar. O PataFunds responde a isso com modelos que rodam **dentro do navegador**: sem servidor de inferência, sem API paga, sem envio de dados a terceiros. O custo fica baixo o bastante para o PetFinder.my oferecê-lo a qualquer abrigo.

1. **Campanha:** prevê a chance de atingir a meta, mostra o que mais pesa, sugere a maior meta com pelo menos 60% de chance, simula ações (vídeo, fotos, custos detalhados, atualizações), analisa o texto, aponta sinais de risco e gera uma mensagem para compartilhar.
2. **Doadores:** ranqueia por recência, frequência e valor; sugere quanto pedir, por qual canal e quem convidar para doação mensal.
3. **Doação constante:** simula o que valores pequenos e mensais (o preço de um café) rendem em 12 meses.

## 2. Dados e método

**Dados: 100% sintéticos nesta submissão.** O notebook gera 2.000 campanhas com 9 variáveis (meta, fotos, tamanho da história, vídeo, urgência, custos detalhados, atualizações, rede de contatos, espécie), com sucesso em cerca de 54%. Os efeitos do gerador são suposições minhas, não achados empíricos. O objetivo é demonstrar um pipeline completo e reaproveitável. Na aba “Dados e método”, o usuário cola um CSV real e o modelo é retreinado no próprio dispositivo.

**Modelo:** regressão logística em NumPy. Roda em milissegundos no celular, cada peso é explicável a um protetor leigo e dá para retreinar no navegador.

**Como cada saída é produzida:** chance = σ(b + Σ peso × valor padronizado). Maior meta = maior valor (RM 50 a 6.000) com chance ≥ 60%. “E se...?” = chance com a mudança menos chance atual. A leitura do texto usa contagens e expressões regulares. O ranking de doadores usa uma **regra fixa** declarada no app: σ(1,2 − 0,012·dias + 0,45·ln(1+doações) + 0,004·média − 0,4).

## 3. Validação (notebook, semente fixa, 7+ verificações)

| Verificação | Resultado |
|---|---|
| AUC no teste (20%) | **0,755**, IC95% bootstrap [0,706; 0,807] |
| AUC, validação cruzada de 5 dobras | 0,762 ± 0,018 |
| Brier do modelo vs. taxa base | 0,199 vs. 0,248 |
| Linha de base “só a meta” (AUC) | 0,708 |
| Gradient boosting (não linear) | 0,738, sem ganho sobre o modelo simples |
| Rótulos de teste embaralhados | 0,499 ± 0,028 |
| Treino em metas baixas, teste em metas altas | 0,710 |
| Pesos aprendidos × efeitos reais | correlação 0,990; 9 de 9 sinais corretos |

**Calibração por quintil (previsto → observado):** 0,21→0,26 · 0,40→0,40 · 0,55→0,53 · 0,71→0,68 · 0,86→0,88.

**Análise de erros (400 campanhas de teste):**
- Matriz com limiar 0,5: 162 acertos de sucesso, 115 de fracasso, 66 falsos positivos e 57 falsos negativos (precisão 0,71, revocação 0,74).
- O viés de calibração ficou entre −0,04 e +0,02 em todos os segmentos testados (meta, rede, urgência, vídeo).
- O modelo acerta menos nas faixas intermediárias: metas de RM 300 a 1.500 (65% de acerto) e redes pequenas (64%). Nelas o resultado depende de fatores que o gerador trata como ruído.
- Erros graves foram raros: 4 sucessos previstos abaixo de 15% e 8 fracassos previstos acima de 85%.

**Doadores (processo oculto diferente da regra, para testar generalização):** AUC de 0,689 só com recência, 0,711 com a regra fixa do app e 0,758 com regressão treinada. O lift no top 20% é parecido (1,53, 1,58 e 1,55). A regra é melhor que a recência, mas um modelo treinado com dados reais deve substituí-la.

**Antiabuso (simulação de bots e teste de cartões):** regra de velocidade com AUC 0,994 e regressão com 1,000. Com 1% de falsos positivos, a precisão é 0,88 e 0,90 e a revocação 0,81 e 1,00. A simulação é fácil de separar, então isso **não** prova resistência a fraudes reais.

**Leitura honesta:** o modelo aprende bem o que o gerador contém, o que prova o pipeline e não a validade em campanhas reais. O ganho sobre usar só a meta é modesto. O “E se...?” mostra associações, não causas: no exemplo do notebook, vídeo +16,9 pontos percentuais, 6 fotos +5,6 e 2 atualizações por semana +5,1, valores que vêm das minhas suposições. Só um teste A/B confirma. O notebook traz uma validação temporal (treino nos 80% mais antigos) que roda quando um `campaigns.csv` real é anexado.

## 4. Por que as pessoas doam e como o dinheiro chega

**Motivos realistas:**
- **Doadores:** conexão com um animal com nome e uma necessidade concreta (custos em RM visíveis), contribuição pequena e recorrente, compartilhamento entre amigos.
- **Donos de animais de estimação:** transformar um gesto cotidiano (aniversário do pet, um café a menos) em apoio mensal.
- **Patrocinadores:** marcas de ração financiam contrapartida 1:1, o que dá visibilidade positiva e estimula a primeira doação.

**Fluxo simulado:** (1) o doador paga por um gateway; (2) o gateway liquida direto na conta do abrigo ou protetor, que recebe 100% da doação menos a taxa do gateway, e o PetFinder.my não segura o dinheiro; (3) o doador pode somar uma **gorjeta opcional, além do valor doado**, que sustenta a plataforma sem taxa para os abrigos; (4) um patrocinador pode cobrir uma contrapartida 1:1 até esgotar o fundo. O **cenário base não conta com patrocinador**. Não há integração real de pagamento: valores e fluxo são **simulados**.

**Salvaguardas:** pagamento só por gateway certificado (3-D Secure), limite de tentativas por dispositivo e CAPTCHA, comprovante de custos (fatura veterinária) e liquidação só para contas verificadas. O app marca sinais de risco para revisão manual (meta alta sem custos detalhados, poucas fotos, história curta, meta alta para rede minúscula).

## 5. Custo por 1.000 usuários ativos por mês × fundos esperados

Monte Carlo com 20.000 sorteios. Todas as entradas são **suposições** (distribuições triangulares no notebook): 2% a 8% dos usuários doam (moda 4%), doação média de RM 15 a 60, 1 a 2 doações por doador, gateway a 2% a 4% mais RM 0,50, gorjeta adicional de 0% a 8% da doação, e ganho relativo de conversão atribuível à ferramenta de 0% a 10% (moda 3%), que **não tem base empírica**.

| Por 1.000 usuários ativos/mês | Mediana | P10–P90 |
|---|---|---|
| Doações brutas | RM 2.162 | 1.247–3.664 |
| Taxas do gateway | RM 97 | 60–156 |
| **Líquido para os animais (sem patrocinador)** | **RM 2.066** | 1.188–3.508 |
| Gorjetas líquidas para a plataforma | RM 72 | 27–154 |
| Contrapartida do patrocinador (total / realmente nova) | RM 227 / 109 | 102–375 / 46–200 |
| Receita extra atribuível à ferramenta | RM 83 | 31–180 |
| **Custo de hospedagem e inferência** | **RM 27** | 14–45 |

- A inferência custa **RM 0**, pois roda no dispositivo. O custo é de hospedagem estática, domínio e e-mail (faixa suposta de RM 5 a 60) e equivale a **1,2% das doações brutas**.
- **Ponto de equilíbrio:** a ferramenta se paga se elevar as doações em 1,2% (mediana; 2,6% no P90). Com o ganho conservador acima, a receita extra supera o custo em 90% dos sorteios, e as gorjetas sozinhas cobrem o custo em 88%.
- **Cenário pessimista** (2% doam, RM 15, uma doação, sem ganho e sem gorjeta): bruto de RM 300, líquido de RM 281, e um custo de RM 20 consumiria 6,7% do bruto. Ainda funciona, mas a margem é apertada.
- Só **cerca da metade** da contrapartida do patrocinador é tratada como dinheiro novo, pois parte substituiria doações que ocorreriam de qualquer forma.
- As taxas de gateway são hipóteses, não tarifas confirmadas.

## 6. Limitações e próximos passos

1. Retreinar e validar com o histórico real do PetFinder.my (AUC temporal e calibração).
2. Testar as recomendações em A/B antes de prometer ganhos. Para detectar um ganho relativo de 10% com 4% de doadores, são necessários cerca de 37.700 visitantes por grupo (alfa 5%, poder 80%), então é preciso agrupar muitos abrigos.
3. Treinar o modelo de doadores com dados reais.
4. Integrar um gateway real e definir regras de patrocínio.
5. Criar versões em inglês e malaio da leitura de texto.
6. Auditar equidade por tipo de animal e porte do protetor antes de qualquer ranking público.

## 7. Elegibilidade

Sistema funcional que aceita informações novas, notebook público que roda de ponta a ponta (só NumPy; o gradient boosting usa scikit-learn se disponível), arrecadação exclusivamente digital, sem extração nem consulta em tempo real ao PetFinder.my e sem APIs pagas nem credenciais.

**Licença:** código sob Apache-2.0 e texto sob CC BY 4.0, conforme as regras da competição, para que o PetFinder.my e abrigos do mundo todo possam reutilizá-lo.
