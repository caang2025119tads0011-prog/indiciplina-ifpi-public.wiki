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
|Cadastrar Aluno| cadastro simples com a matrícula como chave primária, e-mail/número do aluno, nome e senha(que pode ser redefinida uma vez pelo aluno) feitos pelo diretor de ensino .|
|Manter Advertência| as advertências vão ser classificadas de acordo com os critérios da coordenação de indisciplina do campus(advertência oral, escrita e etc... Além disso, irar ter a função de atualizar, listar e deletar(crud).|
|Reincidência| as punições vão acumulando e aumentando para punições mais severas(exemplo: se o aluno já possui duas advertências escritas, então, irá ser punido com suspenção.).Assim, o sistema avisa quando deve ser aplicado a reincidência.|
|Notificar os pais ou responsáveis| o cadastro do aluno deve ser vinculado ao e-mail do pai ou responsável obrigatoriamente, isso para que possa notificar o responsável sempre que houver uma alteração na lista de advertências.|
|Classificação de Autoridade| O sistema ira cadastrar as autoridades com e-mail ou número, cpf e seu cargo na instituição. Logo, se for coordenador poderá apenas advertir oralmente, já o diretor de ensino pode ser escrita e suspenção e o diretor geral poderá ate cancelar a matrícula.|
|Assinatura Por Escaneamento| os pais terão a função de poder fazer a assinatura em casa e poder escanear pela foto no sistema.|
|Cadastrar professor| para cadastrar professor será necessário sua matrícula, nome, e-mail/número|
|Solicitar Advertência| O professor poderá solicitar o tipo de advertência com descrição para a autoridade(coordenador, diretor geral e de ensino)|    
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