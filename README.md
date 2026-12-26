# PriorizAI

Protótipo low-code de priorização automática de atividades, criado no Gemini Canvas. O PriorizAI transforma critérios de prazo, impacto no cliente e esforço em uma pontuação objetiva, para ajudar pessoas e empresas a decidir o que fazer primeiro sem depender apenas de impressão subjetiva.

**Demo ao vivo:** [abrir o protótipo no Gemini Canvas](https://gemini.google.com/share/8a08c84f6620?skid=58c28826-9e0d-4d31-9a77-e06593efeb2d)

**Post de apresentação:** [publicação no LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7511163785488003072/)

## O problema

Listas de atividades costumam misturar urgência, importância e esforço na mesma decisão. Quando tudo parece prioridade, a escolha vira subjetiva e difícil de explicar para outras pessoas da equipe. O PriorizAI testa uma forma simples e auditável de pontuar cada atividade com regras claras.

## Como funciona

Cada atividade recebe pontos em três critérios:

| Critério | Condição | Pontos |
| --- | --- | --- |
| Prazo | Vence hoje | +80 |
| Prazo | Vence em 2 a 5 dias | +50 |
| Prazo | Vence em mais de 5 dias | +30 |
| Impacto no cliente | Sim | +50 |
| Impacto no cliente | Não | +0 |
| Esforço estimado | 1 dia | +40 |
| Esforço estimado | 2 dias | +20 |
| Esforço estimado | 3 dias ou mais | +0 |

A soma dos três critérios gera a nota final da atividade:

- **Nota de corte: 110 pontos.** Atividades com nota igual ou maior que 110 entram na faixa de atenção imediata.
- **Nota máxima: 170 pontos.** É o teto da escala, alcançado por uma atividade que vence hoje, tem impacto no cliente e exige 1 dia de esforço.
- **Prioridade máxima:** a atividade no topo da ordenação, com a maior nota entre as cadastradas, é tratada como prioridade máxima do momento.

## Exemplo de simulação

| Atividade de exemplo | Prazo | Impacto no cliente | Esforço | Nota |
| --- | --- | --- | --- | --- |
| Corrigir falha que afeta o cliente hoje | Hoje, +80 | Sim, +50 | 1 dia, +40 | **170** |
| Preparar relatório da semana | 3 dias, +50 | Não, +0 | 2 dias, +20 | **70** |
| Revisar documentação interna | Mais de 5 dias, +30 | Não, +0 | 3 dias ou mais, +0 | **30** |

Nesse cenário, a primeira atividade atinge a nota máxima de 170 e vira a prioridade máxima. As demais ficam abaixo da nota de corte de 110 e podem ser programadas depois.

## Auditoria da decisão

A pontuação não é uma caixa-preta. Para cada atividade, é possível conferir de onde vieram os pontos:

- quantos pontos vieram do prazo;
- quantos pontos vieram do impacto no cliente;
- quantos pontos vieram do esforço estimado;
- qual foi a nota final e se ela passou da nota de corte.

Isso permite explicar a ordem da lista para qualquer pessoa, revisar uma decisão e identificar se o problema está na regra ou no dado informado.

## Regras ajustáveis

Os pesos foram pensados para poderem ser ajustados ao contexto de cada pessoa ou empresa:

- uma operação mais sensível a prazo pode aumentar os pontos de vencimento;
- um time focado em cliente pode aumentar o peso do impacto;
- um time com pouca capacidade pode valorizar ainda mais tarefas de esforço curto.

A nota de corte também pode ser recalibrada. O importante é manter a regra explícita, para a prioridade continuar comparável entre atividades.

## Simulação antes de decidir

Antes de fechar a lista do dia, a simulação permite testar cenários:

1. cadastre as atividades com prazo, impacto e esforço;
2. veja a nota e a ordem resultante;
3. ajuste um critério, como o prazo ou o esforço, e observe o efeito na nota;
4. compare o cenário novo com o anterior e decida com base na regra, não no achismo.

## Como testar na demo

1. Abra a [demo no Gemini Canvas](https://gemini.google.com/share/8a08c84f6620?skid=58c28826-9e0d-4d31-9a77-e06593efeb2d).
2. Cadastre algumas atividades reais ou de exemplo, informando prazo, impacto no cliente e esforço estimado.
3. Confira a nota de cada atividade e a ordem de prioridade gerada.
4. Teste uma atividade que vence hoje, tem impacto no cliente e esforço de 1 dia: ela deve atingir 170 pontos.
5. Altere os critérios de uma atividade e observe como a nota muda em relação à nota de corte de 110.

## Tecnologias e abordagem

- **Gemini Canvas:** ambiente low-code usado para prototipar a experiência e a lógica de priorização com apoio de IA.
- **Regras de pontuação explícitas:** a decisão é baseada em critérios nomeados e pesos conhecidos, o que facilita auditoria e ajuste.
- **JavaScript:** linguagem da lógica de cálculo e ordenação no protótipo.

Este repositório documenta o protótipo, suas regras e seus links públicos. O código executável do protótipo está na demo compartilhada do Gemini Canvas, e ainda não está versionado aqui.

## Limitações honestas do protótipo

- É um protótipo low-code, não um produto em produção.
- Não há backend próprio, autenticação ou controle de acesso neste estágio.
- A persistência das atividades depende do ambiente da demo, sem garantia de banco de dados próprio.
- Não há integração com ferramentas de gestão, calendário ou mensageria.
- As regras atuais são uma primeira calibragem e ainda precisam de validação com uso real e mais cenários.
- O acesso depende do link compartilhado do Gemini Canvas, que pode mudar ou sair do ar.
- Não insira dados sensíveis de clientes na demo pública.

## Próximos passos

- Versionar o código do protótipo neste repositório, com testes das regras de pontuação.
- Adicionar persistência própria para atividades, histórico e auditoria das decisões.
- Permitir configurar pesos e nota de corte por pessoa ou empresa, com registro das alterações.
- Criar integrações com calendário e ferramentas de gestão de tarefas.
- Usar IA para sugerir prazo, impacto e esforço a partir da descrição da atividade, mantendo a pontuação final auditável.
- Publicar uma versão hospedada própria, sem depender apenas do link do Gemini Canvas.

## Autor

Desenvolvido por [Adalberto Júnior](https://github.com/adalbertojr-code), AI Engineer em especialização, com foco em agentes de IA e automação para pessoas e empresas.

## Licença

Projeto pessoal sob licença MIT. Veja o arquivo [LICENSE](LICENSE).
