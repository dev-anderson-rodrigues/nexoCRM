# CRM: escopo da v1

## O que é e para quem

Um CRM simples para quem vende pelo WhatsApp: provedor, clínica, academia. A ideia não é competir em recursos com RD ou Pipedrive, e sim já nascer ligado ao atendimento. O lead que a IA qualificou aparece no funil com a conversa, o plano sugerido e a temperatura, sem ninguém copiar nada. E o atendimento sabe quando o contato tem uma negociação aberta.

| Pessoa | Usa para |
| --- | --- |
| Consultor ou vendedor | Ver os próprios negócios, falar com o lead, mover no funil, cumprir tarefas |
| Gestor comercial | Ver o funil inteiro, de onde vêm os leads e quanto está sendo fechado |
| Administrador da empresa | Configurar etapas do funil, motivos de perda e quem recebe cada lead |

Tudo fica dentro do nexochat, com os mesmos usuários. O consultor sai do funil e abre a conversa do lead em um clique.

## Requisitos da v1

| ID | Requisito |
| --- | --- |
| CRM01 | Funil em colunas, com etapas configuráveis por empresa. Padrão: Novo, Em contato, Proposta, Fechado ganho, Fechado perdido |
| CRM02 | Negócio com contato, valor, plano de interesse, origem, temperatura, responsável e data prevista |
| CRM03 | Linha do tempo do negócio: conversas do nexochat, mudanças de etapa, tarefas e notas |
| CRM04 | Tarefas com data e responsável, e aviso no nexochat quando vencem |
| CRM05 | Distribuição de leads novos: para um responsável fixo ou em rodízio entre os consultores |
| CRM06 | Motivo obrigatório ao marcar como perdido, de uma lista que a empresa define |
| CRM07 | Origem do lead: atendimento por IA, chatbot, indicação, campanha ou cadastro manual |
| CRM08 | Painel do gestor: negócios por etapa, taxa de conversão por origem e motivos de perda |
| CRM09 | Criar negócio manualmente a partir de uma conversa do nexochat |
| CRM10 | Ao marcar como ganho, criar o cliente no ERP pelo conector (IXC na TopLink). Só deixa ganhar com nome, CPF ou CNPJ, endereço e plano preenchidos, e mostra o código do cliente criado. Se o ERP recusar, o negócio fica ganho com um aviso e uma tarefa para o responsável |
| CRM11 | Funcionar sem o Atendimento por IA: o Chatbot de fluxos ganha o bloco "Criar negócio no CRM", que leva para o funil o que o fluxo coletou |

Regras que valem desde a v1:

- Um contato pode ter vários negócios, mas só um aberto por produto ou plano, para não duplicar lead quando a pessoa chama de novo.
- O negócio que chega da IA já vem com a origem preenchida e não pode ter a origem trocada depois. É o que mede o retorno do atendimento por IA.
- CPF e documentos aparecem mascarados para quem não é o responsável nem o gestor.

## Conversa com os outros produtos

O que o CRM recebe:

| Evento | De | O que o CRM faz |
| --- | --- | --- |
| `lead.qualificado` | Atendimento por IA | Cria o negócio na primeira etapa com resumo da conversa, plano sugerido, temperatura, cobertura confirmada e quem indicou. Distribui para um consultor |
| `lead.capturado` | Chatbot de fluxos | Cria o negócio com o que o fluxo coletou (nome, CEP, opção escolhida) e origem chatbot. Distribui para um consultor |
| `atendimento.finalizado` | Atendimento por IA, Chatbot | Registra na linha do tempo do negócio aberto, se houver |
| `cancelamento.pedido` | Atendimento por IA | Cria tarefa de retenção para o responsável pela conta, com o motivo registrado pela IA |
| `pesquisa.respondida` | Campanhas e pesquisas | Nota baixa vira tarefa de contato |
| `agendamento.criado` | Agendamento | Registra na linha do tempo (ex.: visita de instalação marcada) |

O que o CRM publica:

| Evento | Para | O que acontece lá |
| --- | --- | --- |
| `negocio.aberto` | Atendimento por IA | Se o lead chamar de novo, a IA já sabe da negociação e passa direto para o consultor responsável |
| `negocio.ganho` | Agendamento, Atendimento por IA | O Agendamento sugere a instalação. A IA passa a tratar o contato como cliente |
| `negocio.perdido` | Campanhas e pesquisas | Entra numa lista para campanha futura, respeitando o opt-out |

Consulta na hora: `crm.buscar_negocio(contato)`, usada pelo agente de vendas antes de qualificar. Se já existe negócio aberto, ele não qualifica de novo e entrega para o consultor que já cuida.

No pacote Provedor, o ponto de escolha `ao_qualificar_lead` ganha um caminho automático: se a empresa contratou o CRM, a opção `registrar_no_crm` já vem ligada ao CRM do Nexohub, sem conexão externa. Quem usa outro CRM continua podendo ligar o seu por um conector.

## Telas

Todas dentro do nexochat, num menu CRM que só aparece para quem contratou. As imagens estão em [telas/nexochat](../../telas/nexochat).

| Código | Tela | O que mostra | Requisitos |
| --- | --- | --- | --- |
| C01 | Funil | Colunas por etapa com cartões de negócio (contato, valor, origem, temperatura, dias parado). Arrastar muda a etapa | CRM01, CRM05 |
| C02 | Negócio | Dados do negócio, linha do tempo, tarefas e o atalho para abrir a conversa | CRM02, CRM03, CRM04 |
| C03 | Minhas tarefas | Tarefas do usuário por data, com as vencidas no topo | CRM04 |
| C04 | Painel do gestor | Negócios por etapa, conversão por origem, motivos de perda | CRM07, CRM08 |
| C05 | Configuração do funil | Etapas, motivos de perda e regra de distribuição | CRM01, CRM05, CRM06 |

No painel lateral da conversa (K05) aparece um bloco com o negócio aberto do contato, ou o botão "Criar negócio" quando não houver (CRM09).

## Fora da v1

- Propostas e contratos em PDF, assinatura digital.
- Automações configuráveis pelo cliente ("quando mudar de etapa, faça X"). Na v1 só existem as reações aos eventos acima.
- Metas e comissão por vendedor.
- Integração de e-mail e de ligações.
- Importação de outro CRM, a não ser por planilha simples.
- Vários funis por empresa. Na v1 é um funil só, com etapas configuráveis.
- App próprio. O consultor usa o nexochat no celular.

## Depois da v1: vendas recorrentes

O mesmo CRM ganha um segundo pacote, para quem vende software e serviço recorrente: software houses, agências, freelancers e eu mesmo. Não é outro CRM. Muda o pacote e os conectores (ver [decisão 001](../decisoes/001-nexohub-central-de-produtos.md)).

Minha empresa usa esse pacote como cliente zero. A primeira fatia é a que eu preciso:

| ID | Requisito |
| --- | --- |
| CRM20 | Proposta com itens do catálogo da central (produto, plano, implantação, manutenção mensal) |
| CRM21 | Proposta ganha publica `proposta.ganha`, e a central abre o kickoff com os produtos da proposta |
| CRM22 | Contratos recorrentes (assinatura, manutenção mensal) e avulsos (projeto), com início, reajuste e renovação |
| CRM23 | Carteira de cobrança: o CRM gera a cobrança e a régua, o gateway emite PIX, boleto ou cartão. Uma cobrança por contrato e competência, nunca duas |
| CRM24 | Pagamento confirmado por webhook do gateway, processado pelo id do gateway para não contar duas vezes |
| CRM25 | Visão de receita: recorrente do mês, a vencer, inadimplência e valor por cliente |
| CRM26 | Alerta de risco quando a central publica `saude.alterada` com saúde ruim num cliente ativo |

O que for só da minha operação (nota fiscal, horas de manutenção) entra como módulo liberado por plano.

## Decisões

| Pergunta | Decisão |
| --- | --- |
| O negócio ganho cria o cliente no ERP? | Sim, pelo conector, com os dados mínimos conferidos antes (CRM10) |
| O CRM é vendido sem o Atendimento por IA? | Sim. Sem IA, ele recebe leads do Chatbot de fluxos pelo bloco "Criar negócio no CRM" (CRM11) |
| Precisa de app na v1? | Não. O nexochat no celular resolve |
| Meu CRM e o dos clientes são produtos diferentes? | Não. É o mesmo CRM com pacotes por ramo. O meu usa o pacote de venda de software |

Com isso o CRM tem três portas de entrada de lead: a IA qualificando, o chatbot capturando e o consultor criando a partir de uma conversa. As três chegam no mesmo funil com a origem marcada, e o painel do gestor compara a conversão de cada uma.
