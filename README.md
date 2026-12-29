# Chatbot de temperatura no Telegram

Bot criado no n8n que responde com a temperatura atual de uma cidade brasileira. Envie `Cidade,UF,BR` ou `Cidade,UF`. O fluxo aceita acentos, maiúsculas e espaços extras.

> 🌤️ A temperatura em Belo Horizonte, MG, é de 25°C.

## 1. Prepare as credenciais

- **`TELEGRAM_BOT_TOKEN`**. Crie um bot com o [@BotFather](https://t.me/BotFather) usando `/newbot`. Guarde o token para cadastrar na credencial **Telegram API** do n8n.
- **`OPENWEATHER_API_KEY`**. Gere a chave no [painel da OpenWeather](https://home.openweathermap.org/api_keys). O nó HTTP Request usa a expressão `={{ $env.OPENWEATHER_API_KEY }}`.

Se for usar o Docker Compose deste repositório, crie um arquivo local `.env` ao lado do `docker-compose.yml` e substitua o valor de exemplo:

```dotenv
OPENWEATHER_API_KEY=sua_chave_aqui
```

O Git ignora o `.env`. Cadastre o token do Telegram diretamente no n8n. Em outra instalação self-hosted, configure `OPENWEATHER_API_KEY` no processo do n8n e defina `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` para habilitar a expressão exigida pelo desafio. Essa configuração permite a leitura das variáveis de ambiente por quem edita workflows, então use uma instância local com acesso restrito.

## 2. Suba o n8n e configure o webhook

1. Com o Docker ativo, execute `docker compose up -d`. Abra <http://localhost:5678> e conclua a configuração inicial da conta local do n8n.
2. Para o Telegram acessar o webhook, use um endereço público HTTPS. Para um teste no Mac, você pode instalar o `cloudflared` com `brew install cloudflared` e iniciar um túnel em outro terminal:

   ```bash
   cloudflared tunnel --url http://127.0.0.1:5678
   ```

3. Adicione o endereço HTTPS impresso pelo túnel em `WEBHOOK_URL` no `.env`, com uma barra final, e adicione `N8N_PROXY_HOPS=1`. Execute `docker compose up -d` novamente. Se o endereço temporário mudar, atualize a configuração e publique o workflow de novo para registrar o webhook atualizado.

[Webhook do Telegram no n8n](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.telegramtrigger/common-issues) · [Cloudflare Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)

## 3. Importe e ative o workflow

1. Crie um workflow no editor do n8n, abra o menu de três pontos e selecione **Import from File**. Escolha [workflow-chatbot-telegram.json](workflow-chatbot-telegram.json).
2. No nó **Telegram Trigger**, crie uma credencial **Telegram API** e cole o token no campo **Access Token**.
3. Selecione a mesma credencial nos nós **Enviar temperatura** e **Enviar erro**.
4. Salve e publique o workflow. Mantenha o n8n e o túnel em execução. Use o modo publicado para testar pelo chat, pois o Telegram registra um webhook por bot.

## 4. Teste no Telegram

| Mensagem | Resultado esperado |
| --- | --- |
| `São Paulo,SP,BR` | Temperatura atual de São Paulo, SP, em °C. |
| `  belo horizonte , mg  ` | Temperatura atual de Belo Horizonte, MG, em °C. |
| `Belém,PA,BR` | Temperatura atual de Belém, PA, em °C. |
| `Cidade Inexistente,SP,BR` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |

## Como funciona

O **Telegram Trigger** recebe a mensagem, o fluxo filtra atualizações sem texto e grava a mensagem na variável interna `queue`. O nó seguinte normaliza essa variável e busca o par cidade e UF em 5.571 registros da base **Localidades do Brasil 2022**, do IBGE, incorporados ao workflow. A tabela contém o nome oficial, a UF e as coordenadas da sede. Por exemplo, `Belém,PA,BR` e `Belém,PB,BR` levam a coordenadas diferentes. [IBGE Localidades do Brasil](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/tipologias-do-territorio/27385-localidades.html) · [Arquivos de origem](https://geoftp.ibge.gov.br/organizacao_do_territorio/estrutura_territorial/localidades/Localidades_do_Brasil/2022/)

O enunciado chama a entrada de `queue`. A OpenWeather documenta `q` para busca por nome e restringe o filtro por estado a localidades dos EUA. Para respeitar as UFs brasileiras, o nó **Consultar OpenWeather** envia `lat` e `lon` para `/data/2.5/weather`, com `units=metric` e `lang=pt_br`. A resposta precisa ter status HTTP 2xx e `main.temp` numérico. O fluxo arredonda a temperatura e envia a mensagem em português. Entradas sem correspondência, respostas inválidas e falhas da consulta seguem para a mensagem de erro. [OpenWeather Current Weather](https://openweathermap.org/api/current)
