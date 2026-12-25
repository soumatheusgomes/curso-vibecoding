# Prática guiada • Método PILOTO

Use estas atividades com os vídeos que não exigem um prompt novo. O exemplo acompanha uma agenda de salão. Troque os personagens e as regras pelo contexto do seu produto.

[Ver todas as aulas e prompts](README.md)

## Aula 0.1

**Apresentação · Escolha um problema que você conhece**

Anote quem sente o problema, como a pessoa resolve isso hoje e o que você quer facilitar.

> A recepcionista confere os horários em várias conversas de WhatsApp. Quero que ela encontre uma vaga sem consultar cada conversa.

**Antes de avançar** · Você consegue explicar a ideia em uma frase, sem listar tecnologias?

## Aula 0.2

**Manifesto · Defina o que significa terminar**

Escolha uma entrega que caiba em uma demonstração curta. Separe o que é essencial do que pode esperar.

| Primeira entrega | Como demonstrar | Fica para depois |
| --- | --- | --- |
| Reservar um horário livre | Criar a reserva, atualizar a tela e vê-la na agenda | Pagamento, lembrete e programa de fidelidade |

**Antes de avançar** · Escreva o teste que você mesmo fará para aceitar a entrega.

## Aula 1.1

**Contexto · O que você decide e o que delega à IA**

Defina o comportamento do produto antes de escolher a implementação. Compare dois casos que mudam em um detalhe.

- **Aceitar** uma reserva às 14h se o profissional estiver livre.
- **Recusar** a mesma solicitação se já houver uma reserva para esse profissional no horário. A reserva original precisa continuar intacta.

**Antes de avançar** · Explique a regra para outra pessoa e confira se ela chega aos mesmos dois resultados.

## Aula 3.2

**Projeto no ar · Valide a estrutura da aula 3.1**

1. Abra a pasta que o agente preparou e localize os comandos no README ou em `docs/setup.md` da aplicação.
2. Inicie os serviços locais do projeto. Confira se o banco está pronto e se a aplicação consegue se conectar a ele.
3. Inicie o Next.js e abra a URL indicada pelo terminal. Confira a página inicial e as rotas documentadas.
4. Se algo falhar, registre o comando, o primeiro erro sem dados privados e o resultado esperado. Corrija essa etapa antes de continuar.

**Antes de avançar** · Reinicie o ambiente e repita a verificação. Esta etapa é local. O [deploy em produção](prompts/deploy/configurar-e-publicar-aplicacao.md) vem na aula 6.1.

Se ainda não criou a base, volte ao [prompt da aula 3.1](prompts/desenvolvimento/criar-estrutura-do-projeto.md).

## Aula 4.1

**Claude Design · Transforme uma referência em regras**

Escolha uma tela que você possa usar como referência. No Claude Design, identifique a hierarquia visual e defina como cada elemento se comporta.

| Elemento | Decisão para a agenda |
| --- | --- |
| Texto | O horário fica em destaque. O nome do serviço vem em segundo plano. |
| Cor | O horário selecionado combina cor e marca de seleção. |
| Espaço | Horários do mesmo período formam um grupo. |
| Interação | O botão de reserva diferencia foco, envio em andamento e indisponibilidade. |

**Antes de avançar** · Confira se é possível distinguir um horário livre de um ocupado mesmo sem a cor.

## Aula 4.2

**Landing page · Guarde uma versão que você consiga recuperar**

1. Escreva para quem é o produto, qual problema resolve e qual ação o visitante deve tomar. Para a agenda, a ação pode ser “Ver horários”.
2. Gere a página com as regras da aula anterior. Confira o título, a ação principal e a leitura no celular.
3. Guarde a exportação original. Revise os arquivos antes de criar o commit e confira no GitHub se a versão enviada está no repositório correto. Exclua da seleção credenciais e arquivos locais de configuração.

**Antes de avançar** · Identifique o commit e a pasta de exportação que vai usar na [integração da aula 4.3](prompts/design/aplicar-sistema-de-design.md).

## Aula 4.4

**Landing page e painel · Reutilize os componentes**

Comece pela página pública e valide o caminho do visitante. Em seguida, monte o painel com os mesmos botões, campos e estilos de texto.

- Na página pública, clique em “Ver horários” e confira o destino.
- No painel, confira como a agenda aparece sem reservas, durante o carregamento e quando há um erro.
- Diferencie os dados de demonstração das informações que já vêm do servidor.

**Antes de avançar** · Compare as duas telas em janelas largas e estreitas. Liste quais ações ainda precisam do backend.

## Aula 4.5

**Backend · Leve uma regra da tela para o servidor**

Escolha uma ação do painel. Durante o Brainstorming, defina entrada, permissão, regra e resposta. No plano, separe tarefas que podem ser executadas de forma independente e reserve uma verificação de integração.

| Decisão | Exemplo de reserva |
| --- | --- |
| Entrada | Profissional, serviço e horário |
| Permissão | Recepcionista da unidade selecionada |
| Regra | O mesmo profissional não pode ter duas reservas para o mesmo horário |
| Resultado | Uma reserva salva ou um aviso de conflito, sem duplicação |

**Antes de avançar** · Confirme que a regra continua valendo no servidor e que a tela informa o resultado correto. Na aula 5.1, o [prompt principal](prompts/desenvolvimento/prompt-principal-de-desenvolvimento.md) reúne o processo completo, incluindo publicação na `main`.

## Aula 4.6

**Primeiros testes · Feche um ciclo por vez**

Inicie o ambiente conforme a documentação do projeto. Use dados fictícios para executar um fluxo de ponta a ponta.

1. Reserve um horário livre e recarregue a página. A reserva deve continuar visível.
2. Tente reservar o mesmo horário com o mesmo profissional. Confira se a tentativa foi recusada e se continua existindo uma única reserva.
3. Registre o resultado observado. Resolva qualquer divergência antes de iniciar a próxima funcionalidade.

**Antes de avançar** · Você consegue repetir o teste sem instruções extras? Para automatizar esse cenário depois, use o [guia opcional de testes](prompts/testes/proteger-fluxos-principais.md).

[Voltar ao índice do curso](README.md)
