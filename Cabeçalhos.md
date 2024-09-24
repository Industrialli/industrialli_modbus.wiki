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
### industrialli_modbus_rtu_server.h
### industrialli_modbus_tcp_server.h
### industrialli_modbus_client.h
### industrialli_modbus_rtu_client.h
### industrialli_modbus_tcp_client.h