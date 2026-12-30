# ShortBot — Pipeline Automatizado de Métricas, Webhooks e Publicação via APIs

Sistema em **Python** para automação ponta a ponta de coleta de métricas, processamento de mídia em lote, orquestração via **n8n** (webhooks) e agendamento de publicações em plataformas externas por meio de APIs REST e OAuth 2.0.

## Visão Geral da Arquitetura

O projeto estrutura um fluxo automatizado em etapas desacopladas:

1. **Coleta e Retroalimentação de Indicadores:** raspagem e consolidação periódica de estatísticas de desempenho (visualizações, curtidas e comentários) para orientar decisões dos próximos ciclos.
2. **Orquestração por APIs de IA:** geração estruturada de roteiros e metadados em JSON com separação de papéis entre modelos e fallback automático entre provedores de síntese de voz (ElevenLabs, OpenAI TTS e Edge-TTS).
3. **Processamento e Agendamento em Lote:** montagem automatizada de vídeo/áudio com controle de intervalos de publicação e suporte a execução manual, agendada ou em modo *dry-run*.
4. **Gateway de Webhooks (`n8n`):** exposição de endpoints HTTP locais para disparo agendado de coleta de métricas, envio de relatórios semanais e geração em lote.

## Stack Tecnológico

- **Linguagem:** Python 3.10+
- **Integrações & APIs:** REST APIs, OAuth 2.0 (YouTube Data API / TikTok), APIs de LLM e TTS com fallback
- **Orquestração & Dados:** n8n, Webhooks HTTP, JSON, logs estruturados

## Gateway de Webhooks (`webhook_server.py`)

Para integração com fluxos agendados no **n8n**, inicie o servidor local (porta `8089`):

```powershell
python youtube-shorts-automation/webhook_server.py
```

| Endpoint | Função |
|---|---|
| `GET /run` | Executa o coletor de estatísticas (`scrape_all_stats.py`) de forma síncrona e retorna os indicadores consolidados. |
| `GET /generate` | Aciona de forma assíncrona o lote semanal (`main.py --auto 5 --um-por-dia`), retornando `202 Accepted` e registrando o progresso em `youtube-shorts-automation/logs/weekly_generation.log`. |

## Uso via CLI

### Pipeline Principal (`main.py`)

```powershell
# Execução sob demanda sem publicação externa (teste local)
python main.py --tema "Produtividade e automação" --sem-upload

# Execução automatizada em lote com agendamento diário
python main.py --auto 5 --um-por-dia

# Agendamento em horários específicos
python main.py --auto 3 --agendar 08:00,14:00,20:00
```

### Publicação em Lote de Arquivos Existentes (`upload_existing.py`)

```powershell
# Simulação de metadados e fila sem consumo de cota (dry-run)
python youtube-shorts-automation/upload_existing.py --pasta "pasta_com_videos" --sem-upload

# Publicação agendada em lote com intervalo fixo entre envios
python youtube-shorts-automation/upload_existing.py --pasta "pasta_com_videos" --agendar-lote-inicio "2026-06-01T08:00:00Z" --intervalo-horas 4
```

## Configuração

- Defina as credenciais de API no arquivo `.env` local (não versionado).
- Para integração com o YouTube, forneça o arquivo OAuth `client_secrets.json` localmente conforme a documentação da API do Google.
