# 💬 Chatbot de Reservas - Casa Amarela em Maceió

## Status do Projeto: Demonstração e Estrutura

⚠️ **AVISO DE STATUS:** Este projeto foi um trabalho acadêmico (Projeto Extensionista de POO). O código é funcional, mas o **serviço não está ativo** (o Bot Token e as credenciais do Banco de Dados foram desativados para segurança e custos).

*O repositório serve como prova de conceito e demonstração das habilidades de desenvolvimento.*

---

## 💡 Sobre o Projeto

Este Chatbot foi desenvolvido para a disciplina de **Programação Orientada a Objetos (POO)** na Estácio de sá, com o objetivo de criar uma solução de reserva de serviços para uma chácara em Maceió.

O projeto foi construído para simular um sistema de reservas totalmente automatizado, desde a consulta de disponibilidade até o registro de dados do cliente e confirmação de reserva/cancelamento.

### Principais Aprendizados e Conceitos Demonstrados

Este código é um excelente exemplo da aplicação dos seguintes conceitos de Ciência da Computação e Programação:

| Conceito | Aplicação no Código |
| :--- | :--- |
| **Programação Orientada a Objetos (POO)** | Uso de classes bem definidas (`BancoDeDados`, `TelegramBot`, `Chatbot`) com encapsulamento e métodos específicos. |
| **Máquina de Estados** | A classe `Chatbot` gerencia o fluxo de conversa usando o dicionário `self.estados`, permitindo interações complexas (coleta de dados, confirmação, etc.). |
| **Integração de APIs** | Comunicação com a API do Telegram (`requests`) para enviar e receber mensagens em tempo real. |
| **Persistência de Dados** | Utilização do `mysql.connector` para gerenciar o CRUD (Criação, Leitura, Atualização, Deleção) de clientes e reservas em um banco de dados relacional. |
| **Tratamento de Erros e Logs** | Uso dos módulos `try/except` e `logging` para garantir a robustez do sistema. |

## 🛠 Tecnologias Utilizadas

| Categoria | Tecnologia | Ícone |
| :--- | :--- | :--- |
| **Linguagem** | Python | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="25" height="25"/> |
| **API** | Telegram Bot API | <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" width="90" height="20"/> |
| **Banco de Dados** | MySQL | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" alt="MySQL" width="25" height="25"/> |
| **Pacotes Python** | Requests, `mysql.connector` | |

## ⚙️ Estrutura do Código

O projeto é dividido em três classes principais:

1.  **`BancoDeDados`**: Responsável pela conexão e todas as operações SQL (inserir cliente, inserir/buscar/cancelar reserva).
2.  **`TelegramBot`**: Abstrai a comunicação com o Telegram (enviar e receber mensagens).
3.  **`Chatbot`**: A classe central que contém a lógica do bot, gerencia os estados de cada usuário e coordena as interações entre o Telegram e o Banco de Dados.

## 🚀 Como Visualizar/Rodar

Configuração Necessária

Para iniciar o bot, é preciso configurar o bloco if __name__ == "__main__": com:

-Um token válido de um Bot do Telegram.

-Credenciais ativas para um banco de dados MySQL.

Desenvolvido por: Jardson Gabriel - Estudante de Ciência da Computação na Estácio

### Dependências
Para rodar o código, seria necessário instalar as bibliotecas:
```bash
pip install -r requirements.txt
