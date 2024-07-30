# Obtendo a documentação da api
_Existe duas forma de acessar a documentação das APIs e obter todos os detalhes de schemas, methods, requestBody, responseBody e status:_
- Via request: [http://server:port/context-path/documentation](http://server:port/context-path/documentation)
  - ```server:``` The server name or IP
  - ```port:``` The server port (default 8010)
  - ```context-path:``` The context path of the application (default /api)
  - ![img.png](assets/images/img.png)
- Via UI: [http://server:port/context-path/swagger-ui/index.html](http://server:port/context-path/swagger-ui/index.html)
  - ```server:``` The server name or IP
  - ```port:``` The server port (default 8010)
  - ```context-path:``` The context path of the application (default /api)
  - ![img.png](assets/images/img_0.png)

# Monitorando a aplicação
_Todas as APIs para consultar a saúde/métricas das aplicações/APIs estão disponíveis dentro da collection que pode ser encontrada na seção dos artefatos_

![img_1.png](assets/images/img_1.png)

## Health Check
- Adapter Rest API: ![img_2.png](assets/images/img_2.png)

## Métricas
_As métricas são baseadas na duração média e quantidade de execução para cada endpoint executado._
_Segue alguns exemplos_
- Duração em segundos para o endpoint que Cria Paciente: ![img_3.png](assets/images/img_3.png)
- Quantidade de execuções para o endpoint que Cria Paciente: ![img_4.png](assets/images/img_4.png)

## Stress Test
_Utilizado o K6 para rodar os testes._

_Parametros utilizados: 20000 VUs (Usuários) com uma duração de 60 segundos_

_Cenários: Health check dos adapters, Lista de Médicos_

Para rodar o teste basta entrar na pasta ````/data/stress_test```` a partir do pasta raiz do projeto e rodar os seguintes comandos: ```npm run test```

Após a execução do teste será gerado um html com o consolidado do teste para visualizar basta abrir o arquivo ```summary.html``` localizado na pasta ````/data/stress_test````

![img_5.png](assets/images/img_5.png)

## Analisando o log da aplicação via docker
- 1 - Será dicionado futuramente

## Acessando o prometheus
- 1 - Será dicionado futuramente

## Acessando o grafana
- 1 - Será dicionado futuramente

# Cobertura de Teste Unitário
- 1 - Será dicionado futuramente
