[README.md](https://github.com/user-attachments/files/35954096/README.md)
# Implantação do Software — E-Maintenance (PCM)

Projeto de extensão — Análise e Desenvolvimento de Sistemas (Grupo 5) · Parceiro: E-Maintenance

Este documento descreve como o sistema de Planejamento e Controle de Manutenção (PCM) da E-Maintenance é implantado, onde ele pode ser acessado em produção e como a aplicação deve evoluir após a entrega.

## 1. Planejamento da implantação

### 1.1 Visão geral da arquitetura

A solução é uma aplicação web em três camadas, com front-end e back-end separados e comunicação por API REST em JSON:

- **Front-end (SPA):** interface usada por administradores e técnicos no navegador, em computador, tablet ou celular.

- **Back-end (API REST):** concentra as regras de negócio e a autenticação por token JWT.

- **Banco de dados relacional:** PostgreSQL, acessado pelo ORM Prisma.

Fluxo: **Navegador → Front-end (hospedagem estática) → API REST (Node.js) → PostgreSQL.**

### 1.2 Tecnologias utilizadas

| Camada                  | Tecnologia                       | Função                                                                                                                                    |
|-------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Front-end               | React 19 + TypeScript            | Construção das telas (login, dashboard, clientes, ordens de serviço, agenda, relatórios, notificações)                                    |
| Front-end               | Vite 8                           | Servidor de desenvolvimento e geração do build de produção                                                                                |
| Front-end               | React Router 7                   | Navegação entre telas                                                                                                                     |
| Front-end               | Tailwind CSS 4 + CSS próprio     | Estilo e responsividade                                                                                                                   |
| Front-end               | Lucide React                     | Ícones                                                                                                                                    |
| Back-end                | Node.js + Express 5 + TypeScript | API REST                                                                                                                                  |
| Back-end                | Prisma 5.22                      | ORM e controle de migrações do banco                                                                                                      |
| Back-end                | jsonwebtoken + bcryptjs          | Autenticação por token (validade de 1 dia) e criptografia de senhas                                                                       |
| Back-end                | cors + dotenv                    | Liberação de origens e leitura de variáveis de ambiente                                                                                   |
| Banco de dados          | PostgreSQL                       | Armazenamento de usuários, clientes, equipamentos, ordens de serviço, agendamentos e relatórios                                           |
| Hospedagem do front-end | Vercel                           | Publicação do build estático; o arquivo vercel.json já redireciona todas as rotas para index.html, o que é necessário para o React Router |
| Controle de versão      | Git + GitHub                     | Repositório do projeto                                                                                                                    |

A escolha atende à restrição **RE-005** da especificação (uso preferencial de ferramentas gratuitas ou acadêmicas) e aos requisitos não funcionais de responsividade (RNF-001), autenticação (RNF-004) e senhas protegidas (RNF-005).

### 1.3 Ambientes

| Ambiente                | Finalidade                           | Front-end                    | API                      | Banco                          |
|-------------------------|--------------------------------------|------------------------------|--------------------------|--------------------------------|
| Desenvolvimento (local) | Programação e testes dos integrantes | http://localhost:5173        | http://localhost:3333    | PostgreSQL local               |
| Produção                | Uso real pela E-Maintenance          | Hospedagem estática (Vercel) | Serviço Node.js na nuvem | PostgreSQL gerenciado na nuvem |

### 1.4 Variáveis de ambiente

Nenhum segredo deve ser gravado no repositório. Os arquivos .env já estão no .gitignore do back-end.

| Variável     | Onde      | Descrição                                                                                      |
|--------------|-----------|------------------------------------------------------------------------------------------------|
| DATABASE_URL | Back-end  | String de conexão do PostgreSQL                                                                |
| JWT_SECRET   | Back-end  | Chave usada para assinar os tokens. Deve ser longa, aleatória e exclusiva de produção          |
| PORT         | Back-end  | Porta da API (padrão 3333; a maioria das hospedagens define esse valor sozinha)                |
| VITE_API_URL | Front-end | URL pública da API. É lida no momento do build; sem ela o front-end aponta para localhost:3333 |

### 1.5 Processo de implantação

**Pré-requisitos:** conta na hospedagem do front-end, conta em um serviço que execute Node.js e PostgreSQL, Node.js em versão LTS compatível com o Vite 8 (20.19 ou superior, ou 22 LTS) e acesso ao repositório.

**Etapa 1 — Banco de dados**

1.  Criar uma instância PostgreSQL gerenciada.

2.  Copiar a string de conexão e guardá-la como DATABASE_URL.

**Etapa 2 — Back-end (API)**

1.  Criar um serviço Node.js apontando para a pasta codigo-fonte/backend do repositório.

2.  Cadastrar DATABASE_URL e JWT_SECRET nas variáveis de ambiente do serviço.

3.  Comando de instalação: npm install, seguido de npx prisma generate.

4.  Aplicar as migrações no banco de produção: npx prisma migrate deploy. Esse comando executa as três migrações existentes (inicial, adicionar_relatorios e adicionar_agendamentos) sem apagar dados.

5.  Criar o usuário administrador inicial com npx prisma db seed. Atenção: o script de seed cria o usuário com uma senha de exemplo conhecida, que **deve ser trocada no primeiro acesso**.

6.  Comando de inicialização: npx tsx src/server.ts. Hoje o package.json do back-end só possui o script dev; recomenda-se criar um script start com esse comando (ver seção 3).

7.  Confirmar o funcionamento acessando GET /api/health, que deve responder status: ok.

**Etapa 3 — Front-end**

1.  Importar o repositório na Vercel e definir a pasta raiz como codigo-fonte/frontend.

2.  Configurar o comando de build npm run build e o diretório de saída dist (padrões do Vite).

3.  Cadastrar VITE_API_URL com a URL pública da API criada na Etapa 2.

4.  Publicar. A partir daí, cada push na branch principal gera uma nova versão automaticamente.

**Etapa 4 — Validação em produção**

| \#  | Verificação                                                 | Resultado esperado                                                        |
|-----|-------------------------------------------------------------|---------------------------------------------------------------------------|
| 1   | Abrir a URL do front-end                                    | Tela de login carrega sem erros                                           |
| 2   | Entrar com o administrador                                  | Dashboard exibe os indicadores                                            |
| 3   | Acessar o dashboard sem estar logado                        | Acesso bloqueado (retorno 401), conforme o caso de teste CT-003-I         |
| 4   | Cadastrar um cliente, um equipamento e uma ordem de serviço | Registros salvos e listados                                               |
| 5   | Criar um agendamento e um relatório                         | Registros aparecem na agenda e na tela de relatórios                      |
| 6   | Atualizar a página em uma rota interna                      | A página recarrega normalmente (regra de redirecionamento do vercel.json) |
| 7   | Testar em celular                                           | Layout responsivo (RNF-001)                                               |

Os casos de teste completos estão no Plano de Testes de Software.

### 1.6 Entrega ao parceiro e treinamento

1.  Criar o usuário administrador da E-Maintenance e orientar a troca da senha inicial.

2.  Cadastrar os técnicos pela própria tela de técnicos.

3.  Realizar uma sessão de demonstração com o parceiro cobrindo cadastro de clientes e equipamentos, abertura e atualização de ordens de serviço, agenda, relatórios e notificações.

4.  Colher o aceite do parceiro e registrar na ata e no Termo de Entrega e Aceite.

### 1.7 Riscos e plano de contingência

| Risco                          | Impacto                                             | Mitigação                                                                                                    |
|--------------------------------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Falha após uma nova publicação | Sistema indisponível ou com erro                    | Reverter para a implantação anterior pela própria Vercel e pelo serviço da API (redeploy da versão anterior) |
| Migração do banco com erro     | Perda ou inconsistência de dados                    | Gerar backup antes de aplicar prisma migrate deploy e testar a migração em ambiente local primeiro           |
| Limites dos planos gratuitos   | Lentidão na primeira requisição ou pausa do serviço | Monitorar o uso e migrar para plano pago quando a operação crescer                                           |
| Vazamento de credenciais       | Acesso indevido aos dados                           | Usar apenas variáveis de ambiente, trocar JWT_SECRET e senhas em caso de suspeita                            |


## 2. Planejamento de evolução da aplicação

O plano abaixo parte do que o código atual já entrega e do que a especificação deixou como melhoria futura. Está organizado em três horizontes.

### 2.1 Curto prazo (até 1 mês após a entrega): estabilização e segurança

Ajustes identificados na revisão do código e que devem ser feitos antes do uso intensivo em produção.

| Melhoria                                                           | Motivo                                                                                                                         |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Remover o valor reserva da chave JWT no middleware de autenticação | Hoje, se JWT_SECRET faltar, o middleware aceita uma chave padrão previsível. A API deve recusar a inicialização sem a variável |
| Restringir o cadastro público de usuários (/api/auth/register)     | A rota está aberta e aceita o perfil ADMIN no corpo da requisição. Deve exigir administrador autenticado, atendendo ao RF-012  |
| Aplicar controle por perfil nas rotas                              | O token já carrega o perfil (ADMIN ou TECNICO), mas a maioria das rotas não o verifica                                         |
| Restringir o CORS à URL do front-end                               | Hoje qualquer origem pode chamar a API                                                                                         |
| Criar o script start e um comando de build no back-end             | Facilita a implantação e evita depender do modo de desenvolvimento                                                             |
| Trocar a senha do administrador criado pelo seed                   | A senha de exemplo está no código                                                                                              |
| Remover as rotas duplicadas /agenda e /api/agenda                  | Manter apenas o prefixo /api                                                                                                   |
| Configurar backup automático do banco                              | Proteção contra perda de dados                                                                                                 |

### 2.2 Médio prazo (1 a 3 meses): qualidade e operação

- **Integração e entrega contínuas (CI/CD):** fluxo no GitHub Actions que instale dependências, execute o lint e o build do front-end e valide o back-end a cada pull request.

- **Testes automatizados:** transformar os casos do Plano de Testes em testes automáticos (back-end com testes de API; front-end com testes de componentes e de ponta a ponta).

- **Monitoramento:** registro de erros e verificação periódica do /api/health, com alerta para a equipe.

- **Modelagem de dados:** os módulos Agenda e Relatórios guardam cliente, técnico e equipamento como texto livre. Relacioná-los às tabelas de clientes, usuários e equipamentos evita inconsistências e permite filtros e histórico confiáveis (RF-009).

- **Cobrir itens pendentes da especificação:** gestão completa de usuários pelo administrador (RF-012), edição de equipamentos e histórico de serviços por equipamento.

- **Paginação e busca** nas listagens, para manter o tempo de resposta de até 3 segundos (RNF-003) com o crescimento dos dados.

- **Contêineres:** criar um Dockerfile e um docker-compose para padronizar o ambiente entre os integrantes e a produção.

### 2.3 Longo prazo (3 a 12 meses): novas funcionalidades de negócio

Alinhadas aos objetivos do projeto, descritos na Documentação de Contexto.

| Funcionalidade                                                                                                                   | Benefício para a E-Maintenance                                            |
|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Plano de manutenção preventiva automático, com geração periódica de ordens de serviço                                            | Sair do modelo apenas reativo                                             |
| Módulo PMOC com emissão de laudos e relatórios em PDF                                                                            | Conformidade com a legislação sanitária e agilidade na entrega ao cliente |
| Indicadores avançados (MTTR, cumprimento de SLA, taxa de falhas, custo por equipamento)                                          | Visibilidade operacional em tempo real                                    |
| Controle de peças, insumos e fluidos refrigerantes                                                                               | Redução de custos e disponibilidade de material para o atendimento        |
| Otimização de rotas e agenda por localização e urgência                                                                          | Menor deslocamento e atendimento mais rápido                              |
| Aplicativo web instalável (PWA) para técnicos em campo, com registro de fotos, assinatura do cliente e uso com internet instável | Fim do papel e atualização da ordem de serviço no local                   |
| Notificações por e-mail ou WhatsApp para clientes e técnicos                                                                     | Transparência e redução de faltas                                         |
| Manutenção preditiva com base no histórico de falhas por equipamento                                                             | Antecipar falhas recorrentes                                              |

### 2.4 Governança da evolução

- **Backlog priorizado** com a técnica MoSCoW já adotada na especificação, revisado com o parceiro a cada ciclo.

- **Versionamento semântico** (por exemplo, 1.0.0 para a primeira versão em produção) com registro das mudanças em um histórico de versões.

- **Fluxo de trabalho:** desenvolvimento em branches, revisão por pull request e publicação automática a partir da branch principal.

- **Suporte:** canal único para o parceiro relatar erros e pedir melhorias, com resposta em prazo combinado.

## 3. Histórico de versões

### \[1.0.0\] 06/12/2026

#### Adicionado

- Autenticação com perfis Administrador e Técnico.

- Cadastro de clientes, equipamentos e técnicos.

- Ordens de serviço com controle de status.

- Agenda de atendimentos.

- Relatórios de serviços.

- Dashboard com indicadores e notificações de manutenção.

•	Apresentar o planejamento de evolução da aplicação.
