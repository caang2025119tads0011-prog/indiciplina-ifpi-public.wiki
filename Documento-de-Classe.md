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
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, idade|
|Servidor| Subclasse de Pessoa. Representa o servidor que pode solicitar ou aplicar infração.| matricula|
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
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||