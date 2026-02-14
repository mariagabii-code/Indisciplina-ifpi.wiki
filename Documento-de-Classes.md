# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de classes
Segue abaixo o diagrama de classes.
<img width="761" height="1093" alt="DiagramaDeClasse drawio" src="https://github.com/user-attachments/assets/e7394bcd-187a-4aec-8e10-bfcb5e43bd86" />



# 3. Catálogo de Classes


A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuario|A classe é uma Superclasse abstrata, que servirá de base sendo classe mãe das classes Aluno, Servidor e Pais/Responsaveis.|cpf, login|
|Aluno|Subclasse de Usuario. Faz a representação do discente que cometeu infração.|matricula, nome, cpf, idade, curso,e-mail| 
|Servidor| Subclasse de Usuario. Representa os servidores que executarão seus papéis desde o acontecimento da infração até a execução da penalidade.|nome, idServidor|
|Pais/Responsaveis|Subclasse de Usuario. Representa o pai ou qualquer outro responsável do discente que cometeu infração.|nome, cpf, email, grau de parentesco.|
|Areacargo|Classe que representa os setores e cargos envolvidos como a direção geral por exemplo, que terão participação ativa na problematica da Instituição.| nomeCargo, setor.|
|Penalidades| Classe representativa de todo o tramite para a realização da penalidade ao discente.| id_da_penalidade, tipo_da_penalidade, descricao.|
| Assinatura | Classe inteiramente relacionada a área da assinatura no sistema.| IdAssinatura, Responsavel.|
|Evidencias| Classe responsável por fornecer provas suficientes para que a penalidade seja aplicada corretamente.| anexarEvidencias.|
|Sistema| Classe que representa o sistema como um todo que será criado para facilitar as tramitações das infrações e a execução das penalidades, trazendo rapidez em sua execução.|registroPenalidade|
|Infracao| Classe representativa das infrações cometidas pelo aluno, mostrando etapas como sua descrição, data da infração cometida, por exemplo.|descricaoInfracao, dataInfracao, tipoInfracao, status, hora.|
|Historico| Classe responsável por guardar todo o histórico do aluno para devidas consultas quando necessário.| dadosAnteriores|
|Notificacao| Classe resonsável pela notificação ao pai ou responsável.| Id_notificacao, Data, Status, Mensagem.|
|Tipo Infracao| CLasse responsável pelo tipo específico da infracao, e esta classe ajuda a classe Infracao para melhor compreensão.| IdTipoInfracao, Descricao, Gravidade.|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Usuario|senha|String(20)|senha individual de cada usuário.|-------|
|Usuario|cpf|String(11)|cpf para identificação do usuário.|Único|
|Usuario|login|String(10)|login individual do sistema.|------|
|Aluno|nome|String(50)|nome do discente que terá cometido a infração.|Obrigatório|
|Aluno|matricula|String(50)|matricula de identificação do discente.|único|
|Aluno|cpf| String(11)|cpf para identificação do discente.|único|
|Aluno|idade| String(10)|Idade do discente que revela se o aluno é menor de idade ou não para saber se o pai\responsável precisa ter ciência do acontecido ou se somente o aluno pode estar resolvendo junto com a Instituição a sua situação .|Obrigatório|
|Aluno| endereco| String(50)|Revela endereço do aluno.|Obrigatório|
|Aluno| curso| String(30)| Revela curso do discente para melhor identificação.|---------|
|Aluno| turno| String(10)| Mostra o turno em que o discente estuda também para melhor identificação.|----------|
|Aluno| e-mail| String(50)| email do aluno|Obrigatório|
|Servidor|nome| String(50)| Nome do servidor da instituição.|readOnly|88
|Servidor|idServidor|Int|Identificação do servidor|único|
|Servidor|email_Institucional| String(30)|Email da instituição que cada servidor possui.|-------|
|AreaCargo|nomeCargo| String(20)|Revela o cargo do servidor.|Obrigatório|
|AreaCargo|setor|String(30)|Revela setor onde o servidor atua.|Opcional|
|Areacargo|idCargo|Int|De acordo com o cargo identificado, o servidor pode estar limitado à algumas funções.|nivelAcesso|
|Pais/Responsaveis|nome| String(50)|nome do responsável do aluno|Obrigatório|
|Pais/Responsaveis|cpf|String(11)|cpf que identifica o responsável|Único|
|Pais/Responsaveis|e-mail|String(20)|email para que o responsável receba notificações.|-----------|
|Pais/Respoinsaveis|telefone|String(20)| telefone do responsável para contato|-----------|
|Pais/Responsaveis|endereco|String(30)| endereco do responsável|----------|
|Pais/Responsaveis|grau_de_parentesco|String(50)| revela o grau de parentesco do responsável com o discente|---------|
|Penalidades|id_da_penalidade|Int|identificação da penalidade|---------|
|Penalidades|tipo_da_penalidade|String(20)| revela o tipo da penalidade que o discente deve receber de acordo com suas infrações|----------|
|Penalidades|descricao|String(100)| descricão da penalidade aplicada|----------|
|Penalidades|matricula|String(20)|matricula do aluno que receberá a penalidade|----------|
|Penalidades|assinaPenalidade|String(20)| revela quem assina a penalidade|----------|
|Assinatura|IdAssinatura|Int|Identificacao da respectiva assinatura|Obrigatório|
|Assinatura|Responsavel| String(100)| Revela quem assinou a documentação| obrigatório|
|Evidencias|anexarEvidencias|--------|Anexa a documentação que servirá como prova|---------|
|Sistema| atualizacoes| String(20)| Mostra a atualização do sistema usado|------|
|Sistema|guardar_dados|Boolean| Guarda os dados|---------|
|Sistema|registroPenalidade|String(50)|Registro da penalidade no sistema.|--------|
|Notificacao|Id_notificacao| Int| Identificacao da notificacao para melhor controle.|Obrigatório|
|Notificacao|Data|date| Mostra a data da notificacao enviada ao pai/responsável.| Obrigatório|
|Notificacao| Mensagem| String(1000)| Mensagem enviada para notificar ao pai/responsável da infração cometida pelo aluno| Obrigatório|
|Notificacao| Status |Booleano| revela o status da notificacao enviada ao pai, se foi recebida ou não. Isso garantiria o aviso ao pai.| Obrigatório|
|Historico|dadosAnteriores| String(100)|Mostra histórico do aluno para consulta caso seja necessário.|-------|
|Tipo Infracao | IdTipoInfracao| Int| Identificacao do tipo da infracao cometida| Obrigatório|
|Tipo Infracao| nome| String(50)| Mostra a infracao cometida| Obrigatório|
|Tipo Infracao| Descricao| String(100)| Descreve de forma detalhada o tipo de Infracao cometida|Obrigatório|
|Tipo infracao| Gravidade| String(50) | Revela a gravidade do tipo de infracao cometida|Opcional|
|Infracao|descricaoInfracao|String(50)| Descreve a infração que o aluno veio a cometer.|------|
|Infracao|dataInfracao|Date|Data da infração cometida pelo aluno para um controle melhor de quando cada situação ocorreu.|------|
|Infracao|tipoInfracao|String(20)| Revela o tipo de infração.|------|
|Infracao|status|String(20)| Mostra o status da infração para que seja claro seu tramite a todos que precisam saber de seu respectivo andamento.|----|
|Infracao| Hora|Time| Mostra a hora exata da infracao cometida pelo aluno, sendo registrada pelo prof que presenciou a infracao cometida|Obrigatório|

