# Avaliação heurística comparativa: PlayStation Store × Steam

Trabalho final da disciplina **ENGG58 – Interface Homem-Máquina** (Engenharia da Computação, Escola
Politécnica da UFBA).

- **Autores:** Lucas dos Santos Lima e Eduardo Lazarini Fontana
- **Professor:** Jes Cerqueira
- **Livro-base:** BARBOSA, S. D. J.; SILVA, B. S. *Interação Humano-Computador*. Rio de Janeiro: Elsevier, 2010.

O relatório final está em [`relatorio/main.pdf`](relatorio/main.pdf) e a proposta aprovada, em
[`proposta/proposta-trabalho-final.pdf`](proposta/proposta-trabalho-final.pdf).

## Sobre o projeto

O trabalho usa a **avaliação heurística** (Nielsen) como instrumento de **análise competitiva** entre
as versões *web* da PlayStation Store e da Steam. O planejamento seguiu o *framework* **DECIDE**, e o
procedimento, a Seção 10.1.1 de Barbosa e Silva (2010).

**Tarefa avaliada.** Encontrar um jogo em promoção (*Hogwarts Legacy*), entender a diferença entre as
edições e adicioná-lo à lista de desejos e ao carrinho, parando antes do pagamento. O fluxo foi
dividido em seis passos: P1 Entrada, P2 Busca, P3 Promoções, P4 Detalhes, P5 Edições e P6 Lista e
carrinho. As sessões foram realizadas em 29/11/2026.

**Como a avaliação foi feita.** Cada autor conduziu uma fonte, sem acesso aos registros do outro:

| Fonte | Responsável | O que registra |
|---|---|---|
| Inspeção técnica | Eduardo Lazarini Fontana | Exame tela por tela frente às 10 heurísticas: rótulos, terminologia, consistência, *feedback*, prevenção de erros, filtros e ordenação |
| Relato de experiência de uso | Lucas dos Santos Lima | Execução da tarefa nas duas lojas, com expectativa, resultado, dificuldade (0 a 3) e sentimento em cada passo |

As duas fontes foram consolidadas por consenso em uma única lista. Cada problema traz heurísticas
violadas, local, severidade (escala de 0 a 4 de Nielsen), justificativa, sugestão e origem: inspeção
técnica (T), relato (E) ou ambas (T+E).

**Principais resultados.**

- 23 problemas: **10 na Steam** (severidade média 1,90) e **13 na PlayStation Store** (média 2,15).
- A Steam concentra problemas de excesso de informação e de acesso às promoções.
- A PlayStation Store concentra problemas de consistência, terminologia e retorno das ações no carrinho.
- Cada loja resolve bem o que a outra resolve mal: a Steam confirma com clareza as ações de lista e
  carrinho, e a PlayStation Store informa melhor a validade e o histórico de preço das promoções.
- O relatório traz uma matriz comparativa por passo e recomendações de reprojeto baseadas nas
  soluções da concorrente.

## Estrutura do repositório

```
proposta/
  proposta-trabalho-final.pdf     proposta do trabalho apresentada ao professor
relatorio/
  main.tex                        documento principal (abnTeX2): capa, folha de rosto, listas e ordem dos capítulos
  main.pdf                        relatório compilado a partir desta versão dos .tex
  referencias.bib                 referências bibliográficas (ABNT, via abntex2cite)
  secoes/
    00-resumo.tex                 resumo e palavras-chave
    01-introducao.tex             contexto, objetivo e organização do relatório
    02-objetivos-escopo.tex       objetivos, perguntas Q1–Q3, perfil de usuário, passos, jogo e ambiente
    03-metodo.tex                 heurísticas, escala de severidade, avaliadores, DECIDE e procedimento
    04-problemas.tex              visão geral, quadros de problemas por loja e consolidação
    05-matriz-comparativa.tex     matriz comparativa por passo e aspectos transversais
    06-recomendacoes.tex          recomendações de reprojeto e soluções transferíveis
    07-consideracoes-finais.tex   respostas às perguntas da avaliação e limitações
    A-fichas-individuais.tex      apêndice com os registros de cada avaliador
    tabelas/                      tabelas, gráfico e quadros de problemas montados a partir dos dados
  figuras/
    steam/, psstore/              capturas de tela anotadas usadas no relatório
dados/
  roteiro.md                      jogo, cenário, fluxo e procedimento das sessões
  A-experiencia.csv               relato de experiência de uso (Lucas)
  A-tecnico.csv                   achados da inspeção técnica (Eduardo)
  A-unificada.csv                 lista consolidada dos 23 problemas (origem T, E ou T+E)
  capturas/                       capturas de tela originais das sessões
  capturas-navegador/             capturas complementares da Steam (ordenação e carrinho)
```

Os dados de cartão que aparecem na tela do carrinho da PlayStation Store foram borrados, tanto na
captura original quanto na figura do relatório.

## Compilação

O relatório usa a classe [abnTeX2](https://www.abntex.net.br/) e segue as normas ABNT para relatório
técnico (NBR 10719, 14724, 6024, 6027, 6028, 10520 e 6023). Com uma distribuição TeX Live completa:

```bash
cd relatorio
latexmk -pdf main.tex
```
