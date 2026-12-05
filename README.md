# RateLimit API

Uma API simples desenvolvida para estudar e testar o funcionamento de **Rate Limiting baseado no endereço IP**.

O projeto possui diferentes endpoints, cada um com seu próprio limite de requisições e intervalo de tempo.

## Funcionalidades

* Rate limit baseado no IP do usuário
* 3 endpoints com diferentes limites de requisições
* Controle do tempo de cada limite
* Contagem de requisições por endpoint
* Contagem de requisições por IP
* Página para visualizar as estatísticas das requisições
* Resposta `429 Too Many Requests` quando o limite é atingido

## Tecnologias

* Python.
* FastAPI.
* HTML.
* CSS.
* JavaScript.

Este projeto foi desenvolvido como um exercício para entender melhor como funciona o **Rate Limiting**, controle de requisições e identificação de usuários através do endereço IP.

O projeto também foi utilizado para praticar a criação de APIs e o monitoramento das requisições realizadas em diferentes endpoints.
