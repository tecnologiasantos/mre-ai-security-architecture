# MRE·AI · Arquitetura de segurança

🇧🇷 Português · [🇺🇸 English](README.en.md)

O **MRE·AI** é uma plataforma de recrutamento com IA da [Tecnologia Santos](https://tecnologiasantos.com): ela classifica currículos para uma vaga e explica cada nota. Este repositório mostra **como o MRE·AI protege os dados dos candidatos e a integridade das avaliações**: o desenho das camadas de segurança e o porquê de cada escolha.

> Este repositório traz **arquitetura e decisões, não código**. As regras de detecção, os limites e a implementação das defesas não são publicados, para continuarem eficazes.

## As camadas, do cadastro ao resultado

```mermaid
flowchart LR
    U([Recrutador]) --> A[1 · Entrada<br/>anti-robô]
    A --> B[2 · Arquivo<br/>anonimização e<br/>verificação de conteúdo oculto]
    B --> C[3 · IA<br/>chamadas monitoradas<br/>e com limite de uso]
    C --> R([Ranking explicável])
    U -.-> D[4 · Acesso<br/>equipes com papéis<br/>e sessões que expiram]
    T([Equipe Tecnologia Santos]) --> E[5 · Administração<br/>verificação adicional<br/>de identidade]
```

| Camada | O que protege | Como, em uma frase |
|---|---|---|
| 1 · Entrada | Cadastro, login e contato | Verificação anti-robô (Cloudflare Turnstile) antes de qualquer conta ser criada |
| 2 · Arquivo | A integridade da avaliação | Currículos anonimizados no navegador e verificados contra texto oculto e instruções escondidas para a IA |
| 3 · IA | Custo, abuso e privacidade | Todas as chamadas ao modelo passam por um gateway que registra uso e custo, sem guardar o texto |
| 4 · Acesso | Os dados de cada empresa | Login sem senha, papéis por equipe e sessões que expiram |
| 5 · Administração | O painel interno | Verificação adicional de identidade antes do controle de acesso do próprio painel |

Detalhes: [docs/architecture.md](docs/architecture.md) · Decisões: [docs/decisions/](docs/decisions/)

## Princípios

1. **Defesa em camadas.** Nenhuma camada sozinha é suficiente; cada uma reduz o que chega à seguinte.
2. **Menos dados, menos risco.** O texto do currículo é anonimizado antes de sair do navegador e não é armazenado na íntegra.
3. **A IA apoia, a pessoa decide.** A verificação de manipulação avisa o recrutador, mas nunca altera a nota.
4. **Falhar com segurança.** Se um serviço de apoio fica fora do ar, o MRE·AI segue funcionando com as demais camadas e registra o ocorrido.
5. **Publicar o desenho, não as regras.** Arquitetura aberta; detecção fechada.

## Privacidade e LGPD

A página pública de Segurança descreve onde os dados ficam, por quanto tempo, quem são os suboperadores e como exercer os direitos do titular:

**https://tecnologiasantos.com/mre-ai/seguranca/** ([EN](https://tecnologiasantos.com/mre-ai/seguranca/en/) · [ES](https://tecnologiasantos.com/mre-ai/seguranca/es/))

## Relatar uma falha de segurança

Veja [SECURITY.md](SECURITY.md). Resposta inicial em até 5 dias úteis.

## Créditos

A verificação de conteúdo oculto nos currículos foi inspirada no projeto [ResumeShield](https://github.com/jbarach2012/ResumeShield) (Apache-2.0). As ideias foram reimplementadas do zero; nenhum código dele é usado.

## Licença

Documentação sob [CC BY 4.0](LICENSE). © 2026 Tecnologia Santos.
