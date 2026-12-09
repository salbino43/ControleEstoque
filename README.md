# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real


Toda semana, antes do fim de semana, eu confiro se o estoque de mobiliário de uma locação para eventos dá conta das reservas dos próximos dias. A conferência manual, evento por evento, é repetitiva e sujeita a erro de conta, e um erro desses vira cadeira faltando no dia do evento. Por isso a tarefa vale a pena delegar à IA, com a conferência do resultado feita por mim.


### Meus Atalhos


Adaptei dois modelos do kit.

O primeiro vem do template `02-templates/01-bom-prompt.md` (contexto, instrução, objetivo e formato) e serve para conferir o estoque contra as reservas toda semana. O que fica fixo é o contexto, a instrução e o formato da resposta. O que muda a cada uso são só os DADOS: a tabela de estoque e as reservas da semana.

O segundo vem do prompt `01-prompts/04-comparar-alternativas.md` e serve para decidir como cobrir uma falta. O que fica fixo são as opções, os critérios e a regra de a IA não decidir por mim. O que muda são a quantidade, o item e a data da falta.



```text
CONTEXTO
Controlo o estoque de mobiliário de uma locação para eventos. Tenho a tabela de estoque (total e em manutenção) e a lista de reservas da semana. Peças em manutenção não podem ser alugadas.

INSTRUÇÃO  
Compare, item por item, o que tenho disponível com o que as reservas pedem em cada data. Mostre a conta.

OBJETIVO
Saber antes do fim de semana quais itens faltam e quais sobram, para decidir com tempo.

FORMATO
Tabela com: item, disponível útil, demanda e situação (falta ou sobra, com a quantidade). Depois, duas seções separadas: "Fatos (vêm da tabela)" e "Sugestões da IA".

```


```text
Quero comparar alugar peças de terceiros, remanejar de outro evento e ajustar a quantidade com o cliente.

Meu objetivo é: cobrir a falta de [quantidade] de [item] no dia [data].

Use estes critérios:
1. custo
2. prazo para resolver
3. risco para a qualidade do evento
4. facilidade de execução

Para cada opção:
- apresente evidências relevantes;
- destaque benefícios;
- destaque riscos ou limitações;
- sinalize quando faltar informação.

Ao final, faça uma comparação clara com base nos critérios.
Não tome a decisão por mim. Mostre o raciocínio e os dados para que eu possa decidir.
```

### Minha Delegação

```text
OBJETIVO
Ter, toda semana antes do fim de semana, o relatório de disponibilidade do estoque de mobiliário para os eventos reservados, com as faltas e as sobras de cada item.

CONTEXTO
Controlo o estoque de mobiliário de uma locação para eventos. Cada evento reserva quantidades de cada item. Peças em manutenção não podem ser alugadas. Uso como base o meu atalho de conferência de estoque.

RECURSOS
Somente a tabela de estoque e a lista de reservas que eu colar na conversa. Sem internet e sem acesso a nenhum sistema meu.

LIMITES
Não inventar quantidade. Se faltar algum dado, me perguntar.
Não enviar mensagem a ninguém nem alterar reserva ou estoque.
Não usar nome de cliente no relatório.
Qualquer ação fora desta conversa depende da minha aprovação.

SUCESSO
Relatório de 1 página, com a conta de cada falta ou sobra visível.
Fatos (da tabela) separados das sugestões da IA.
Cada número bate quando eu refizer a conta na mão.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

<img width="608" height="571" alt="image" src="https://github.com/user-attachments/assets/4ea2e77b-9cdf-4a0f-87d1-8d01341cfa02" />


### O Resultado

<img width="848" height="308" alt="image" src="https://github.com/user-attachments/assets/dcaf3274-b453-49aa-aa15-050b9545c3aa" />

Estoque:

| Item | Total | Em manutenção |
|---|---|---|
| Cadeira | 200 | 8 |
| Mesa redonda | 25 | 1 |
| Puff | 40 | 0 |
| Aparador | 10 | 2 |

Reservas de sábado:

| Evento | Cadeira | Mesa redonda | Puff | Aparador |
|---|---|---|---|---|
| Evento A | 120 | 15 | 10 | 2 |
| Evento B | 90 | 8 | 20 | 3 |

Resultado entregue pela IA:

| Item | Disponível útil | Demanda | Situação |
|---|---|---|---|
| Cadeira | 192 | 210 | Falta 18 |
| Mesa redonda | 24 | 23 | Sobra 1 |
| Puff | 40 | 30 | Sobra 10 |
| Aparador | 8 | 5 | Sobra 3 |

**Fatos (vêm da tabela)**
- Cadeira: 200 menos 8 em manutenção dá 192 disponíveis. A demanda de sábado é 120 + 90 = 210. Faltam 18.
- Mesa redonda: 25 menos 1 dá 24. A demanda é 15 + 8 = 23. Sobra 1.
- Puff: 40 menos 0 dá 40. A demanda é 10 + 20 = 30. Sobram 10.
- Aparador: 10 menos 2 dá 8. A demanda é 2 + 3 = 5. Sobram 3.

**Sugestões da IA**
- Avaliar o aluguel de 18 cadeiras de terceiros para sábado.
- Verificar se alguma das 8 cadeiras em manutenção pode voltar antes de sábado.
- Conversar sobre a quantidade de cadeiras do Evento B.
- A sobra de 1 mesa redonda é pequena, então uma quebra pode virar falta.

Como conferi, com o checklist Pare, Confira, Use (`03-checklists/01-pare-confira-use.md`): primeiro avaliei o risco, porque uma conta errada significa peça faltando no dia do evento. Depois refiz a conta de cada item na mão, a partir da tabela de estoque e das reservas, e conferi se as peças em manutenção foram descontadas antes de comparar com a demanda. Por fim, separei o que a IA apresentou como fato (vem da tabela) do que é sugestão dela. A decisão de como cobrir a falta continua sendo minha.

### Como Foi para Você


Em vez de refazer a conta evento por evento, agora eu colo os dados, peço o relatório já com a conta aberta e uso o meu tempo para conferir. O ganho maior foi a separação entre fatos e sugestões: sei o que posso confiar direto da tabela e o que ainda preciso decidir. A regra que ficou é que a IA calcula e eu refaço ao menos uma conta antes de usar o relatório.

