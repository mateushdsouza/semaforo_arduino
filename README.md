# 🚦 Semáforo Híbrido: Arduino + Web

Este repositório contém o código e a documentação para um projeto que simula um semáforo de trânsito, integrando o controle físico via **Arduino** com uma interface de usuário dinâmica desenvolvida em **HTML, CSS e JavaScript**.

É um projeto ideal para quem deseja explorar a comunicação entre hardware e software web, aplicando conceitos de eletrônica básica, programação de microcontroladores e desenvolvimento frontend.

## ✨ Funcionalidades

* **Simulação Realista:** Sequência de luzes (Vermelho, Amarelo, Verde) com tempos de ciclo configuráveis.
* **Hardware Controlado:** O código do Arduino controla os LEDs físicos simulando o semáforo real.
* **Interface Web:** Uma representação visual do semáforo no navegador, atualizando seu estado em tempo real.
* **Controle Interativo (Opcional):** Possibilidade de acionar ou pausar o ciclo do semáforo a partir da interface web (dependendo do método de comunicação utilizado).

## 🛠️ Tecnologias Utilizadas

| Categoria | Tecnologia | Uso |
| :--- | :--- | :--- |
| **Hardware** | Arduino UNO (ou similar) | Controle dos LEDs (luzes do semáforo). |
| **Firmware** | C/C++ (Arduino IDE) | Programação da lógica de transição das luzes. |
| **Interface** | HTML5 | Estrutura da página web. |
| **Estilo** | CSS3 | Estilização do semáforo e layout da interface. |
| **Lógica Web** | JavaScript (Vanilla) | Lógica de atualização da interface e manipulação do DOM. |`