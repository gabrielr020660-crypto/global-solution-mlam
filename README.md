# Global Solution - MLAM

## Tema
Analise estatistica da evolucao de objetos lancados ao espaco, considerando o contexto da nova economia espacial.

## Objetivo
Transformar uma base real em informacoes uteis para tomada de decisao, usando Python, estatistica descritiva, tabelas de frequencia, graficos e interpretacao dos resultados.

## Base de dados
Base utilizada: **Annual number of objects launched into space**, da Our World in Data, com dados processados a partir da United Nations Office for Outer Space Affairs (UNOOSA).

Link da base CSV:
https://ourworldindata.org/grapher/yearly-number-of-objects-launched-into-outer-space.csv?csvType=full&useColumnShortNames=true&v=1

Justificativa: a base e real, publica e adequada ao tema da Global Solution, pois mostra como os lancamentos espaciais evoluiram ao longo do tempo. Isso permite analisar crescimento do setor espacial, concentracao por pais/entidade e impactos relacionados a sustentabilidade, trafego orbital e infraestrutura tecnologica.

## Estrutura do repositorio
- `src/analise_mlam_gs.py`: codigo Python principal.
- `data/yearly_number_objects_launched_space.csv`: base de dados baixada automaticamente quando o codigo roda.
- `output/`: tabelas, graficos e arquivos de estatistica gerados pelo codigo.
- `docs/relatorio_estatistico_final.pdf`: relatorio final consolidado.
- `entrega.txt`: arquivo para enviar no portal/chat do professor, com nomes, RMs e link do GitHub.

## Como executar
1. Abra o projeto no Google Colab ou VS Code.
2. Instale as bibliotecas, se necessario:
```bash
pip install pandas matplotlib reportlab
```
3. Execute:
```bash
python src/analise_mlam_gs.py
```
4. Confira os arquivos gerados nas pastas `data`, `output` e `docs`.

## O que foi feito
- Selecao e justificativa de uma base real.
- Tabela de frequencia para variavel quantitativa discreta.
- Tabela de frequencia para variavel quantitativa continua.
- Dois graficos estatisticos com variaveis diferentes.
- Duas analises univariadas com media, mediana, moda, maximo, minimo, amplitude, variancia, desvio padrao e quartis.
- Relatorio tecnico final em PDF.

## Integrantes
Gustavo Guedes — RM 569779
Lucas Angelo — RM 569530
Gabriel Rodrigues – RM 569322
