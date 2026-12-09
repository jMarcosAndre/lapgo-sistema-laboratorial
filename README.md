# LAPGO: Sistema de Gestão de Dados Laboratoriais

Sistema que desenvolvi na Iniciação Científica (PIBIC/CNPq, UNESP) para armazenar e controlar os dados de pesquisas experimentais de um laboratório da Faculdade de Medicina de Botucatu. Ele substituiu planilhas soltas por um banco de dados único, com controle de acesso, histórico de alterações e backup automático.

> Este repositório é uma apresentação do projeto. O código-fonte e os dados ficam em repositório privado, porque pertencem ao laboratório. As telas mostradas usam dados fictícios.

**Trabalho apresentado:** *Desenvolvimento de software para armazenamento e controle de dados de pesquisas em modelo de diabete e prenhez de ratas*, XXXVIII Congresso de Iniciação Científica da UNESP (2026).

---

## O problema

Os dados dos experimentos ficavam espalhados em planilhas e documentos. Na prática, isso significava:

- mais de uma versão do mesmo dado, sem saber qual era a correta
- nenhum registro de quem alterou o quê, nem quando
- risco de perder meses de trabalho com um arquivo corrompido ou apagado por engano
- qualquer pessoa com acesso à pasta podia editar o dado de qualquer projeto

## O que o sistema faz

- Cadastro de projetos de pesquisa, com orientador, alunos responsáveis e status
- Registro completo de cada animal do experimento: grupo experimental, gestação, fetos e marcadores bioquímicos (TBARS, SOD, GSH-Px, colesterol, triglicerídeos, entre outros)
- Importação dos dados antigos a partir de planilhas Excel
- Painel com gráficos por projeto e exportação de relatórios em PDF
- Tela de auditoria e tela de backup para o administrador

## Segurança e governança dos dados

Como o sistema guarda dados de pesquisa, boa parte do trabalho foi garantir quem pode ver e alterar cada coisa, e que nada se perca.

| Controle | Como foi implementado |
|---|---|
| Autenticação | Login com JWT. Toda rota de dados da API exige token válido; ficam abertos só o login e o retorno da autorização do Google Drive |
| Senhas | Armazenadas com hash bcrypt, nunca em texto puro |
| Controle de acesso em dois níveis | Perfil do sistema (administrador ou usuário) e papel por projeto: só o responsável pelo projeto pode alterar os dados dele |
| Rotas administrativas | Criação, edição e exclusão de usuários bloqueadas para quem não é administrador (HTTP 403) |
| Trilha de auditoria | Cada criação, edição, exclusão e login fica registrado com usuário, ação, entidade e data |
| Exclusão segura | Registros apagados vão para uma lixeira (soft delete) e só são removidos de vez após 90 dias, por rotina automática semanal |
| Backup | Cópia automática do banco todos os dias às 18h, enviada para o Google Drive, além do backup manual pela interface |
| Isolamento | Roda na rede local do laboratório, sem exposição à internet |

## Arquitetura

```mermaid
flowchart LR
    U[Pesquisadores<br/>navegador na rede local] -->|HTTP + JWT| S

    subgraph S[Servidor do laboratório: executável Windows]
        F[Interface React] --- A[API Express<br/>autenticação e permissões]
        A --> P[Prisma ORM]
        P --> D[(SQLite)]
        A --> L[Trilha de auditoria]
        C[Rotinas agendadas<br/>backup diário e limpeza semanal] --> D
    end

    C -->|backup diário| G[(Google Drive)]
```

O sistema é distribuído como um único executável para Windows, com scripts de instalação e atualização. Assim o laboratório consegue rodar sem precisar instalar Node.js ou banco de dados na máquina.

## Tecnologias

**Back-end:** Node.js, TypeScript, Express, Prisma ORM, SQLite (libSQL), JWT, bcrypt, node-cron, Google Drive API
**Front-end:** React, Vite, React Router, Recharts, jsPDF
**Distribuição:** executável Windows gerado com pkg

## Telas

As imagens desta seção usam dados fictícios.

### Login
Acesso restrito a pesquisadores cadastrados pelo administrador. Não existe cadastro aberto.

![Tela de login](docs/prints/01-login.png)

### Projetos
Cada projeto mostra o responsável, o status e quantos animais estão cadastrados.

![Lista de projetos](docs/prints/02-projetos.png)

### Detalhe do projeto
Filtros por linhagem, grupo experimental, prenhez, status e tipo de dado registrado, para localizar rapidamente cada animal do experimento.

![Detalhe do projeto com filtros](docs/prints/03-detalhe-projeto.png)

### Controle de acesso por projeto
Ao criar um projeto, o administrador define o responsável, que pode alterar os dados, e os colaboradores. Um usuário também pode ser atribuído depois a um projeto existente, sempre como colaborador.

![Cadastro de novo projeto](docs/prints/04-novo-projeto.png)

![Atribuição de usuário a projeto](docs/prints/05-atribuir-projeto.png)

## O que aprendi

- Segurança de aplicação começa no desenho: decidir cedo quem pode fazer o quê evitou retrabalho depois
- Auditoria e backup não são extras quando o dado é resultado de meses de experimento
- Levantar requisitos com quem usa o sistema no dia a dia (pesquisadores, não desenvolvedores) muda o que é prioridade

---

Orientação: Profa. Dra. Débora Cristina Damasceno (FMB/UNESP)
