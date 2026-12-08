# VETOR · Laboratório Visual de IA

O VETOR estima a taxa de aprovação do 6º ao 9º ano em escolas de Goiás usando indicadores de 2025. Na bancada visual, é possível conectar modelos, executar os protocolos de avaliação e inspecionar as diferenças entre as taxas estimadas e observadas.

Além da análise principal com dados de 2025, o VETOR avalia o desempenho em municípios reservados para teste e usa dados históricos de 2023 e 2024 para testar a estimativa da aprovação de 2025.

Projeto Integrador da disciplina de Inteligência Artificial, curso de Sistemas de Informação da Universidade Estadual de Goiás (UEG), Unidade Universitária de Trindade.

[Ler o relatório final (PDF)](Projeto%20Integrador%20de%20IA%20-%20Educa%C3%A7%C3%A3o.pdf)

![Bancada do VETOR com os cinco modelos conectados à avaliação](prints/fluxo.png)

## Sobre o projeto

Os indicadores de rendimento escolar auxiliam no acompanhamento das instituições de ensino e no planejamento educacional. A taxa de aprovação também constitui um dos componentes utilizados no cálculo do Índice de Desenvolvimento da Educação Básica (IDEB).

O problema investigado neste projeto é:

> Como utilizar características das escolas e indicadores educacionais disponíveis para estimar a taxa de aprovação dos anos finais do Ensino Fundamental?

O VETOR permite investigar esse problema por meio de uma bancada visual, na qual é possível conectar modelos de aprendizado de máquina, executar experimentos, comparar métricas e analisar as diferenças entre as taxas estimadas e observadas.

A proposta não é substituir os indicadores oficiais, calcular o IDEB ou determinar as causas do rendimento escolar, mas investigar a capacidade e as limitações dos modelos como ferramentas de apoio à análise educacional.

## Objetivos

- Investigar a relação entre características escolares e taxas de aprovação.
- Comparar diferentes técnicas de regressão.
- Avaliar a influência dos atributos utilizados nas estimativas.
- Identificar discrepâncias entre valores observados e estimados.
- Investigar a capacidade de generalização geográfica e temporal.
- Disponibilizar um ambiente visual para reprodução dos experimentos.

## Executar no Windows

1. Clone este repositório ou baixe e extraia o ZIP em **Code → Download ZIP**.
2. Com o **Python 3.12 de 64 bits** disponível, abra `iniciar.bat` na pasta do projeto. O inicializador cria a pasta `.venv` e instala as dependências de `requirements.txt`. A instalação inicial precisa de internet. Com as dependências instaladas, a aplicação funciona offline.
3. Abra o endereço exibido no terminal, normalmente [127.0.0.1:8501](http://127.0.0.1:8501), e mantenha o terminal aberto.
4. Clique em **Abrir exemplo**, escolha o protocolo no bloco **Avaliação** e clique em **Executar fluxo**. No bloco **Resultados**, veja o ranking, expanda **Referências estatísticas e partições** ou abra **Diagnóstico por escola**.
5. Para o **cenário B**, escolha **Cenário B · perfil ampliado** em **Preparação**, deixe apenas M2 ligado à avaliação e execute o teste 80/20.

### Explicar uma estimativa na apresentação

No cenário A, abra **Preparação → Comparar registro original e preparado** e busque `52007120` para mostrar as entradas de Mara Rosa. Depois de executar o teste 80/20, abra **Resultados → Estimativa por escola**, procure o mesmo código e selecione **M3**. A tela mostra o intercepto e as contribuições dos cinco campos para a estimativa de **98,79%**, a taxa observada de **100,00%** e o erro de **−1,21 p.p.** Use `52053253` para conferir o caso de Jataí, estimado em **99,13%** ante **81,30%** observados. A busca aceita nome, município e código. Os coeficientes exibidos vêm do treino da divisão que produziu aquela estimativa.

## Experimentos

O **cenário A** usa 850 escolas com a taxa de aprovação dos anos iniciais disponível. Compara regressão linear simples (M1), regressão por perfil (M2), regressão múltipla (M3), árvore de regressão (M4) e Random Forest (M5). O **cenário B** inclui 1.742 escolas e usa M2 com localização e rede de ensino.

| Protocolo | Escolas avaliadas | Menor RMSE entre os modelos fixos |
| --- | ---: | --- |
| A · teste 80/20 | 170 | M3 · 3,221 p.p. |
| A · validação cruzada | 680 | M4 · 3,211 p.p. |
| A · validação aninhada | 850 | M5 · 3,491 p.p. |
| B · teste 80/20 | 349 | M2 · 2,721 p.p. |
| A · municípios fora do treino | 850 | M5 · 3,493 p.p. |
| A · previsão retrospectiva de 2025 | 779 | M1 · 5,079 p.p. |

O relatório recomenda M3 para análise exploratória porque é possível explicar a contribuição de cada entrada. Na validação aninhada, a regra de seleção interna obteve RMSE de 3,941 p.p. No cenário B, a mediana do treino (100%) teve o menor MAE, de 1,408 p.p., e M2 teve o menor RMSE, de 2,721 p.p.

Selecione **Municípios fora do treino** em Avaliação para reproduzir cinco divisões externas com municípios inteiros reservados e quatro divisões internas agrupadas por município. No cenário A, a cobertura é de 850 escolas em 152 municípios.

Selecione **Previsão retrospectiva 2024 → 2025** na base original, com o cenário A. O treino relaciona as entradas de 2023 às taxas finais de 2024 em 790 escolas. O teste estima 2025 com entradas de 2024 em 779 escolas. A taxa final de 2024 de cada escola serve de referência histórica. Esse é um teste retrospectivo com uma transição anual.

## Reproduzir os resultados

Execute na raiz do projeto após instalar as dependências:

```powershell
.\.venv\Scripts\python.exe -X utf8 testes.py
```

Para reexecutar os experimentos e atualizar os CSVs:

```powershell
.\.venv\Scripts\python.exe -X utf8 testes.py --exportar resultados
```

Os roteiros de navegador requerem Node.js, Google Chrome e Playwright. Com o VETOR rodando, execute em outro PowerShell na raiz do projeto:

```powershell
npm.cmd install --no-save --no-package-lock playwright
node resultados/conferir_protocolos.cjs
node resultados/testar_interface.cjs
```

Caso o Streamlit use outra porta, defina `$env:VETOR_PORT` com esse número antes de executar os roteiros. O [registro de testes](testes.txt) documenta as versões, os cenários e os resultados de cada rodada.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| `app.py`, `estilo.css`, `.streamlit/` | Interface Streamlit, editor visual e configuração local |
| `fluxo.py`, `motor.py`, `paineis.py` | Validação das conexões, modelos Orange3, métricas e visualizações |
| [`dados/`](dados/) | Base de Goiás, dicionário de atributos e partições dos experimentos |
| [`resultados/`](resultados/) | Métricas, previsões por escola, seleção interna e testes de navegador |
| [`prints/`](prints/) | Capturas da bancada, das avaliações e dos diagnósticos |
| `testes.py`, `testes.txt` | Suíte Python e evidências de execução |

Os dados foram fornecidos na disciplina a partir das [Taxas de Rendimento Escolar do Inep](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais/taxas-de-rendimento-escolar). A [conferência da origem](resultados/inep.txt) documenta o recorte de Goiás.

`dados/goias_2023.csv` e `dados/goias_2024.csv` são recortes de Goiás da aba ESCOLAS das planilhas oficiais de [2023](https://download.inep.gov.br/informacoes_estatisticas/indicadores_educacionais/2023/tx_rend_escolas_2023.zip) e [2024](https://download.inep.gov.br/informacoes_estatisticas/indicadores_educacionais/2024/tx_rend_escolas_2024.zip), identificados pelo código escolar. Mantêm localização, rede e as taxas de aprovação dos anos iniciais e finais, com campos vazios para taxas ausentes. Os recortes têm 3.462 e 3.497 linhas, respectivamente. A validação temporal vincula os anos pelo código escolar e usa o CSV da disciplina para os alvos de 2025.

**Equipe:** Adail de Oliveira, Diego Abreu, Geanderson Augusto e Shinayder Anjos.

**Professor:** Rafael Viana de Carvalho.
