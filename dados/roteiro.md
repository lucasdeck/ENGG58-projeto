# Roteiro de avaliação: inspeção técnica (Eduardo) + relato de experiência (Lucas)

## Jogo e cenário
- **Validação de candidatos (29/11/2026, preços BR):**

  | Jogo | Steam | PS Store | Situação |
  |---|---|---|---|
  | **Hogwarts Legacy** | Padrão −90% (R$ 24,99) · Ed. Digital Deluxe −90% (R$ 29,99) | Padrão PS5 R$ 299,90 / PS4 R$ 249,90 (sem desconto; selo "Extra" do PS Plus) · Ed. Digital Deluxe −90% (R$ 34,99) · pacote Deluxe + Quadribol −90% (R$ 39,99) | **Escolhido**: mesmos nomes de edição e Deluxe em promoção nas duas |
  | **Red Dead Redemption 2** | Padrão −75% (R$ 74,97) · Ultimate Edition −80% (R$ 99,98) | Padrão R$ 299,90 (sem desconto) · Edição Definitiva −80% (R$ 99,98) | **Reserva**: edições equivalentes, mas com nomes diferentes (Ultimate × Definitiva) |
  | Resident Evil 4 | Padrão −75% · Gold −70% · Remake Trilogy −58% | Padrão R$ 199,50 · Gold R$ 249,50 · Trilogy R$ 339,90 (sem desconto) | Descartado: sem promoção na PS Store |
  | Monster Hunter Wilds | Padrão −25% · Gold −25% | Padrão R$ 199,50 (sem desconto); Gold não aparece na busca | Descartado |
  | Resident Evil Requiem | Padrão −43% · Deluxe R$ 349,00 | Padrão R$ 339,90 · Deluxe R$ 399,90 (sem desconto) | Descartado |

- **Jogo:** Hogwarts Legacy (reserva: Red Dead Redemption 2). As duas lojas têm Edição Padrão e
  Edição Digital Deluxe; a Deluxe está −90% nas duas, e a Padrão só tem desconto na Steam. A PS Store
  ainda separa versões PS4/PS5, mostra o selo do PS Plus Extra e oferece um pacote extra, o que dá
  bastante material para o P5. **Conferir antes de cada sessão se a promoção continua ativa.**
- **Cenário (perfil da Seção 2.4):** "Você soube que Hogwarts Legacy está em promoção. Quer encontrá-lo,
  entender qual edição vale a pena e deixá-lo na lista de desejos ou no carrinho para decidir depois."
- **Fluxo:** P1 Entrada → P2 Busca → P3 Promoções → P4 Detalhes → P5 Edições → P6 Lista/Carrinho. Parar antes do pagamento.
- **Situações de erro provocadas:** buscar com erro de digitação ("hogwats"), buscar algo inexistente,
  adicionar ao carrinho um item que já está lá, remover um item e tentar desfazer.

## Inspeção técnica (Eduardo)
Por loja, em duas passadas:
1. **Passada 1:** executar o fluxo inteiro e anotar o caminho percorrido (número de cliques e telas).
2. **Passada 2 (por tela):** cada tela do escopo comparada às 10 heurísticas, examinando também rótulos,
   textos alternativos, filtros, ordenação e o comportamento de adicionar/remover itens. Cada achado vira
   uma linha em `A-tecnico.csv` com local, tipo de local, heurística, severidade, justificativa e sugestão.
- Steam: sessão autenticada, todos os passos.
- PS Store: P1 a P5 em páginas públicas; P6 a partir das capturas autenticadas.

## Relato de experiência (Lucas)
Para **cada loja**, antes de consultar a inspeção técnica:
1. Fazer o fluxo P1→P6 de forma natural, como se fosse comprar de verdade (cerca de 15 a 20 min).
2. Preencher `A-experiencia.csv` durante a navegação: o que esperava, o que aconteceu, dificuldade (0 a 3),
   sentimento e observações.
3. Registrar capturas das telas, em especial do P6 na PS Store (adicionar à lista, lista, adicionar ao
   carrinho, carrinho, remover, adicionar de novo).

## Consolidação
1. Comparar os achados da inspeção técnica com o relato e unir duplicatas.
2. Novo julgamento de severidade e severidade final por consenso.
3. Registrar a origem de cada problema (T, E ou T+E).
