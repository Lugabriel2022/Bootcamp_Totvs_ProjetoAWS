# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 19 de Maio de 2026
Empresa: Abstergo Industries 
Responsável: Luis Gabriel S. Novaes

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Luis Gabriel S. Novaes. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi estruturado com foco em serviços totalmente gerenciados e serverless, eliminando custos com servidores ociosos e storages físicos subutilizados. A seguir, serão descritas as 3 ferramentas selecionadas:

Etapa 1: 
- **AWS S3 (Simple Storage Service)**
- **Foco da ferramenta:** Armazenamento de objetos escalável, seguro e de baixíssimo custo para dados históricos e regulatórios.
- **Descrição de caso de uso:** Armazenamento de longo prazo de registros de lotes de medicamentos, documentações de auditoria e dados de ensaios clínicos antigos. Utilizando as Políticas de Ciclo de Vida do S3 (S3 Lifecycle), os arquivos serão movidos automaticamente após 90 dias para a classe S3 Glacier Deep Archive, reduzindo o custo de armazenamento de $0.023/GB para meros $0.00099/GB (uma economia de mais de 95% em retenção de dados).

Etapa 2: 
- **AWS Lambda**
- **Foco da ferramenta:** Computação serverless baseada em eventos, executando código Python sob demanda sem a necessidade de provisionar ou gerenciar servidores ligados 24/7.
- **Descrição de caso de uso:** Processamento automatizado de relatórios de vendas diárias e conciliação de estoques de insumos. O script em Python roda apenas quando um arquivo novo é recebido. O faturamento é cobrado estritamente pelo tempo de execução (em milissegundos), garantindo custo ZERO para a empresa nos momentos em que o sistema estiver ocioso.

Etapa 3: 
- **AWS Athena**
- **Foco da ferramenta:** Serviço de consultas interativo e serverless que permite analisar dados diretamente no Amazon S3 usando SQL padrão.
- **Descrição de caso de uso:** Utilizado pela equipe de compliance e analistas de dados para rodar consultas SQL sazonais em cima dos dados brutos e tratados armazenados no S3. Elimina a necessidade de licenças caríssimas de bancos de dados relacionais tradicionais ativos em tempo integral, cobrando apenas $5 por Terabyte de dados varridos durante as consultas realizadas.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado uma redução de até 60% nos custos operacionais de TI, eliminação de investimentos em hardware físico (CapEx) e total conformidade com regras regulatórias de armazenamento seguro, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- Arquitetura Conceitual do Pipeline de Dados Serverless (S3 -> Lambda -> Athena)
- Manual de Configuração de Políticas de Ciclo de Vida do Amazon S3

Assinatura do Responsável pelo Projeto:

Luis Gabriel S. Novaes
