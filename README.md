<p align="center">
  <img src="docs/images/icone.webp" alt="Ícone do Socorra-Me" width="140">
</p>

<h1 align="center">SocorraMeV2</h1>

<p align="center">
  <strong>Pedido de socorro em poucos toques.</strong><br>
  Aplicativo Android que envia sua localização por GPS e aciona a polícia, os bombeiros, a ambulância ou seus contatos de emergência.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/linguagem-Java-ED8B00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
</p>

<p align="center">
  <img src="docs/images/tela-principal.webp" alt="Tela principal do Socorra-Me" width="300">
</p>

## Sumário

- [Contexto](#contexto)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Autores](#autores)

## Contexto

Acidentes podem acontecer a qualquer momento: um acidente de trânsito, um acidente doméstico ou até um incêndio. Quase sempre há alguém com um celular à mão, mas nem sempre é fácil explicar onde se está em um momento de pânico.

O **Socorra-Me** é uma alternativa simples e intuitiva à ligação de emergência tradicional. A pessoa escolhe o tipo de socorro e o app obtém a localização pelo GPS do aparelho, para que a ocorrência seja informada com o endereço, sem depender de descrições. Também é possível avisar, com um toque, os contatos de emergência cadastrados.

Este repositório é a segunda versão do projeto, desenvolvido como trabalho acadêmico.

## Funcionalidades

| Recurso | Descrição |
|---|---|
| **Pedido de socorro com um toque** | Botões para chamar polícia, bombeiros, ambulância ou um contato de emergência. |
| **Localização por GPS** | O app obtém a posição atual e exibe o status ("Procurando localização..." / "Localização obtida!"). |
| **Aviso aos contatos de emergência** | Envia por SMS uma mensagem de socorro com o endereço obtido pelo GPS para os contatos cadastrados. |
| **Discagem direta** | Abre o discador já com o número do serviço selecionado, para o usuário confirmar a chamada. |
| **Gerenciamento de contatos** | Cadastro, edição e remoção de contatos de emergência, em ordem alfabética. |
| **Login e cadastro** | Autenticação de usuários com Firebase Authentication. |
| **Telas de introdução** | Apresentação do app e de cada serviço de socorro na primeira abertura. |
| **Sobre** | Descrição do projeto e contatos dos desenvolvedores. |

## Como funciona

```mermaid
flowchart LR
    A[Usuário abre o app] --> B{Login}
    B --> C[Tela principal]
    C --> D[Escolhe o socorro]
    D --> E[Obtém localização via GPS]
    E --> F{Qual opção?}
    F -->|Polícia / Bombeiros / Ambulância| G[Abre o discador com o número]
    F -->|Contato de emergência| H[Envia SMS com mensagem e endereço]
    G --> I[Usuário confirma a ligação]
    H --> J[Contatos recebem o pedido de ajuda]
```

1. O usuário entra com sua conta.
2. Na tela principal, toca no serviço que precisa (polícia, bombeiros, ambulância ou contato).
3. O app busca a localização pelo GPS enquanto o usuário aguarda.
4. Para os serviços públicos, o discador é aberto com o número correspondente. Para os contatos, o app envia a mensagem de socorro com o endereço.

## Tecnologias

- **Java** com Android SDK
- **Firebase** (Authentication e Realtime Database)
- **Material Intro** (telas de apresentação) e **Android About Page** (tela Sobre)
- **RecyclerView**, **Material SearchView** e **SQLite** (`DBHelper`) para a lista de contatos

## Como executar

Pré-requisitos: Android Studio, um projeto no [Firebase Console](https://console.firebase.google.com/) com o app Android cadastrado.

```bash
git clone https://github.com/ribeiro-paulo/SocorraMeV2.git
cd SocorraMeV2
```

1. Baixe o `google-services.json` do seu projeto Firebase e coloque em `app/`.
2. Abra a pasta no Android Studio e aguarde a sincronização do Gradle.
3. Execute em um dispositivo ou emulador com GPS e SMS habilitados.

> O app pede permissões de localização, telefone e SMS na primeira utilização.

## Estrutura do projeto

```
app/src/main/java/com/example/gladson/socorramev2/
├── activity/   # Login, cadastro, tela principal, contatos, ajuda, sobre
├── fragment/   # Pedido de socorro, contatos e telas de carregamento
├── adapter/    # Adapter da lista de contatos
├── helper/     # Permissões, validação, máscara de CPF, DAO e banco local
├── model/      # User e EmmergencyContact
└── config/     # Configuração do Firebase
```

## Autores

- Gladson Souza de Araujo
- Paulo Victor Ribeiro da Silva
- Mirlem Rodrigues Ribeiro (orientador)
