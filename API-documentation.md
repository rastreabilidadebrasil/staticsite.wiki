# índice
1. [Introdução](#introdução)
2. [Protocolo de comunicação](#Protocolo-de-Comunicação)
3. [Token do Lado do Cliente](#Token-do-Lado-do-Cliente)
4. [Verificação de Processo Assíncrono](#Fluxo-de-Mensagens-e-Verificação-de-Processo-Assíncrono) 
5. [Regras de Negócio](#Regras-de-Negócio)
6. [Interação com o Usuário](#Interação-com-o-Usuário)
7. [Requisitos do Sistema da API Consumer](#Requisitos-do-sistema-da-API-Consumer)
8. [API SERVICES](#API-SERVICES)
    1. [especificação de mensagem do cabeçalho](#Especificação-de-mensagem-do-cabeçalho)
    2. [mensagem única de registro de item médico em lote](#mensagem-única-de-registro-de-item-médico-em-lote)
    3. [mensagem de registro de item médico em lote](#batch-medical-item-registration-message)
    4. [Evento de geração de seriais para produtos médicos](#Evento-de-geracao-de-seriais-para-produtos-medicos)
    5. [Evento de geração de seriais para produtos genericos](#Evento-de-geracao-de-seriais-para-produtos-genericos)  
    6. [mensagem de agregação](#mensagem-de-agregação)
    7. [mensagem de transferência](#mensagem-de-transferência-checkout-ou-checkin)
    8. [mensagem de finalização](#mensagem-de-fim-de-vida-retenção-de-qualidade-destruição-etc)
    9. [cancelamento de evento](#cancelamento-de-evento)
    10. [estrutura de eventos síncronos](#estrutura-de-eventos-síncronos)
    11. [status service](#status-service)
    12. [encontrar checkout](#encontrar-checkout)
    13. [encontrar a agregação](#encontrar-a-agregação)




## Introdução
Este é o site de documentação da API de rastreabilidade de produtos médicos R&B
A versão 2.0 da API é uma versão renovada e tem muitas novas funcionalidades
* Os eventos são enviados para o serviço de captura de eventos (registro, alteração de estado, agregação ou cancelamento)
* Uma vez processada, a mensagem retornará:
    * http response code 200 for messages that were processed _without_ errors
    * http response code 400 for messages that were processed _with_ errors

## Protocolo de Comunicação
A API da R&B funciona sob http (https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html) por SSL, o que significa que todas as mensagens são criptografadas com a chave pública do servidor e só podem ser lidas pelo servidor usando chave privada. A autenticidade da chave é garantida pela autoridade de certificação presente na hierarquia de certificados.

Cumprimos as regras e recomendações do RFC 2616, vale citar o código de resposta HTTP:
* 1xx: Informação - Solicitação recebida, continuando processo
* 2xx: Sucesso - A ação foi recebida, entendida e aceita com sucesso
* 3xx: Redirecionamento - outras ações devem ser tomadas para concluir a solicitação
* 4xx: Erro do cliente - A solicitação contém uma sintaxe incorreta ou não pode ser atendida ou contém erros na regras de negócios
* 5xx: Erro do servidor - O servidor não conseguiu atender a uma solicitação aparentemente válida

**INFORMAÇÃO IMPORTANTE DE IMPLEMENTAÇÃO**

#### 2xx respostas
Se o processo ocorrer corretamente, você obterá um código 200.

#### 4xx respostas 
* NÃO DEVE SER RETIDO SEM AS CORREÇÕES ADEQUADAS *


Se você receber um código de status 4xx de uma solicitação, isso significa um dos seguintes:
* bad JSON format
* authentication Issue - Suas informações de autenticação não são válidas
* authorization Issue - Embora você tenha autenticado com sucesso, você está tentando realizar uma ação que não tem a devida permissão
* business rule Issue - (veja a [regra de negócios](#business-rules))

#### 5xx respostas
* 504 Gateway Timeout - *ATTENTION* por favor veja [verificação de processo Assíncrono](#asynchronous-process-verification) antes de tentar novamente

* other 5xx errors - *SHOULD ALWAYS BE RETRIED* Sugerimos que a mensagem seja repetida após um atraso predefinido (talvez 30 segundos), mas isso realmente corresponde aos seus requisitos de implementação - geralmente significa um problema de disponibilidade do servidor, portanto, você deve continuar tentando enviar as mensagens até que elas passem.

#### Conexão quebrada
* *ATTENTION* por favor veja [verificação de processo assíncrono](#message-flow-and-asynchronous-process-verification) antes de tentar novamente


## Token do Lado do Cliente
O token do lado do cliente é um token exclusivo gerado pelo sistema consumidor da API que pode ser usado posteriormente na verificação do processo em caso de um problema de comunicação
O token do lado do cliente é ** OBRIGATÓRIO ** para TODAS as mensagens de rastreamento e rastreio e deve ser uma implementação da [UUID] (https://en.wikipedia.org/wiki/Universally_unique_identifier) versão 4 ou versão 5 (de acordo com [ RFC4122] (https://tools.ietf.org/html/rfc4122))
Estão prontos para implementar o UUID para todas as linguagens de programação conhecidas.

## Fluxo de Mensagens e Verificação de Processo Assíncrono
No advento de atingir o tempo limite ou uma falha de conexão, você precisa verificar se a mensagem foi processada corretamente ou não antes de enviar outra mensagem ao sistema.
Geralmente, as chances são de que sua mensagem tenha sido recebida pelo nosso sistema antes do tempo limite ou da conexão a ser interrompida. Portanto, o primeiro passo seria verificar (consulte [serviço de verificação de status] (# status-service)) usando o token do lado do cliente se a mensagem foi recebida e se foi processada sem erros antes de enviar qualquer outra mensagem (sob o risco de quebrar a regra sagrada de ordenação de mensagens)

**INFORMAÇÃO IMPORTANTE DE IMPLEMENTAÇÃO:**
A ordenação de mensagens é *primordial* para que as mensagens com itens comuns (isto é, as mensagens tenham pelo menos um item comum, direta ou indiretamente afetado) só devem ser enviadas depois de confirmar que a mensagem anterior foi processada sem erros
*Veja como uma falha deve ser tratada *: uma mensagem de agregação e uma mensagem de retenção de qualidade referentes à mesma agregação devem ser enviadas usando o seguinte fluxo:

1. gerar o Token do Lado do Cliente (UUID_1)
2. enviar mensagem de agregação com UUID_1
3. enquanto aguarda a resposta da mensagem de agregação para a conexão foi descartada
4. chame o [status service] (# status-service) usando o UUID_1 token
5. assumindo que a resposta do serviço de status foi de que a mensagem de agregação foi processada sem erros
6. gere outro Token do Lado do Cliente (UUID_2) - tem que ser gerado para cada mensagem e não pode ser reutilizado
7. envie uma mensagem de retenção de qualidade referente à agregação criada anteriormente (e confirmado)
8. o sistema responde com um código 200 - processado sem erros


## Regras de Negócio
Todos os eventos de envio são processados de forma assíncrona de acordo com essas regras de negócios:
* Existência (não solicitada para chamadas de registro) - O item deve estar previamente cadastrado na RB
* Propriedade - O item deve estar em posse do chamador do evento, o que significa que o produto não deve ter um checkout da empresa usuária registrada anteriormente. (Em relação às mensagens de registro, a validação é um pouco diferente: o item será verificado quanto à duplicação e se a empresa tiver direitos de produção para esse número de GTIN)
* Cronologia - O sistema não aceitará mensagens com registro de data e hora que sejam menores ou iguais do que o último registro de data e hora da mensagem aceito anteriormente. Em outras palavras, nenhum evento poderá ter uma data menor ou igual ao último evento recebido e processado.
* Disponibilidade - O sistema não aceitará mensagens com itens que não estejam disponíveis (ou seja, descartados - roubo, destruição, retenção de qualidade ou qualquer outro status de evento de fim de vida)

## Interação com o Usuário
**INFORMAÇÃO IMPORTANTE DE IMPLEMENTAÇÃO:** Qualquer erro de regra de negócios deve ser * IMEDIATAMENTE * notificado ao usuário atual do sistema. A violação de regras de negócios é uma falha de regulamentação e você deseja notificar o usuário do sistema (geralmente por meio do sistema GUI), por exemplo, se houver um erro de propriedade para uma agregação, você deve informar ao usuário para selecionar outro identificador de agregação. usado e que será uma falha de regulação grave para permitir que o usuário continue usando o identificador defeituoso. (os identificadores de agregações expiram em um período de tempo configurável, se o identificador de agregação expirar, isso não acionará erros de propriedade).

## Requisitos do sistema da API Consumer
Requisitos mínimos para qualquer sistema de clientes a ser aprovado pelos padrões de qualidade da RB:
* Ter um caminho de auditoria de mensagens enviadas
* Ter relatórios de mensagens atualmente enfileiradas
* Assegure-se de que as mensagens serão processadas de maneira ordenada e que nenhuma sequência de mensagens com itens comuns será enviada sem confirmar o status de bem sucedido de cada uma delas antes de enviar a próxima.
* IMEDIATAMENTE avisar o usuário sobre uma violação de alguma regra de negócio
* Ter os controles de fila apropriados para garantir que, em caso de problemas de servidor ou conectividade, as mensagens serão enfileiradas corretamente e serão enviadas de acordo com as regras de ordem de item comuns mencionadas acima (se um item estiver presente em mais de uma mensagem, o sistema precisa garantir que as mensagens serão enviadas em ordem e que serão processadas com sucesso antes de enviar a próxima)
* Avisar IMEDIATAMENTE o usuário que há um problema de comunicação (servidor ou conectividade) para que o usuário possa executar as ações adequadas.

## API SERVICES

### Especificação de mensagem do cabeçalho
Todas as mensagens da API devem ter os seguintes campos de cabeçalho
* Company-Id: o número de identificação da empresa fornecido pela RB
* Login: o usuário  
* Auth-Token: o token de autenticação fornecido pelo RB ou pelo processo de login
* ClientSideToken: (opcional) - UUID - um UUID é representado por 32 dígitos hexadecimais minúsculos, exibidos em cinco grupos separados por hífens, na forma 8-4-4-4-12 para um total de 36 caracteres (32 caracteres alfanuméricos e quatro hífens) .

### single medical item registration message
* url: */rest/2/event/medical_item/registration*
* http method: *POST*


#### corpo da mensagem:
* trackableItem
  * gtin - _obrigatório_ - até 14 dígitos
  * anvisaNumber - _obrigatório_ - 13 elementos numéricos
  * serialNumber - _obrigatório_ - 13 elementos numéricos
  * batchCode - _obrigatório_ - até 20 caracteres alfa num[ericos (Letra Maiúscula é _OBRIGATÓRIO_)
  * expirationDate - _obrigatório_ -  DDMMYY format
* info - _opcional_ - até 256 alpha numéricos - deve ser usado como um campo _"aberto"_, destinado a informações relacionadas à segurança
* timestamp - _obrigatório_ - Unix Timestamp em segundos
* timezoneOffset - _obrigatório_ - signed integer
* isFreeSample - _opcional_ - boolean

#### exemplo do corpo da mensagem
```json
{
"trackableItem":{
    "gtin":"12345678901234",
    "anvisaNumber":"1234567890123",
    "serialNumber":"1234567890123",
    "batchCode":"AAAAAA",
    "expirationDate":"1014"
},
"isFreeSample": false,
"info":"this is an example",
"timestamp":1404828334,
"timezoneOffset":-3
}
```


### mensagem única de registro de item médico em lote
* url: */rest/2/event/medical_item/registration/batch*
* http method: *POST*


#### corpo da mensagem
* gtin - _obrigatório_ - até 14 dígitos 
* anvisaNumber - _obrigatório_ - 13 elementos numéricos
* serialNumbers - _obrigatório_ - **ARRAY** de 13 elementos numéricos (até 500)
* batchCode - _obrigatório_ - até 20 elementos alfa númericos (maiúsculas)
* productionDate - _opcional_ - formato DDMMYY  
* expirationDate - _obrigatório_ - format DDMMYY 
* info - _optional_ - até 256 alfa numérico - deve ser usado como um campo _"aberto"_, destinado a informações relacionadas à segurança
* timestamp - _obrigatório_ - Unix Timestamp
* timezoneOffset - _obrigatório_ - signed integer
* isFreeSample - _opcional_ - boolean

#### exemplo de corpo da mensagem
```json
{
"gtin":"12345678901234",
"anvisaNumber":"1234567890123",
"batchCode":"AHF74634",
"productionDate":"160114",
"expirationDate":"161014",
"serialNumbers":["0123987654321","0123987654322","0123987654323"],
"clientUserInfo":"line operator 1",
"timestamp":1404836728,
"timezoneOffset": -3,
"info":"this is an example",
"isFreeSample": false,
}
```
### Evento de geração de seriais para produtos médicos
* url: *rest/2/event/medical_item/registration/serials*
* http method: *POST*

#### corpo da mensagem
* gtin - _obrigatório_ - até 14 dígitos 
* anvisaNumber - _obrigatório_ - 13 elementos numéricos
* batchCode - _obrigatório_ - até 20 elementos alfa númericos (maiúsculas)
* productionDate - _opcional_ - formato MMYY  
* expirationDate - _obrigatório_ - format MMYY 
* timestamp - _obrigatório_ - Unix Timestamp
* timezoneOffset - _obrigatório_ - signed integer
* quantity - _obrigatório_ - integer maior que 0 e não pode utrapassar 25 mil


#### exemplo de corpo da mensagem

```json
{
"gtin":"12345678901234",
"anvisaNumber":"1234567890123",
"batchCode":"AHF74634",
"productionDate":"0114",
"expirationDate":"1014",
"timestamp":1404836728,
"timezoneOffset": -3,
"quantity":7,
}
```


### Evento de geração de seriais para produtos genericos
* url: *rest/2/event/medical_item/registration/serials*
* http method: *POST*

#### corpo da mensagem
* gtin - _obrigatório_ - até 14 dígitos 
* identifierType - _obrigatório_ - Integer - 5 código de produto não médico 
* identifierId - _obrigatório_ -  String - mínimo 3 caracteres e somente valores numéricos
* presentationType - _obrigatório_ Integer - 1 para GTIN 14 / 2 para GTIN 7 
* presentationId - _obrigatório_ - String - mínimo 3 e máximo 14 e somente valores numéricos
* batchCode - _obrigatório_ - até 20 elementos alfa númericos (maiúsculas)
* productionDate - _opcional_ - formato MMYY  
* expirationDate - _obrigatório_ - format MMYY 
* timestamp - _obrigatório_ - Unix Timestamp
* timezoneOffset - _obrigatório_ - signed integer
* quantity - _obrigatório_ - integer maior que 0 e não pode utrapassar 25 mil


#### exemplo de corpo da mensagem
```json
{
"gtin":"12345678901234",
"identifierId": "1756235478945",
"identifierType": 1,
"presentationId": "07899784562103",
"presentationType": 1,
"batchCode":"AHF74634",
"productionDate":"0114",
"expirationDate":"1014",
"timestamp":1404836728,
"timezoneOffset": -3,
"quantity":7,
}
```

### mensagem de agregação 
criar ou atualizar uma agregação com itens previamente registrados
* url: */rest/2/event/aggregate* 
* http method: *POST*

#### corpo da mensagem
* parentId - _obrigatório_ - até 64 alfa numérico - identificador de grupo a ser registrado
* childrenIds - _obrigatório_ -  ARRAY of trackableItemId (IUMs ou outras agregações)
* volumeTypeCode - _obrigatório_ - Inteiro (100=Pallet || 200= Bundle || 300= Case || 400= Package || 500= Virtual)
* info - _opcional_ - até 256 alfanuméricos - deve ser usado como um campo "aberto", destinado a informações relacionadas à segurança
* newAggr - _opcional_ - boolean - default false - if true,  a agregação só será criada se o identificador não existir
* unpack - _opcional_ - boolean - default true - Se você estiver reconstruindo uma caixa contida em um palete e o valor for true, o mesmo será removido dela. Se o valor for falso, mantenha a hierarquia das caixas igual
* timestamp - _obrigatório_ - Unix epoch time
* timezoneOffset - _obrigatório_ - signed integer

#### mensagem de agregação e registro
```json
{
"parentId":"543439074309988965",
"childrenIds":
    [
    "987654321012301239876543221014AHF74634",
    "987654321012301239876543231014AHF74634"
    ],
"volumeTypeCode":300,    
"info":"pallet operator",
"newAggr": false,
"unpack": true,
"timestamp":1415642847,
"timezoneOffset": -3
}
```

### mensagem de transferência (checkout ou checkin)
* url: */rest/2/event/change_state/batch*
* http method: *POST*

#### corpo da mensagem
* code - obrigatório - O código do evento - deve ser um dos listados abaixo:
    * 3001 sale checkin (recebimento de compra)
    * 3002 transfer checkin (recebimento de transferencia)
    * 3003 donation checkin (recebimento em doação)
    * 3004 devolution checkin (recebimento em devolução)
    * 3005 recall checkin (recebimento em recolhimento) 
    * 3006 free sample checkin (recebimento de amostra gratis)
    * 3007 damaged (recebimento por avaria) 
    * 3008 expired (recebimento por expiração)
    * 4001 sale checkout (entrega de venda)
    * 4002 transfer checkout (entrega de transferencia) 
    * 4003 donation checkout (entrega de doação)
    * 4004 devolution checkout (entrega de devolução)
    * 4005 recall checkout (entrega de recolhimento)
    * 4006 free sample checkout (entrega de amostra gratis) 
    * 4007 damaged (entrega de avaria)
    * 4008 expired (entrega de expiração)

* trackableItemIds - obrigatório - ARRAY DE ITENS até 64 alfanuméricos ** IMPORTANTE ** PODERIA SER UM IUM (identificador médico único) OU UM ID DE AGREGAÇÃO / GROUP_ID (registado anteriormente através do serviço de agregação)
* info - _opcional_ - até 1024 alfanumérico - para ser usado em eventos que precisam de mais detalhes (ou seja, para qual médico a doação / amostra foi fornecida ou por que a remessa de agregação foi desativada)
* timestamp - _obrigatório_  Unix epoch time tempo EM SEGUNDOS (NÃO milissegundos)
* timezoneOffset - _obrigatório_  signed integer
* toUniversalCompanyId - _obrigatório_   até 32 caracteres - um identificador representando a empresa de destino
* toCpRegType - _obrigatório_  inteiro - Informações fiscais do tipo de identificador da empresa de destino:  (1=CNPJ || 2=CPF || 3=CNES || 4=RP || 5=CRM || 6=SGLN || 7=RN)
* toFiscalCpId - _obrigatório_   até 32 caracteres - um identificador representando a empresa de destino
* toFiscalRegType _obrigatório_  inteiro - Tipo de identificador da empresa de destino:  (1=CNPJ || 2=CPF || 3=CNES || 4=RP || 5=CRM || 6=SGLN || 7=RN)
* byUniversalCompanyId - _obrigatório_ (for all 3000s or 4000s codes) - Identificador representando a empresa de transporte
* byCpRegType _obrigatório_ (for all 3000s or 4000s codes)  inteiro - tipo de identificador da empresa de transporte:  (1=CNPJ || 2=CPF || 3=CNES || 4=RP || 5=CRM || 6=SGLN || 7=RN)
* fromUniversalCompanyId - _obrigatório_ (for all 3000s or 4000s codes) - Um identificador representando a empresa de origem
* fromCpRegType _obrigatório_ (for all 3000s or 4000s codes)  inteiro - tipo de identificador da empresa de origem:  (1=CNPJ || 2=CPF || 3=CNES || 4=RP || 5=CRM || 6=SGLN || 7=RN)
* fromFiscalCpId- _obrigatório_   até 32 caracteres - Identificador representando a empresa de destino
* fromFiscalRegType - _obrigatório_  integer - Source company identifier type:  (1=CNPJ || 2=CPF || 3=CNES || 4=RP || 5=CRM || 6=SGLN || 7=RN)
* latitude - _opcional_  float number - latitude do evento acontece se não for fornecida a latitude padrão do usuário será usada
* longitude - _opcional_  float number - longitude do evento acontece se não for fornecida a latitude padrão do usuário será usada
* unpack - _opcional boolean - usado somente para mensagens de check-in, se presente e verdadeiro fará com que as agregações no nível mais alto sejam desmontadas, significa que todos os itens ou agregações abaixo do nível mais alto serão desprovidos de pai 
* docs - _obrigatório_ Um array de objetos de documento - deve ter pelo menos um documento!
    * document object:
        * type 
            * NF  - NOTA FISCAL 
            * PO  - ORDEM DE COMPRA
            * BOL - BILL OF LANDING
            * INV - INVOICE
            * RMA - RETURN MERCHANDISE AUTHORIZATION
            * PDG - PEDIGREE
            * DAV - DESPATCH ADVICE
            * RAV - RECEIVING ADVICE            
        * id - identificador de documento number/code
        * key - chave da Nota Fiscal com 44 caracteres (Pode ser enviado no lugar do campo id)
* checkNFContent - _opcional boolean default: true_ Caso esta propriedade seja `true` ao menos um `doc` do tipo `NF` é obrigatório e a nota deve ser enviada para o sistema, para que haja a validação do seu conteúdo com o checkin/checkout. caso seja `false`, o uso de um documento do tipo `NF` é opcional e mesmo que este documento seja enviado, não será necessário enviar uma nota para o sistema, pois seu conteúdo não será validado.
* checkoutEventId - _opcional string - **somente checkin**_ caso seja de conhecimento do cliente, informar o `checkoutEventId` ajudará o sistema a encontrar o checkout correspondente, evitando assim, eventuais duplicidades.

#### exemplo do corpo da mensagem
```json
{
"code":3001,
"trackableItemIds": ["003443400434343"],
"timestamp":1604828336,
"timezoneOffset":-3,
"docs": [{"type": "PO", "id": "36374343"}, {"type": "NF", "id": "89223.2323"}],
"latitude":-22.9033175,
"longitude":-43.177173599999996,
"toUniversalCompanyId":"00000000000000",
"toCpRegType":1,
"toFiscalCpId":"00000000000000",
"toFiscalRegType":1,
"fromUniversalCompanyId":"00000000000000",
"fromCpRegType":1,
"fromFiscalCpId":"00000000000000",
"fromFiscalRegType":1,
"byUniversalCompanyId":"89281688000139",
"byCpRegType":1,
"unpack":true
}
```
### mensagem de fim de vida (retenção de qualidade, destruição, etc.)

* url: */rest/2/event/change_state/batch*
* http method: *POST*


#### corpo da mensagem
* code - _mandatory_ - The event code - should be one of the listed below:
    * 1012 Automatic Rejection
    * 1014 Manual Rejection
    * 1016 Manual removal
    * 1017 Manual Quality
    * 1019 Manual Retention
    * 5001 Dispensation 
    * 5005 Discard
    * 5006 Deplete
    * 5007 Damage
    * 5008 Theft
    * 5011 Disappearance
    * 5012 Retention
    * 5013 Export

* trackableItemIds - _obrigatório_ - ARRAY DE ITENS até 64 caracteres numéricos ** IMPORTANTE ** PODERIA SER UM IUM (identificador médico exclusivo) OU UM AGGREGATION_ID / GROUP_ID (registrado anteriormente por meio do serviço de agregação)
* info - _obrigatório_  - até 1024 alfanumérico - para ser usado em eventos que precisam de mais detalhes (ou seja, para qual médico a doação / amostra foi fornecida ou por que a remessa de agregação foi desativada)
* timestamp - _obrigatório_  Unix epoch time EM SEGUNDOS (NÃO millisegundos)
* timezoneOffset - _obrigatório_  signed integer
* latitude - _opcional_  float number - latitude do evento acontece se não for fornecida a latitude padrão do usuário será usada
* longitude - _opcional_  float number - longitude do evento acontece se não for fornecida a latitude padrão do usuário será usada

#### exemplo de mensagem
```json
{
"code":1017,
"trackableItemIds":["003443400434343","00737433494342"],
"timestamp":1604828336,
"timezoneOffset":-3,
"docs": [{"type": "PO", "id": "36374343"}, {"type": "NF", "id": "89223.2323"}],
"latitude":-22.9033175,
"longitude":-43.177173599999996,
"info": "motivo da finalizacao"
}
```

### cancelamento de evento
* url: */rest/2/event/cancel*
* http method: *POST*

### corpo da mensagem

* eventId - _obrigatório_ - identificação do evento previamente registrado, exceto registro e cancelamento, ou seja, o token recebido na conclusão da mensagem.
* clientUserInfo - _opcional_ - até 256 alfanumérico - deve ser usado como um campo _ "aberto" _, destinado a informações relacionadas à segurança
* info - _opcional_ - até 1024 alfanumérico - para ser usado em eventos que precisam de mais detalhes (ou seja, para qual médico a doação / amostra foi fornecida ou por que a remessa de agregação foi desativada)
* timestamp - _obrigatório_  Unix epoch time EM SEGUNDOS (NÃO milissegundos)
* timezoneOffset - _obrigatório_  signed integer

#### exemplo de mensagem
```json
{
"eventId":"000O3J2IA0FA",
"clientUserInfo":"wrong checkout registered",
"info": "pallet detail 123",
"timestamp":1604828336,
"timezoneOffset":-3,
}
```

#### estrutura de eventos síncronos 

* token - _sempre vem_ - é o código que identifica a requisição, serve para chamar o status service, caso o campo _httpStatus_ não venha no corpo, indicando que a resposta será assíncrona. Quando há erro de autenticação/autorização ou no formato da mensagem enviada, esse campo não vem.
* httpStatus - _optional_ - a presença desse campo indica uma resposta síncrona. Se o valor for 200, o evento foi executado com sucesso, 400 erro de negócio detalhado nos campos _name_ e _number_, 300 checkin pendente do checkout correspondente, que será concluído assim que o checkout estiver OK.
(Os campos abaixo só aparecem em casos de _httpStatus_ 300 ou 400)
* number - código do erro.
* name - descrição do erro.
* items - Não é obrigatório vir esse campo. Existem eventos que afetam vários TrackableItems, quando acontece algum erro, nesse campo vem a lista de Ids de itens problemáticos em relação ao erro indicado nos campos _name_ e _number_
* errors - Também não vem sempre, só quando erro apresentado acima precisa ser decomposto. Esse campo é uma lista de objetos, onde cada objeto e composto pelos seguintes campos já apresentados acima: _httpStatus_, _number_, _name_ e _items_. Nas mesmas condições já descritas.

### mensagem de sucesso
```json
{
  "token": "0000O5BQGJ0W",
  "httpCode": 200
}
```

### pending result
```json
{
  "token": "0000O5BQGJ0W"
}
```
### single error
```json
{
  "number": 2000,
  "name": "USER_NOT_LOGGED",
  "httpCode": 401
}
```

### single error with items
```json
{
  "number": 7000,
  "name": "DUPLICATED_IUM",
  "httpCode": 400,
  "items": [
    "100330154001214454349586051014H2Z8ZV66",
    "100330154001214454349586061014H2Z8ZV66",
    "100330154001214454349586071014H2Z8ZV66"
  ],
  "token": "000O5BQLN01C"
}
```

### decomposed erros
```json
{
  "number": 7022,
  "name": "BUSINESS_VALIDATION_ERROR",
  "httpCode": 400,
  "errors": [
    {
      "number": 7003,
      "name": "CHRONOLOGY_ERROR",
      "httpCode": 400,
      "items": [
        "100330154001214454349583071014H2Z8ZV66"
      ]
    },
    {
      "number": 7004,
      "name": "POSSESSION_ERROR",
      "httpCode": 400,
      "items": [
        "100330154001214454349583071014H2Z8ZV66"
      ]
    }
  ],
  "token": "000O5BQVS020"
}
```
### status service
* url: */rest/2/event/verify_status/{clientSideToken}*
* http method: *GET*


#### Mensagem de resposta de sucesso 
```json
{
  "status": {
    "code":200
  }
}
```
#### mensagem de resposta de erro
```json
{
  "status": {
    "code": 400,
    "errors": [{
      "code": 7003,
      "message": "CHRONOLOGY_ERROR",
      "items": [
        "1000000000001144543395824901014H2Z8ZV66"
      ]
    }, {
      "code": 7004,
      "message": "POSSESSION_ERROR",
      "items": [
        "1000000000001144543395824901014H2Z8ZV66"
      ]
    }]
  }
}
```
### encontrar checkout
* url: */rest/2/search/event_report/checkout/{nf}*
* http method: *GET*

Consulta checkout através da nota fiscal.

#### Mensagem de resposta de sucesso
```json
{
  "code": 4001,
  "timestamp": 1452889462,
  "timezoneOffset": -2,
  "docs": [
    {
      "type": "NF",
      "key": "35150860409075011863550010017111711115468296",
      "id": "001711171001"
    }
  ],
  "toCompany": {
    "id": "00000000000000",
    "regType": 1
  },
  "byCompany": {
    "id": "05886614000136",
    "regType": 1
  },
  "fromCompany": {
    "id": "61230314000507",
    "regType": 1
  },
  "toFiscal": {
    "id": "01798578786",
    "regType": 2
  },
  "fromFiscal": {
    "id": "60409075011863",
    "regType": 1
  },
  "eventId": "0000O6KJ9S0I",
  "items": ["00278960942000139044"],
  "notaFiscal": {
    "products": [
      {
        "name": "BSO - Ritual Lungo (unit)",
        "quant": "1,0000",
        "commercialUnit": "UN",
        "value": "39,13",
        "productCode": "50050/L",
        "NCMcode": "69111090",
        "CFOP": "6910",
        "EANcomercial": "7630030386671",
        "EANfiscal": "7630030386671",
        "commercialUnitValue": "39,1304300000",
        "fiscalUnitValue": "39,1304300000",
        "purchaseOrderNumber": "49117756"
      },
      {
        "name": "BSO 150 Capsules - Intense NET/TEL",
        "quant": "1,0000",
        "commercialUnit": "UN",
        "value": "285,00",
        "productCode": "9822",
        "NCMcode": "09012100",
        "CFOP": "6108",
        "EANcomercial": "7630030384325",
        "EANfiscal": "7630030384325",
        "commercialUnitValue": "285,0000000000",
        "fiscalUnitValue": "285,0000000000",
        "purchaseOrderNumber": "49117756"
      }
    ],
    "transportationCompany": {
      "name": "DIRECT EXPRESS LOGISTICA INTEGRADA SA",
      "cnpj": "05.886.614/0001-36",
      "stateInscription": "206211938117",
      "address": "AVENIDA TAMBORE",
      "city": "BARUERI",
      "state": "SP"
    },
    "sourceCompany": {
      "name": "NESTLE BRASIL LTDA",
      "fantasyName": "NESTLE BRASIL L",
      "cnpj": "60.409.075/0118-63",
      "address": "Estrada dos Alvarengas, Predio 1 Parte A",
      "district": "Jardim Alvarengas",
      "zipCode": "09850-550",
      "city": "Sao Bernardo Campo",
      "phone": "8777-7737",
      "state": "SP",
      "country": "BRASIL",
      "stateInscription": "3548708",
      "cityInscription": ""
    },
    "destinationCompany": {
      "name": "Marcus David Bronstein",
      "cnpj": "017.985.787-86",
      "address": "Rua Da Quitanda, 2. Andar",
      "district": "Centro",
      "zipCode": "20091-902",
      "city": "RIO DE JANEIRO",
      "phone": "",
      "state": "RJ",
      "country": "BRASIL",
      "stateInscription": "",
      "email": "marcusdb@gmail.com;"
    },
    "additionaInfo": "Val aproximado Tributos R$ 32,21  ( 9,76 %) BR - Directlog Courier Standard escritorio REGUS - edificio sul america / SEU PEDIDO - 49117756   LOTE = 120864 / Entrega: Rua Da Quitanda, 86 2. Andar Centro - Rio De Janeiro - RJ-CEP:20091902 - A/C  / Modo de Pagamento = IC escritorio REGUS - edificio sul america *** Para obter 2a via boleto bancario acesse www.itaubba.com.br/meusboletos duvidas contate 0800 7777 747 ***  Cliente : 00119693  Pedido : 11546829"
  }
}
```
#### Mensagem de resposta de erro
```json
{
  "number": 5038,
  "name": "EVENT_NOTFOUND",
  "httpCode": 404
}
```
### encontrar a agregação 
* url: */rest/2/search/trackable_item/group/{agregacao}*
* http method: *GET*

Lista os filhos dado o número de uma agregação.

#### Mensagem de resposta de sucesso
```json
{
  "current": [
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952044158504315031816C0800",
      "serialNumber": "2044158504315"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952137832646576031816C0800",
      "serialNumber": "2137832646576"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950323753214991031816C0800",
      "serialNumber": "0323753214991"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500951443112921388031816C0800",
      "serialNumber": "1443112921388"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500953394817047799031816C0800",
      "serialNumber": "3394817047799"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500959500626377416031816C0800",
      "serialNumber": "9500626377416"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958498241491781031816C0800",
      "serialNumber": "8498241491781"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954795601909392031816C0800",
      "serialNumber": "4795601909392"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950683568642178031816C0800",
      "serialNumber": "0683568642178"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952862220178307031816C0800",
      "serialNumber": "2862220178307"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500955004421366962031816C0800",
      "serialNumber": "5004421366962"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956853772524727031816C0800",
      "serialNumber": "6853772524727"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956227079223756031816C0800",
      "serialNumber": "6227079223756"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500953389747376211031816C0800",
      "serialNumber": "3389747376211"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954708673863657031816C0800",
      "serialNumber": "4708673863657"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950045790787180031816C0800",
      "serialNumber": "0045790787180"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950452811828758031816C0800",
      "serialNumber": "0452811828758"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500955062783432359031816C0800",
      "serialNumber": "5062783432359"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952302508046267031816C0800",
      "serialNumber": "2302508046267"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954661641368192031816C0800",
      "serialNumber": "4661641368192"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500957162207243523031816C0800",
      "serialNumber": "7162207243523"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500959177035842257031816C0800",
      "serialNumber": "9177035842257"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500959680074826899031816C0800",
      "serialNumber": "9680074826899"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954267850750308031816C0800",
      "serialNumber": "4267850750308"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500957435123243184031816C0800",
      "serialNumber": "7435123243184"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500953525697267965031816C0800",
      "serialNumber": "3525697267965"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956889873147371031816C0800",
      "serialNumber": "6889873147371"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958328783139023031816C0800",
      "serialNumber": "8328783139023"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958054514303064031816C0800",
      "serialNumber": "8054514303064"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500955304407886828031816C0800",
      "serialNumber": "5304407886828"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500953306996433588031816C0800",
      "serialNumber": "3306996433588"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958384757923913031816C0800",
      "serialNumber": "8384757923913"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958842877836712031816C0800",
      "serialNumber": "8842877836712"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500951401486323013031816C0800",
      "serialNumber": "1401486323013"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954446924362142031816C0800",
      "serialNumber": "4446924362142"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956200536741524031816C0800",
      "serialNumber": "6200536741524"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500957560014595939031816C0800",
      "serialNumber": "7560014595939"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956722986183450031816C0800",
      "serialNumber": "6722986183450"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950852440040307031816C0800",
      "serialNumber": "0852440040307"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952697776998979031816C0800",
      "serialNumber": "2697776998979"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950147145999391031816C0800",
      "serialNumber": "0147145999391"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950172918097776031816C0800",
      "serialNumber": "0172918097776"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958785986550129031816C0800",
      "serialNumber": "8785986550129"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500950149261992192031816C0800",
      "serialNumber": "0149261992192"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500952791391140135031816C0800",
      "serialNumber": "2791391140135"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500958360473888799031816C0800",
      "serialNumber": "8360473888799"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500956125562688511031816C0800",
      "serialNumber": "6125562688511"
    },
    {
      "anvisaNumber": "1003301150095",
      "batchCode": "16C0800",
      "companyId": 386,
      "creationEventId": "000O6M0FB04G",
      "expirationDate": 1519862400000,
      "gtin": "7896094203020",
      "id": "10033011500954961646503193031816C0800",
      "serialNumber": "4961646503193"
    }
  ],
  "id": "00278960942000139044"
}
```
#### Mensagem de resposta com erro
```json
{
  "number": 5041,
  "name": "TRACKABLEITEM_NOTFOUND",
  "httpCode": 404
}
```