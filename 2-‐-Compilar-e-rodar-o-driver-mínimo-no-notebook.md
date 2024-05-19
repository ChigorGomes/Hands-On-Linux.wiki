## Objetivo Final
Conseguir que a mensagem "SmartLamp: Dispositivo conectado ...\n" pareca no dmesg no momento que o dispositivo é inserido na porta usb, indicando que o driver foi carregado naquele momento

### Comandos de terminal para descarregar o driver padrão do esp32

1. Para clonar

`git clone https://github.com/natalia-rufino/Hands-On-Linux.git`

`cd Hands-On-Linux`

2. Para listar os módulos carregados

`lsmod`

3. Para descarregar o módulo padrão 

`sudo rmmod smartlamp.ko`

4. Para carregar 

`sudo insmod smartlamp.ko`

### Comandos de terminal necessários para encontrar os ids do smartlamp

1. Conectar o dispositivo e verificar mensagens do kernel
`sudo dmesg | tail`

Encontramos então as informações:
* Vendor_id:10c4
* Product_id:ea60

Esses IDs foram usados para modificar o arquivo `probe.c`

2. Modificação do Makefile

`cd smartlamp-kernel-module`

`nano Makefile`

3. Compilar/carregar o módulo

`make`

`sudo insmod probe.ko`

4. Verificar mensagem "SmartLamp: Dispositivo conectado ..."

`sudo dmesg`


Aluna: Natalia
