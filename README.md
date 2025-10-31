# ⚙️ Documentação de Funcionalidades JavaScript (Atividades 3 & 4)

Este arquivo README foca na **Atividade 3 (JavaScript)**, que é a implementação da interatividade e funcionalidade, e serve como a **Documentação Final (Atividade 4)** para o projeto da Plataforma Conecta ONG.

O projeto é baseado na Estrutura HTML (Atividade 1) e no Layout Responsivo (Atividade 2).

---

## 💻 Funcionalidades Implementadas (`script.js`)

A interatividade do site é controlada pelo arquivo `script.js`, que implementa duas funcionalidades principais:

### 1. Validação de Formulário (Página de Cadastro)

* **Objetivo:** Garantir que o usuário insira dados válidos antes de enviar o formulário, melhorando a qualidade dos dados.
* **Campos Validados:**
    * **CPF:** Implementação de uma máscara e lógica de verificação de 11 dígitos.
    * **Telefone:** Aplicação de máscara para o formato (XX) XXXXX-XXXX.
    * **Campos Obrigatórios:** Verificação de que todos os campos com asterisco foram preenchidos antes de permitir a submissão.
* **Feedback ao Usuário:** Exibição de mensagens de erro claras e dinâmicas se a validação falhar.

### 2. Menu Responsivo (Hambúrguer)

* **Objetivo:** Adaptar a navegação para telas de dispositivos móveis.
* **Mecanismo:** Ao clicar no ícone de hambúrguer em telas menores, o JavaScript manipula classes CSS para alternar a visibilidade do menu principal.
* **Design:** O menu é escondido/exibido de forma fluida, respeitando o Design System do projeto.

## 🛠️ Tecnologias Utilizadas

* **JavaScript (ES6+):** Linguagem principal para manipulação do DOM e lógica de validação.
* **HTML/CSS:** Estrutura e estilização dos elementos controlados pelo JS.

---

## 🚀 Como Executar

Para testar as funcionalidades:
1.  Abra `cadastro.html` no navegador.
2.  Preencha o formulário e teste a validação dos campos.
3.  Redimensione a janela do navegador (ou use a visualização de celular do DevTools) para testar o menu móvel.