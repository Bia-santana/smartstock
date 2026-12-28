<div align="center">

<img src="view/imagens/logo.svg" alt="Logo do SmartStock" width="96">

# SmartStock

**Gestão de estoque por conversa com IA**

![HTML5](https://img.shields.io/badge/HTML5-12382C?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1D6B50?style=for-the-badge&logo=css&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Camada View](https://img.shields.io/badge/MVC-View-E0A526?style=for-the-badge)

Trabalho da disciplina **Tópicos Avançados em Programação** · Turma 2026.2

[Protótipo no Figma](https://www.figma.com/design/8nLnrl8QUstH39okb4HCh3/Projeto-T%C3%B3picos-Avan%C3%A7ados?node-id=33-38)

</div>

## 💡 Sobre o projeto

O SmartStock é um aplicativo de estoque para donos e gestores de pequenas e médias empresas. A ideia é cuidar do estoque conversando: em vez de preencher formulários, a pessoa escreve *"Dê baixa em 5 mouses"* e a IA cuida do resto.

Este repositório tem a **camada de apresentação (View)** do sistema, feita só com HTML e CSS. Os botões, o chat e os relatórios ainda não funcionam de verdade: essa parte será do Controller e do Model. O **Python** (back-end) e o **Kotlin** (aplicativo) entram nas próximas etapas.

## 📱 Telas

![Telas do SmartStock](docs/telas.png)

| Tela | Arquivo | O que mostra |
| --- | --- | --- |
| Login | `login.html` | Entrada na conta |
| Cadastro | `cadastro.html` | Dados da pessoa e da loja |
| Início | `inicio.html` | Resumo do estoque e alertas da IA |
| Assistente | `chat.html` | Conversa com a IA e recibo das operações |
| Estoque | `estoque.html` | Busca, categorias, produtos e novo produto |
| Detalhes do produto | `detalhes-produto.html` | Quantidade, descrição e últimas movimentações |
| Relatórios | `relatorios.html` | Pedido de análise, resposta da IA e tabela de dados |
| Histórico | `historico.html` | Entradas e saídas por período |
| Ajustes | `ajustes.html` | Conta, equipe e administração |
| Recuperar senha | `recuperar-senha.html` | Pedido do link para criar outra senha |
| Editar dados | `editar-dados.html` | Nome e e-mail da pessoa |
| Alterar senha | `alterar-senha.html` | Senha atual e senha nova |
| Funcionário | `detalhes-funcionario.html` | Dados, perfil e remoção da equipe |
| Histórico de conversas | `historico-conversas.html` | Conversas da equipe com o assistente |

## 🚀 Como ver

1. Baixe o projeto em **Code > Download ZIP** e extraia.
2. Abra `mock/login.html` no navegador.
3. Navegue pelos botões e pelo menu.

Não precisa instalar nada.

## 📂 Organização

```text
smartstock/
├── view/          Telas sem dados, prontas para receber o Controller
│   ├── css/       Estilos gerais, ícones, animações e um arquivo por tela
│   ├── fontes/
│   └── imagens/
└── mock/          As mesmas telas, preenchidas com dados de exemplo
```

As duas pastas usam o mesmo CSS e os mesmos ids. Os dados da pasta `mock` são inventados. Ela tem dois arquivos a mais: `nova-conversa.html`, o Assistente antes da primeira mensagem, e `detalhes-funcionario-ana.html`, o perfil de outra pessoa da equipe.

## 🧩 Onde a View entra no MVC

```mermaid
flowchart LR
    P([Pessoa]) --> V[View<br>este repositório]
    V -->|ações| C[Controller]
    C -->|consulta e altera| M[(Model)]
    M -->|dados| C
    C -->|preenche pelos ids| V
```

## 🏷️ Padrão dos ids

Os ids são o contrato entre a View e o Controller. O visual pode mudar, **os ids não**.

- Escritos em `kebab-case`, em português e sem acento.
- Começam pelo assunto e terminam no detalhe: `resumo-total-itens`, `produto-quantidade`.

| Começo do id | Usado em | Exemplo |
| --- | --- | --- |
| `tela-` | Área principal da tela | `tela-estoque` |
| `form-` | Formulários | `form-login` |
| `botao-` | Botões de ação | `botao-novo-produto` |
| `lista-` | Onde entram itens repetidos | `lista-produtos` |
| `modelo-` | Molde de um item da lista | `modelo-produto` |
| `modal-` | Janelas sobre a tela | `modal-adicionar-produto` |

**Itens repetidos.** Cada lista tem um molde em `<template>`, com ids terminados em `-n`. Para mostrar um item, o Controller copia o molde e troca o `n` pelo número dele: `produto-nome-n` vira `produto-nome-1`.

**Do mock para os dados reais.** Basta o Controller preencher, nas telas de `view/`, os mesmos ids que o `mock/` já mostra preenchidos.

**Telas sem dados.** Enquanto um id está vazio, o CSS mostra uma barra clara no lugar dele. Listas vazias mostram uma explicação (`produtos-vazio`, `movimentacoes-vazio`, `chat-vazio`, `conversas-vazio`), que some quando entra o primeiro item.

**Cores.** A paleta inteira (verde-garrafa, creme e mostarda) fica no começo de `view/css/base.css`. Mudou ali, mudou em todas as telas.

**Classes que mudam com o dado.** Duas situações trocam a cor por classe, sem mexer nos ids:

| Onde | Classes |
| --- | --- |
| Movimentação (`movimentacao-n`) | `tipo-entrada` ou `tipo-saida` |
| Situação do produto (`produto-status-n`) | `status-cheio` ou `status-baixo` |

## 👩‍💻 Integrantes

- Beatriz Mendonça
- Heitor Vinicius
- João Vitor

## 📄 Créditos

Fonte [Poppins](https://fonts.google.com/specimen/Poppins) (licença OFL) e ícones [Lucide](https://lucide.dev) (licença ISC).
