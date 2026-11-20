# Desenvolvimento de subprojeto Python — ETL Markdown para LambdaTest Test Manager

## 1. Objetivo

Analise integralmente o projeto Python atual e desenvolva um NOVO SUBPROJETO, independente e autocontido, dentro de uma nova pasta na raiz do projeto original.

O objetivo é criar uma ferramenta de ETL responsável por ler arquivos Markdown (`.md`) contendo cenários de testes, interpretar sua estrutura, normalizar os dados e realizar a carga no LambdaTest Test Manager.

O projeto atual já possui uma implementação funcional de ETL que integra com o LambdaTest Test Manager. Utilize essa implementação exclusivamente como referência técnica para compreender e reproduzir os padrões de integração, autenticação, estrutura de dados, criação de cenários, steps, campos personalizados e demais regras necessárias.

**IMPORTANTE: NÃO MODIFIQUE A IMPLEMENTAÇÃO EXISTENTE.**

O novo projeto deverá ser desenvolvido integralmente dentro de uma nova pasta e não poderá possuir dependências de código, módulos ou arquivos externos do projeto original.

A intenção é que, futuramente, essa nova pasta possa ser extraída e copiada para outro repositório, funcionando normalmente de maneira independente.

## 2. Análise obrigatória do projeto original

Antes de implementar qualquer código:

1. Analise a estrutura completa do projeto original.
2. Identifique como funciona o ETL atual.
3. Localize e analise os mecanismos de autenticação e comunicação com a API do LambdaTest.
4. Identifique como são criados os projetos, pastas, cenários e steps.
5. Identifique como são tratados os campos personalizados, tags e demais metadados.
6. Identifique como são tratados os erros, logs, evidências e relatórios de execução.
7. Analise as dependências e versões utilizadas.
8. Identifique os padrões de nomenclatura, organização e qualidade de código.

Utilize essas informações para reproduzir os comportamentos necessários dentro do novo subprojeto.

Não faça importações de módulos do projeto original.

Não utilize caminhos relativos que dependam da raiz do projeto pai.

Não reutilize arquivos de configuração externos ao novo subprojeto.

Tudo que for necessário para executar a nova ferramenta deverá existir dentro da nova pasta.

## 3. Criação do novo projeto

Crie uma nova pasta na raiz do projeto original com o nome:

`etl-markdown-lambdatest`

**Não estabeleça previamente uma arquitetura ou estrutura obrigatória de diretórios.**

Analise a arquitetura, a organização dos módulos e os padrões utilizados no projeto original e utilize-os como referência para definir a estrutura interna do novo projeto.

A estrutura poderá ser semelhante à existente, desde que as adaptações necessárias sejam realizadas para atender ao novo fluxo de ingestão de arquivos Markdown.

O mais importante é garantir que:

- O novo projeto tenha todos os seus próprios arquivos.
- Todas as dependências estejam declaradas e sejam independentes.
- Todas as configurações necessárias estejam dentro da nova pasta.
- Os módulos e serviços necessários sejam recriados.
- Nenhum código dependa da execução ou importação do projeto original.
- O projeto possa ser extraído e executado em outro repositório.

Tenha liberdade para definir a melhor organização interna, mantendo simplicidade, modularidade e facilidade de manutenção.

## 4. Origem dos dados — arquivos Markdown

Diferentemente do ETL original, a nova ferramenta NÃO deverá consultar a API do Kanbanize para obter os cenários.

A origem dos dados será exclusivamente uma pasta local contendo arquivos Markdown.

Crie dentro do novo projeto uma pasta destinada ao recebimento dos arquivos `.md`.

Essa pasta será o diretório de entrada da ferramenta.

Todos os arquivos Markdown existentes nesse diretório deverão ser identificados e processados automaticamente.

Requisitos:

- Identificar todos os arquivos Markdown disponíveis.
- Permitir o processamento de múltiplos arquivos na mesma execução.
- Não depender de nomes específicos dos arquivos.
- Ler o conteúdo integral dos arquivos.
- Identificar todos os cenários presentes em cada arquivo.
- Processar os cenários individualmente.
- Preservar a ordem original dos cenários.
- Ignorar arquivos que não sejam Markdown.
- Informar arquivos vazios ou com estrutura inválida.
- Não interromper todo o processamento quando um cenário apresentar erro isolado.

## 5. Arquivos de referência e regras de interpretação dos cenários

Esta etapa é fundamental para o funcionamento correto do projeto.

Durante a implementação, serão fornecidos dois materiais de referência:

**ANEXO 1 — Arquivo Markdown original**

Será anexado um arquivo Markdown completo, exatamente no formato em que os cenários de testes são atualmente gerados por inteligência artificial.

Esse arquivo representa a estrutura real de entrada que a ferramenta deverá interpretar.

Ele poderá conter diversos cenários sequenciais, descrições detalhadas, pré-condições, dados de teste, steps, ações, resultados esperados e outras informações.

O arquivo deverá ser analisado integralmente para compreender sua estrutura, organização e os padrões utilizados na geração dos cenários.

**ANEXO 2 — Template de extração dos cenários**

Será fornecido um template contendo as regras e o formato exato das informações que deverão ser identificadas, extraídas e transformadas em cenários de testes para o LambdaTest Test Manager.

Esse template representa o padrão de interpretação e mapeamento dos dados.

Ele deverá ser tratado como a especificação funcional do parser.

O template indicará:

- Quais informações devem ser extraídas do Markdown.
- Como identificar o início e o término de cada cenário.
- Como identificar o título de cada cenário.
- Quais informações devem compor a descrição.
- Como identificar e separar os steps.
- Como identificar as ações de cada step.
- Como identificar os resultados esperados.
- Como tratar pré-condições e dados de teste.
- Quais informações devem ser descartadas.
- Quais informações devem ser combinadas.
- Como organizar o conteúdo no formato esperado pelo LambdaTest Test Manager.

**REGRA FUNDAMENTAL: O PARSER DEVERÁ SEGUIR O TEMPLATE DE EXTRAÇÃO FORNECIDO, E NÃO CRIAR UM PADRÃO PRÓPRIO DE INTERPRETAÇÃO.**

Utilize o Markdown completo para compreender a origem e o template para definir exatamente o que deverá ser extraído.

Não presuma que cada arquivo Markdown representa apenas um cenário.

Um único documento poderá conter vários cenários, por exemplo:

- Cenário 1.
- Cenário 2.
- Cenário 3.
- Cenário 4.
- Cenário 5.

Cada cenário deverá ser identificado e processado individualmente, respeitando a sequência original.

Não faça divisões baseadas exclusivamente em quantidade de linhas ou separadores genéricos.

Utilize os marcadores e padrões reais encontrados no arquivo de referência.

Não descarte informações relevantes silenciosamente.

Caso exista alguma inconsistência entre o arquivo Markdown e o template, sinalize a situação antes de implementar uma regra arbitrária.

## 6. Interpretação e transformação dos dados

Implemente um parser responsável por transformar o conteúdo Markdown em uma estrutura intermediária padronizada.

Essa estrutura deverá representar os cenários de forma compatível com o formato de cadastro do LambdaTest Test Manager.

Cada cenário deverá possuir os campos identificados no template de extração.

Os steps deverão ser individualizados, respeitando:

- Ordem original.
- Descrição da ação.
- Resultado esperado.
- Estrutura exigida pela API do LambdaTest.

Garanta que a interpretação seja consistente entre diferentes arquivos Markdown.

Evite acoplamento entre o parser e o cliente da API. A interpretação dos arquivos deverá ser independente da integração com o LambdaTest.

Implemente validações para identificar cenários incompletos, campos obrigatórios ausentes e estruturas inesperadas.

## 7. Destino e integração com LambdaTest

O destino da carga continuará sendo o LambdaTest Test Manager.

Analise a implementação existente para reproduzir os comportamentos de integração já homologados.

Recrie dentro do novo projeto:

- Cliente de API.
- Autenticação.
- Configuração de endpoints.
- Headers necessários.
- Tratamento de respostas HTTP.
- Tratamento de erros.
- Criação de cenários.
- Criação e associação dos steps.
- Associação dos cenários à pasta informada.
- Preenchimento de campos personalizados.
- Aplicação de tags.
- Logs e evidências.

Não invente endpoints, payloads ou estruturas de requisição.

Utilize a documentação, os exemplos e a implementação funcional existentes como referência.

A integração deverá ser completamente independente do projeto original.

## 8. Variáveis de ambiente

Todas as configurações variáveis deverão ser centralizadas no `.env`.

Utilize o `.env.example` para documentar todas as variáveis necessárias, sem expor credenciais reais.

Considere inicialmente:

```env
# LambdaTest Authentication
LAMBDATEST_USERNAME=
LAMBDATEST_ACCESS_KEY=
LAMBDATEST_BASE_URL=

# Destination
LAMBDATEST_PROJECT_ID=
LAMBDATEST_FOLDER_ID=

# Custom Fields
CUSTOM_FIELD_TEST_TYPE_ID=
CUSTOM_FIELD_TEST_TYPE_VALUE=Functional

CUSTOM_FIELD_AUTOMATION_STATUS_ID=
CUSTOM_FIELD_AUTOMATION_STATUS_VALUE=Not Automated

CUSTOM_FIELD_BU_ID=
CUSTOM_FIELD_BU_VALUE=Carrefour

# Tags
DEFAULT_TAGS=

# Execution
DRY_RUN=true
LOG_LEVEL=INFO
```

Os nomes e formatos definitivos deverão respeitar os contratos da API e os padrões identificados no projeto original.

IMPORTANTE:

- Os IDs de projeto e pasta serão informados pelo usuário.
- Os campos personalizados deverão ser configuráveis.
- Os IDs dos campos personalizados não poderão ficar hardcoded.
- Os valores padrão poderão ser alterados pelo `.env`.
- O valor Carrefour para BU será inicial, mas configurável.
- Não invente IDs ou valores de campos personalizados.
- Caso existam outros campos obrigatórios na implementação atual, identifique-os e inclua-os na configuração.

## 9. Padronização dos cenários

Todos os cenários carregados deverão seguir inicialmente estas regras:

| Campo | Valor inicial |
|---|---|
| Tipo de teste | Functional |
| Status de automação | Not Automated |
| BU | Carrefour |
| Origem | Markdown |
| Tags | Conforme padrão do projeto original |

Reproduza as regras de normalização de tags já utilizadas no ETL existente.

Mantenha a padronização dos campos personalizados e a compatibilidade com o LambdaTest Test Manager.

Não implemente automação de testes neste projeto. O objetivo é cadastrar cenários de testes manuais.

## 10. Processamento e execução

O fluxo de execução deverá seguir esta sequência:

1. Inicializar o projeto.
2. Carregar e validar as variáveis de ambiente.
3. Validar a conexão com o LambdaTest.
4. Obter os parâmetros de projeto e pasta.
5. Identificar todos os arquivos `.md` na pasta de entrada.
6. Ler os arquivos.
7. Interpretar e separar os cenários conforme o template fornecido.
8. Validar a estrutura de cada cenário.
9. Normalizar os dados.
10. Aplicar campos personalizados e tags.
11. Preparar os payloads.
12. Realizar a carga no LambdaTest.
13. Registrar os resultados de cada cenário.
14. Gerar relatório consolidado.
15. Finalizar a execução apresentando um resumo.

O processamento deverá ser individualizado por cenário, permitindo identificar quais foram carregados com sucesso e quais apresentaram falhas.

Implemente um modo `DRY_RUN` para permitir validar a leitura, interpretação e montagem dos payloads sem realizar a carga efetiva.

## 11. Logs, evidências e relatórios

O projeto deverá possuir mecanismos próprios de observabilidade.

Registre:

- Data e horário da execução.
- Arquivos processados.
- Quantidade de cenários identificados.
- Quantidade de cenários válidos.
- Quantidade de cenários inválidos.
- Quantidade de cenários carregados.
- Quantidade de falhas.
- Mensagens de erro.
- Identificadores retornados pelo LambdaTest, quando disponíveis.

Gere evidências em arquivos dentro de uma pasta própria do projeto.

O relatório deverá permitir identificar individualmente cada cenário processado.

Não registre credenciais ou informações sensíveis nos logs.

## 12. Dependências e ambiente

O projeto deverá possuir ambiente Python próprio e independente.

Requisitos:

- Criar `requirements.txt` com todas as dependências necessárias.
- Utilizar versões compatíveis identificadas na análise.
- Não depender do ambiente virtual do projeto original.
- Não depender do `requirements.txt` do projeto original.
- Criar instruções de instalação e execução próprias.
- Utilizar variáveis de ambiente para configurações.
- Incluir `.gitignore` adequado.
- Garantir compatibilidade com Python 3.13.5.

O projeto deverá funcionar após ser copiado para outro diretório ou repositório, desde que suas dependências sejam instaladas e o `.env` seja configurado.

## 13. Testes

Implemente testes unitários para validar:

- Identificação de múltiplos arquivos Markdown.
- Leitura dos arquivos.
- Separação de múltiplos cenários em um mesmo documento.
- Identificação dos títulos.
- Extração das informações previstas no template.
- Extração dos steps.
- Preservação da ordem dos steps.
- Tratamento de cenários incompletos.
- Normalização dos campos.
- Padronização de tags.
- Montagem dos payloads.

Utilize mocks para os testes de integração com a API.

Não execute cargas reais durante os testes unitários.

Utilize o arquivo Markdown anexado como fixture de referência e crie testes que validem a extração esperada conforme o template fornecido.

## 14. Regras e restrições obrigatórias

- Não modificar arquivos do projeto original.
- Não refatorar o ETL existente.
- Não importar módulos do projeto pai.
- Não utilizar configurações externas ao novo projeto.
- Não deixar funcionalidades essenciais como TODO.
- Não criar apenas uma estrutura vazia de pastas.
- Não utilizar dados fictícios para simular uma integração funcional.
- Não inventar contratos de API.
- Não eliminar informações dos cenários sem justificativa.
- Não deixar dependências ou configurações implícitas.
- Não implementar funcionalidades que não fazem parte do objetivo.
- Não impor uma arquitetura interna diferente sem necessidade: utilize os padrões do projeto original como referência.
- Não assumir que os cenários terão apenas um step ou que cada arquivo terá apenas um cenário.

## 15. Critérios de aceite

O desenvolvimento somente deverá ser considerado concluído quando:

1. O novo subprojeto estiver criado e organizado.
2. Todas as dependências estiverem declaradas.
3. O `.env.example` estiver documentado.
4. O README estiver completo.
5. Os arquivos Markdown forem identificados automaticamente.
6. Vários cenários dentro do mesmo arquivo forem interpretados corretamente.
7. A extração respeitar fielmente o template fornecido.
8. A estrutura dos cenários for compatível com o LambdaTest Test Manager.
9. Os campos personalizados forem configuráveis.
10. As tags seguirem a padronização existente.
11. A carga funcionar utilizando Project ID e Folder ID.
12. Os logs e relatórios forem gerados.
13. Os testes unitários forem executados com sucesso.
14. O modo DRY_RUN funcionar.
15. O projeto puder ser executado sem qualquer dependência do projeto original.

## 16. Entrega final

Implemente efetivamente o projeto.

Não se limite a apresentar um plano ou sugerir códigos.

Crie todos os arquivos, implemente os módulos, instale e valide as dependências quando possível, execute os testes e corrija os problemas encontrados.

Antes de finalizar:

- Verifique se existe alguma importação externa à nova pasta.
- Verifique se os caminhos utilizados são independentes.
- Verifique se todas as configurações necessárias estão documentadas.
- Verifique se o projeto pode ser extraído do repositório original.
- Valide a interpretação do Markdown anexado utilizando o template fornecido.
- Apresente um exemplo do resultado da extração de um cenário.
- Apresente um resumo da implementação.
- Informe os comandos para instalação e execução.
- Informe eventuais limitações que dependam de credenciais, permissões ou acesso à API.

**PRIORIDADE MÁXIMA: entregar um subprojeto Python funcional, independente e pronto para ser extraído do repositório original, utilizando a integração existente com o LambdaTest apenas como referência técnica.**
