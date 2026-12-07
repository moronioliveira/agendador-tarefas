# 🗓️ Serviço de Agendamento de Tarefas

Microsserviço responsável pelo **CRUD de tarefas agendadas** do ecossistema *Agendador de Tarefas*. Cada tarefa pertence a um usuário (identificado pelo e-mail contido no JWT), tem data do evento e um status de notificação (`PENDENTE`, `NOTIFICADO`, `CANCELADO`).

> Parte de um sistema com 4 repositórios: [`usuario`](https://github.com/moronioliveira/usuario) · [`agendador-tarefas`](https://github.com/moronioliveira/agendador-tarefas) (este) · [`notificacao`](https://github.com/moronioliveira/notificacao) · [`bff-agendador-tarefas`](https://github.com/moronioliveira/bff-agendador-tarefas). O diagrama do sistema completo está no README do BFF.

## Como uma requisição é processada

```mermaid
flowchart LR
    C([Cliente]) -->|"POST /tarefas<br/>Authorization: Bearer JWT"| F

    subgraph AG["agendador-tarefas :8081"]
        F["JwtRequestFilter<br/>extrai o e-mail do token"] --> UDS["UserDetailsServiceImpl"]
        UDS -->|"Feign: GET /usuario?email="| UC[["UsuarioClient"]]
        F --> CT["TarefasController"] --> SV["TarefasService<br/>(regras + conversores)"] --> RP["TarefasRepository"]
    end

    UC -.->|"HTTP + mesmo token"| US["usuario :8080"]
    RP --> M[("MongoDB<br/>coleção tarefa")]
```

1. O filtro lê o `Authorization`, extrai o e-mail do JWT e valida assinatura e expiração.
2. Para montar o usuário autenticado, o serviço **consulta o serviço de usuário via OpenFeign** repassando o token — o agendador não guarda nem duplica dados de usuário.
3. O service grava a tarefa já com `emailUsuario` (vindo do token, nunca do corpo), `dataCriacao` e status `PENDENTE`.

## Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| **MongoDB para tarefas** | Tarefa é um documento autocontido, sem joins, que muda de formato com facilidade. Consultas por e-mail e por período (`findByDataEventoBetween`) são simples. Já o usuário, relacional, ficou em PostgreSQL — *persistência poliglota* escolhida por tipo de dado. |
| **OpenFeign para falar com o serviço de usuário** | Cliente HTTP declarativo (uma interface), fácil de ler e de trocar por *service discovery* depois. |
| **E-mail do dono vem do JWT, não do payload** | Impede que um usuário crie ou liste tarefas em nome de outro só alterando o JSON. |
| **Status como `enum` (`PENDENTE/NOTIFICADO/CANCELADO`)** | Estados válidos explícitos; `PATCH /tarefas` muda só o status, sem reenviar a tarefa inteira. |
| **Converters separados (`TarefasConverter`, `TarefaUpdateConverter`)** | Update parcial: só os campos enviados sobrescrevem a entidade, e a entidade nunca sai pela API (DTOs). |
| **Segurança stateless** | Sem sessão; escala horizontalmente. |
| **Gradle + CI no GitHub Actions** | Todo PR para `main` compila e roda testes (`.github/workflows/gradle.yml`). |

## Stack

Java 21 · Spring Boot 4 · Spring Security + JWT · Spring Data MongoDB · Spring Cloud OpenFeign · Lombok · Gradle · GitHub Actions

## Endpoints (todos exigem `Authorization: Bearer <token>`)

| Método | Rota | O que faz |
|---|---|---|
| POST | `/tarefas` | Cria tarefa para o usuário do token |
| GET | `/tarefas` | Lista as tarefas do usuário do token |
| GET | `/tarefas/eventos?dataInicial=&dataFinal=` | Lista tarefas num período (ISO `date-time`) |
| PUT | `/tarefas?id=` | Atualiza campos da tarefa |
| PATCH | `/tarefas?id=&status=` | Altera o status da notificação |
| DELETE | `/tarefas?id=` | Remove a tarefa |

## Como rodar localmente

Pré-requisitos: **JDK 21**, **MongoDB** e o serviço [`usuario`](https://github.com/moronioliveira/usuario) rodando em `localhost:8080`.

```bash
docker run -d --name mongo-tarefas -p 27017:27017 mongo:7

git clone https://github.com/moronioliveira/agendador-tarefas.git
cd agendador-tarefas
export JWT_SECRET="a-mesma-chave-usada-no-servico-usuario"   # obrigatória
# opcionais: MONGODB_URI (padrão mongodb://localhost:27017/db_agendador), USUARIO_URL (padrão localhost:8080)

./gradlew bootRun        # http://localhost:8081
```

Configuração em `src/main/resources/application.properties`, lida das variáveis `JWT_SECRET`, `MONGODB_URI` e `USUARIO_URL`; `server.port=8081`. O `JWT_SECRET` precisa ser **o mesmo** do serviço `usuario`, porque o token é emitido lá e validado aqui.

Fluxo de teste: crie um usuário e faça login no serviço `usuario`, depois:

```bash
curl -X POST localhost:8081/tarefas \
  -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" \
  -d '{"nomeTarefa":"Reunião","descricao":"Alinhamento semanal","dataEvento":"10-01-2027 09:00:00"}'
```

## Estado atual e próximos passos

- [ ] **Disparo automático de lembretes:** o serviço [`notificacao`](https://github.com/moronioliveira/notificacao) já envia o e-mail; falta um job `@Scheduled` aqui que busque tarefas `PENDENTE` do período, chame a notificação e marque `NOTIFICADO`.
- [x] Chave JWT e URLs de Mongo/usuário vindas de variáveis de ambiente (sem segredo no código).
- [ ] Garantir que apenas o dono da tarefa possa alterar/remover (`id` + `emailUsuario`).
- [ ] Testes automatizados da regra de negócio.
- [ ] Dockerfile e `docker-compose` unindo os 4 serviços.
