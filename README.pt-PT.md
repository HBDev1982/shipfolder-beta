# Shipfolder (Beta Privada)

[English](README.md) | Português (PT-PT)

Aplicação nativa para Mac que liga projetos Xcode ao App Store Connect através da API oficial da Apple, mantendo metadados, capturas e pré-visualizações em ficheiros locais.

## O que faz
- Valida limites de caracteres, tamanhos de capturas e inconsistências entre idiomas antes do envio.
- Compara ficheiros locais com o App Store Connect, sinalizando conflitos e alterações.
- Inclui modo de ensaio (apenas leitura), confirmação explícita antes do envio e histórico de operações.
- Prepara regras locais para agentes de IA dentro do projeto sem alterar código.

## O que não faz (de propósito)
- Não submete apps para revisão, não escolhe compilações nem publica automaticamente.
- Não pede credenciais nem chaves de terceiros; a configuração fica no Porta-chaves do Mac.

## Estado atual e beta privada
Em desenvolvimento ativo (já testado no envio de conteúdos de uma app própria para conta real; estatísticas e relatórios em validação). A beta privada no TestFlight é gratuita, inclui funcionalidades Pro durante o teste e destina-se a um grupo reduzido de developers iOS/macOS.

- Inscrição: https://docs.google.com/forms/d/e/1FAIpQLScHA7u2naZl7hB35mx0Jmi0oOfyfzK5pS5ds1gIafSBZ6UBnQ/viewform?usp=header

## Capturas (dados fictícios)
- `docs/01_biblioteca.png` — Biblioteca com várias apps, problemas na pasta e estado do App Store Connect
- `docs/02_alteracoes-modo-ensaio.png` — Modo de ensaio, conflitos e comparação local vs. App Store Connect
- `docs/04_capturas.png` — Capturas por idioma e tamanhos
- `docs/05_projeto-xcode-agentes.png` — Ligação ao projeto Xcode e regras para agentes de IA
- `docs/06_historico.png` — Histórico de operações com envio parcial
