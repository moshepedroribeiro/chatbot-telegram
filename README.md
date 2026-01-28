# Instruções para rodar o projeto

Dentro do `docker-compose.yml` tem o serviço do ngrok. Descomente o serviço para poder rodar.

Para que o projeto possa rodar, será necessário adicionar as seguintes variáveis de ambiente no arquivo `.env` criado:
    - NGROK_AUTHTOKEN=<seu-token>
    - NGROK_URL_WITHOUT_PROTOCOL=<sua-url-ngrok-sem-protocolo-https>
    - NGROK_URL=<sua-url-ngrok>

A chave de API já está no projeto configurada, não será necessário adicionar, pois a API da OpenWeather solicita que ela seja enviada no body da aplicação então ela está fixada lá. A chave de API estará ativa até o final do Módulo, a fins de teste.


Para a chave do Telegram, precisa adicionar as credencias de `Telegram API`

Para executar o Workflow:
    - Após configurar o Docker, subir os container com `docker compose up -d`
    - depois utilizar sua url do ngrok que você setou para abrir o N8N.
    - Importe o arquivo JSON `workflow-chatbot-telegram.json` para o Workflow
    - Rode o Workflow clicando em `Execute Workflow`

Com o workflow rodando, você pode Usar como exemplo a cidade `São Paulo, SP` que deveremos ter o retorno: 🌤️ A temperatura em São Paulo, SP é de 22.6°C.

