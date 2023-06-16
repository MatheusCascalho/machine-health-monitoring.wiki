Sensores escolhidos:

* Porcentagem de memória utilizada
* Porcentagem de CPU utilizada

Linguagem escolhida: Python

Implementação:

* SensorMonitor - Cascalho
  - Requisitos:
    1. Parametrização da frequência de amostragem por linha de comando ou arquivo de configuração 
    2. Leitura de dados e publicação de mensagens no tópico MQTT devem ser feitos em tarefas distintas
    3. executar `send_identifier()` a cada início de execução e a cada intervalo de tempo configurável.
    4. Frequência de amostragem de dados e frequência de identificação são distintas!

  - Funcionalidades:
    - read_memory()
    - read_cpu()
    - get_UUID()
    - send_to_topic()
    - send_identifier()


* DataProcessor - Cristóvão