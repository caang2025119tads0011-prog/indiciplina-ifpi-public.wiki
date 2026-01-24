# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="1061" height="592" alt="Indiciplina-ifpi-diagrama-CLASSE_4 4 drawio" src="https://github.com/user-attachments/assets/ddbc7661-c874-4883-b32b-209a9bb27840" />



# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone, senha, id-pessoa|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matriculaAlunoSUAP, idade|
|Servidor| Subclasse de Pessoa. Representa o servidor que pode solicitar ou aplicar infração.| matriculaSUAP|
|Responsável| Subclasse de Pessoa. Representa os responsáveis (ou pais) do aluno que cometeu a infração.|ID, Nome|
|Autoridade| Classe responsável por definir o poder de um servidor no momento de aplicar infração|Null|
|Curso| Classe responsável por registrar tipos de cursos e os cursos dos alunos que cometeram infração| cursoAluno, tipoCurso|
|Cargo| Classe responsável por registrar tipos de cargos e os cargos dos servidores| cargoAutoridade, tipoCargoNome|
|Infração| Classe responsável por registrar as infrações|solicitaçõesFeitas, quantidadePenalidade|
|Penalidade| Classe responsável por definir a pena do Aluno que cometeu infração|descriçãoInfração, tipo, dataFimPenalidade, dataRegistro|
|AssinaturaDigital| Classe responsável por manter os dados da Assinatura Digital| assinatura, algoritimo, dataHora, hash|
|Evidências| Classe responsável por conter os dados das evidências| idEvidência, tipo, dataRegistro, arquivo , descrição|


# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||telefone|String(50)|numero de telefone para notificações.|Obrigatório|
||senha|String(100)|senha para proteção de login.|Obrigatório,Único|
||id-pessoa|Int| Identificador único do usuário.| Chave primária|
|Aluno|matriculaAlunoSUAP|String(50)|Matrícula única do aluno.|Chave primária|
||idade|Int|idade do aluno|Obrigatório,Único|
|Servidor| matriculaSUAP|String(50)| Matrícula única do Servidor.|Chave primária|
|Responsável| idDependente| Int| Identificador de usuário de cada dependente|Obrigatório|
||nomeDependente| String(100)| Nome de cada dependente|Obrigatório|
|Autoridade|Null||||
|Curso|cursoAluno|String(100)| Atributo que contém o curso do Aluno.|Obrigatório,Único|
||tipoCurso|String(100)| Atributo que contém todos os tipos de curso disponíveis.|Obrigatório|
|Cargo|cargoAutoridade| String(100)| Atributo que contém o cargo do Servidor.|Obrigatório,Único|
||tipoCargoNome| String(100)| Atributo que contém todos os tipos de cargos disponíveis. |Obrigatório|
|Infração| solicitaçõesFeitas| String(100)| contém as solicitações de advertências feitas. | Opcional|
||  quantidadePenalidade| Int| contém a quantidades de infrações para alertar reincidência| Opcional|
|Penalidade| descriçãoInfração| String(500)| contém a descrição escrita da infração| Obrigatório, Único|
||tipo| String(50)| contém o tipo de penalidade(escrita, oral e etc.).| Obrigatório, Único|
||dataRegistro| Date| a data de registro da infração.| Obrigatório, Único|
||dataFimPenalidade|Date| A data de fim da penalidade| Opcional, Único|
|AssinaturaDigital| assinatura| String(100)| Onde está contido a assinatura| Obrigatório,Único|
|| algoritimo| String(100)| O método de criptografia utilizado (ex: "RSA", "ECDSA")| Obrigatório, Único|
|| dataHora| DateTime| data da assinatura| Obrigatório, Único|
|| hash| String(100)| O código único gerado a partir do conteúdo assinado (SHA-256, por exemplo)|Obrigatório, Único|
|Evidência| idEvidência| Int| identificador da evidência| Chave primária|
|| tipo| String(50)| tipo de evidência( foto, vídeo e etc.)| Obrigatório, Único|
||dataRegistro| Date| data de registro da evidência| Obrigatório, Único|
||arquivo| String(100)| caminho ou hash do arquivo| Obrigatório, Único|
||descrição| String(500)| descrição escrita da evidência| Obrigatório, Único|


