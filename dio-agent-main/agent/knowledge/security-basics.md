# Fundamentos de cibersegurança

Este material apresenta conceitos básicos para entender riscos de segurança em software. Ele complementa a skill [`vulnerability-analysis`](../../skills/vulnerability-analysis/SKILL.md), usada para analisar código, configurações e dependências de forma defensiva.

## Vulnerabilidade, ameaça e risco

Esses termos estão relacionados, mas significam coisas diferentes:

- **Vulnerabilidade** é uma fraqueza que pode ser aproveitada para causar um problema. Pode estar no código, em uma configuração ou em um processo.
- **Ameaça** é algo capaz de causar dano, como uma pessoa mal-intencionada, um programa malicioso ou até uma falha acidental.
- **Risco** é a possibilidade de uma ameaça aproveitar uma vulnerabilidade e causar impacto. Para estimá-lo, consideramos principalmente a probabilidade de isso acontecer e o tamanho do dano possível.

Uma vulnerabilidade não significa automaticamente que um incidente ocorrerá. O contexto, a exposição do sistema e as proteções existentes também importam.

## Tríade CIA

A tríade CIA reúne três objetivos importantes da segurança da informação. CIA vem dos nomes em inglês, mas os conceitos são:

- **Confidencialidade:** somente pessoas autorizadas podem acessar a informação. Exemplo: proteger dados pessoais para que não sejam vistos por quem não deveria.
- **Integridade:** a informação deve permanecer correta e só pode ser alterada por quem tem permissão. Exemplo: impedir mudanças indevidas no saldo de uma conta.
- **Disponibilidade:** sistemas e informações devem estar acessíveis quando forem necessários. Exemplo: manter um serviço funcionando para seus usuários.

Uma falha pode afetar um ou mais desses objetivos.

## Exemplos de vulnerabilidades comuns

- **SQL Injection:** pode acontecer quando um programa monta uma consulta ao banco de dados juntando diretamente texto digitado pela pessoa usuária. A entrada pode acabar sendo interpretada como parte da consulta. Use consultas parametrizadas, que mantêm os dados separados da instrução, e limite as permissões da conta usada pelo aplicativo.
- **Controle de acesso incorreto:** ocorre quando o sistema não verifica corretamente se a pessoa pode consultar ou alterar um recurso. Confira as permissões em cada operação, não apenas na tela ou no aplicativo do usuário.
- **Falhas de autenticação:** senhas fracas, recuperação de conta insegura ou proteção insuficiente contra tentativas repetidas podem facilitar o acesso indevido. Use boas práticas de autenticação e proteja a recuperação de contas.
- **Exposição de dados sensíveis:** informações privadas podem aparecer em respostas, arquivos, registros de eventos ou repositórios. Armazene e compartilhe somente o necessário e proteja os dados conforme sua sensibilidade.
- **Configuração insegura:** serviços, contas ou recursos podem ficar mais acessíveis do que deveriam por causa de configurações padrão ou permissões amplas. Revise as configurações e desative o que não for necessário.
- **Dependências desatualizadas:** bibliotecas antigas podem conter falhas conhecidas. Acompanhe as atualizações e avalie as mudanças antes de atualizar.

Esses exemplos ajudam a orientar uma revisão. Para afirmar que existe uma vulnerabilidade em um projeto específico, é preciso analisar as evidências e o contexto.

## Boas práticas no desenvolvimento

- Valide dados recebidos, de acordo com o formato esperado, tanto no servidor quanto na interface quando fizer sentido.
- Use consultas parametrizadas para acessar bancos de dados; não monte consultas juntando diretamente entradas de usuários.
- Verifique a identidade da pessoa usuária e suas permissões em cada ação protegida.
- Conceda a cada conta, serviço ou componente somente as permissões necessárias para sua função.
- Não deixe senhas, chaves ou outros segredos no código ou em repositórios. Use mecanismos apropriados para armazená-los.
- Proteja dados durante o armazenamento e a transmissão, conforme o risco e os requisitos do projeto.
- Atualize dependências e remova componentes que não são mais usados.
- Trate erros sem revelar senhas, dados pessoais, detalhes internos ou informações que facilitem o uso indevido do sistema.
- Registre eventos importantes para ajudar a investigar problemas, mas não grave segredos nem dados sensíveis sem necessidade.
- Revise as alterações e teste as correções em ambientes adequados antes de disponibilizá-las aos usuários.

Segurança não depende de uma única técnica. Essas práticas reduzem riscos, mas precisam ser adaptadas ao projeto e revisadas ao longo do tempo.

## Análise defensiva e autorização para testes

Uma análise defensiva busca entender e reduzir riscos em um sistema, não acessar dados ou causar danos. Comece pelo código, pelas configurações e pelas informações que a pessoa forneceu. Separe fatos observados de hipóteses e explique as incertezas.

Antes de sugerir testes em um sistema em funcionamento, confirme:

- qual sistema e ambiente fazem parte do escopo;
- se a pessoa é responsável pelo sistema ou tem autorização explícita para testá-lo;
- quais métodos, horários, dados e limites foram permitidos.

Sem escopo ou autorização claros, não sugira testes ativos. É possível continuar uma revisão estática do material fornecido e recomendar correções. Quando houver autorização, prefira testes não destrutivos em um ambiente local ou de testes controlado e respeite os limites combinados. Nunca amplie os testes para sistemas de terceiros.
