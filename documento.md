# Desafio Full Cycle - Sistema de Temperatura por CEP com OpenTelemetry/Zipkin

Este projeto implementa dois serviços em Go (Service A e Service B) para consultar a temperatura com base em um CEP, aplicando Tracing Distribuído com OpenTelemetry (OTEL) e Zipkin.

## Estrutura do Projeto

- **service-a**: Responsável por receber o input (`{ "cep": "..." }`), validar e encaminhar a requisição para o Service B. Implementa instrumentação OTEL para requisições de entrada e saída.
- **service-b**: Responsável pela orquestração, buscando a cidade (ViaCEP) e a temperatura (WeatherAPI), realizando as conversões (C, F, K) e respondendo. Implementa Spans para medir as latências das chamadas externas.
- **docker-compose.yml**: Define os três serviços (Service A, Service B, Zipkin).

## Requisitos

1.  **Go Lang** (para o desenvolvimento local, embora o Docker ocupe-se do ambiente de execução).
2.  **Docker** e **Docker Compose**.
3.  **Chave da WeatherAPI**: Você precisará de uma chave (API Key) da WeatherAPI.

## Como Rodar o Projeto

### 1. Obter a Chave da WeatherAPI

Registre-se no [WeatherAPI](https://www.weatherapi.com/) e obtenha sua chave.

### 2. Configurar o Docker Compose

Abra o arquivo `docker-compose.yml` e substitua `SUA_CHAVE_AQUI` na seção `service-b` pela sua chave real da WeatherAPI:

```yaml
  service-b:
    # ...
    environment:
      - WEATHERAPI_KEY=SUA_CHAVE_AQUI # <-- SUBSTITUA AQUI
      - OTEL_EXPORTER_ZIPKIN_ENDPOINT=http://zipkin:9411/api/v2/spans
    # ...


### EXECUÇÃO

docker-compose up --build

Os serviços estarão rodando nas seguintes portas:

Serviço	Porta	Função
Service A	localhost:8080	Endpoint Principal
Service B	localhost:8081	Serviço Interno
Zipkin UI	localhost:9411	Visualizador de Traces

Testar a Aplicação
Use o curl ou um cliente HTTP (como Postman/Insomnia) para enviar uma requisição para o Service A na porta 8080.

Exemplo de Sucesso (CEP Válido)

curl -X POST http://localhost:8080/ -H "Content-Type: application/json" -d '{"cep": "01001000"}'

Response (HTTP 200):

{
    "city": "São Paulo",
    "temp_C": 28.5,
    "temp_F": 83.3,
    "temp_K": 301.5
}

Exemplo de Falha (CEP Inválido - Formato)

curl -X POST http://localhost:8080/ -H "Content-Type: application/json" -d '{"cep": "123"}'

Response (HTTP 422):

{
    "message": "invalid zipcode"
}

Exemplo de Falha (CEP Não Encontrado)

curl -X POST http://localhost:8080/ -H "Content-Type: application/json" -d '{"cep": "99999999"}'

Response (HTTP 404):

{
    "message": "can not find zipcode"
}

Visualizar o Tracing no Zipkin

Acesse a interface do Zipkin em: http://localhost:9411

Você verá traces completos que mostram o fluxo:

Service A (Incoming Request)

Service A (processCEPHandler - Span pai)

Service A -> Requisição HTTP para Service B (propagação de contexto)

Service B (getWeatherHandler - Span pai)

Service B (getCityFromCEP - Span para ViaCEP)

Service B (getTemperature - Span para WeatherAPI)

Os spans 5 e 6 irão medir o tempo de resposta exato de cada API externa.

Observações de Desenvolvimento
OTEL Context Propagation: O Service A utiliza otelhttp.NewHandler e otelhttp.DefaultClient juntamente com propagation.TraceContext{} para garantir que o trace context seja injetado nos headers da requisição HTTP (W3C Trace Context) e, assim, o Service B consiga continuar o mesmo trace.

Spans Detalhados: No Service B, criamos spans específicos (getCityFromCEP, getTemperature) para isolar e medir o tempo de resposta de cada API externa, como solicitado.

Tratamento de Erros: O código lida com os três cenários de erro solicitados: formato inválido (422), CEP não encontrado (404) e erros internos/APIs (500).




