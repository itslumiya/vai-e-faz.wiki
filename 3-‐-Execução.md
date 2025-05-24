# Fase de Modelagem

## Modelo de Processo As Is

### As Is - Guias de Fácil Compreensão
![AsIsGuias](https://github.com/user-attachments/assets/003c778e-dbb7-421f-86e3-129649cc3d90) <br>
Atualmente, quando alguém precisa buscar aprender alguma coisa ou como fazer alguma atividade sobre algum assunto, seja ele limpeza, remoção de manchas, receitas, etc, é necessário que o usuário pesquise em vários sites para que consiga encontrar todas as informações necessárias para sanar suas dúvidas, filtrando diversos conteúdos da internet, levando um tempo considerável para conseguir realizar suas atividades.

### As Is - Gestão Financeira
![AsIsGestao](https://github.com/user-attachments/assets/31e88504-bf02-4d01-bae7-9d5e1c80b484) <br>
Atualmente, quando alguém precisa fazer sua gestão financeira, normalmente é utilizado o excel/plataformas de planilha no geral, onde cada dado é inserido manualmente, sendo necessário também o desenvolvimento de funções e lógicas para ser possível realizar os cálculos necessários, além de ter a necessidade de inserir as mesmas informações mês a mês para casos de compras parceladas

## Modelo de Processo To Be

### To Be - Guias de Fácil Compreensão
![ToBeGuias](https://github.com/user-attachments/assets/8b442adf-123a-4a00-bbb2-b6bf4591282e)

### To Be - Gestão Financeira
![ToBeGestaoFinanceira](https://github.com/user-attachments/assets/6634f6ec-45a5-4246-be7e-2439599e5eb2)

## Detalhamento das tarefas do processo
| **Campo**            | **Descrição**                                                                                                                                                          |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome**             | Cadastrar usuário                                                                                                                                                       |
| **Dados de entrada** | Formulário de cadastro                                                                                                                                                  |
| **Detalhamento**     | + Usuário seleciona opção de cadastro<br>+ Sistema exibe formulário<br>+ Usuário preenche o formulário<br>+ Sistema verifica os dados do formulário<br>&nbsp;&nbsp;&nbsp;&nbsp;> se usuário não existente, sistema conclui o cadastro.<br>&nbsp;&nbsp;&nbsp;&nbsp;> se usuário já existente, sistema deve exibir mensagem de erro. |
| **Dados de saída**   | Usuário cadastrado      |

| **Campo**            | **Descrição**                                                                                                                                                          |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome**             | Logar usuário                                                                                                                                                           |
| **Dados de entrada** | Formulário de login                                                                                                                                                     |
| **Detalhamento**     | + Usuário seleciona opção de login<br>+ Sistema exibe formulário<br>+ Usuário preenche o formulário<br>+ Sistema verifica se a combinação de usuário e senha está correta<br>&nbsp;&nbsp;&nbsp;&nbsp;> O usuário será autenticado com as credenciais corretas<br>&nbsp;&nbsp;&nbsp;&nbsp;> Caso contrário exibe mensagem de erro |
| **Dados de saída**   | Sessão de usuário iniciada                                                                                                                                              |

| **Campo**            | **Descrição**                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome**             | Retornar conteúdo da página                                                                                                                            |
| **Dados de entrada** | Solicitação de página                                                                                                                                   |
| **Detalhamento**     | + O usuário acessa as guias de conteúdo<br>+ Usuário seleciona guia específica<br>+ O sistema retorna a página de conteúdo desejada                     |
| **Dados de saída**   | Página de conteúdo                                                                                                                                      |

| **Campo**            | **Descrição**                                                                                                                                                   |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome**             | Carregar Ferramenta de gestão financeira                                                                                                                        |
| **Dados de entrada** | Solicitação de página                                                                                                                                            |
| **Detalhamento**     | + Usuário acessa a página de gestão financeira<br>+ Sistema retorna a ferramenta de gestão financeira<br>+ Sistema exibe as informações atualizadas              |
| **Dados de saída**   | Página de gestão financeira                                                                                                                                      |

| **Campo**            | **Descrição**                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome**             | Registrar despesa                                                                                                                                  |
| **Dados de entrada** | Despesa do usuário (Valor e categoria)                                                                                                             |
| **Detalhamento**     | + Usuário seleciona inserir despesa<br>+ Sistema retorna formulário<br>+ Usuário preenche e envia<br>+ Sistema salva e exibe na ferramenta         |
| **Dados de saída**   | Exibição da despesa em visualização de ferramenta                                                                                                  |

## Diagrama de Casos de Uso
![CasosDeUso](https://github.com/user-attachments/assets/b13e866f-809d-4b13-830a-17622fcd5e29)

## Especificação dos Casos de uso
| **Campo**             | **Descrição**                                                                                                                                                                     |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**     | UC01 - Cadastrar usuário                                                                                                                                                          |
| **Descrição**         | Permitir o cadastro de novo usuário                                                                                                                                               |
| **Atores**            | Usuário                                                                                                                                                                           |
| **Pré-condição**      | Usuário não cadastrado no sistema                                                                                                                                                 |
| **Pós-condição**      | Usuário cadastrado e encaminhado para a tela de login                                                                                                                             |
| **Fluxo principal**   | 1. Usuário seleciona a opção de criar conta<br>2. O sistema disponibiliza a página com o formulário de cadastro<br>3. O usuário preenche as informações do formulário<br>4. O sistema verifica se o usuário não está cadastrado e valida as informações<br>5. O sistema notifica o usuário que o cadastro foi realizado com sucesso |
| **Fluxo secundário**  | Não há                                                                                                                                                                            |
| **Fluxo de exceção**  | 4e1.1 - O usuário já está cadastrado no sistema.<br>4e1.2 - O sistema exibe uma mensagem de erro informando que o usuário já está cadastrado, possibilitando que o usuário seja redirecionado para a tela de recuperação de senha. |

| **Campo**             | **Descrição**                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**     | UC02 - Autenticar usuário                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Descrição**         | Permitir que o usuário faça a autenticação no sistema                                                                                                                                                                                                                                                                                                                                                                                      |
| **Atores**            | Usuário                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Pré-condição**      | Usuário previamente cadastrado no sistema                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Pós-condição**      | Usuário autenticado no sistema e redirecionado para a tela inicial                                                                                                                                                                                                                                                                                                                                                                          |
| **Fluxo principal**   | 1. Usuário seleciona a opção de entrar na conta<br>2. O sistema disponibiliza os campos de login<br>3. Usuário preenche as informações de login<br>4. O sistema valida as informações<br>5. O sistema realiza a autenticação do usuário, redirecionando para a tela principal.                                                                                                                                                               |
| **Fluxo alternativo** | 2a1.1 - O usuário seleciona a opção "Esqueci minha senha" na tela de login<br>2a1.2 - O sistema solicita o email que o usuário cadastrou no sistema<br>2a1.3 - O sistema valida o email inserido<br>2a1.4 - Caso o email não esteja cadastrado, o sistema exibe uma mensagem informando o usuário que não existe nenhum cadastro realizado com esse email<br>2a1.5 - Caso o email esteja cadastrado, é enviada uma notificação por email para o usuário redefinir sua senha<br>2a1.6 - Caso o email não esteja cadastrado, o sistema exibe uma mensagem para o usuário informando que o email de redefinição de senha foi enviado para o endereço inserido |
| **Fluxo de exceção**  | 3e1.1 - O usuário não está cadastrado no sistema.<br>3e1.2 - O sistema exibe uma mensagem de erro informando que o usuário não está cadastrado, possibilitando que o usuário seja redirecionado para a tela de cadastro<br>3e1.3 - O usuário seleciona a opção de voltar para a tela inicial ou para a tela de realizar o cadastro<br>3e2.1 - O usuário insere a senha incorretamente<br>3e2.2 - O sistema informa que a senha foi inserida incorretamente |

| **Campo**             | **Descrição**                                                                                                                                                                                                                             |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**     | UC03 - Acessar Guias                                                                                                                                                                                                                     |
| **Função**            | Permitir que o usuário logado consiga visualizar os guias disponíveis, ao clicar em um guia                                                                                                                                                |
| **Atores**            | Usuário                                                                                                                                                                                                                                 |
| **Pré-condição**      | Usuário cadastrado e logado no sistema                                                                                                                                                                                                  |
| **Pós-condição**      | Usuário visualiza o guia selecionado                                                                                                                                                                                                    |
| **Fluxo Principal**   | 1. O sistema apresenta a aba “Guias”<br>2. O usuário seleciona a aba “Guias”<br>3. O sistema exibe as trilhas de conhecimento (conjunto de guias)<br>4. O usuário seleciona a trilha de conhecimento desejada<br>5. O sistema exibe os guias da trilha selecionada<br>6. O usuário seleciona o guia desejado<br>7. O sistema exibe o guia selecionado pelo usuário |
| **Fluxo Secundário**  | Não há                                                                                                                                                                                                                                  |

| **Campo**             | **Descrição**                                                                                                                                                                                                                              |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**      | UC-04 – Ferramenta de gestão financeira                                                                                                                                                                                                  |
| **Função**            | Exibir ferramenta de gestão financeira                                                                                                                                                                                                    |
| **Atores**            | Usuário                                                                                                                                                                                                                                   |
| **Pré-condição**      | Usuário logado                                                                                                                                                                                                                            |
| **Pós-condição**      | Retornar ferramenta                                                                                                                                                                                                                        |
| **Fluxo Principal**   | 1. Usuário logado acessa o atalho de gestão financeira<br>2. Sistema abre a tarefa de gestão financeira                                                                                                                                     |
| **Fluxo Alternativo** | **Inserir despesa na ferramenta**<br>2a1.1 - Usuário seleciona a opção de cadastrar despesa<br>2a1.2 - Sistema retorna um modal para inserir as informações<br>2a1.3 - Usuário preenche com Valor e categoria<br>2a1.4 - Usuário envia<br>2a1.5 - Sistema exibe a despesa cadastrada na ferramenta<br><br>**Atualizar despesa**<br>2a2.1 - Usuário seleciona a opção de atualizar uma despesa exibida<br>2a2.2 - Sistema retorna um modal com as informações da despesa<br>2a2.3 - Usuário altera as informações<br>2a2.4 - Usuário envia<br>2a2.5 - Sistema exibe a despesa atualizada na ferramenta<br><br>**Excluir despesa**<br>2a3.1 - Usuário seleciona a opção de excluir uma despesa exibida<br>2a3.2 - Sistema retorna um modal exigindo confirmação do usuário<br>2a3.3 - Usuário confirma a exclusão<br>2a3.4 - Sistema exclui a despesa da ferramenta<br>2a3.5 - Sistema notifica o usuário sobre o processo de exclusão |
| **Fluxo de exceção**  | 3e1.1 - No passo 2a1.3, não é possível enviar caso a despesa não tenha valor                                                                                                                                                               |

## Especificação das Regras de Negócio
- É necessário estar cadastrado para acessar a plataforma

## Especificação de Requisitos não funcionais
RNF01 - O sistema deve armazenar dados em ambiente com segurança via criptografia, para proteger informações dos usuários. <br>
RNF02 - O sistema deve ter Baixa latência para melhor reprodução de mídias. <br>
RNF03 - O sistema deve ter Escalabilidade sob demanda para suportar grande tráfego de usuários e informações. <br>
RNF04 - O sistema deve ser desenvolvido em Arquitetura modular. <br>
RNF05 - O sistema deve incluir relatório (dashboard) para diagnostico e Monitoramento de erros. <br>
RNF06 - O sistema deve ter Compatibilidade com diversos tipos de dispositivos móveis. <br>

# Fase de Análise

## Identificação de Operações Candidatas
| **Operação Candidata** | **Modelo To Be**                     | **Casos de Uso**          |
|-----------------------|------------------------------------|--------------------------|
| Cadastrar Usuário     | Guias de fácil compreensão e Gestão financeira | UC-01                    |
| Editar Usuário        | Guias de fácil compreensão e Gestão financeira | UC-01                    |
| Obter Usuário         | Guias de fácil compreensão e Gestão financeira | UC-01                    |
| Autenticar Usuário    | Guias de fácil compreensão e Gestão financeira | UC-02                    |
| Obter Conteúdo        | Guias de fácil compreensão          | UC-03                    |
| Cadastrar Despesa     | Gestão financeira                   | UC-04                    |
| Editar Despesa        | Gestão financeira                   | UC-04                    |
| Excluir Despesa       | Gestão financeira                   | UC-04                    |
| Obter Despesa         | Gestão financeira                   | UC-04                    |
| Notificar             | Guias de fácil compreensão e Gestão financeira | UC-01, UC-02, UC-04      |

## Serviços Candidatos Identificados
![ServiçosCandidatos](https://github.com/user-attachments/assets/d54bb8b7-e948-4614-ae4d-69a9c7b0ccd6)

## Camada de Serviços
![CamadaServiço](https://github.com/user-attachments/assets/1fc6fe7c-439a-41a4-9eaf-61d6af71fbae)

## Análise de Gaps

- Não aplicável

# Fase de Design

## Especificar os Esquemas de Mensagens dos Serviços
![EsquemaDeMensagens](https://github.com/user-attachments/assets/f7b23522-ca3d-40a5-8042-9633f1bf9b6b)

## Especificar Interfaces dos Serviços
![InterfaceDeServiços](https://github.com/user-attachments/assets/c1db39f3-901a-4579-994f-5490fa6c23e8)

## Especificar Políticas e SLA’s das Operações dos Serviços
### Serviço Usuário

| Operação        | Políticas                                                                                         | SLA                                                                                              |
|-----------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Cadastrar usuário | • Requisitos de cadastro<br>• Autenticação<br>• Proteção de dados<br>• Confirmação de cadastro | • O sistema deve estar disponível para realizar cadastro 24/7<br>• O sistema deve levar até 500m/s para registrar o cadastro<br>• O sistema deve ter 95,99% de taxa de sucesso na operação |
| Editar Usuário  | • Autenticação<br>• Proteção de dados<br>• Histórico de alterações<br>• Confirmação de edição    | • O sistema deve estar disponível para realizar edição 24/7<br>• O sistema deve levar até 500m/s para registrar a edição<br>• O sistema deve ter 95,99% de taxa de sucesso na operação        |
| Obter Usuário   | • Criptografia dos dados verificados<br>• Confirmação de sucesso na obtenção dos dados do usuário| • O sistema deve estar disponível para realizar autenticação 24/7<br>• O sistema deve levar até 500m/s para autenticar o usuário<br>• O sistema deve ter 95,99% de taxa de sucesso na operação  |

### Serviço Autenticação

| Operação         | Políticas                                                                                | SLA                                                                                                          |
|------------------|------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Autenticar Usuário | • Autenticação<br>• Criptografia dos dados verificados<br>• Confirmação de autenticação | • O sistema deve estar disponível para realizar autenticação 24/7<br>• O sistema deve levar até 500m/s para autenticar o usuário 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |

### Serviço Notificar

| Operação         | Políticas                                                                                  | SLA                                                                                                            |
|------------------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Autenticar Usuário | • Criptografia dos dados na autenticação<br>• Autorização das notificações no dispositivo do usuário | • O sistema deve estar disponível para enviar notificação de push 24/7<br>• O sistema deve levar até 500m/s para enviar uma notificação 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |

### Serviço Despesa

| Operação        | Políticas                                      | SLA                                                                                                       |
|-----------------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Cadastrar Despesa | • Confirmação de cadastro da despesa<br>• Criptografia dos dados da despesa | • O sistema deve estar disponível para cadastrar despesa 24/7<br>• O sistema deve levar até 500m/s para fazer o cadastro de uma despesa 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |
| Editar Despesa  | • Criptografia dos dados da despesa<br>• Confirmação de edição da despesa | • O sistema deve estar disponível para cadastrar despesa 24/7<br>• O sistema deve levar até 500m/s para fazer o cadastro de uma despesa 95% das vezes<br>• <br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |
| Obter Despesa   | • Criptografia dos dados da obtidos da despesa<br>• Confirmação de sucesso na obtenção dos dados da despesa | • O sistema deve estar disponível para cadastrar despesa 24/7<br>• O sistema deve levar até 500m/s para fazer o cadastro de uma despesa 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |
| Excluir Despesa | • Criptografia dos dados da despesa<br>• Confirmação de exclusão da despesa | • O sistema deve estar disponível para excluir despesa 24/7<br>• O sistema deve levar até 500m/s para fazer a exclusão de uma despesa 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |

### Serviço Conteúdo

| Operação       | Políticas                       | SLA                                                                                                           |
|----------------|--------------------------------|---------------------------------------------------------------------------------------------------------------|
| Obter Conteúdo | • Confirmação de obtenção do conteúdo | • O sistema deve estar disponível para obter dados de conteúdo 24/7<br>• O sistema deve levar até 500m/s para obter um conteúdo 95% das vezes<br>• O sistema deve ter 95,99% ou mais de taxa de sucesso na operação |

## Diagrama de Realização de Serviços
![DiagramaDeRealizacaoDeServiços](https://github.com/user-attachments/assets/65990269-ac81-4bd3-9309-ad7aea0a8576)
![DiagramaDeRealizacaoDeServiços2](https://github.com/user-attachments/assets/255a972e-0609-4207-9127-6cfe5e620414)
![DiagramaDeRealizacaoDeServiços3](https://github.com/user-attachments/assets/d0ff0ac5-8ed0-4e70-9e7d-a13f0b60db85)

# Fase de Contrução e Gerenciamento

## Estratégia de Teste

### Tipo de Teste: Teste de Integração
| **Campo**                | Descrição                                                                                 |
|--------------------------|-------------------------------------------------------------------------------------------|
| Objetivo do Teste        | Testar a funcionalidade criação de despesa                                               |
| Técnica                  | - Criação de cenários de teste<br>- Caso 1: Despesa criada com sucesso<br>- Caso 2: Despesa com dados incorretos |
| Critério de Finalização  | - Caso de uso está funcionando de acordo com as definições<br>- Casos de erro são monitoráveis |

### Tipo de Teste: Teste de Contrato
| **Campo**                | Descrição                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------|
| Objetivo do Teste        | Garantir que a operação autenticar usuário está funcionando corretamente                        |
| Técnica                  | - Consumidor faz uma requisição HTTP com usuário e senha na header<br>- Provedor deve retornar json com Bearer token ou código de erro |
| Critério de Finalização  | - O formato da requisição e resposta está dentro do esperado<br>- Caso de uso validado conforme as definições |

### Tipo de Teste: Teste End to End
| **Campo**                | Descrição                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------|
| Objetivo do Teste        | Teste end-to-end da ferramenta de controle de despesas                                       |
| Técnica                  | - Simular ações reais dos usuários utilizando RPA a partir de cenários de teste:<br>- Simulação de cadastro de Despesa de acordo com caso de uso<br>- Simulação de atualização de Despesa de acordo com caso de uso<br>- Simulação de exclusão de Despesa de acordo com caso de uso |
| Critério de Finalização  | Fluxo de acesso a conteúdo e ferramentas executado com sucesso                               |

### Tipo de Teste: Teste Segurança
| **Campo**                | Descrição                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------|
| Objetivo do Teste        | Garantir que a operação autenticar usuário está funcionando corretamente                        |
| Técnica                  | - Testar um login correto<br>- Testar um login incorreto                                    |
| Critério de Finalização  | - Se correto o usuário deve ser autenticado<br>- Se incorreto, o usuário não deve ser autenticado |

## Manutenção de Serviços

### Serviço: Usuário
Operação: Autenticar usuário  
SLA: Autenticação

a. Métrica: Quantidade de tentativas de acesso  
b. Alerta: De 0 a 2 erros, nenhum incidente, a partir de 3 erros, bloqueio de acesso  
a. Incidente: Conta bloqueada  
b. Ações Corretivas: Envio de email para conta bloqueada informando o bloqueio e fornecendo um link para redefinição de senha.

### Serviço: Despesa
Operação: Obter despesa  
SLA: Tempo máximo de 500 ms para obter as despesas 95% das vezes,

c. Métrica: Tempo médio para obter todas as despesas de um usuário  
d. Alerta: Tempo de resposta para obtenção dos dados maior que 10 segundos  
e. Incidente: Tempo de resposta para obtenção dos dados maior que 20 segundos  
f. Ações Corretivas: Verificação de logs da AWS para identificar possíveis erros, monitoramento de consumo de memória de instâncias da aplicação e verificação da conexão da aplicação com o banco de dados

### Serviço: Conteúdo
Operação: Obter conteúdo  
SLA: Disponibilidade de 24 horas por dia 7 dias por semana

a. Métrica: Tempo de resposta das requisições feitas ao banco  
b. Alerta: Tempo de resposta maior que 10 segundos  
c. Incidente: Serviço fora do ar (Retorno HTTP 503)  
g. Ações Corretivas: Verificação de logs da AWS para identificar possíveis erros, monitoramento de consumo de memória de instâncias da aplicação e verificação da conexão da aplicação com o banco de dados

## Monitoração de Atividades de Negócio
**Métrica de Negócio 1:** Taxa de adesão as notificações de push do aplicativo  
• Medida: Percentual de usuários que permitem as notificações de push em seus aparelhos  
• Meta: Manter acima de 60%

**Métrica de Negócio 2:** Índice de cadastros de usuários no aplicativo  
• Medida: Percentual de usuários que se cadastram no aplicativo em relação ao número de visitantes  
• Meta: Manter acima de 80%

**Métrica de Negócio 3:** Tempo médio de visualização dos usuários nos conteúdos disponibilizados no aplicativo  
• Medida: Percentual de tempo gasto pelos usuários nas publicações de conteúdo do aplicativo  
• Meta: Manter acima de 60%

**Métrica de Negócio 4:** Índice de satisfação dos usuários com os conteúdos publicados no aplicativo  
• Medida: Percentual de curtidas nos conteúdos em relação ao total de curtidas.  
• Meta: Manter acima de 80%

