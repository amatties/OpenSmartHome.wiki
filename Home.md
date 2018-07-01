![logo senac](https://github.com/amatties/OpenSmartHome/blob/master/imagens/logo_senac.png)

# Titulo 
## **Open Smart Home**

#  Introdução

* O tema do projeto é um sistema para automação de casas utilizando uma plataforma de prototipagem eletrônica de código aberto como o Arduino ou plataformas similares.

* Autor:  [Alberto Matties](https://github.com/amatties)

* Orientador:  [Prof. Me. Gladimir Ceroni Catarino](https://github.com/gladimircc)


# Motivação/Justificativa

* De acordo com um relatório divulgado pela empresa IDC Brasil, haverá, em 2018, um grande aumento em investimentos em Internet das Coisas (IoT) em vários segmentos. Segundo a IDC, o mercado de internet das coisas (IoT, na sigla em inglês) deve movimentar US$ 8 bilhões no Brasil neste ano de 2018. (fonte: [IDC Brasil](http://br.idclatin.com/releases/news.aspx?id=2275)).
 Um conhecimento prévio na área de automação e eletrônica fez com que surgisse o interesse em criar um sistema/ferramenta que utilize essa tecnologia na automação da casa e ou até outros lugares.



# Objetivo geral

* Desenvolver um sistema que auxilie na automação de uma casa sem que morador/proprietário tenha de fazer grandes investimentos financeiros e que não precise ter conhecimento de alguma linguagem de programação ou tecnologia.

# Funcionamento

A estrutura do sistema se apresenta da seguinte forma, um servidor que hospedará um sistema _web_ que se comunicará através de uma rede de dados sem fios com módulos(nós) que terão funcionalidades especificas como controlar luzes, portas e outros dispositivos.

Através de um sistema _web_ será possível cadastrar usuários e dispositivos, e gerenciar os mesmos, haverá também aplicativo móvel que funcionará no sistema Android que poderá controlar os dispositivos que foram cadastrados através de um _web service_.

* Diretório onde está sendo desenvolvida a aplicação Android: [Open Smart Home Mobile](https://github.com/amatties/OpenSmartHomeMobile)

* Abaixo um diagrama exemplificando a topologia do sistema.

 ![Topologia](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/Diagrama2.png) 



# Comunicação

Como funciona a troca de mensagens entre os **nós** e o **servidor**.

O protocolo que será utilizado é o **MQTT**.

Para os dispositivos de Internet das Coisas **(IoT)**, a conexão com a Internet é um requisito. A conexão com a Internet permite que os dispositivos trabalhem entre si e com serviços de _backend_. O protocolo de rede subjacente da Internet é o **TCP/IP**. Desenvolvido com base na pilha **TCP/IP**, o **MQTT** (_Message Queue Telemetry Transport_) tornou-se o padrão para comunicações de **IoT**.  

O protocolo leve permite a implementação em _hardware_ de dispositivo altamente restringido e em redes de largura da banda limitada e de alta latência. 

  


# Objetivos específicos 

Abaixo serão descritos os objetivos específicos.

* Desenvolver um sistema de controle da iluminação.

* Desenvolver um sistema de controle de trancas.

* Desenvolver um sistema de monitoramento de energia elétrica.

* Desenvolver um sistema de Monitoramento do consumo de água.

* Desenvolver um sistema de Monitoramento de condições climáticas.

* Desenvolver um sistema que permita adicionar uma funcionalidade customizada.

* Desenvolver um modulo _web_.

* Desenvolver uma aplicação Android.

* Desenvolver um _web service_.

* Implementar um sistema de controle de usuários e permissões.
 
* Implementar o uso da plataforma Raspberry Pi como servidor da aplicação.


# Requisitos funcionais

A seguir serão apresentados os requisitos funcionais:

* **RNF01 -**  Acionamento e desligamento da iluminação. 

  Permite ligar ou desligar a iluminação a partir do sistema web ou Android.

* **RNF02 -**  Controlar a intensidade da iluminação.

  Permite controlar a intensidade da iluminação.

* **RNF03 -**  Agendar horários de funcionamento da iluminação.
  
  Permite agendar um horário e ou data para o funcionamento da iluminação.

* **RNF04 -**  Cadastrar de cartões RFID para acesso de trancas.
  
  Permite que as trancas possam ser abertas utilizando um cartão RFid.

* **RNF05 -**  Controlar trancas de portas.
  
  Permite abrir as trancas a partir do sistema web ou Android.  

* **RNF06 -**  Cadastrar de usuários.

  Permite cadastrar usuários no sistema.

* **RNF07 -**  Gerenciar acessos e horários de acesso em trancas.

  Permite que as as trancas só possam ser acessadas por determinados usuários e em determinados horários.

* **RNF08 -**  Cadastrar senhas para acesso em trancas.

   Permite cadastrar uma senha para acessoa tranca caso ela possua teclado numérico. 

* **RNF09 -**  Gerenciar preferências de usuários.

   Permite que o usuário possa suas preferências na aplicação Android.

* **RNF10 -**  Gravar Log do sistema.

  Permite que o sistema faça registro de todas ações executadas no sistema.

* **RNF11 -**  Gerar gráficos do consumo de energia.

   Permite que o usuário possa monitorar o consumo de energia da casa durante um período.

* **RNF12 -**  Mostrar consumo de energia em tempo real.

    Permite visualizar o valor do consumo de energia atual.

* **RNF13 -**  Gerar gráficos do consumo de água.

   Permite que o usuário possa monitorar o consumo de água da casa durante um período.

* **RNF14 -**  Mostrar fluxo do consumo de água atual.

   Permite visualizar o valor do consumo de água atual.

* **RNF15 -**  Permitir monitoramento das condições climáticas.

   Permite que sejam visualizados valores de dados como temperatura, umidade e pressão barométrica.

* **RNF16 -**  Cadastrar um dispositivo customizado.

  Permite adicionar um disposito qualquer que possa ser controlado de maneira simples como apenas ligar ou desligar.



 
 


# Requisitos não funcionais

A seguir serão apresentados os requisitos não funcionais:

* Controle a Distância.
* Aplicação deve ser distribuída.
* Deve utilizar plataformas Open Source.
* Usar hardware de fácil aquisição e acesso.
* Tutoriais de uso na documentação.

# Tecnologias utilizadas

A seguir serão demonstradas as tecnologias utilizadas. 

## Hardware
###  [Arduino](https://www.arduino.cc/) é uma plataforma de prototipagem eletrônica de hardware livre.

* Características:
* Controlador: Atmel AVR de 8 bits 16Mhz.
* RAM: 2KB.

![Arduino Uno](https://github.com/amatties/OpenSmartHome/blob/master/imagens/arduino.jpg)

###  [Rasberry Pi](https://www.raspberrypi.org/) é uma série de pequenos computadores de placa única.

* Características:
* CPU: ARM Cortex-A7 quadcore de 900 MHz.
* RAM: 1GB.


![Raraspberry pi 3](https://github.com/amatties/OpenSmartHome/blob/master/imagens/raspberry.jpg)


###  [ESP 8266](https://www.espressif.com/en/support/explore/get-started/esp8266/getting-started-guide) é um SOC(System on Chip) com protocolo TCP/IP integrado que consegue dar a qualquer microcontrolador acesso a uma rede WiFi.

* Características:
* Controlador: Xtensa LX106 32 bits 80MHz.
* RAM: 32KB

![ESP8266](https://github.com/amatties/OpenSmartHome/blob/master/imagens/esp.jpg)

###  [RFID-RC522](https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf) é módulo de [RFID](https://pt.wikipedia.org/wiki/Identifica%C3%A7%C3%A3o_por_radiofrequ%C3%AAncia) usa o CI de fabricação Philips MFRC522 de frequência de operação de 13,56MHz, desenvolvido para aplicações de escrita e leitura sem contato de cartões.


![RFID-RC522](https://github.com/amatties/OpenSmartHome/blob/master/imagens/rfid.jpg)

 
## Software

* [**NetBeans**](https://netbeans.org) - desenvolvimento dos códigos da aplicação _web_ nas linguagens [**PHP**](www.php.net) e [**JavaScript**](https://www.javascript.com) Utilizando o _framework_ [**Laravel**](https://laravel.com).


* [**Android Studio**](https://developer.android.com/studio/) - Desenvolvimento da aplicação móvel utilizando a linguagem [**Java**](https://www.oracle.com/br/java/index.html).


* [**Arduino IDE**](https://www.arduino.cc/) - Desenvolvimento das aplicações em [**C++**](https://pt.wikipedia.org/wiki/C%2B%2B) para os microcontroladores.


* [**MySQL**](https://www.mysql.com) - Sistema de gerenciamento de banco de dados escolhido.

* [**MQTT**](http://mqtt.org/) - O MQTT é um protocolo de conectividade máquina a máquina (M2M) / Internet das Coisas.

* [**Raspbian**](https://www.raspbian.org/) - Raspbian é um sistema operacional livre baseado no Debian otimizado para o hardware Raspberry Pi.

# Diagramas de casos de uso

A seguir serão apresentados os diagramas de casos de uso.

## Geral
![Diagrama Geral](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/geral.jpg)

## Controle de Usuários
![Controle de Usuários](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/usuario.jpg)
## Controle de Trancas
![Controle de Trancas](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/trancas.jpg)
## Controle de Iluminação
![Controle de Iluminação](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/iluminacao.jpg)
## Controle de Dispositivos Custumizados
![Controle de Dispositivos Costumizados](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/custom.jpg)
## Monitoração 
![Monitoração](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/monitor.jpg)

# Cadastros implementados
Abaixo serão demonstrados os cadastros implementados.

## Módulos
### Tela abaixo mostra a lista de módulos cadastrados.

Os módulos(nós) tem como atributos como pub_topic e sub_topic que são dados utilizados no protocolo MQTT.  

![Lista módulos cadastrados](https://github.com/amatties/OpenSmartHome/blob/master/imagens/tela_modulos.JPG)


## Dispositivos
### Tela abaixo mostra a lista de dispositivos cadastrados.

Para se adicionar um dispositivo é necessário ter pelo menos um módulo cadastrado.

![Tela dispositivos](https://github.com/amatties/OpenSmartHome/blob/master/imagens/tela_dispositivos.JPG)

## Luzes
### Tela abaixo mostra lista de luzes cadastradas.

Para se adicionar uma iluminação é necessário ter pelo menos um módulo cadastrado.

![Tela Iluminação](https://github.com/amatties/OpenSmartHome/blob/master/imagens/tela_iluminacao.JPG)

## Usuários
### Tela abaixo mostra o cadastro de usuários.
![Tela cadastro de usuários](https://github.com/amatties/OpenSmartHome/blob/master/imagens/tela_cadastro_usuarios.JPG)

# Diagrama ER

A seguir será apresentado o diagrama ER. 

![Diagrama ER](https://github.com/amatties/OpenSmartHome/blob/master/diagramas/NovoER.JPG)
## Descrição das Tabelas:

* **users / password_resets** - Sistema de usuários.

* **lock** - Sistema de trancas onde são armazenados dados como nome e status.

* **log** - Log do sistema onde todas as ações são registradas.

* **devices** - Tabela do sistema de dispositivos costumizados.

* **lights** - Tabela do sistema de iluminação.

* **modules** - Tabela onde são armazenados os módulos cadastrados.

* **sensor / sensor_data** - Sistema de sensores e dados de sensores.

* **schedules** - Sistema agendamentos.



# Sistemas similares



* Uma rápida pesquisa nas ferramentas de busca mostra que existem diversas ferramentas e aplicações similares, algumas gratuitas outras pagas e com diversas funcionalidades. 

A seguir serão demonstrados alguns sistemas similares
------
* [**ThingsBoard**](https://thingsboard.io/)

O **ThingsBoard** é uma plataforma de IoT de código aberto para coleta de dados, processamento, visualização e gerenciamento de dispositivos.

![thingsboard](https://github.com/amatties/OpenSmartHome/blob/master/imagens/thingsboard.png)

------

* [**thinger.io**](https://thinger.io/)

O **thinger.io** é uma plataforma de código aberto com características de gerenciamento similares a outros sistemas do gênero, o uso é grátis apenas para um número limitado de dispositivos e suporte diferenciado.

![thinger](https://github.com/amatties/OpenSmartHome/blob/master/imagens/thinger.png)

------


* [**Windows 10 IoT**](https://docs.microsoft.com/en-us/windows/iot-core/windows-iot)

**Windows IoT Core Dashboard** é um aplicativo oficial da Microsoft desenvolvido para ser uma plataforma de controle de dispositivos IoT, ele é gratuito.

![win10](https://github.com/amatties/OpenSmartHome/blob/master/imagens/win10.png)

------


# Cronograma


|| Mar | Abr | Mai | Jun  | Jul | Ago | Set | Out | Nov | Dez |
|---|---|---|---|---|---|---|---|---|---|---|
|  Levantamento de requisitos | :white_check_mark: | :white_check_mark: |   |   |   |   |   |   |   |   |
| Fazer  Testes |   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :black_square_button: |   |   |   |   |   |
| Desenvolver Sistema de cadastro e controle de usuários|   | :white_check_mark: | :white_check_mark: | :white_check_mark: |   |   |   |   |   |   |
| Desenvolver o web service |   |   | :white_check_mark:   | :white_check_mark:  | :black_square_button:  |   |   |   |   |   |
| Desenvolver a aplicação movel(Android)|   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :black_square_button: | :black_square_button: | :black_square_button: | :black_square_button: | :black_square_button: |   |
| Desenvolver o sistema web| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |   |   |   |   |   |   |   |
| Desenvolver módulo de comunicação com Arduino |   |   | :white_check_mark: | :white_check_mark: |  :black_square_button:  |  |   |   |       
| Desenvolver Sistema de controle de luzes |   |   |  | :white_check_mark: | :black_square_button: |  :black_square_button:  |   |   |   |   |
| Desenvolver Sistema de controle de trancas  |   |  :white_check_mark: | :white_check_mark: | :heavy_exclamation_mark: |  |   |   |   |   |   |
| Desenvolver Sistema de monitoramento de consumo de energia |   |   |   |  |  | :black_square_button: | :black_square_button: |   |   |   |
| Desenvolver Sistema de monitoramento de consumo de água |   |   |   |  |  |   | :black_square_button: | :black_square_button: |   |   |
| Desenvolver Sistema de monitoramento de condições climáticas |   |   |   |  |  |   |   | :black_square_button: | :black_square_button: |   |
| Implementar o uso da plataforma Raspberry Pi como servidor |   |   |   |  |  | :black_square_button: | :black_square_button: | :black_square_button: |   |   |
| Fazer Documentação |   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :black_square_button: | :black_square_button: | :black_square_button: | :black_square_button: | :black_square_button: | :black_square_button: |

##  Legenda

* :white_check_mark: Realizado.
* :black_square_button: Á realizar.
* :heavy_exclamation_mark: Atrasado.
