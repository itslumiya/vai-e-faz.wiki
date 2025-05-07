
## IC-02 - As Is
### Processo As Is do Guias de Fácil Compreensão
![AsIsGuias](https://github.com/user-attachments/assets/003c778e-dbb7-421f-86e3-129649cc3d90)


### Processo As Is do Gestão Financeira
![AsIsGestao](https://github.com/user-attachments/assets/31e88504-bf02-4d01-bae7-9d5e1c80b484)

---

## IC-03 - To Be
### Processo To Be do Guias de Fácil Compreensão
![ToBeGuias](https://github.com/user-attachments/assets/8b442adf-123a-4a00-bbb2-b6bf4591282e)


### Processo To Be do Gestão Financeira
![ToBeGestaoFinanceira](https://github.com/user-attachments/assets/6634f6ec-45a5-4246-be7e-2439599e5eb2)

---

## IC-04 - Casos de Uso (Diagrama e Especificações)
### Diagrama
![DiagramaUC](https://github.com/user-attachments/assets/94c9cfb6-2a53-4eed-a88c-031c324a83f6)


### Especificações

---

## IC-05 - Histórias de Usuário
| ID  | Requisito atrelado | História | Prioridade |
| --- | ------------------ | -------- | ---------- |
| H1  | RF01 | **Como:** usuário, eu quero ter acesso a guias de fácil compreensão <br>**Dado:** Usuário logado e guias disponíveis <br>**Quando:** Usuário clicar nos guias <br>**Então:** Guia disponível para o usuário | Alta |
| H2  | RF02 | **Como:** usuário, eu quero ter a possibilidade de inserir minhas despesas, separadas por categoria, em uma ferramenta de monitoramento <br>**Dado:** Usuário logado <br>**Quando:** Usuário selecionar a ferramenta e inserir uma despesa <br>**Então:** O sistema armazena minha despesa cadastrada | Alta |
| H3  | RF02 | **Como:** usuário, eu quero visualizar de forma simples minhas despesas mensais com possibilidade de filtro por categoria <br>**Dado:** Usuário logado, ferramenta selecionada e com alguma despesa cadastrada com categoria incluída <br>**Quando:** Usuário selecionar a ferramenta e filtrar por categorias <br>**Então:** Sistema exibe um gráfico com os gastos com uma separação visual de categoria por cor | Alta |
| H4  | RF03 | **Como:** usuário, quero poder inserir itens em uma lista de mercado virtual <br>**Dado:** Usuário logado e ferramenta selecionada <br>**Quando:** Usuário selecionar a ferramenta e inserir um item <br>**Então:** Sistema deve armazenar item inserido | Média |
| H5  | RF03 | **Como:** usuário, quero poder visualizar minha lista de mercado virtual <br>**Dado:** Usuário logado <br>**Quando:** Usuário selecionar a ferramenta <br>**Então:** Sistema deve exibir a lista | Média |
| H6  | RF03 | **Como:** usuário, quero poder excluir itens da minha lista de mercado virtual <br>**Dado:** Usuário logado, ferramenta selecionada e ter pelo menos 1 item na lista <br>**Quando:** Usuário selecionar um item da lista <br>**Então:** Sistema deve excluir item inserido na lista | Média |
| H7  | RF04 | **Como:** usuário, quero poder consultar locais de interesse nas proximidades (Hospital, Farmácia, Mercado, Restaurantes), separados por filtro <br>**Dado:** Usuário logado, ferramenta selecionada e estar compartilhando a localização com o aplicativo <br>**Quando:** Usuário selecionar a ferramenta <br>**Então:** Sistema exibe um mapa mostrando APENAS os locais de interesse, dependendo do filtro | Média |
| H8  | RF05 | **Como:** usuário quero poder visualizar e interagir com posts presentes em fórum <br>**Dado:** Usuário logado, ferramenta selecionada e pelo menos um post publicado no fórum <br>**Quando:** Usuário selecionar a ferramenta <br>**Então:** Sistema exibe a página de feed do fórum | Média |
| H9  | RF05 | **Como:** usuário quero poder incluir posts em fórum, com marcação de categoria <br>**Dado:** Usuário logado e ferramenta selecionada <br>**Quando:** Usuário acessar o fórum e selecionar a opção de incluir um post <br>**Então:** Sistema deve incluir e exibir o post do usuário no feed | Média |
| H10 | RF06 | **Como:** usuário, quero poder pesquisar por materiais de superfície em uma ferramenta e receber uma lista de produtos de limpeza compatíveis <br>**Dado:** Usuário logado e ferramenta selecionada <br>**Quando:** Usuário pesquisar pelo tipo de material da mobília ou superfície <br>**Então:** Sistema retorna quais componentes químicos podem corroer a superfície, quais são recomendados e lista produtos conhecidos que atendem os requisitos | Média |
| H11 | RF07 | **Como:** usuário, quero poder inserir as cores que irei utilizar em um ciclo da máquina de lavar roupa para verificar se são compatíveis <br>**Dado:** Usuário logado e ferramenta selecionada <br>**Quando:** Usuário inserir as cores do ciclo da máquina na ferramenta <br>**Então:** Sistema retorna um OK se as cores são compatíveis e um não OK caso não sejam. Separando quais cores podem ser misturadas dentre as inseridas | Média |
| H12 | RF08 | **Como:** usuário, quero poder visualizar um calendário com meus lembretes e datas importantes <br>**Dado:** Usuário logado <br>**Quando:** Usuário selecionar a ferramenta <br>**Então:** Sistema exibe o calendário com lembretes | Média |

---

## IC-06 - Requisitos Não Funcionais
RNF01 - O sistema deve armazenar dados em ambiente com segurança via criptografia, para proteger informações dos usuários.
RNF02 - O sistema deve ter Baixa latência para melhor reprodução de mídias.
RNF03 - O sistema deve ter Escalabilidade sob demanda para suportar grande trafego de usuários e informações.
RNF04 - O sistema deve ser desenvolvido em Arquitetura modular.
RNF05 - O sistema deve incluir relatório (dashboard) para diagnostico de Monitoramento de erros.
RNF06 - O sistema deve ter Compatibilidade com diversos tipos de dispositivos móveis.

---

## IC-08 - Estimativa de Complexidade
Caso de uso | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Totais PNAS | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | --
UC01 - Cadastrar Usuário | Complexa - Cliente interagindo   com front end     Média - API para autenticação | N/A | Simples -   Apenas cliente | Média - Criação   de usuário | 8 | 8 | 18 | 4
UC02   - Autenticar Usuário | Complexa   - Cliente interagindo com front end     Média - Autenticaçõ resolvida pela api | N/A | Simples - Apenas Cliente | Complexa - Validação de dados | 9 | 9 | 18 | 4,5
UC03 - Acessar Guias | Complexa - Cliente interagindo   com interface     Média - Requisição de conteúdo interna | É necessário   estar logado para acessar o contéudo | Simples -   Apenas cliente | Simples -   Leitura de conteúdo | 8 | 8 | 18 | 4
UC04   - Ferramenta de gestão financeira | Complexa   - Cliente interagindo com interface     Média - Acesso a ferramenta | N/A | Simlples - Apenas cliente | Complexa - Inserção, leitura e atualização de dados | 9 | 9 | 18 | 4,5

---

## IC-09 - Estimativa de Esforço, Prazo e Custo
PUC Total = 17 <br>
Horas por PUC = 20 <br>
Mínimo de horas = 340 <br>
Valor hora = R$70,00 <br>
Expediente = 8 horas por dia <br>
Equipe = 3 pessoas <br>
Prazo minimo = horas totais / (equipe * expediente) = 14,16 ~= 15 dias <br>
<br>
Tempo de sprint escolhido = 20 dias <br>
Total = 20 dias* 8 horas p/dia* 3 pessoas = 480 horas * 70 reais= R$33600

---

## IC-10 - Análise de Riscos

---

## IC-11 - Cronograma
![CronogramaSprint1](https://github.com/user-attachments/assets/45108c9f-98fb-497f-85fe-2526adaf409a)
