# Athonis Web (painel)

Painel web do **Athonis**, sistema de roteirização e acompanhamento de entregas B2B desenvolvido como TCC de Engenharia de Software na Católica SC, com piloto na empresa parceira. Pelo painel a empresa cadastra clientes e pedidos, monta as rotas, acompanha os motoristas em tempo real e compara o planejado com o executado.

- **Stack:** Next.js + React + TypeScript, Vitest + Testing Library, Sentry
- **Ambientes:** staging (push em `desenvMobile`) e produção (release em `master`), servidos pela mesma VPS da API, com HTTPS automático
- **CI/CD:** GitHub Actions (lint, typecheck, testes com cobertura, build, SonarCloud, imagem no GHCR e deploy por runner self-hosted)
- **Autoria:** a base do painel veio do projeto do semestre anterior ([@GustavoJRoss](https://github.com/GustavoJRoss)); a integração com o app do motorista, a análise comparativa, os testes e a infraestrutura são deste TCC

## Documentação

A documentação completa do projeto (requisitos, casos de uso, arquitetura C4, modelo de dados, ADRs, deploy, monitoramento e LGPD) fica na Wiki do repositório principal:

➡️ **[Wiki do Athonis](https://github.com/kevin-elazar/AthonisMobile/wiki)**

## Repositórios

| Repositório | Papel |
|---|---|
| [AthonisMobile](https://github.com/kevin-elazar/AthonisMobile) | App do motorista (Expo / React Native), repositório principal do TCC |
| [AthonisBackend](https://github.com/kevin-elazar/AthonisBackend) | API (NestJS) e infraestrutura |
| [athonis-front-end](https://github.com/kevin-elazar/athonis-front-end) | Este painel web |
