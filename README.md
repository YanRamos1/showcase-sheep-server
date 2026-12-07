# 🐑 sheep-server — um servidor de casa dentro de um celular Android

Projeto pessoal: transformei um **POCO (Android, rooteado)** em um servidor 24/7 que hospeda
meus apps, com túnel seguro para a internet, deploy automático e monitoramento.
Este repositório é a **vitrine**: explica a arquitetura e o que aprendi. O código e as
configurações reais ficam em repositórios privados.

## O que ele faz

- Hospeda vários serviços (sites, APIs, um hub de painéis) em um celular que fica ligado em casa.
- Expõe tudo pela internet **sem abrir porta no roteador**, usando túnel Cloudflare.
- Faz **deploy por GitHub Actions**: merge na `main` dispara o pipeline, que roda em um *runner*
  self-hosted no meu PC e atualiza o celular.
- Tem *health gate*, recuperação automática de serviços e alertas.
- Um hub web (mobile-first) mostra estado, histórico de CPU/temperatura/latência e atalhos
  (ligar o PC por Wake-on-LAN, controlar a TV na rede local).

## Arquitetura

```mermaid
flowchart LR
  U[Usuário] -->|HTTPS| CF[Cloudflare<br/>DNS + túnel]
  CF -->|túnel| T[cloudflared no celular]
  T --> P[Proxy de entrada]
  P --> S1[Hub web + API de logs]
  P --> S2[Apps web<br/>Next.js / PHP]
  P --> S3[Outros serviços]
  GH[GitHub<br/>PR + merge] --> A[Actions<br/>runner self-hosted no PC]
  A -->|ADB + SSH| D[Deploy por unidade]
  D --> S1 & S2 & S3
  M[Coletor de métricas<br/>SQLite] --> S1
```

## Stack

Android (Termux + root) · Bash / Python · Cloudflare Tunnel · GitHub Actions (self-hosted runner)
· SQLite · Nginx-like proxy · PowerShell (deploy) · Next.js / Laravel nos apps hospedados.

## Decisões que valem contar

- **Deploy sempre pelo fluxo do CI**, nunca "na mão": o pipeline fixa o commit (SHA) da release e
  recusa deploy fora da `main`.
- **Fail-closed nos acessos sensíveis**: controles da rede local só respondem a IPs exatos de
  dispositivos confiáveis, nunca por faixa aberta nem através do túnel.
- **Identidade do aparelho antes de agir**: o script de deploy confirma o modelo do celular e a
  permissão de root antes de mexer em qualquer coisa (aprendi isso depois que um deploy
  "adotou" a TV Android da sala por engano).
- **Métricas leves**: coleta periódica em SQLite com retenção, em vez de uma stack de monitoramento pesada.

## O que aprendi

- Celular como servidor exige cuidar de **energia, temperatura e modo de economia** do Android.
- Endereços na rede doméstica mudam: nada de IP fixo no código; configuração por arquivo e
  validação por identidade.
- Automatizar o deploy muda o jeito de pensar: cada passo precisa ser **idempotente** e deixar
  rastro legível nos logs quando falha.
- Um bom *health gate* vale mais que muitos alertas.

> 🔒 Este repositório não contém código, configurações, domínios internos, IPs ou credenciais.
