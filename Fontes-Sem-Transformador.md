Vamos discutir abaixo como criar fontes de energia em baixa tensão, preferencialmente abaixo de 15V sem uso de transformadores ou circuitos complexos de chaveamento.

Antes de tudo é preciso compreender o funcionamento do capacitor, então sugiro a leitura da página "[Como Funciona o Capacitor](Como Funciona o Capacitor)", assim poderá entenderá melhor como será usado aqui para obter nossa tensão desejada.

É importante também entender [Como Funciona o Diodo Zener](./Como Funciona o Diodo Zener) e como [Como Funciona o Regulador de Tensão](./Como Funciona o Regulador de Tensão)".

Existem várias formas de se desenvolver uma fonte capacitiva, eu vou seguir um modelo próprio por mim proposto e que deve ser ajustado conforme a necessidade de cada um.

Normalmente a fonte capacitiva tem um único capacitor na entrada que com base em sua [reatância](./O que é Reatância) ele apresenta uma resistência e assim compondo junto com a carga um divisor de tensão.

Mas este modelo comumente usado tem um problema grave que é um dos fios para obtenção da [diferença de potencial](./O que é Diferença de Potencial) ser conectado diretamente a fonte de energia de alta tensão, podendo assim causar risco de choques de alta tensão no circuito caso tocado e principalmente se espete fio estiver conectado a fase.

Assim com o uso de dois capacitores teremos um diverso de tensão mais complexo e poderemos ter ambos os pontos de diferença de potencial isolados da rede pelo [acoplamento capacitivo](./Como Funciona o Capacitor).

Abaixo está nosso circuito proposto para analise e debate:

![Fonte Capacitiva](http://arduinominas.com.br/Smart-Font/images/Smart%20Font%20Capacitiva%20-%20V0.1.1_Esquem%C3%A1tico.png)


# Fontes (de informação)

## Fontes Capacitivas (Sem transformador e sem chaveamento)

* http://www.newtoncbraga.com.br/index.php/artigos/54-dicas/376-projetando-e-montando-fontes-sem-transformador
* http://newtoncbraga.com.br/index.php/artigos/54-dicas/566-fontes-sem-transformador-art045.html
