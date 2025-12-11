# Login App - Prova Android

Este repositório contém a solução do desafio de desenvolvimento mobile para Android, implementando as telas de Login e Home com base no layout fornecido no Figma:
[login-android-prova](https://www.figma.com/design/yITUWcYRvTuBtyOMod1FaS/login-android-prova?node-id=0-1&p=f&t=9FDDKG8Pqk8ADL8H-0)

## Requisitos Implementados

O projeto atende aos seguintes critérios da prova:

1.  **Layout Fiel ao Figma:**
    * Fundo principal `#F0F0F7`.
    * Inputs no estilo *Underline* com fundo branco.
    * Stroke da linha do input: `#1D1B20` (Padrão), `#6750A4` (Foco) e `#B3261E` (Erro).

2.  **Lógica de Validação:**
    * O botão é sempre clicável para acionar a validação.
    * A cor do botão muda para verde (`#34C759`) com os dois campos preenchidos
    * Mensagens de erro visual (linha vermelha e texto) exibidas somente se não tiver um email valído e com uma senha com 4 ou mais caracteres.

3.  **Navegação e Home:**
    * Navegação para a `HomeActivity` após login bem-sucedido.
    * Mensagem de boas-vindas na Home, extraindo o nome do usuário (o que vier antes do '@' do e-mail em uppercase).

## 🧑‍💻 Desenvolvedores

| Nome | Função |
| :--- | :--- |
| **Saulo Rodrigues Brilhante** | Desenvolvimento e Implementação Android |
| **Bianca** | Colaboração e Revisão |
