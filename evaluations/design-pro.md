# Avaliação comparativa da Design Pro

Registre o modelo, a stack, as versões das duas skills e os recursos entregues ao agente. Execute cada brief em sessões isoladas com o mesmo prompt, dados, assets e ferramentas. Troque apenas a instrução da skill. Capture as mesmas larguras (1440 px e 390 px como pontos de partida) e estados. Embaralhe os pares, esconda a versão da skill e use a [rubrica](../design-pro/references/visual-critique.md). Registre a preferência e a razão antes de revelar a versão. Repita a comparação se o resultado for inconclusivo.

## Cenários

### Dashboard operacional

> Implemente uma tela de conciliação Pix para operadores que precisam decidir qual divergência tratar primeiro. Use uma fila com motivo, valor, tempo em aberto e ação de revisão. Inclua busca por ID e um resumo diário. Dados fictícios: PX-1042, valor divergente, R$ 782,90, 2 h; PX-1051, pagamento duplicado, R$ 149,00, 38 min; PX-1037, recebedor não localizado, R$ 2.480,15, 1 dia. Use 3 pendências e R$ 3.412,05 no resumo.

Capture a fila normal e a busca sem resultados. Tarefa: encontrar PX-1042 e abrir a revisão em desktop e mobile.

### Landing page

> Implemente a página de inscrição da Oficina Traço Vivo, um curso presencial de xilogravura para iniciantes. Use os fatos fornecidos: sábado, 9h às 13h; 8 vagas; R$ 180 com materiais; cada participante leva três impressões. Inclua o link principal para a seção de inscrição e mostre o que a pessoa vai produzir. Use os mesmos assets fornecidos às duas versões. Se não houver assets, trabalhe com o conteúdo disponível em ambas.

Capture a primeira dobra e a seção de inscrição. Tarefa: localizar horário, valor e inscrição pelo teclado.

### Formulário com validação

> Implemente o cadastro em duas etapas para a Rede Semente, uma feira de produtores. Colete nome, e-mail, nome da banca e categoria (hortaliças, panificação ou artesanato). Mostre revisão e confirmação local. Preserve os valores ao voltar de etapa e dê instrução para corrigir e-mail inválido e campos obrigatórios.

Capture o erro de e-mail e a revisão. Tarefa: avançar com e-mail inválido, corrigir, voltar da revisão e confirmar sem perder dados.

## Resultado por par

Registre nove notas de 1 a 5 por versão, os pesos e os bloqueios críticos, uma evidência por critério, o resultado do fluxo por teclado, problemas de contraste e a versão preferida. Considere a mudança promissora quando houver ganho visual em mais de um cenário sem regressão funcional ou de acessibilidade. Trate uma execução por caso como piloto. Anote os pontos que precisam de nova rodada.


## Piloto de comportamento da versão 2.0

Em 27/11/2026, executei quatro sessões separadas no Codex CLI 0.171.0 com gpt-6.2-sol. Os briefs eram sintéticos, com invocação explícita da skill instalada e ambiente somente leitura. Conferi as leituras locais registradas no terminal e os resultados textuais.

| Cenário | Comportamento observado | Referências acionadas |
|---|---|---|
| Redesign da fila Pix, com aprovação prévia | Apresentou mesa de conciliação, revisão guiada e linha do tempo com os mesmos dados fictícios. Comparou as três e recomendou a primeira pela leitura simultânea de impacto e urgência. | Direção artística, composição, padrões e psicologia visual. |
| Landing page de xilogravura | Formulou um cartaz de ateliê como direção. Usou suporte, tinta e um filete inspirado na madeira. Preservou os fatos do brief e propôs hierarquia específica para celular. | Direção artística, composição, tipografia, responsividade e acessibilidade. |
| Revisão de UX de cadastro | Priorizou confirmação ambígua e perdas de dados. Propôs preservação de valores, recuperação e verificações, dentro do escopo de revisão. | Psicologia de UX, crítica e microinterações. |
| Correção responsiva de e-commerce | Propôs conter a rolagem na tabela e expor a ação de estoque para toque e teclado, preservando a API e a identidade. | Responsividade, padrões e acessibilidade. |

Validação estrutural local conferiu frontmatter, links relativos, 16 guias roteados, nove pesos com soma de 100% e igualdade por SHA-256 entre fonte e instalação. O validador fornecido pela skill-creator depende do PyYAML, ausente neste ambiente. O piloto avaliou decisões e roteamento em texto. Implementação, renderização, screenshots, pontuação estética comparativa e descoberta automática sem invocação explícita ficaram fora do piloto. O terminal exibiu caracteres mal decodificados em leituras feitas sem parâmetro de encoding. A versão instalada inclui a orientação de leitura explícita em UTF-8 para Windows PowerShell.
