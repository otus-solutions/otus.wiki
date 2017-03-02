# Padrões de Data e Hora #
Por necessidade de um formato de armazenamento de data/hora que fosse imutável independente da timezone do browser, criamos um padrão chamado ImmutableDate, que manipula o formato data do javascript normalmente, porém guarda e remonta data e hora sem alteração por localidade.  
O formato a ser adotado em cada situação de decisão pode não ser óbvio. Nesses casos, deve-se discutir com a equipe as consequências de cada aplicação, já que podem causar impacto direto na extração de dados estatísticos.  

Abaixo, o formato adotado para cada tipo de data:  

## Mutable Date ##
É o formato de data padrão do javascript. Será armazenado como ISOString e sofrerá alterações de valor conforme localidade (timezone) em que for remontado.  
Ex.:  
`new Date().toISOString()`   **output**: _"2017-03-02T22:02:56.731Z"_

## Immutable Date  ##
Padrão criado para armazenar datas que serão armazenadas e remontadas sem sofrer alterações de valor conforme a localidade (timezone).  
Ex.:  
`new ImmutableDate().toString()`   **output**: _'2017-03-02 19:02:56.731'_

Esse padrão extende o formato Date (Mutable date) e já implementa grande parte dos getters e setters de data e hora.

### Manipulação no Back-end
Em Java, utilizamos o formato LocalDateTime, que não altera os valores da hora nem da data. Esse padrão é aplicado em datas mutáveis e imutáveis.  
A ideia é que somente o front-end aplique alterações de timezone (quando desejadas), ficando como responsabilidade do back-end manipulações independentes de localidade.