# Sprint 11 – Análise de Funil e Teste A/A/B do Aplicativo de Produtos Alimentícios

## Descrição do Projeto

Neste projeto, meu objetivo foi analisar o comportamento dos usuários no aplicativo de uma startup que vende produtos alimentícios. Eu precisava entender o **funil de vendas**, identificar onde os usuários perdem interesse e avaliar a eficácia de um **teste A/A/B** relacionado à alteração da fonte do aplicativo.

O foco principal do projeto foi:

- Estudar o funil de vendas e descobrir quantos usuários chegam até a etapa de compra.  
- Identificar em quais etapas os usuários ficam retidos.  
- Analisar os resultados do teste A/A/B para determinar se a nova fonte melhora ou prejudica a experiência do usuário.  
- Garantir que os grupos de controle (dois grupos A) sejam consistentes para validar a precisão do teste.

---

## Dados Utilizados

Arquivo principal: `/datasets/logs_exp_us.csv`

- **EventName** — nome do evento registrado no aplicativo.  
- **DeviceIDHash** — identificador único do usuário.  
- **EventTimestamp** — data e hora do evento.  
- **ExpId** — número do experimento (246 e 247 são grupos de controle, 248 é o grupo de teste com fontes novas).

---

## Passos do Projeto

### Passo 1: Carregar e Explorar os Dados
- Li o arquivo e explorei a informação geral.  
- Verifiquei tipos de dados e valores ausentes.  
- Adicionei colunas separadas para data e hora.

### Passo 2: Preparar os Dados
- Renomeei as colunas para facilitar a análise.  
- Corrigi tipos de dados e valores ausentes.  
- Certifiquei-me de que todos os usuários estavam incluídos nos três grupos experimentais.

### Passo 3: Estudar os Dados
- Quantifiquei o número total de eventos e usuários.  
- Calculei a média de eventos por usuário.  
- Verifiquei o período de tempo dos dados e ajustei a análise para considerar apenas períodos completos, eliminando dados incompletos.  
- Assegurei que não perdi muitos usuários ao filtrar os dados antigos.

### Passo 4: Analisar o Funil de Eventos
- Classifiquei os eventos por frequência de ocorrência.  
- Calculei o número de usuários que executaram cada evento pelo menos uma vez.  
- Estimei a sequência provável das ações no funil.  
- Calculei a proporção de usuários que passam de uma etapa para a próxima.  
- Identifiquei em qual fase ocorre a maior perda de usuários.  
- Determinei a parcela de usuários que completam o caminho inteiro até a compra.

### Passo 5: Analisar o Experimento A/A/B
- Verifiquei a quantidade de usuários em cada grupo.  
- Comparei os dois grupos de controle (246 e 247) para confirmar que não há diferenças estatisticamente significativas.  
- Selecionei os eventos mais populares e calculei a proporção de usuários que os realizaram em cada grupo.  
- Comparei os resultados do grupo de teste (248) com os grupos de controle.  
- Analisei a significância estatística das diferenças observadas.  
- Ajustei o nível de significância conforme necessário e revisei minhas conclusões.

---

## Ferramentas e Formato
- Todo o projeto foi desenvolvido em **notebook Jupyter**.  
- O código está em células de código (`code`) e as explicações estão em células de texto (`markdown`).  
- Organizei o notebook com títulos, seções e comentários detalhados em cada etapa da análise.

---

## Critérios de Avaliação
Meu projeto foi avaliado com base em:

- Preparação e limpeza dos dados.  
- Estudo detalhado do funil de eventos.  
- Análise estatística adequada para grupos de controle e teste.  
- Interpretação dos resultados do teste A/A/B.  
- Escolha do nível de significância e número de testes realizados.  
- Clareza e organização do notebook.  
- Comentários detalhados em cada passo do projeto.  
- Conclusões fundamentadas e acionáveis para melhorar o aplicativo.
