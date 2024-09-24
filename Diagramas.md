### Diagrama de classe
Diagrama de classe básico contendo apenas os métodos principais. Está biblioteca foi estruturada da seguinte forma: a classe modbus é responsável pela manipulação dos registradores, as classes client e server são responsáveis por processar a PDU, que é genérica para todas as variações do protocolo modbus, por fim, as classes modbus_tcp_client, modbus_tcp_server, modbus_rtu_client e modbus_rtu_server são responsáveis pela manipulação da ADU, que é específica para cada variação do protocolo modbus. 

<p align="center">
  <img src="https://github.com/Industrialli/industrialli_modbus/blob/Arduino/class_diagram.png" />
</p>

### Diagrama de sequência
O fluxo da comunicação entre cliente e servidor via modbus é bastante simples. Basicamente o cliente, ao executar uma das seguintes funções modbus: read_coils, read_input_coils, read_holding_registers, read_input_registers, write_single_coil, write_single_register, write_multiple_coils e write_multiple_registers, ira enviar uma requisição para os servidores. Todos os servidores irão receber requisição através da função task(), está por sua vez ira processar e responder somente se a requisição for destinada a ela.

<p align="center">
  <img src="https://github.com/Industrialli/industrialli_modbus/blob/Arduino/sequence_diagram.png" />
</p>

### Diagrama de conexões

<p align="center">
  <img src="https://github.com/Industrialli/industrialli_modbus/blob/Arduino/industrialli_hub_rs485.png" />
</p>