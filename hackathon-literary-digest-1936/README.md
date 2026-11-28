# O Desastre Preditivo de 1936: Investigação Forense do Erro da *Literary Digest*

Projeto desenvolvido para o **Hackathon / Summit UMC** (Engenharia de Software — 6º período, Turma A).

## Sobre o Projeto
Análise exploratória e diagnóstico estatístico do histórico erro de previsão eleitoral cometido pela revista *Literary Digest* na eleição presidencial dos EUA de 1936, comparando os dados da enquete com os resultados oficiais da Wikipedia para 1932 (ano-âncora) e 1936 (ano-alvo).

### Principais Achados
* **Salto do erro:** Em 1932, a pesquisa apresentou desvio de **-0,66 p.p.** na proporção de votos republicanos; em 1936, o erro saltou para **+19,56 p.p.** (prevendo 57,1% para Landon contra 37,5% reais na base de dois partidos).
* **Erro sistemático:** A enquete superestimou o candidato republicano em todos os 48 estados avaliados.
* **Viés de amostragem (*Frame Bias*):** Cruzando o voto declarado pelos respondentes de 1936 referente à eleição anterior (1932), identificou-se que 52,5% da amostra declarava ter votado em Hoover, contra 40,9% do resultado real nacional — evidenciando um viés de seleção de **+11,6 p.p.** antes mesmo do efeito de não-resposta.

## Estrutura dos Arquivos
* `analise_literary_digest.ipynb`: Notebook completo com extração de dados, limpeza, análise estatística e visualizações.
* `LitDigestFull.xlsx`: Base de dados original utilizada na análise.
* `images/`: Gráficos gerados durante a investigação.

## Tecnologias Utilizadas
* Python 3 (Pandas, NumPy, OpenPyXL, Matplotlib, Scikit-Learn)

## Equipe
* Amanda Barreto Lima
* Ana Paula Santos de Melo
* Gustavo de Araújo Sprangoski
* Rafaella Novaes Ramalho
