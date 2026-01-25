# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de classes
Segue abaixo o diagrama de classes.

<img width="761" height="996" alt="Diagramamodificado3 drawio" src="https://github.com/user-attachments/assets/eb2b6856-d49d-401a-a8aa-14b5a2fafbf9" />

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuario|A classe é uma Superclasse abstrata, sendo classe mãe das classes Aluno, Servidor e Pais/Responsaveis.|cpf, login|
|Aluno|Subclasse de Usuario. Faz a representação do discente que cometeu infração.|matricula, nome, cpf, idade, curso| 
|Servidor| Subclasse de Usuario. Representa os servidores que executarão seus papéis desde o acontecimento da infração até a execução da penalidade.|nome, idServidor|
|Pais/Responsaveis|Subclasse de Usuario. Representa o pai ou qualquer outro responsável do aluno.|nome, cpf, email, grau de parentesco.|
|Areacargo|Classe que revela os setores e cargos envolvidos como a direção geral por exemplo.| nomeCargo, setor.|
|Penalidades| Classe que representa tudo que precisa para a realização da penalidade.| id_da_penalidade, tipo_da_penalidade, descricao.|
|Evidencias| Classe que serve para a anexação das provas que serão necessárias para a execução da penalidade cometida.| anexarEvidencias.|
|Sistema| Classe que representa o sistema como um todo que será criado para facilitar as tramitações das infrações e a execução das penalidades, trazendo rapidez em sua execução.|registroPenalidade|
|Infracao| Classe relacionada as infrações cometidas pelos alunos que revela toda a tramitação das mesmas e seus detalhes|descricaoInfracao, dataInfracao, tipoInfracao, status.|
|Historico| Classe responsável por guardar todo o histórico do aluno.| dadosAnteriores|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Usuario|senha|String(20)|senha individual de cada usuário.|readOnly|
|Usuario|cpf|String(11)|cpf para identificação do usuário.|Único|
|Usuario|login|String(10)|login individual do sistema.|realOnly|
|Aluno|nome|String(50)|nome do discente.|Obrigatório|
|Aluno|matricula|String(50)|matricula de identificação do do discente.|único|
|Aluno|cpf| String(11)|cpf para identificação do discente.|único|
|Aluno|idade| String(10)|Idade do discente que revela se o aluno é menor de idade ou não.|Obrigatório|
| Aluno| endereco| String(50)|Revela endereço do aluno.|Obrigatório|
|Aluno| curso| String(30)| Revela curso do discente.|---------|
|Aluno| turno| String(10)| Mostra o turno em que o discente estuda.|----------|
|Servidor|nome| String(50)| Nome do servidor da instituição.|readOnly|88
|Servidor|idServidor|Int|Identificação do servidor|único|
|Servidor|email_Institucional| String(30)|Email da instituição que cada servidor possui.|readOnly|
|AreaCargo|nomeCargo| String(20)|Revela o cargo o cargo do servidor.|Obrigatório|
|AreaCargo|setor|String(30)|Revela setor onde o servidor atua|Opcional|
|Areacargo|idCargo|Int|De acordo com o cargo identificado, o servidor pode estar limitado à algumas funções.|nivelAcesso|
|Pais/Responsaveis|nome| String(50)|nome do responsável do aluno|Obrigatório|
|Pais/Responsaveis|cpf|String(11)|cpf que identifica o responsável|Único|
|Pais/Responsaveis|e-mail|String(20)|email para que o responsável receba notificações.|-----------|
|Pais/Respoinsaveis|telefone|String(20)| telefone do responsável para contato|-----------|
|Pais/Responsaveis|endereco|String(30)| endereco do responsável|----------|
|Pais/Responsaveis|grau_de_parentesco|String(50)| revela o grau de parentesco do responsável com o discente|---------|
|Penalidades|id_da_penalidade|Int|identificação da penalidade|---------|
|Penalidades|tipo_da_penalidade|String(20)| revela o tipo da penalidade que o discente deve receber de acordo com sua infrações|----------|
|Penalidades|descricao|String(100)| descricão da penalidade aplicada|----------|
|Penalidades|matricula|String(20)|matricula do aluno que receberá a penalidade|----------|
|Penalidades|assinaPenalidade|String(20)| revela quem assina a penalidade|----------|
|Evidencias|anexarEvidencias|--------|Anexa a documentação que servirá como prova|---------|
|Sistema| atualizacoes| String(20)| Mostra a atualização do sistema usado|readOnly|
|Sistema|guardar_dados|Boolean| Guarda os dados|---------|
|Sistema|registroPenalidade|String(50)|O sistema registra a penalidade.|--------|
|Historico|dadosAnteriores| String(100)|Mostra histórico do aluno para consulta.|readOnly|
|Infracao|descricaoInfracao|String(50)| Descreve a infração do aluno|readOnly|
|Infracao|dataInfracao|Date|Data da infração cometida pelo aluno.|readOnly|
|Infracao|tipoInfracao|String(20)| Revela o tipo de infração.|readOnly|
|Infracao|status|String(20)| mostra o status da infração para que seja claro seu tramite|readOnly|

