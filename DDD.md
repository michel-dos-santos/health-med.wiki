# DDD
## Dicionário de linguagem Ubíqua

|Termo| Significado                                                                                                                                                                                                                                                                                               |
|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Paciente| Indivíduo que recebe cuidados médicos e atenção em uma consulta online. Esses cuidados podem incluir diagnóstico, tratamento, reabilitação e cuidados paliativos.                                                                                                                                         |
|Médico| Profissional de saúde qualificado e licenciado que fornece cuidados medicos aos pacientes em um ambiente de consulta online                                                                                                                                                                               |
|Telemedicina ou Teleconsulta| Forma de prestar cuidados de saúde à distância, utilizando tecnologias digitais. Ela permite consultas e diagnósticos por videoconferência, troca de informações médicas e análise de resultados de exames. A telemedicina oferece acessso remoto a médicos e pacientes, além do acompanhamento contínuo. |
|Prontuário Eletrônico| Lugar onde é armazenada informações sobre a saúde de um paciente, usado por profissionais de saúde para registrar informações como histórico médico, exames, cartão de vacinas, diagnósticos, tratamentos entre outros registros médicos.                                                                 |
|Exames| Procedimento realizado por um profissional de saúde para avaliar o estado de saúde de um paciente. Os exames médicos podem ser usados para diagnosticar doenças, monitorar a saúde de um paciente e avaliar a eficácia do tratamento.                                                                     |
|Cartão de vacinas| Documento que registra as vacinas que uma pessoa recebeu, com ele é possível rastrear o histórico de vacinação de uma pessoa e garantir que ela esteja protegida contra doenças evitáveis por vacinas.                                                                                                    |
|CRM| Conselho Regional de Medicina, órgão estadual que regulamenta a prática médica no Brasil. Para exercer a medicina no Brasil, é obrigatório que o médico seja registrado no CRM do estado em que atua, com isso o médico terá um número de registro possibilitando exercer a sua especialidade.            |
|Agendamento de consultas| Ato de agendar uma teleconsulta para um determinado médico em uma data e hora especifica com base na disponibilidade da agenda do médico em questão.                                                                                                                                                      |
|Histórico médico| Lugar onde é armazenada um resumo abrangente das informações de saúde de um paciente ao longo de sua vida, como exames, cartão de vacinas dados gerais sobre alergias, altura, peso, tipo sanguíneo entre outras informações relevantes apenas ao paciente                                                |

## Mapeamento de domínios
* **Domínio** - Consulta Médico/Paciente de forma digital (online)

|Subdomínio|Descrição|
|---|---|
|Principal|Agendamento e consultas médicas|
|Genérico|Sistema de pagamento|
|Suporte|Gerenciamento dos pacientes; Gerenciamento dos médicos; Gerenciamento de prontuário eletrônico|

## Diagramas
[![Alternative Text](assets/ddd/context-map.drawio.svg)](assets/ddd/context-map.drawio.svg)
[![Alternative Text](assets/ddd/bounded-context.drawio.svg)](assets/ddd/bounded-context.drawio.svg)
[![Alternative Text](assets/ddd/domain-storytelling.drawio.svg)](assets/ddd/domain-storytelling.drawio.svg)