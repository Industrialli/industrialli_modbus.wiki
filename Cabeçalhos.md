### industrialli_modbus.h
Segue abaixo as funções genéricas do protocolo Modbus referentes a classe Industrialli_Modbus para gerenciamento de registradores.

<details>
<summary>create_status_coil</summary>

Inicializa um registrador do tipo coil.

**Parâmetros:**
- uint16_t _address: endereço do coil.
- bool: _value: valor do coil.

**Retorno:** void

**Exemplo**
```cpp
modbus.create_status_coil(11, 1);
```
</details>
  
<details>
<summary>create_input_coil</summary>

Inicializa um registrador do tipo discrete input coil.

**Parâmetros:**

- uint16_t _address: endereço do coil.
- bool: _value: valor do coil.

**Retorno:** void

**Exemplo**
```cpp
  modbus.create_input_coil(11, 1);
```
</details>

<details>
<summary>create_input_register</summary>

Inicializa um registrador do tipo input.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t: _value: valor do registrador.

**Retorno:** void

**Exemplo**
```cpp
  modbus.create_input_register(15, 1332);
```
</details>

<details>
<summary>create_holding_register</summary>

Inicializa um registrador do tipo holding.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t: _value: valor do registrador.

**Retorno:** void

**Exemplo**
```cpp
  modbus.create_holding_register(12, 5543);
```
</details>

<details>
<summary>set_status_coil</summary>

Atualiza um registrador do tipo coil.

**Parâmetros:**
- uint16_t _address: endereço do coil.
- bool: _value: valor do coil.

**Retorno:** void

**Exemplo**
```cpp
modbus.set_status_coil(11, 1);
```
</details>
  
<details>
<summary>set_input_coil</summary>

Atualiza um registrador do tipo discrete input coil.

**Parâmetros:**

- uint16_t _address: endereço do coil.
- bool: _value: valor do coil.

**Retorno:** void

**Exemplo**
```cpp
  modbus.set_input_coil(11, 1);
```
</details>

<details>
<summary>set_input_register</summary>

Atualiza um registrador do tipo input.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t: _value: valor do registrador.

**Retorno:** void

**Exemplo**
```cpp
  modbus.set_input_register(15, 1332);
```
</details>

<details>
<summary>set_holding_register</summary>

Atualiza um registrador do tipo holding.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t: _value: valor do registrador.

**Retorno:** void

**Exemplo**
```cpp
  modbus.set_holding_register(12, 5543);
```
</details>

<details>
<summary>get_status_coil</summary>

Retorna o valor de um registrador do tipo coil.

**Parâmetros:**
- uint16_t _address: endereço do coil.

**Retorno:** bool: valor do coil.

**Exemplo**
```cpp
bool value = modbus.get_status_coil(11);
```
</details>
  
<details>
<summary>get_input_coil</summary>

Retorna o valor de um registrador do tipo discrete input coil.

**Parâmetros:**

- uint16_t _address: endereço do coil.

**Retorno:** bool: valor do coil.

**Exemplo**
```cpp
bool value = modbus.get_input_coil(11);
```
</details>

<details>
<summary>get_input_register</summary>

Retorna o valor de um registrador do tipo input.

**Parâmetros:**

- uint16_t _address: endereço do registrador.

**Retorno:** uint16_t: valor do registrador.

**Exemplo**
```cpp
uint16_t value = modbus.set_input_register(15);
```
</details>

<details>
<summary>get_holding_register</summary>

Retorna o valor de um registrador do tipo holding.

**Parâmetros:**

- uint16_t _address: endereço do registrador.

**Retorno:** uint16_t: valor do registrador.

**Exemplo**
```cpp
uint16_t value = modbus.get_holding_register(12);
```
</details>

### industrialli_modbus_server.h
<details>
<summary>process_request_read_coils</summary>

Processa requisição para leitura de registradores do tipo status_coil.

**Parâmetros:**

- uint16_t _start_address: endereço do primeiro registrador a ser lido.
- uint16_t _n_coils: quantidade de registradores a serem lidos.

**Retorno:** void
</details>

<details>
<summary>process_request_read_input_coils</summary>

Processa requisição para leitura de registradores do tipo input_coil.

**Parâmetros:**

- uint16_t _start_address: endereço do primeiro registrador a ser lido.
- uint16_t _n_coils: quantidade de registradores a serem lidos.

**Retorno:** void
</details>

<details>
<summary>process_request_read_holding_registers</summary>

Processa requisição para leitura de registradores do tipo holding.

**Parâmetros:**

- uint16_t _start_address: endereço do primeiro registrador a ser lido.
- uint16_t _n_registers: quantidade de registradores a serem lidos.

**Retorno:** void
</details>

<details>
<summary>process_request_read_input_registers</summary>

Processa requisição para leitura de registradores do tipo input.

**Parâmetros:**

- uint16_t _start_address: endereço do primeiro registrador a ser lido.
- uint16_t _n_registers: quantidade de registradores a serem lidos.

**Retorno:** void
</details>

<details>
<summary>process_request_write_single_coil</summary>

Processa requisição de escrita em um registrador do tipo status_coil.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t _value: valor ser escrito no registrador.

**Retorno:** void
</details>

<details>
<summary>process_request_write_single_register</summary>

Processa requisição de escrita em um registrador do tipo holding.

**Parâmetros:**

- uint16_t _address: endereço do registrador.
- uint16_t _value: valor ser escrito no registrador.

**Retorno:** void
</details>

<details>
<summary>process_request_write_multiple_coils</summary>

Processa requisição de escrita múltiplos registradores do tipo status_coil.

**Parâmetros:**

- uint8_t *_pdu: endereço da pdu (apenas para leitura dos valores dos registradores).
- uint16_t _start_address: endereço do primeiro registrador.
- uint16_t _n_coils: quantidade de registradores a serem escritos.

**Retorno:** void
</details>

<details>
<summary>process_request_write_multiple_registers</summary>

Processa requisição de escrita múltiplos registradores do tipo holding.

**Parâmetros:**

- uint8_t *_pdu: endereço da pdu (apenas para leitura dos valores dos registradores).
- uint16_t _start_address: endereço do primeiro registrador.
- uint16_t _n_registers: quantidade de registradores a serem escritos.

**Retorno:** void
</details>

### industrialli_modbus_rtu_server.h

<details>
<summary>receive_request</summary>

Realiza a leitura de um frame modbus e retorna true caso o frame estiver correto, e false caso o frame estiver corrompido ou não for endereçado ao servidor.

**Parâmetros:** void

**Retorno:** bool
</details>

<details>
<summary>process_request</summary>

Realiza a leitura dos dados do frame e o processa conforme as funções do industrialli_modbus_server.h

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>send_normal_response</summary>

Monda a ADU contendo endereço do servidor, pdu e crc para o cliente.

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>send_echo_response</summary>

Envia o frame para o cliente exatamente como recebeu.

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>void clear_rx_buffer</summary>

Limpa o buffer de leitura do serial.

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>crc</summary>

Calcula o valor do CRC (Cyclic Redundancy Check) do frame modbus

**Parâmetros:**  
- uint8_t _address: endereço do servidor
- uint8_t *_pdu: ponteiro para a PDU.
- int _pdu_size: tamanho da PDU.  

**Retorno:**  uint16_t: valor do CRC.
</details>

<details>
<summary>Industrialli_Modbus_RTU_Server</summary>

**Parâmetros:**  
- HardwareSerial *_serial: objeto serial para comunicação

**Retorno:**  void
</details>

<details>
<summary>begin</summary>

Inicializa o servidor modbus rtu.

**Parâmetros:**  void

**Retorno:**  void
</details>

<details>
<summary>end</summary>

Finaliza o servidor modbus rtu desalocando endereços de memória.

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>set_server_address</summary>

Configura o endereço do servidor modbus rtu.

**Parâmetros:**  
- uint8_t _server_address: endereço do servidor modbus

**Retorno:** void
</details>

<details>
<summary>get_server_address</summary>

Retorna o endereço do servidor modbus rtu.

**Parâmetros:** void

**Retorno:** uint8_t: endereço do servidor modbus
</details>

<details>
<summary>task</summary>

Está função é responsável por detectar, processar e responder às requisições dos clientes.

**Parâmetros:** void

**Retorno:** void
</details>

### industrialli_modbus_tcp_server.h

<details>
<summary>receive_request</summary>

Realiza a leitura de um frame e retorna true caso o frame estiver correto, isto é, estiver no formato modbus tcp.

**Parâmetros:**  
- EthernetClient *_client: ponteiro para o cliente que realizou a requisição.

**Retorno:**  bool
</details>

<details>
<summary>process_request</summary>

Realiza a leitura dos dados do frame e o processa conforme as funções do industrialli_modbus_server.h

**Parâmetros:** void

**Retorno:** void
</details>

<details>
<summary>send_normal_response</summary>

Envia o frame de resposta para o cliente que realizou a requisição.

**Parâmetros:**  
- EthernetClient *_client: ponteiro para o cliente.

**Retorno:** void
</details>

<details>
<summary>begin</summary>

Inicializa o servidor modbus tcp.

**Parâmetros:**  
- EthernetServer *_server: ponteiro para o servidor Ethernet.

**Retorno:**  void
</details>

<details>
<summary>end</summary>

Finaliza o servidor modbus rtu desalocando endereços de memória.

**Parâmetros:**  void

**Retorno:**  void
</details>

<details>
<summary>task</summary>

Está função é responsável por detectar, processar e responder às requisições dos clientes.

**Parâmetros:**  void

**Retorno:**  void
</details>


### industrialli_modbus_client.h

<details>
<summary>process_response_read_coils</summary>

Processa os valores recebidos do servidor na requisição de leitura de registradores do tipo status_coil.

**Parâmetros:**  
- uint16_t _start_address: endereço inicial.  
- uint16_t _n_coils: quantidade de registradores.

**Retorno:** void
</details>

<details>
<summary>process_response_read_input_coils</summary>

Processa os valores recebidos do servidor na requisição de leitura de registradores do tipo input_coil.

**Parâmetros:**  
- uint16_t _start_address: endereço inicial.  
- uint16_t _n_coils: quantidade de registradores.

**Retorno:**  
void
</details>

<details>
<summary>process_response_read_holding_registers</summary>

Processa os valores recebidos do servidor na requisição de leitura de registradores do tipo holding.

**Parâmetros:**  
- uint16_t _start_address: endereço inicial. 
- uint16_t _n_of_registers: quantidade de registradores.

**Retorno:** void
</details>

<details>
<summary>process_response_read_input_registers</summary>

Processa os valores recebidos do servidor na requisição de leitura de registradores do tipo input.

**Parâmetros:**  
- `uint16_t _start_address`: endereço inicial. 
- `uint16_t _n_of_registers`: quantidade de registradores.

**Retorno:**  void
</details>

<details>
<summary>is_exception_response</summary>

Verifica se a resposta do servidor é uma exceção (erro).

**Parâmetros:**  
- uint8_t _function_code: código da função para verificar se é uma resposta de exceção.

**Retorno:** bool
</details>

<details>
<summary>clear_pdu</summary>

Reseta a pdu.

**Parâmetros:**  void

**Retorno:**  void
</details>

<details>
<summary>get_last_exception_response</summary>

Retorna o código da ultima exceção recebida pelo servidor.

**Parâmetros:** void

**Retorno:**  uint8_t: código da exceção.
</details>

### industrialli_modbus_rtu_client.h
### industrialli_modbus_tcp_client.h