# Compilação
Para compilação foi necessário adicionar o objeto do módulo serial.o ao Makefile junto ao do probe.o

Além disso, também foi necessário aplicar o vendor id e product id ao arquivo do serial.c

Com isso o módulo já era capaz de ser compilado, mas ainda não executava a função desejada.
# Leitura da serial
Feito isso o próximo passo foi fazer a leitura da serial.
Foi feito um debugging intenso para compreeender como era a mensagem de retorno do comando  usb_bulk_msg, até se perceber que ele basicamente retornava strings.
Com isso foi feito uma lógica utilizando um laço for para capturar os ultimos 4 digitos recebidos da resposta do esp.

Além disso foi preciso fazer uma lógica para transformar esse conjunto de char em um valor inteiro novamente, se escolheu trabalhar com o valor inteiro em ASCII e diminuir 48 para obter o verdadeiro valor inteiro novamente.

Com isso já era possível obter o valor de cada caractere e varrer a string, por fim foi feita uma lógica dentro do mesmo laço para adicionar cada número (da esquerda para direita) e multiplicá-los por 10, obtendo assim novamento o numero de 4 algarismos correspondente ao valor do LDR.
# Ajuste
Testar com a função rodando logo após a inicialização do esp32 era muito ruim, muito lixo era capturado em conjunto, com isso se decidiu implementar o envio da própria função GET_LDR logo antes de iniciar o recebimento, assim era possível trabalhar com uma reposta mais limpa e poupar trabalho nas próximas etapas.

Aluno: Vinicius