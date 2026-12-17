# Desafio 03: O Mistério do Festival Ilha do Som

## 1. Squad
- **Juan Leite** — Ciência de Dados
- **Beatriz Leite** — Ciência de Dados
- **Gabriel Marinho** — Ciência de Dados
- **Evelly Sales** — Ciência de Dados
- **Leandra Sofia** — Ciência de Dados
- **Lara Sousa** — Automação

## 2. Ferramenta usada
Python (Pandas, Matplotlib e Seaborn) no Google Colab, integrado ao Google Sheets, além de automação no Make para coleta de relatos e disparo de e-mail executivo.

## 3. Link da planilha do squad
https://docs.google.com/spreadsheets/d/11KJeGe1uOgLHFT_RhAr2j2sCfdgHamqOPK-PAmX7Yy4/edit?usp=sharing

## 4. Como fizemos
- **Tratamento de vendas:** Leitura da base original, remoção de linhas duplicadas, padronização dos 4 setores e das 4 faixas horárias, e conversão de `valor_vendido` para formato numérico (`valor_numero`).
- **Preparação dos relatos:** Leitura da base de relatos coletados pela Automação, remoção de colunas duplicadas, padronização de nomes (`ID` → `id_relato`, `Categoria` → `tag`), extração de `hora` e `faixa_horaria` a partir de `data_hora`, e filtro para os 4 pontos de venda e tags de problema (`Fila`, `Estoque` e `Pagamento`).
- **Cruzamento e mapas:** Agrupamento de vendas e relatos por setor e faixa horária (14/11 e 15/11), cálculo da variação percentual em relação à faixa anterior e geração dos mapas de calor.

## 5. Mapas de calor
![Mapa de vendas](imagens/mapa_vendas.png)
![Mapa de relatos](imagens/mapa_relatos.png)

## 6. Respostas às 3 perguntas
1. **Horário e setor com mais reclamação no geral:** `Praça de Alimentação, 20h - 22h (10 relatos)`
2. **Principal motivo por local:**
   - Bar Central: Fila (5 relatos)
   - Bar Lagoa: Pagamento (3 relatos)
   - Bar Palco Principal: Pagamento (4 relatos)
   - Praça de Alimentação: Estoque (5 relatos)
3. **Ponto crítico (reclamação + queda de vendas):** `Praça de Alimentação em 20h - 22h: 10 relatos (principal motivo: Estoque) e queda de -19% nas vendas.`

## 7. Resumo (Contrato de Saída — aba `Resumo`, A2:E2)
- **ponto_critico:** Praça de Alimentação, 20h - 22h
- **principal_motivo:** Estoque
- **qtd_relatos_ponto_critico:** 10
- **variacao_vendas:** -19%
- **recomendacoes:**
  1) Reforçar o estoque e criar um ponto de reposição rápida na Praça de Alimentação antes do pico das 20h - 22h.
  2) Aumentar o número de atendentes/caixas no Bar Central para reduzir as filas nos horários de maior movimento.
  3) Disponibilizar maquininhas extras com conexão de backup (4G/5G) nos Bares Lagoa e Palco Principal para evitar falhas de pagamento.

## 8. Recomendações para a diretoria
1. Reforçar o estoque e criar um ponto de reposição rápida na Praça de Alimentação antes do pico das 20h - 22h.
2. Aumentar o número de atendentes/caixas no Bar Central para reduzir as filas nos horários de maior movimento.
3. Disponibilizar maquininhas extras com conexão de backup (4G/5G) nos Bares Lagoa e Palco Principal para evitar falhas de pagamento.
