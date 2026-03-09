# DESAFIO-QA-BEEDOO-2026


O desafio proposto para a vaga de Analista de Qualidade de Software Júnior na Beedoo consiste na análise de uma aplicação de cadastro e listagem de cursos, com o objetivo de avaliar a capacidade de investigação, criação de cenários de teste e identificação de possíveis falhas no sistema.

Durante a execução do desafio foram realizadas as seguintes atividades:

1. Análise do fluxo e comportamento da aplicação
2. Identificação dos principais pontos críticos do sistema
3. Criação de cenários e casos de teste para o módulo de cursos
4. Execução dos testes definidos
5. Identificação de possíveis defeitos e oportunidades de melhoria
6. Registro e documentação dos bugs encontrados


## Análise inicial da aplicação:
   A aplicação analisada permite o cadastro e a visualização de cursos em uma plataforma educacional. Durante a análise foi possível identificar que o sistema permite registrar cursos em modalidades online ou presencial, contendo informações como título, descrição, data de início, data de término, número de vagas e imagem de capa.   
Após o cadastro, os cursos são exibidos em uma listagem, permitindo ao usuário visualizar os registros criados.

## Decisões tomadas para criação dos testes:
    As decisões para criação dos cenários de teste foram baseadas em possíveis situações de uso real da aplicação. Foram considerados tanto fluxos positivos, onde o usuário realiza o cadastro corretamente, quanto fluxos negativos, nos quais podem ocorrer erros de preenchimento, ausência de dados obrigatórios ou inserção de informações inválidas.
Também foram considerados cenários que poderiam comprometer a integridade dos dados, como inconsistência entre datas, valores inválidos para número de vagas e possíveis falhas de validação no formulário.


## Explicação do raciocínio durante a análise
    Durante a análise da aplicação, os testes foram pensados com o objetivo de simular diferentes comportamentos de usuários dentro do sistema.
Além dos cenários ideais de uso, também foram exploradas situações em que o usuário poderia inserir dados incorretos ou incompletos. Essa abordagem permite identificar possíveis falhas de validação e verificar se o sistema possui mecanismos adequados para impedir registros inválidos.
Dessa forma, os casos de teste elaborados buscam refletir situações reais de uso da aplicação, contribuindo para uma análise mais completa do comportamento do sistema.


## Casos de teste

Os casos de teste elaborados durante o desafio podem ser acessados na planilha abaixo:

[Planilha de Casos de Teste - Google Sheets](https://docs.google.com/spreadsheets/d/1Pt5r9DOZuWqHMsm_iVjCGvLNBU_LBB2CFmm_OuvzHsk/edit?usp=sharing)

[Evidência de testes - Google Drive](https://drive.google.com/drive/folders/193gf3P70mkxQgmNCRPUSdsJ1BGMmPxPo?usp=sharing)


## Conclusão

Durante a execução dos testes foram identificadas algumas falhas relacionadas principalmente à ausência de validações no formulário de cadastro de cursos, como campos obrigatórios não verificados, inconsistência de datas e aceitação de valores inválidos.

Esses comportamentos indicam oportunidades de melhoria no processo de validação de dados da aplicação, contribuindo para aumentar a confiabilidade e integridade das informações cadastradas no sistema.
