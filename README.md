Ajuste na migração Kanbanize → LambdaTest Test Manager: suporte a Gherkin e Manual Test Steps

1. Contexto do projeto

Tenho um projeto desenvolvido em Python responsável por migrar cenários de teste do Kanbanize para o Test Manager da LambdaTest.

Atualmente, o projeto já realiza corretamente:

- Extração dos cards do Kanbanize.
- Leitura do título e da descrição dos cenários.
- Identificação e migração de cenários escritos em Gherkin.
- Conversão dos cenários Gherkin em conteúdo estruturado no Test Manager.
- Cadastro dos metadados e demais campos já implementados.

Entretanto, identificamos um problema em alguns boards do Kanbanize.

Nem todos os cenários foram documentados em Gherkin. Alguns foram escritos em formato tradicional de passo a passo, utilizando listas numeradas ou tópicos.

Atualmente, esses cenários estão sendo enviados incorretamente como descrição textual, sem serem transformados em Test Steps na LambdaTest.

Precisamos evoluir a lógica de migração para identificar automaticamente o formato de cada cenário e cadastrá-lo utilizando o template correto.

IMPORTANTE: Antes de implementar qualquer alteração, analise toda a arquitetura do projeto, os arquivos Python existentes, os métodos de extração, tratamento, transformação e envio dos dados para a API da LambdaTest. Preserve o funcionamento atual da migração Gherkin.

---

2. Objetivo principal

Implementar uma identificação automática do formato do cenário de teste, utilizando duas possibilidades:

Tipo A — Cenário Gherkin (BDD)

Quando o conteúdo apresentar uma estrutura válida de Gherkin, como:

- Feature:
- Background:
- Scenario:
- Scenario Outline:
- Given / Dado que
- When / Quando
- Then / Então
- And / E
- But / Mas

O sistema deverá:

1. Identificar que o cenário está escrito em Gherkin.
2. Selecionar o template "Behaviour Driven Development" no Test Manager.
3. Preservar integralmente a estrutura Gherkin.
4. Cadastrar o conteúdo na seção "Test Steps", como cenário BDD.
5. Preservar a ordem, as palavras-chave, os textos e as quebras de linha.
6. Não converter o Gherkin em etapas manuais.
7. Manter a descrição do caso de teste separada do conteúdo BDD.

A identificação deve considerar a estrutura do texto, e não apenas a presença isolada de palavras como "Quando" ou "Então".

Exemplo:

Scenario: Redirecionamento ao clicar no banner do carrossel na Home

Given que o usuário está logado no aplicativo
And está na tela principal (Home)
When o carrossel de banners for exibido na tela
And o usuário clicar em um dos banners do carrossel
Then o aplicativo deve redirecionar o usuário para o deeplink externo correspondente ao banner clicado

Resultado esperado:

- O cenário deve aparecer no editor BDD.
- O template deve ser "Behaviour Driven Development".
- O conteúdo deve permanecer estruturado em Gherkin.

Tipo B — Cenário tradicional (Manual Test Steps)

Quando o conteúdo estiver escrito em formato de passo a passo tradicional, sem estrutura Gherkin, o sistema deverá:

1. Identificar o formato como teste manual.
2. Selecionar o template "Manual Test Steps".
3. Identificar os passos numerados ou organizados em tópicos.
4. Transformar cada etapa identificada em um Test Step individual.
5. Preservar a ordem original das etapas.
6. Separar a descrição da ação e o resultado esperado quando essas informações estiverem explicitamente disponíveis.
7. Não inventar resultados esperados quando eles não estiverem presentes na origem.
8. Cadastrar as etapas utilizando a API de Test Steps da LambdaTest.

Exemplo de conteúdo de origem:

Comportamento esperado:

- Gera notificação (alert) e registra no inbox.

Pré-condições:

- App instalado, logado e em segundo plano.
- Mensagem configurada com imagem e deeplink externo.

Passos:

1. Enviar o push via Salesforce Journey Builder.
2. Validar o recebimento da notificação no dispositivo.
3. Abrir o alert e verificar o registro no inbox.
4. Abrir a mensagem para validar o deeplink.

Resultado esperado:

- O alert é exibido com a imagem corretamente.
- A mensagem é registrada no inbox.
- Ao abrir, o link externo é aberto no navegador.

Resultado esperado da migração:

Template: "Manual Test Steps"

Test Steps:

Step Description| Expected Outcome
Enviar o push via Salesforce Journey Builder.| 
Validar o recebimento da notificação no dispositivo.| 
Abrir o alert e verificar o registro no inbox.| A mensagem deve estar registrada no inbox.
Abrir a mensagem para validar o deeplink.| O link externo deve ser aberto no navegador.

Observação: o exemplo ilustra a possibilidade de separar ações e resultados. Não se deve atribuir automaticamente um resultado a uma etapa quando a relação não estiver clara no texto de origem. Nesse caso, preservar os resultados na descrição ou no campo apropriado, sem inventar associações.

---

3. Tratamento da descrição do caso de teste

Outro ajuste importante é melhorar a organização do campo "Description" do Test Manager.

Atualmente, algumas informações são enviadas com quebras de linha inadequadas, prejudicando a leitura.

Precisamos criar uma rotina de tratamento e formatação da descrição antes de enviar os dados à API.

Regras obrigatórias de formatação

Regra 1 — Títulos em negrito

Sempre que identificar um tópico, seção ou complemento, colocar seu título em negrito.

Exemplos:

Link da planilha:
https://drive.google.com/drive/folders/xxxxx

Comportamento esperado:

- Gera notificação (alert) e registra no inbox.

Pré-condições:

- App instalado, logado e em segundo plano.
- Mensagem configurada com imagem e deeplink externo.

Resultado esperado:

- O alert é exibido com a imagem corretamente.

Regra 2 — Links na mesma linha do título

Este é um dos problemas prioritários.

Quando existir um link de documentação, planilha, evidência ou referência, o sistema deverá manter o título e o link na mesma linha.

Formato obrigatório:

Link da planilha: https://drive.google.com/drive/folders/xxxxx

Não permitir:

Link da planilha:

https://drive.google.com/drive/folders/xxxxx

O mesmo padrão deve ser aplicado a qualquer informação complementar que contenha um link.

Exemplos:

- Link da planilha: URL
- Documentação de referência: URL
- Evidências: URL
- Protótipo: URL

O sistema deve identificar URLs de forma confiável, preservar o endereço completo e evitar remover parâmetros ou caracteres válidos.

Regra 3 — Preservação de quebras de linha

- Preservar a separação entre os tópicos.
- Não juntar parágrafos diferentes.
- Não criar quebras de linha desnecessárias entre títulos e seus respectivos conteúdos.
- Preservar listas numeradas e listas com marcadores.
- Remover somente espaços e linhas vazias excedentes.
- Não modificar o conteúdo funcional original.

Regra 4 — Preservação do conteúdo

A descrição original não pode perder informações durante a transformação.

O processo deve preservar:

- Títulos.
- Textos explicativos.
- Links.
- Pré-condições.
- Comportamentos esperados.
- Resultados esperados.
- Complementos.
- Referências externas.

Não eliminar conteúdo apenas porque ele não foi reconhecido como um Test Step.

Atenção à implementação técnica

O Test Manager possui editor de texto rico (Rich Text Editor).

Investigue na documentação oficial e no contrato da API qual formato de conteúdo é aceito para os campos de descrição e etapas.

Verifique se o envio deve utilizar HTML, texto ou outro formato suportado.

Se HTML for aceito, implemente uma conversão segura, utilizando elementos adequados como:

- "<strong>" para negrito.
- "<p>" para parágrafos.
- "<br>" para quebras de linha.
- "<ul>" e "<li>" para listas com marcadores.
- "<ol>" e "<li>" para listas numeradas.
- "<a>" para links clicáveis.

Não assumir que a API aceita HTML sem confirmar isso no schema e, se necessário, em um teste controlado.

---

4. Regras de classificação automática

Criar uma função específica e independente para classificar os cenários.

Sugestão de arquitetura:

"classify_test_case_format(description)"

Retorno esperado:

- "BDD"
- "MANUAL"
- "UNDEFINED"

Critérios:

1. Identificar palavras-chave Gherkin em português e inglês.
2. Verificar se as palavras-chave aparecem em posições estruturais válidas.
3. Identificar a existência de uma sequência lógica de contexto, ação e resultado.
4. Reconhecer listas numeradas como possíveis passos manuais.
5. Reconhecer listas com marcadores quando estiverem dentro da seção "Passos" ou "Passo a passo".
6. Não classificar uma descrição inteira como BDD apenas porque contém uma palavra como "Quando".
7. Considerar cenários com títulos, links, pré-condições e complementos antes dos passos.
8. Não confundir uma lista de pré-condições ou resultados esperados com uma lista de passos.
9. Não descartar conteúdo que não se enquadre em nenhum dos formatos.

Se não for possível identificar o formato com segurança, utilizar um tratamento alternativo que preserve o conteúdo original e registre um aviso no log.

Não realizar conversões destrutivas.

---

5. Integração com a API do LambdaTest Test Manager

Consultar a documentação oficial:

https://swagger-api-support.lambdatest.com/test_management/index.html

Endpoints identificados na documentação:

Test Cases

"POST /api/v1/test-cases"

Criação de casos de teste.

"GET /api/v1/projects/{project_id}/test-cases"

Consulta de casos de teste por projeto.

"GET /api/v2/test-cases/{test_case_id}"

Consulta de um caso de teste.

"PUT /api/v2/test-cases"

Atualização de caso de teste.

Test Steps

"POST /api/v1/test-steps"

Criação de etapas para um caso de teste.

"PUT /api/v1/test-steps/{test_step_id}"

Atualização de uma etapa.

Ajustar a integração conforme os contratos e schemas reais da API.

Não inventar campos, propriedades ou valores de enumeração.

Investigar especificamente:

- Como selecionar o template "Manual Test Steps".
- Como selecionar o template "Behaviour Driven Development".
- Como enviar cenários BDD.
- Como cadastrar etapas manuais.
- Como enviar Step Description e Expected Outcome.
- Como preservar a ordenação dos steps.
- Como informar corretamente o identificador do Test Case.
- Como tratar a criação de múltiplas etapas para o mesmo caso de teste.
- Como consultar o resultado do cadastro.

A implementação deve respeitar os contratos oficiais da API e os requisitos de autenticação já utilizados no projeto.

---

6. Organização recomendada do processamento

Organizar o fluxo da seguinte maneira:

1. Extrair o card do Kanbanize.
2. Obter título, descrição e demais campos.
3. Identificar e separar as seções do conteúdo.
4. Identificar links e referências.
5. Classificar o formato do cenário.
6. Normalizar e formatar a descrição.
7. Criar o caso de teste na LambdaTest.
8. Identificar o ID retornado pela criação.
9. Se for BDD:
   - Utilizar o template BDD.
   - Cadastrar os cenários Gherkin na estrutura correspondente.
10. Se for MANUAL:

- Utilizar o template Manual Test Steps.
- Criar os Test Steps individualmente.
- Preservar a ordem.
- Preencher os resultados esperados quando disponíveis.

11. Consultar o caso criado para validar a migração.
12. Registrar o resultado no log.

A criação do caso de teste deve ocorrer antes do cadastro das etapas, respeitando a dependência do identificador retornado pela API.

---

7. Testes automatizados obrigatórios

Criar testes unitários para validar a nova lógica.

Cobrir pelo menos os seguintes cenários:

Cenário 1 — Gherkin em português

- Given/Dado que.
- When/Quando.
- Then/Então.
- And/E.
- Classificação BDD.

Cenário 2 — Gherkin em inglês

- Given.
- When.
- Then.
- And.
- Classificação BDD.

Cenário 3 — Passo a passo numerado

- Lista de passos numerados.
- Classificação MANUAL.
- Cada passo deve gerar um Test Step.

Cenário 4 — Passo a passo com marcadores

- Lista de etapas com bullet points.
- Classificação MANUAL quando identificada na seção de passos.

Cenário 5 — Descrição com pré-condições

- Preservar as pré-condições na descrição ou no campo apropriado.
- Não transformá-las em etapas.

Cenário 6 — Descrição com links

- Título em negrito.
- Dois-pontos e espaço.
- Link na mesma linha.
- Preservação da URL integral.

Cenário 7 — Descrição com múltiplas seções

- Preservar títulos.
- Preservar parágrafos.
- Preservar listas.
- Preservar quebras de linha.

Cenário 8 — Cenário sem estrutura identificável

- Não perder informações.
- Registrar aviso.
- Utilizar fallback seguro.

Cenário 9 — Migração regressiva

- Garantir que os cenários Gherkin que já funcionavam continuem sendo migrados corretamente.

Cenário 10 — Falha na criação de etapas

- Registrar o erro.
- Preservar o ID do caso de teste já criado.
- Permitir identificar e retomar a migração sem duplicar o caso.

---

8. Requisitos de qualidade da implementação

- Preservar a arquitetura atual do projeto.
- Reutilizar métodos existentes sempre que possível.
- Evitar duplicação de código.
- Separar classificação, parsing, formatação e integração com API.
- Implementar tratamento de exceções.
- Adicionar logs detalhados por caso de teste.
- Não alterar os campos que já são migrados corretamente.
- Não modificar os metadados existentes sem necessidade.
- Garantir compatibilidade com Python 3.13.5.
- Não introduzir dependências desnecessárias.
- Manter o processo de migração rastreável.

A migração deve ser segura para grandes volumes de cenários.

---

9. Resultado esperado da implementação

Ao finalizar, quero que o projeto consiga migrar automaticamente os dois formatos existentes no Kanbanize:

Origem| Template LambdaTest| Destino
Gherkin| Behaviour Driven Development| BDD Scenarios
Passo a passo| Manual Test Steps| Test Steps individuais

Além disso, toda descrição deve ser formatada corretamente, preservando títulos em negrito, links na mesma linha, listas, parágrafos e quebras de linha.

Instrução final ao Copilot

Antes de alterar o código:

1. Faça uma análise completa do projeto.
2. Identifique exatamente onde ocorre a extração e transformação da descrição.
3. Identifique como o projeto atualmente cria os casos de teste e os cenários BDD.
4. Consulte os schemas da API oficial da LambdaTest.
5. Apresente uma proposta objetiva das alterações necessárias.

Depois, implemente as alterações nos arquivos existentes.

Ao terminar, apresente:

- Arquivos modificados.
- Funções criadas ou alteradas.
- Explicação da nova lógica de classificação.
- Mapeamento dos campos enviados para a LambdaTest.
- Testes implementados e resultados.
- Possíveis limitações identificadas na API.

Não reescreva o projeto do zero. O objetivo é evoluir a implementação existente, corrigindo a migração de cenários tradicionais e aprimorando a preservação da formatação, sem quebrar a migração Gherkin que já funciona.
