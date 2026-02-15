# 1.Escopo do Projeto
Esse projeto visa ser uma descrição de como criar um sistema para resolver os problemas da coordenação de indisciplina do Instituto Federal do Piauí Campus Angical. Esse projeto está sendo criado porque o sistema atual do IFPI não consegue ter todas as funcionalidades necessárias para que os alunos indisciplinares sejam punidos de maneira justa e eficiente.
# 2.Problema
## 2.1 instrução do problema
|Item| descrição|
|----|---------|
|O problema é| falta de funcionalidades como Verificação de reincidência, notificação aos pais e entre outras|
|O que acontece| isso afeta no trabalho dos coordenadores que punem mal comportamento ,pois , fica mais burocrático|
|O impacto do problema é| Isso deixa um prejuízo comportamental do aluno, já que , pode deixar uma sensação de impunidade ou injustiça|
|Uma solução seria| desenvolver funcionalidades para resolver esses problemas.
## 2.2 Problemas a serem resolvidos
|Problema |Descrição|
|--------|---------|
|Advertências no SUAP| a dois problemas nessas advertências, sendo elas, os pais não tem acesso a essas advertências e não há reincidência nessas advertências.|
|Assinatura dos pais| para dar advertência a menores de idade é necessário a assinatura dos responsáveis.| 
|Burocracia| as várias etapas da advertência poderia ser automatizado|
# 3 Descrição da Parte Interessada e do Usuário
## 3.1 Resumo das Partes Interessadas
|interessados |Porque?|
|------------|-------|
|Alunos| Não estão necessariamente interessados, mas serão obrigados a usar de certa forma.|
|coordenadores/diretores| Isso ira facilitar o trabalhos que eles teriam para advertir um aluno.|
|Pais| Poderão acompanhar o comportamento dos filhos de perto.|
## 3.2 Resumo dos Usuários
|Usuários| Utilidade|
|--------|---------|
|Alunos| Não estão necessariamente interessados, mas poderão listar suas advertências|
|coordenadores/diretores| Iriam advertir os alunos infratores|
|Pais| Para estarem atualizados do comportamento do filho e poderão listar suas advertências.|

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
Por ser um sistema genérico e sem muita especialização, ele poderá ser utilizado para todos os campus do instituto federal. 
## 4.2 Resumo dos Recursos
Recursos humanos(conforto, alimentação, água e etc.), recursos financeiros e recursos tecnológicos(linguagem de programação(python, java, c e etc), máquinas necessárias(Computadores), internet e etc.)
# 5. Recursos do Produto(Funcionalidades)
As funcionalidades vão ser muito baseadas nos problemas a serem resolvidos;

|Funcionalidade |Descrição|
|--------------|---------|
|Cadastrar Usuário| cadastro simples com a matrícula ( se for responsável  pode ser o do filho) como chave primária, e-mail/número do usuário, nome e senha(que pode ser redefinida uma vez pelo aluno) feitos pelo diretor de ensino .|
|Definir tipo Usuário| o Diretor de Ensino ira selecionar que tipo de usuário será, pode ser responsável, aluno e servidores. Ele é uma inclusão obrigatória de cadastrar usuário.|
|Definir Autoridade/Cargo| O Diretor de Ensino seleciona os cargos dos servidores que definem seu poder como autoridade. Ele é uma extensão opcional de cadastrar usuário.|
|Definir Curso| O Diretor de Ensino seleciona os cursos dos alunos que serve como um filtro de alunos. Ele é uma extensão opcional de cadastrar usuário.|
|Remover Usuário| remoção simples realizada pelo diretor de ensino que usa as informações de cadastro para remover .|
|Manter Penalidade| as penalidades vão ser classificadas de acordo com os critérios da coordenação de indisciplina do campus(advertência oral, escrita e etc... Além disso, irar ter a função de atualizar, listar e deletar(crud).|
|Solicitar Infração| O servidor faz uma descrição simples da infração e envia para uma autoridade que possa realizar seu pedido.|
|Consultar Solicitações| o servidor ver o histórico de suas solicitações e verifica seus status.|
|Registrar Infrações| o servidor pode registrar infrações com  tipos de penalidades variados que dependem de seu poder como autoridade.|
|Verificar Reincidência| após o registro de uma infração, o numero de infrações de um aluno atualiza atualiza. Ele é inclusão de registrar infração.|
|Alertar Reincidência| O Sistema de Comunicação notifica os alunos, servidores e responsáveis sobre a reincidência. Ele é inclusão de Verificar Reincidência.|
|Concluir infração| inclusão de registrar infração, atualiza o status de infração para concluído.|
|Enviar notificação| O Sistema de Comunicação notifica alunos e responsáveis de que o aluno foi advertido. Inclusão de concluir infração.| 
|Atender Solicitação| O servidor com mais poder atende a solicitação podendo negar ou atender.|  
|Atualizar status Solicitação| Atualiza automaticamente o status para atendido ou negado . Inclusão de atender solicitação.| 
|Consultar Histórico Penalidade| Todos podem ver o histórico do Aluno caso o responsável seja registrado como responsável do aluno em específico.|
|Dar ciência| o responsável da ciência com assinatura.|
|Vizualizar Infração| uma forma de pré-ciência que o aluno e responsável podem fazer apenas por acessar a notificação de infração.|
|Validar Assinatura Digital| os responsáveis e autoridades que aplicaram a infração devem fazer a assinatura digital para dar total ciência. Inclusão em concluir infração e em Dar ciência. |  
# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso

<img width="604" height="811" alt="Casos de Uso-indisciplina-ifpi_2 0 drawio" src="https://github.com/user-attachments/assets/0f71f225-7646-4052-9a5f-a28a03175df8" />




## 6.2 Fluxo de Casos de Uso
Autor: Diretor, Aluno, Pais e professor

Fluxo normal:

1- diretor de ensino cadastra novo aluno com nome, e-mail/número dos pais e matrícula.

2- coordenadores, diretor de ensino ou diretor geral colocam as advertências

3- pais recebem notificação por e-mail/número

4- alunos e pais listam as advertências

5- aluno pode mudar a senha do site depois de ter acesso, mas os pais e autoridades ainda terão acesso livre.

Extensão:

1- o diretor de ensino deixa umas das opções do cadastro em falta é lhe enviado uma mensagem de erro dizendo o que falta.

2- caso os pais ignorem as mensagem, isso será interpretado pelo sistema como falta de atenção dos pais e serão notificados de 3 em 3 dias para atender o chamado e mandarem a assinatura.

3- se uma autoridade por uma advertência que não lhe é permitido, ele recebera uma mensagem de erro alertando sobre o limite do seu cargo.

4- se o aluno não mudar a senha, vai ser mostrado uma mensagem de alerta para mudar a senha na home do site.
# 7. Restrições

## 7.1 Restrições de Design
No caso devemos seguir regras básicas da instituição, como não deixar conteúdos sugestivos no design. Além disso, deve ser algo genérico e simples de se entender.
## 7.2 Restrições de Segurança
A segurança deve garantir que dados pessoais dos alunos e servidores sejam acessados apenas por pessoas autorizadas, em conformidade com a LGPD (Lei Geral de Proteção de Dados).Todas as ações como advertências, ocorrências, anexos e decisões devem ser registradas, com data, autor e justificativa, sem possibilidade de exclusão final, apenas arquivamento.
## 7.3 Restrições de Metodologia (Processos e Ferramentas)
Deve ser usados métodos de produção (Kanban ou Scrum) e documentação em GITHUB. As máquinas devem ter sistemas operacionais compatíveis com as máquinas do IFPI. Além disso, todas a funcionalidades devem ser testadas antes de serem 