*Todas as APIs estão disponibilizadas na sessão de [artefatos](https://github.com/michel-dos-santos/health-med/wiki/Artefatos)*
# Cadastrando e Autenticando um paciente

*Para que seja possível usar a api o paciente precisa se cadastrar.*
1 - Localize a API Criar Paciente
2 - Como requisito esta API necessita que sejá informada o nome, cpf, email, telefone e a senha do paciente
![img.png](assets/images/img_api_0.png)
3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio o cadastro do paciente será criado, caso contrario a API retornará o que aconteceu de errado.
4 - Após a criação do cadastro execute a API Identificar Paciente, nesta API deverá ser informado o usuário e a senha o resultado será algo parecido com:
![img_1.png](assets/images/img_api_1.png)

# Buscando por Médicos
1 - Localize a API Consulta Médicos e execute-a
![img_2.png](assets/images/img_api_2.png)

# Cadastrando horários disponíveis para consulta
1 - Localize a API Disponibilizar horário de consulta médica
2 - Informe a data e hora que deseja cadastrar e o CRM do médico e execute a API
![img_3.png](assets/images/img_api_3.png)

# Editando horários disponíveis para consulta
1 - Localize a API Atualizar horário disponível da agenda pelo Médico
2 - Informe o id da agenda que deseja atualizar e o nova data e hora que deseja e execute a API
![img_4.png](assets/images/img_api_4.png)

# Agendando uma consulta
1 - Localize a API Agendar consulta médica
2 - Informe o número do CRM do médico e a data e hora que deseja realizar a consulta e execute a API
![img_5.png](assets/images/img_api_5.png)

# Consultando agendamentos pendentes de aprovação pelo médico
1 - Localize a API Consulta agenda médica pendente de aprovação
![img_6.png](assets/images/img_api_6.png)

# Aceitando ou recusando um agendamento
1 - Localize as APIs Aceita agendamento pelo Médico ou Recusa agendamento pelo Médico
2 - Informe a identificação do agendamento e o status ACEITA ou RECUSADA e execute-a
![img_7.png](assets/images/img_api_7.png)