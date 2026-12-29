# AVM - Analise de Video para Monitoramento

## English — AVM: real-time video analytics MVP

An independent portfolio application demonstrating how to connect a test RTSP video source to web-accessible previews and configurable computer vision rules. It illustrates backend service design, runtime coordination, detector integration, user-scoped data and event evidence.

### Engineering highlights

- **Video:** OpenCV-backed RTSP processing with WebSocket JPEG preview.
- **Analytics:** configurable regions of interest, schedules and occupancy/dwell conditions; optional Ultralytics YOLO person detection with CPU or NVIDIA GPU selection.
- **Backend:** Python, FastAPI, per-camera runtime and analytics managers.
- **Data and identity:** JSON storage for local development or PostgreSQL with Docker Compose; Google OAuth for the authenticated demonstration.
- **Events:** snapshots and optional email delivery, with user-scoped configuration and event history.

```mermaid
flowchart LR
    A[Authorized RTSP test stream] --> B[RuntimeManager]
    B --> C[FastAPI WebSocket preview]
    B --> D[PeopleDetector - optional YOLO]
    D --> E[AnalysisManager]
    E --> F[Event evidence and metadata]
    F --> G[JSON or PostgreSQL]
    F --> H[Optional evidence email]
    C --> I[Browser UI]
```

### Recruiter walkthrough

1. Review `app/main.py` for API, authentication, WebSocket and application-lifecycle boundaries.
2. Review `app/detectors.py` for optional detector initialization and CPU/GPU selection.
3. Follow the local or Docker instructions below; use an authorized test stream or non-sensitive sample source.
4. Configure a region and rule, inspect the preview and examine event handling. When the detector is unavailable, the app can show preview/ROI but detections remain empty.

**Status:** MVP for demonstration, not a certified production surveillance product. A real deployment requires security and privacy review, properly configured authentication, secrets, TLS, access controls and retention. No company production credentials or proprietary SDKs are required for this public project. Avoid exposing live feeds, biometric data or third-party footage without valid authorization.

[Project case study](https://elineison.github.io/#avm) · [Elevator event-processing demo](https://github.com/Elineison/elevator-dwell-analytics) · [VMS observability demo](https://github.com/Elineison/vms-ops-health-dashboard)

---

## Português — documentação técnica e instalação

MVP autoral para demonstrar analise de video CFTV por RTSP.

Os sistemas usados como referencia operacional usam SDKs/sidecars especificos por fabricante. Este MVP usa RTSP de proposito para facilitar demonstracao em portfolio, reduzir dependencias e permitir testar com cameras, NVRs ou streams de exemplo de diferentes marcas.

Importante: quem acessa o RTSP e o backend, nao o navegador. Para testar cameras do cliente, rode o backend dentro da rede do cliente ou garanta VPN/roteamento ate a rede das cameras.

O sistema permite cadastrar uma camera por URL RTSP, abrir preview via WebSocket e configurar duas analises:

- Intrusao fora do horario permitido em uma area da imagem.
- Grupo parado/conversando: quantidade configuravel de pessoas, inclusive 1 pessoa, dentro da area por mais de um tempo configuravel.
- Snapshot JPEG da ocorrencia como evidencia visual.
- Recortes opcionais das pessoas que geraram o alerta, salvos junto do evento.
- Envio opcional da evidencia por e-mail quando SMTP estiver configurado.

Este projeto foi desenhado para portfolio e demonstracao comercial. Ele nao depende de SDK proprietario, bancos reais, credenciais da Locktec, modelos privados ou dados de producao.

## Stack

- FastAPI
- OpenCV
- WebSocket JPEG
- Ultralytics YOLO opcional
- Frontend vanilla HTML/CSS/JS
- Docker com CUDA para demo com GPU NVIDIA

## Rodando localmente

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8088
```

Acesse:

```text
http://127.0.0.1:8088
```

Para testar a tela de entrada/cadastro Google sem depender do login durante o desenvolvimento:

```text
http://127.0.0.1:8088/?login=preview
```

## Rodando com Docker + CUDA

Pre-requisitos no host:

- Driver NVIDIA instalado.
- Docker Engine.
- NVIDIA Container Toolkit.
- `nvidia-smi` funcionando.

Suba o MVP:

```bash
docker compose up -d --build
```

Com GPU NVIDIA:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

Acesse:

```text
http://127.0.0.1:8088
```

Para acessar pela rede:

```text
http://IP_DO_SERVIDOR:8088
```

Veja mais em [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Login, LGPD e Trial

O MVP usa login Google via OpenID Connect/OAuth. Configure:

```text
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
VMS_SESSION_SECRET=valor-longo-aleatorio
VMS_ADMIN_TOKEN=valor-longo-aleatorio
VMS_ADMIN_EMAILS=seu-email@gmail.com
VMS_SMTP_HOST=smtp.gmail.com
VMS_SMTP_PORT=587
VMS_SMTP_USER=seu-email@gmail.com
VMS_SMTP_PASSWORD=senha-de-app-do-google
VMS_SMTP_FROM=seu-email@gmail.com
VMS_SMTP_TLS=1
```

Use `.env.example` como base, sem versionar o `.env` real.

Cada e-mail autenticado tem cameras, configuracoes, eventos e snapshots separados. O trial padrao e de 7 dias por e-mail.

E-mails em `VMS_ADMIN_EMAILS` entram como administradores e nao ficam limitados ao trial. Todos os demais e-mails entram automaticamente na regra de trial de 7 dias.

Para testar o fluxo real do usuario, configure `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` e SMTP. Nao use `VMS_DEV_AUTH_EMAIL` na demo real, porque ele cria uma sessao local e pula o login Google.

Em desenvolvimento, `VMS_DEV_AUTH_EMAIL=seu-email@gmail.com` ainda pode ser usado apenas para validar preview, ROI e analises rapidamente.

Resetar trial:

```bash
python -m app.admin_cli --data-dir ./data reset-trial cliente@gmail.com --days 7
```

Apagar usuario e permitir novo cadastro limpo:

```bash
python -m app.admin_cli --data-dir ./data delete-user cliente@gmail.com
```

## Detector

Por padrao, se `ultralytics` estiver instalado e houver modelo disponivel, o backend usa YOLO para detectar pessoas. Caso contrario, o sistema continua subindo e mostra preview/ROI, mas as deteccoes ficam vazias.

Para usar YOLO:

```bash
pip install -r requirements-yolo.txt
export VMS_YOLO_MODEL=yolov8n.pt
```

O arquivo `.pt` nao deve ser versionado.

Na primeira execucao com `yolov8n.pt`, o Ultralytics pode baixar o modelo publico automaticamente. Para demonstracoes sem internet, coloque o arquivo do modelo localmente e aponte `VMS_YOLO_MODEL=/caminho/modelo.pt`.

## Banco de dados

No Docker, o sistema sobe com PostgreSQL local automaticamente. O Compose cria:

- container `portfolio-vms-postgres`;
- banco `avm`;
- usuario `avm`;
- volume local `postgres-data`.

Cada computador onde a demo for instalada passa a ter seu proprio banco local, com usuarios, cameras, configuracoes, trial e eventos daquela instalacao.

Em execucao local sem `VMS_DATABASE_URL`, o app ainda usa `data/store.json` para acelerar desenvolvimento. Isso e suficiente para testes de bancada, mas nao e o ideal para uma demo autenticada com varios clientes.

Recomendacao para demo real:

- Usar PostgreSQL local via Docker Compose.
- Manter usuarios, cameras, configuracoes, trial, eventos e snapshots indexados por `user_id`.
- Deixar snapshots no volume `data/events/` ou storage equivalente, salvando no banco apenas metadados e caminho do arquivo.

SQLite tambem funcionaria para uma demo local simples, mas PostgreSQL deixa o sistema mais proximo de um produto SaaS multiusuario.

## Como testar em um PC de cliente

1. Instalar Docker no PC/notebook.
2. Se houver GPU NVIDIA, instalar driver NVIDIA e NVIDIA Container Toolkit.
3. Configurar `.env` com Google OAuth, e-mail SMTP, `VMS_SESSION_SECRET`, `VMS_ADMIN_TOKEN`, `VMS_ADMIN_EMAILS` e senha do Postgres.
4. Subir:

```bash
docker compose up -d --build
```

5. Com GPU NVIDIA:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

6. Abrir:

```text
http://IP_DO_PC:8088
```

7. Fazer login Google.
8. Cadastrar a URL RTSP da camera local do cliente.
9. Editar ROI, desenhando quantos pontos quiser; clique com botao direito em um ponto para remover.
10. Clicar em `Salvar ROI` ou `Aplicar análise` para persistir a area no backend.
11. Opcionalmente ativar `Capturar rosto/recorte no alerta`.
12. Ativar as analises, configurar horarios/quantidade/tempo e clicar em `Aplicar análise`.

O backend detecta CUDA automaticamente quando `VMS_YOLO_DEVICE=auto`; se nao houver GPU compativel, usa CPU.

## Variaveis uteis

```text
VMS_DATA_DIR=./data
VMS_DATABASE_URL=postgresql://avm:senha@127.0.0.1:5432/avm
POSTGRES_DB=avm
POSTGRES_USER=avm
POSTGRES_PASSWORD=senha
VMS_SESSION_TIMEOUT_S=300
VMS_YOLO_MODEL=yolov8n.pt
VMS_ANALYSIS_FPS=2
VMS_YOLO_DEVICE=auto
VMS_SESSION_SECRET=troque-este-valor
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
VMS_ADMIN_EMAILS=seu-email@gmail.com
VMS_SMTP_HOST=smtp.gmail.com
VMS_SMTP_PORT=587
VMS_SMTP_USER=seu-email@gmail.com
VMS_SMTP_PASSWORD=senha-de-app-do-google
VMS_SMTP_FROM=seu-email@gmail.com
VMS_SMTP_TLS=1
```

## Evidencias e e-mail

Quando uma regra dispara, o backend salva um snapshot com overlay em:

```text
data/events/
```

Se SMTP estiver configurado, o sistema envia a evidencia para o e-mail autenticado pelo Google. Configure:

```text
VMS_SMTP_HOST=smtp.gmail.com
VMS_SMTP_PORT=587
VMS_SMTP_USER=seu-email@gmail.com
VMS_SMTP_PASSWORD=senha-de-app-do-google
VMS_SMTP_FROM=seu-email@gmail.com
VMS_SMTP_TLS=1
```

No Gmail, crie a conta remetente manualmente pelo fluxo oficial do Google, habilite verificacao em duas etapas e gere uma senha de app. Use a senha de app em `VMS_SMTP_PASSWORD`; nao use a senha normal da conta Google.

Recomendacao para demo: use um e-mail remetente exclusivo do sistema, por exemplo `suporte.avm-ia@gmail.com`, `avm.demo@suaempresa.com` ou uma conta Google Workspace/Gmail criada so para o AVM. O cliente continua autenticando com o Google dele; o sistema apenas usa esse remetente SMTP para enviar alertas ao e-mail autenticado do cliente.

Se `Capturar rosto/recorte no alerta` estiver ativo na camera, o backend acompanha cada pessoa rastreada dentro da ROI e guarda o melhor recorte encontrado durante o periodo anterior ao alerta. A escolha exige uma face detectada pelo OpenCV e prioriza nitidez, tamanho e exposicao. Quando o evento e confirmado, ate 4 melhores recortes aparecem no historico e seguem anexados ao e-mail, junto do snapshot principal. Se nenhuma face for detectada com qualidade suficiente, o sistema nao anexa um recorte ruim de tronco/braco como se fosse rosto.

Eventos podem ser excluidos pela interface. Ao excluir um evento, o backend remove tambem o snapshot principal e os recortes associados daquele evento.

Sem SMTP configurado, a mensagem fica salva como `.eml` em:

```text
data/outbox/
```

## Principios importados do ecossistema real

- Preview/live por WebSocket.
- Sessoes de preview com limite de 300 segundos.
- ROI persistida em coordenadas relativas ao frame.
- Analytics independente do frontend.
- Backend e a fonte da verdade para eventos.
- Nenhuma credencial, SDK proprietario ou dado real no repositorio publico.

## Engineering verification / Verificação técnica

Run from the repository root in a Python 3.12 virtual environment (execute na raiz do repositório):

```bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

Tests use synthetic inputs and do not require production credentials, external camera feeds or model downloads. / Os testes utilizam entradas sintéticas, sem credenciais de produção, câmeras externas ou download de modelos.

[Architecture decision record / Decisão de arquitetura (ADR)](docs/adr/0001-public-demo-boundaries.md)
