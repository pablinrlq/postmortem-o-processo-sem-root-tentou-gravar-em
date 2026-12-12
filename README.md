<div align="center">

# 🧯 O processo sem root tentou gravar em /root

<sub>Post mortem sem culpados · Descomplicando o Docker · Oficina de Incidentes</sub>

![Descomplicando o Docker](https://img.shields.io/badge/Descomplicando_o_Docker-Oficina_de_Incidentes-2496ED?style=flat-square&logo=docker&logoColor=white) ![revisão](https://img.shields.io/badge/revis%C3%A3o-aprovado-2ea44f?style=flat-square) ![MTTR](https://img.shields.io/badge/MTTR-1_min_09_s-0969da?style=flat-square) ![formato](https://img.shields.io/badge/formato-sem_culpados-8250df?style=flat-square)

</div>

> [!NOTE]
> Exercício de **Oficina de Incidentes** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| 🧾 Ficha | |
|---|---|
| **Resultado da revisão** | ✅ Aprovado na revisão da plataforma |
| **MTTR (medido pela plataforma)** | ⏱️ 1 min 09 s |
| **Formato** | post mortem sem culpados, 8 seções |

## 📌 Resumo

No cenário fictício da Oficina sobre o processo sem root, após a revisão de configuração (09:00 UTC), o container passou a rodar como UID 10001 mas com `HOME=/root`; ao iniciar, a aplicação tentou criar `prova.txt` em `/root` e recebeu erro de permissão. Reproduzi com o starter (`AssertionError` no teste #1) e corrigi definindo `HOME=/home/app`, diretório criado e entregue ao UID/GID 10001; a submissão passou em todos os testes.

## 💥 Impacto

Fato observado: a inicialização da aplicação fictícia falhou ao gravar seu arquivo de trabalho `prova.txt`, então o processo não ficou utilizável. Informação ausente: não há evidência para estimar quantos ambientes ou usuários foram afetados nem prejuízo financeiro; não declaro números que não observei. A correção não exigiu rodar como root nem abrir permissões.

## 🔎 Detecção

O sintoma foi apresentado pela fixture de reprodução às 09:05 UTC e o chamado chegou às 09:08 UTC. Na investigação, a evidência objetiva foi executar o starter nos samples: o teste #1 falhou com `AssertionError`, porque o processo sem privilégio não conseguia escrever em `Path.home()`, que apontava para `/root`. Não havia teste de inicialização como usuário não root antes da mudança.

## ⏱️ Linha do tempo

### 🎬 Antes do plantão (cenário)

| Hora | O que aconteceu |
|:--:|---|
| **09:00**<br><sub>UTC</sub> | Revisão de configuração registrada. |
| **09:05**<br><sub>UTC</sub> | Fixture de reprodução apresenta o sintoma. |
| **09:08**<br><sub>UTC</sub> | Chamado chega ao plantão. |

### 🧑‍🚒 Atendimento

- **15:46:20** · 🚨 Assumi o incidente
- **18:26:18** · 📤 **Submissão: passou em todos os testes** — Antes de alterar, executei o starter: teste #1 falhou com `AssertionError` porque o UID 10001 não conseguia gravar em `HOME=/root`. Com `ENV HOME=/home/app` (diretório do UID/GID 10001) os samples passaram e esta submissão foi aceita em todos os testes.
- **18:26:18** · ✅ **Conserto confirmado pelo servidor**

## 🧬 Causa raiz

Mecanismo: o Dockerfile já criava `/home/app` com dono 10001:10001 e definia `USER` 10001:10001, mas mantinha `ENV HOME=/root`. A aplicação grava em `Path.home()/prova.txt`, que lê a variável HOME; assim tentava escrever em `/root`, diretório do root sem permissão de escrita para o UID 10001, e falhava com permission denied. A migração para usuário sem privilégio foi feita pela metade: trocou o usuário, mas não o diretório de trabalho que o processo usa.

## 🛠️ Resolução

Troquei `ENV HOME=/root` por `ENV HOME=/home/app`, mantendo a base `python:3.12-slim-bookworm`, o `RUN` `mkdir -p /home/app` && `chown 10001:10001 /home/app`, o `USER` 10001:10001 e o `CMD` que escreve teste em `HOME/prova.txt`. Antes: teste #1 com `AssertionError`. Depois: samples passaram, a submissão foi aceita em todos os testes e o servidor confirmou o conserto. Alternativa descartada: voltar a rodar como root ou dar `chmod 777` em `/root`; resolveria o sintoma, mas anula o objetivo de rodar sem privilégio e abre o diretório do root.

## ⚖️ O que ajudou e o que atrapalhou

> [!TIP]
> **O que ajudou**
>
> O contrato explícito (`HOME=/home/app`, `USER` 10001:10001) e o comando do `CMD` que usa `Path.home()`, o que ligou diretamente o erro à variável HOME; rodar o starter antes guardou a evidência de antes/depois.

> [!WARNING]
> **O que atrapalhou**
>
> O Dockerfile já tinha o diretório certo criado com o dono certo, o que dava a impressão de estar completo, e a variável HOME herdada é fácil de esquecer ao trocar o `USER`.

## ✅ Ações para não repetir

| # | Responsável | Prazo | Critério de pronto |
|:-:|---|---|---|
| 1 | Time de plataforma | 2 semanas | Lint de Dockerfile no CI alerta quando há `USER` não root com HOME apontando para `/root`. |
| 2 | Mantenedores do serviço | 1 semana | Teste de fumaça que sobe o container como o UID final e grava em HOME, falhando o pipeline se der permission denied. |
| 3 | Plataforma | 1 mês | Checklist de migração rootless inclui `USER`, HOME, `WORKDIR` e dono dos diretórios graváveis. |

---

<div align="center">

<sub>📚 Exercício do treinamento <i>Descomplicando o Docker</i> (LINUXtips / plataforma MESA) · cenário fictício · formato sem culpados</sub>

</div>
