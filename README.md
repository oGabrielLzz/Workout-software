# workout - software
> **Treine. Evolua. Conecte.**

O **Stren** é um SaaS em desenvolvimento voltado para o universo fitness, criado para conectar alunos e personal trainers em uma plataforma de acompanhamento de treinos, evolução física e organização de rotinas de treino e dieta.

> 🚧 Projeto em desenvolvimento, criado como projeto de portfólio.

## 📖 Breve História

Muitos alunos ainda dependem de planilhas, anotações soltas ou conversas informais para acompanhar treinos e evolução, o que torna o histórico fragmentado e difícil de analisar ao longo do tempo.

O **Stren** surge para centralizar essa rotina em um só lugar:

- Treinos organizados e execução guiada
- Histórico de evolução física e de cargas
- Chat integrado entre aluno e personal trainer
- Registro de cargas, progresso e métricas
- Registro de dieta com cálculo de macros a partir de foto de refeição

## 🎯 Objetivo do Projeto

Construir uma plataforma SaaS segura e escalável que permita:

- 👤 **Alunos:** acompanhar treinos, registrar cargas e métricas, registrar refeições e conversar com o personal
- 🧑‍🏫 **Personal trainers:** gerenciar alunos vinculados, organizar rotinas e acompanhar dúvidas e feedbacks pelo chat de forma centralizada
- 📊 **Evolução:** registrar e consultar histórico de progresso ao longo do tempo
- 🔗 **Conexão:** manter vínculo direto e comunicação em tempo real entre aluno e personal dentro da plataforma

## 👥 Perfis

| Perfil | O que faz |
|---|---|
| 👤 **Aluno** | Executa o treino do dia, registra cargas, acompanha a evolução, fotografa refeições e conversa com o personal |
| 🧑‍🏫 **Personal** | Vincula alunos, cria e atribui planos de treino, acompanha a evolução de cada aluno e conversa pelo chat |

## 📱 Navegação do App

O app usa uma barra inferior com cinco abas. Inicialmente o personal usa a mesma barra do aluno, e a diferença fica no conteúdo de cada tela.

| Aba | Visão do aluno | Visão do personal |
|---|---|---|
| **Feed** | Publicações de treino e refeição | Publicações dos alunos vinculados |
| **Chat** | Conversa com o personal | Conversas com todos os alunos |
| **Sua Página** | Dados pessoais ao longo do tempo (peso, medidas, cargas, macros) e botão para fotografar a refeição | Seleção de aluno e acompanhamento da evolução dele |
| **Treino** | Marcador de treino: executa o treino do dia e registra séries e cargas | Cria, edita e atribui planos de treino |
| **Perfil** | Como os outros te veem: foto, bio, publicações e configurações | Perfil profissional e configurações |

> **Sua Página** é privada e analítica. **Perfil** é público e social.

## 🗺️ Estratégia e Roadmap (Mobile-First)

O desenvolvimento segue uma ordem intencional para priorizar velocidade de entrega e consistência entre plataformas:

1. **Mobile Android:** base do produto, com as funcionalidades primeiro e a parte burocrática (login, verificação, segurança) por último
2. **Mobile iOS:** expansão para iOS sobre a mesma base mobile, ajustando UX, permissões de dispositivo e build/distribuição
3. **Landing Page Web:** apresentação do produto, proposta de valor e captura de interesse
4. **Aplicação Web:** experiências web complementares reaproveitando regras, tipagem e a mesma API

### Fases do Android

| Fase | Entrega | Estimativa |
|---|---|---|
| 0 | Figma: telas e fluxo | 1 a 2 semanas |
| 1 | Fundação do projeto | 1 semana |
| 2 | Treino: marcador de treino do aluno | 2 a 3 semanas |
| 3 | Sua Página: evolução ao longo do tempo | 1 a 2 semanas |
| 4 | Sua Página: refeição por foto e macros | 2 a 3 semanas |
| 5 | Perfil e Feed | 2 a 3 semanas |
| 6 | Chat em tempo real | 2 semanas |
| 7 | Visão do personal | 2 semanas |
| 8 | Login, verificação e segurança | 2 a 3 semanas |
| 9 | Testes | 1 a 2 semanas |
| 10 | Polimento e publicação | 1 a 2 semanas |

Detalhes completos em [`docs/Stren_Roadmap_Android.pdf`](docs/Stren_Roadmap_Android.pdf).

## ⚙️ Stack e Arquitetura

A arquitetura prioriza **velocidade com segurança**, centralizando regras de negócio, permissões (RBAC), rate limiting, comunicação em tempo real do chat e chamadas a serviços externos (como visão computacional para macros) no backend, evitando expor segredos ou chaves de IA no cliente.

```
Front-end (React Native, React)  <-- REST + WebSocket -->  Back-end (Python, FastAPI)  <-- SQL -->  PostgreSQL
                                                                      |
                                                           Serviços externos (IA de visão e storage)
```

### Backend

- **Python + FastAPI:** expõe os endpoints da API e canais em tempo real (WebSockets para o chat), valida entradas, organiza regras de negócio (vínculo personal e aluno, permissões/RBAC e rate limiting) e integra serviços externos (visão computacional para estimar macros por foto e storage de imagens)
- **PostgreSQL:** banco de dados relacional para usuários, perfis, rotinas, cargas, histórico, refeições, publicações e mensagens do chat
- **psycopg:** conecta o Python ao PostgreSQL e executa queries SQL puras com parâmetros, com controle direto das consultas e das migrations em `.sql` (sem ORM)

### Frontend

- **React Native (com Expo):** aplicativo mobile a partir de uma base unificada em React/TypeScript, começando pelo Android e seguindo para o iOS
- **React + TypeScript:** landing page e, em seguida, aplicação web conectada à mesma API Python

### Design

- **Figma:** organização das telas, componentes e fluxo de navegação antes da implementação
- **Paleta:** `#C9D0D6` · `#6F7780` · `#C7FF2E` · `#0A0A0A` · `#F7F7F1`

Detalhes completos em [`docs/Stren_Plano_Arquitetural.pdf`](docs/Stren_Plano_Arquitetural.pdf).

## 📂 Estrutura do Repositório

```
stren/
  README.md
  docs/                 plano arquitetural e roadmap
  design/               exportações do Figma
  backend/              API FastAPI, migrations .sql e testes
  mobile/               Expo + React Native + TypeScript
  web/                  React + TypeScript (landing e aplicação)
  docker-compose.yml    PostgreSQL local
```

## 🔒 Segurança

- Regras de negócio, permissões e rate limiting no backend
- Chaves de IA e de storage nunca expostas no cliente
- Consultas SQL sempre parametrizadas
- Dados de saúde tratados como dados sensíveis (LGPD): privacidade por padrão e possibilidade de exclusão da conta
- Autenticação e RBAC completos na fase final do roadmap; até lá, o desenvolvimento usa um usuário mock apenas em ambiente local

## 🚀 Como Rodar

> Em breve. As instruções serão adicionadas conforme o projeto avançar.

## 👨‍💻 Autor

**Gabriel Lázaro** · dez 2026
