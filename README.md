![Vibe Coding • Método PILOTO com Matheus Gomes. Do prompt ao projeto e ao deploy.](assets/metodo-piloto.svg)

# Guia de aulas e prompts

**21 aulas**  ·  **12 prompts de aula**  ·  **9 roteiros de prática**  ·  **4 materiais extras**

[Início](#primeiros-passos)　/　[Design](#design-e-implementa%C3%A7%C3%A3o)　/　[Desenvolvimento e deploy](#desenvolvimento-e-deploy)　/　[Manutenção](#manuten%C3%A7%C3%A3o)　/　[Extras](#materiais-extras)

**📋 Prompt** abre o bloco para copiar no agente. **🧭 Roteiro** abre uma atividade para acompanhar o vídeo. Os exemplos usam uma agenda de salão para mostrar como uma ideia vira uma funcionalidade testável.

## Como usar os prompts

1. Abra o guia da aula e leia o que ele pode alterar. Procure a seção **Prompt** e copie o bloco inteiro pelo botão de copiar no canto do bloco.
2. Cole na conversa do agente com a **pasta da sua aplicação** aberta. Antes de enviar, substitua os campos entre colchetes. Deixe senhas, chaves e dados reais de clientes fora da conversa.
3. Confira o resultado na última coluna da tabela. A preparação do computador e o deploy não exigem preencher um formulário.

O bloco já pede o Brainstorming do Superpowers. Não é preciso digitar `/brainstorm` antes. Em um computador novo, comece pela [preparação do ambiente](prompts/ambiente/preparar-ambiente-de-desenvolvimento.md).

## Primeiros passos

**Módulos 0 a 3** · Da escolha do problema à primeira execução local.

| Aula | GitHub | O que conferir |
| --- | --- | --- |
| 0.1 · Apresentação | [🧭 Escolher o projeto](ROTEIRO.md#aula-01) | Você consegue dizer quem vai usar o produto e para quê. |
| 0.2 · Manifesto | [🧭 Definir o primeiro resultado](ROTEIRO.md#aula-02) | Uma entrega pequena e um limite claro. |
| 1.1 · Por que Vibe Code | [🧭 Orientar a IA](ROTEIRO.md#aula-11) | Uma regra de negócio com exemplos de sucesso e de erro. |
| 2.1 · Setup do ambiente | [📋 Preparar o computador](prompts/ambiente/preparar-ambiente-de-desenvolvimento.md) | VS Code, GitHub, agentes e Docker verificados em uma nova sessão. |
| 3.1 · O prompt base | [📋 Criar a estrutura](prompts/desenvolvimento/criar-estrutura-do-projeto.md) | Base local, documentação e comando de inicialização. |
| 3.2 · Projeto no ar | [🧭 Validar a base local](ROTEIRO.md#aula-32) | Aplicação, rotas e banco funcionando no computador. |

## Design e implementação

**Módulo 4** · Da referência visual ao primeiro fluxo completo.

| Aula | GitHub | O que conferir |
| --- | --- | --- |
| 4.1 · Claude Design | [🧭 Analisar uma referência](ROTEIRO.md#aula-41) | Cores, tipografia, espaçamentos e estados dos componentes. |
| 4.2 · Landing page do SaaS | [🧭 Versionar a página](ROTEIRO.md#aula-42) | Uma versão identificável no GitHub e uma ação principal clara. |
| 4.3 · Aplicação do Design System | [📋 Integrar a exportação](prompts/design/aplicar-sistema-de-design.md) | Componentes reutilizáveis e página de demonstração. |
| 4.4 · Landing page e painel | [🧭 Montar as telas](ROTEIRO.md#aula-44) | Página pública e painel com a mesma linguagem visual. |
| 4.5 · Backend com Superpowers | [🧭 Planejar um fluxo](ROTEIRO.md#aula-45) | Uma regra validada pelo servidor e coberta por teste. |
| 4.6 · Primeiros testes | [🧭 Testar uma entrega](ROTEIRO.md#aula-46) | Evidência do que funcionou antes do próximo pedido. |

## Desenvolvimento e deploy

**Módulos 5 e 6** · Da entrega de uma funcionalidade à publicação em produção.

| Aula | GitHub | O que conferir |
| --- | --- | --- |
| 5.1 · Desenvolva qualquer feature | [📋 Prompt principal de desenvolvimento](prompts/desenvolvimento/prompt-principal-de-desenvolvimento.md) | Uma funcionalidade por vez, testes, cinco revisões e publicação na `main` após aprovação do escopo. |
| 5.2 · Projeto limpo | [📋 Sanear o projeto](prompts/manutencao/sanear-projeto.md) | Lista de remoções justificadas e testes de funcionamento. |
| 5.3 · Arquitetura | [📋 Revisar a organização](prompts/arquitetura/revisar-arquitetura.md) | Diagnóstico e plano de refatoração, sem alterar o código. |
| 5.4 · Agente de UI/UX | [📋 Revisar a interface com Agent Browser](prompts/design/revisar-interface-com-agent-browser.md) | Evidências e prioridades de uso, acessibilidade e responsividade. |
| 6.1 · Sistema em produção | [📋 Configurar e publicar a aplicação](prompts/deploy/configurar-e-publicar-aplicacao.md) | URL pública, banco, HTTPS e deploy automático a cada push na `main`. |

## Manutenção

**Módulo 7** · Use o sintoma para escolher o guia.

| Aula | GitHub | O que conferir |
| --- | --- | --- |
| 7.1 · Bugs | [📋 Investigar e corrigir um erro](prompts/manutencao/investigar-e-corrigir-bug.md) | Reprodução do erro, causa e teste que protege a correção. |
| 7.2 · Segurança | [📋 Revisar e corrigir a segurança](prompts/seguranca/revisar-e-corrigir-seguranca.md) | Permissões verificadas localmente com dados fictícios e pendências documentadas. |
| 7.3 · Performance e escala | [📋 Medir e corrigir lentidão](prompts/desempenho/investigar-e-corrigir-lentidao.md) | Comparação antes e depois com a mesma carga. |
| 7.4 · Evolução técnica | [📋 Avaliar filas, cache e banco](prompts/planejamento/avaliar-evolucao-tecnica.md) | Recomendação com custos e critérios de decisão, sem instalar ou migrar. |

## Materiais extras

Estes guias são opcionais e podem ser usados de forma independente.

- [Testes dos fluxos principais](prompts/testes/proteger-fluxos-principais.md) · Automatize um cenário que você já validou manualmente na aula 4.6.
- [Onde o Jev faz sentido no meu projeto?](prompts/planejamento/avaliar-adocao-do-jev.md) · Compare alternativas e obtenha um relatório HTML antes de decidir sobre a adoção.
- [Créditos de IA e benefícios para startups](prompts/dicas/buscar-creditos-de-ia.md) · Pesquise programas, confira elegibilidade e acompanhe inscrições.
- [Candidatura ao Startup Qatar Investment Program](prompts/dicas/candidatar-startup-qatar.md) · Prepare os documentos e preencha a inscrição com assistência no navegador.

[↑ Voltar ao índice](#guia-de-aulas-e-prompts)
