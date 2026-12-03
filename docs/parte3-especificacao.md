# Especificação do Projeto (Tolerância a Falhas)

**Unidade 2 – Parte 3 · Explicar e demonstrar a tolerância a falhas**

|                         |                                                                                                                                              |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo**            | Explicar os mecanismos de tolerância a falhas implementados na Parte 2, mostrando no código como funcionam, e provar, executando o sistema, que eles realmente melhoram a tolerância a falhas. |
| **O que se implementa** | Só a forma de executar e medir as duas versões. O IMDTravel não muda nesta parte.                                                            |
| **Equipe**              | A mesma das Partes 1 e 2. Mínimo 2, máximo 3 pessoas.                                                                                        |
| **Pré-requisito**       | As tags BASELINE (Parte 1) e FAULT-TOLERANT (Parte 2), as duas subindo com um único comando.                                                |
| **Entrega**             | Um relatório (slides ou documento), os scripts e as saídas das execuções, e um vídeo de aproximadamente 20 minutos explicando o relatório.   |
| **Restrição central**   | As duas versões são executadas com todas as falhas ligadas, com o mesmo procedimento e os mesmos parâmetros. Sem isso, não há comparação.   |

> **Terceira de três partes subsequentes.** A [Parte 1](parte1-especificacao.md) construiu o IMDTravel sem proteção (tag BASELINE). A [Parte 2](parte2-especificacao.md) injetou falhas nas dependências e tornou o IMDTravel resiliente a elas (tag FAULT-TOLERANT). Esta parte explica o que foi feito e demonstra, com as duas versões lado a lado, o que mudou.

**Documentos desta parte**

| Documento | Conteúdo |
|---|---|
| Esta especificação | O que o relatório explica, as evidências exigidas, o vídeo e a entrega. |
| [Especificação da Parte 2](parte2-especificacao.md) | As propriedades P1–P12 que os mecanismos precisam garantir. |
| [Injeção de falhas](../FALHAS.md) | O modelo de falhas e como ligar cada falha. |
| [Testes com falhas](../TESTES-FALHAS.md) | O `cenario.sh`, que pode servir de ponto de partida para a execução das duas versões. |

# 1. O que esta parte pede

Na Parte 2, a equipe implementou no IMDTravel estratégias de tolerância a falhas. Esta parte pede duas coisas:

1. **Explicar os mecanismos.** Quais mecanismos de tolerância a falhas foram implementados, que falha cada um trata e como ele foi implementado — mostrando o código.
2. **Provar que eles funcionam.** Executar as duas versões — BASELINE (sem tolerância) e FAULT-TOLERANT (com tolerância) — com **todas as falhas ligadas**, e mostrar, com evidências da execução, que a versão tolerante tolera de fato o que a outra não tolera.

As duas coisas são apresentadas num **relatório** (slides ou documento) e num **vídeo** de aproximadamente 20 minutos que explica o relatório.

> O entregável desta parte não é “implementamos um circuit breaker”. É “este é o circuit breaker, nesta linha; com as falhas ligadas, a versão sem ele fez isto, a versão com ele fez aquilo, e este trecho do log mostra o momento em que ele agiu”. Mecanismo sem evidência de execução conta como não implementado.

# 2. A explicação dos mecanismos

Para **cada** mecanismo de tolerância a falhas implementado no IMDTravel, o relatório apresenta:

| **Item**                     | **O que se espera**                                                                                                      |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **Nome e padrão**            | O nome do mecanismo e o padrão do catálogo de onde ele vem (HANMER, *Patterns for Fault Tolerant Software*), quando houver. |
| **Falha tratada**            | Qual das falhas das dependências ele trata (Tempo, Omissão, Resposta, Crash) e quais propriedades P1–P12 da Parte 2 ele ajuda a garantir. |
| **Como funciona**            | O comportamento, em poucas frases ou num diagrama: o que ele detecta, o que faz quando detecta, quando volta ao normal.    |
| **Onde está no código**      | Arquivo e linha, com o trecho de código que implementa o essencial — não o arquivo inteiro.                              |
| **Parâmetros**               | Os valores adotados (prazos, limites, tamanhos, idades), a variável de ambiente de cada um e a justificativa do valor.     |
| **Limitações**               | O que ele não resolve, e o que acontece se a hipótese em que ele se apoia não valer.                                     |

Se a equipe usou um framework de resiliência pronto, a explicação é a mesma: qual estratégia o framework implementa, como ele foi configurado e onde essa configuração está no código.

O relatório termina com uma visão de conjunto: como os mecanismos convivem no caminho de uma compra, e em que ordem cada um age.

# 3. As evidências

## 3.1 O que é obrigatório

- **As duas versões.** O mesmo procedimento roda contra o IMDTravel da tag BASELINE e contra o da tag FAULT-TOLERANT. Trocar de versão não pode exigir editar código.

- **Todas as falhas ligadas.** As quatro falhas da Parte 2 ([Injeção de falhas](../FALHAS.md)) ficam ligadas ao mesmo tempo, pelas variáveis `FAULT_*`:

  | **Falha** | **Endpoint**    | **Serviço** | **Variáveis**                              |
  |-----------|-----------------|-------------|--------------------------------------------|
  | Tempo     | `GET /flight`   | AirlinesHub | `FAULT_FLIGHT_P`, `FAULT_FLIGHT_TTL_SEC`   |
  | Omissão   | `POST /sell`    | AirlinesHub | `FAULT_SELL_P`, `FAULT_SELL_TTL_SEC`       |
  | Resposta  | `GET /convert`  | Exchange    | `FAULT_CONVERT_P`, `FAULT_CONVERT_TTL_SEC` |
  | Crash     | `POST /bonus`   | Fidelity    | `FAULT_BONUS_P`, `FAULT_BONUS_TTL_SEC`     |

  Os valores de `p` e `ttlSec` são escolhidos pela equipe, declarados no relatório e **idênticos nas duas versões**. Eles precisam ser altos o bastante para que cada falha aconteça várias vezes durante a execução.

- **Os mesmos parâmetros.** Mesmo número de compras, mesma concorrência, mesmo catálogo, mesmas imagens de dependência (tag `parte2`), mesma máquina. O estado é limpo antes de cada execução: dependências recriadas e registro de vendas vazio.

- **Volume que signifique alguma coisa.** Pelo menos 100 compras por execução, e mais de uma compra simultânea.

- **Reprodutível.** O procedimento está num script versionado no repositório, que qualquer pessoa consegue rodar seguindo o README.

## 3.2 A ferramenta é livre

Não há obrigação de usar ferramentas como JMeter, k6 ou Postman. Um script shell com `curl`, um programa em qualquer linguagem ou qualquer outra opção serve, desde que execute as duas versões da mesma forma e produza as medidas da seção 3.3. O [`cenario.sh`](../TESTES-FALHAS.md) do repositório pode servir de ponto de partida.

## 3.3 O que as evidências mostram

**Comparação das duas versões**, com números medidos em cada uma:

| **Medida**                                    | **BASELINE** | **FAULT-TOLERANT** |
|-----------------------------------------------|--------------|--------------------|
| Compras tentadas                              |              |                    |
| Compras concluídas (201)                      |              |                    |
| Respostas por código (409, 500, 502, 503, 504, sem resposta) |  |                  |
| Tempo de resposta: médio, p95 e máximo        |              |                    |
| Compras que passaram do prazo total           |              |                    |
| Vendas com valor inválido em `/sales`         |              |                    |
| Assentos consumidos sem venda registrada      |              |                    |
| Bônus devidos × bônus creditados              |              |                    |

**O mecanismo em ação.** Para cada mecanismo explicado na seção 2, pelo menos uma evidência de que ele agiu durante a execução: o trecho do log (com o `X-Correlation-Id`), a resposta do `GET /status` ou a saída do script que mostra o momento em que ele detectou a falha e o que fez em seguida.

**A ligação entre as duas.** Para cada diferença relevante entre as versões, qual mecanismo a explica.

# 4. O relatório

Em slides ou em documento, à escolha da equipe, com:

1. a lista dos mecanismos e a visão de conjunto;
2. a explicação de cada mecanismo (seção 2), com os trechos de código;
3. o procedimento de execução: a ferramenta, os parâmetros, os valores de `p` e `ttlSec`, a máquina;
4. a tabela de comparação e as evidências de cada mecanismo em ação (seção 3.3);
5. a avaliação: o que melhorou, o que não melhorou como esperado, e por quê.

# 5. O vídeo

- Aproximadamente **20 minutos** (entre 17 e 23).
- Explica o relatório: os mecanismos, o código e as evidências.
- Mostra **pelo menos uma execução real** das duas versões com as falhas ligadas, e não só capturas de tela.
- Todos os membros da equipe aparecem falando.
- Link no README do repositório (YouTube não listado, Google Drive ou similar), acessível sem pedido de permissão.

# 6. Forma de entrega

- O **relatório**, em PDF, no repositório (ou com link no README).
- Os **scripts** de execução, numa pasta `evidencias/` do repositório.
- As **saídas** de cada execução das duas versões, em `evidencias/`: a saída do script e os trechos de log usados como evidência.
- No **README**: como rodar os scripts contra cada versão, os parâmetros usados e o link do vídeo.
- As tags BASELINE e FAULT-TOLERANT continuam existindo e funcionando, porque a demonstração depende delas.

# 7. Avaliação

| **Critério**                          | **Peso** | **O que distingue nota alta de nota baixa**                                                                                  |
|---------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------|
| **Explicação dos mecanismos**         | 30       | Cada mecanismo com falha tratada, funcionamento, código apontado, parâmetros justificados e limitações.                       |
| **Evidências da execução**            | 35       | As duas versões com todas as falhas ligadas, mesmos parâmetros, números medidos e cada mecanismo flagrado em ação.            |
| **Relatório**                         | 15       | Claro, completo e coerente com o código e com as evidências.                                                                 |
| **Vídeo**                             | 15       | Explica o relatório, mostra execução real, cabe nos ~20 minutos, todos os membros falam.                                     |
| **Reprodutibilidade**                 | 5        | Os scripts rodam seguindo o README e produzem resultados da mesma ordem dos apresentados.                                    |

# 8. Erros que custam pontos

| **O erro**                                              | **Por que é um erro**                                                                                     |
|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Mecanismo explicado, mas sem evidência de execução      | Não há como saber se ele existe fora do slide.                                                            |
| Executar só a versão tolerante                          | Sem a BASELINE, não há com o que comparar: a melhora não aparece.                                         |
| Parâmetros ou falhas diferentes entre as duas versões   | A diferença medida passa a ser a dos parâmetros, não a das versões.                                       |
| Ligar só algumas falhas                                 | A especificação pede todas ligadas ao mesmo tempo: é assim que os mecanismos precisam conviver.           |
| Captura de tela sem o script que a produziu             | Não é evidência reproduzível: é anedota.                                                                  |
| Mostrar o arquivo inteiro em vez do trecho essencial    | O código que importa se perde; a explicação vira leitura de código.                                       |
| Contar só as compras concluídas                         | Uma versão que conclui mais compras vendendo assentos sem registro ou com valor errado não está melhor.    |
| Vídeo que só lê os slides, ou muito além dos 20 minutos | O vídeo explica e demonstra; não substitui nem repete o relatório.                                        |
