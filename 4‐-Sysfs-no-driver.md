## O que é o sysfs?
O sysfs é um recurso do Kernel para exportar informações úteis sobre o sistema para os processos (programas) dos usuários por meio de um sistema de arquivo em memória.

## Struct kobj_attribute

1. led| ldr: sensor utilizado na função podendo ser led ou ldr. 
2. S_IRUGO | S_IWUSR : permissões de execução do arquivo no usuário.
3. attr_show: função que ler o valor de um atributo(LDR ou LED) e escreve em um buffer.
4. attr_store: função que escreve no arquivo convertendo o valor recebido (LED/LDR) para um inteiro, retorna erro caso o valor passado seja inválido.


Aluno: Cicero
# Modificações no código
Com as mudanças preparadas na task 3 para o envio de comandos via USB, bastou integrar essas mudanças no arquivo sysfs.c e adicionar uma logica para enviar GET_LDR ou GET_LED a depender de qual local no sysfs recebeu o cat.
Com isso apenas alguns ajustes precisaram ser feitos para enviar o comando no attr_show e receber a resposta do usb_serial_read.

Aluno: Vinicius (mudanças no sysfs.c)