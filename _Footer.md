Objetivo do Projeto

O projeto SenseClima foi desenvolvido com o objetivo de criar uma estação ambiental inteligente e conectada, capaz de monitorar em tempo real as condições de temperatura e umidade de um ambiente, com envio dos dados para a nuvem via protocolo MQTT sobre NB-IoT, utilizando o microcontrolador iMCP HTNB32L.
Funcionalidades Implementadas
Leitura de temperatura e umidade com o sensor DHT22
Envio dos dados para um broker MQTT em tópicos padronizados:
•	senseclima/temperatura
•	senseclima/umidade
•	senseclima/status

Recebimento de comandos via tópico:
senseclima/config/intervalo

Alteração dinâmica do intervalo de envio dos dados
Implementação de modo de baixo consumo de energia para maior autonomia do dispositivo
Visualização dos dados por qualquer dispositivo conectado à Internet

 Etapas Realizadas
•	Configuração do Ambiente
•	Instalação do SDK e bibliotecas específicas para o iMCP HTNB32L
•	Criação do projeto no Visual Studio Code
•	Testes de conexão NB-IoT com chip habilitado


Integração com o Sensor DHT22
Conexão do sensor ao GPIO configurado como entrada digital
Implementação da rotina de leitura (tempo, checksum e conversão dos dados)
Conversão de dados para formato float com precisão

Comunicação MQTT

•	Estabelecimento de conexão NB-IoT com APN e credenciais adequadas
•	Publicação periódica dos dados lidos nos tópicos corretos
•	Recepção de mensagens no tópico de comando para alterar o intervalo de envio

Resultados Obtidos

O sistema enviou dados com sucesso a cada intervalo programa
O intervalo pôde ser alterado remotamente via MQTT (senseclima/config/intervalo)
O consumo de energia foi reduzido em mais de 70% com a implementação do modo low-power
O sistema operou de forma estável, com leitura precisa e envio contínuo por várias horas.


Conclusão
O projeto SenseClima atingiu todos os objetivos propostos, demonstrando a viabilidade de soluções IoT de baixo consumo energético com o iMCP HTNB32L e conectividade NB-IoT. A flexibilidade no controle remoto do comportamento do dispositivo, aliada à confiabilidade dos dados transmitidos, torna a estação ideal para monitoramento ambiental em áreas urbanas, rurais ou industriais com cobertura NB-IoT.
