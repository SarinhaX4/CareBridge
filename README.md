# CareBridge

Plataforma digital de descoberta e conexão de oportunidades de cuidado em saúde: atendimentos gratuitos, pelo SUS, a preço social ou por meio de pesquisas.

Projeto de conclusão do curso de Engenharia de Software da Universidade Católica de Brasília (UCB), desenvolvido em 2026 por uma equipe de seis pessoas. **Este repositório não contém código**: reúne a descrição do projeto e os links para os repositórios da equipe.

## O problema

Existe no Brasil uma oferta relevante de atendimento gratuito, a preço social ou em pesquisas (clínicas-escola, hospitais universitários, projetos de extensão, organizações sociais), mas ela é divulgada em canais dispersos e chega pouco a quem mais precisa. O CareBridge reúne essas oportunidades em um só lugar, com critérios de acesso claros, triagem e acompanhamento da solicitação.

## Como funciona

- **Paciente:** usa um aplicativo móvel para buscar e filtrar oportunidades, preencher a triagem, enviar documentos e acompanhar a solicitação.
- **Profissional de saúde:** usa um painel web para publicar oportunidades, configurar a triagem e responder às solicitações.
- **Validador:** confere o registro profissional antes de liberar a publicação.

## Arquitetura

Cliente-servidor com API REST sem estado, autenticação por JWT e contrato documentado em OpenAPI.

| Parte | Tecnologias | Repositório |
| :-- | :-- | :-- |
| Aplicativo do paciente | Swift 6, SwiftUI (iOS), Clean Architecture com MVVM | [trabalho-andre-mobile](https://github.com/LuisFontinelles/trabalho-andre-mobile) |
| Painel do profissional | React 19, TypeScript, Vite, Vitest; CI com GitHub Actions; publicado no GitHub Pages | [trabalho-andre-web](https://github.com/LuisFontinelles/trabalho-andre-web) · [site publicado](https://luisfontinelles.github.io/trabalho-andre-web/) |
| API | Java 21, Spring Boot, Spring Security (JWT), JPA, migrações Flyway, Docker | [carebridge-api](https://github.com/Joao-Victor-Medeiros/carebridge-api) |
| Banco de dados | PostgreSQL 15 | — |

Infraestrutura de entrega: API em contêiner Docker (build multi-stage) hospedada no Render, banco gerenciado no Neon, painel web publicado automaticamente pelo GitHub Actions.

## Situação

MVP acadêmico. Os dois clientes rodam sobre um servidor simulado que segue o contrato da API, e a integração com a API real estava em andamento ao fim do semestre.

## Minha participação

Contribuí no painel web com ajustes de navegação e texto conforme o protótipo (PR #1 do repositório `trabalho-andre-web`).

## Documentação

O projeto tem Documento de Visão, Documento de Requisitos de Software (histórias de usuário), Documento de Arquitetura (visões 4+1, diagramas UML e modelo entidade-relacionamento), protótipo no Figma e quadro no Trello. Os documentos são da equipe e não estão publicados aqui.
