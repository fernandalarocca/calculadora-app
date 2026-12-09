
<!-- HEADER -->
<img width="100%" alt="Ionic Calculator" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Ionic%20Calculator&fontSize=45&fontColor=F8FAFC&animation=fadeIn&fontAlignY=35&desc=Mobile%20Development%20with%20Angular%20and%20Ionic&descAlignY=55&descSize=17"/>

<div align="center">

![Angular](https://img.shields.io/badge/Angular-16-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-7-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-5.2-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7.8-B7178C?style=for-the-badge&logo=reactivex&logoColor=white)

![Tipo](https://img.shields.io/badge/Projeto-Acadêmico-2563EB?style=flat-square)
![Categoria](https://img.shields.io/badge/Categoria-Desenvolvimento_Mobile-7C3AED?style=flat-square)
![Arquitetura](https://img.shields.io/badge/Architecture-Component_Based-06B6D4?style=flat-square)
![Operações](https://img.shields.io/badge/Operações-4-22C55E?style=flat-square)

</div>

## 📖 Sobre o projeto

O **Ionic Calculator** é uma aplicação desenvolvida com Angular, Ionic e TypeScript durante a disciplina de Programação para Dispositivos Móveis do curso de Análise e Desenvolvimento de Sistemas.

A aplicação consiste em uma calculadora que permite inserir dois valores numéricos, selecionar uma operação matemática e visualizar o resultado por meio de um alerta interativo.

O projeto explora conceitos fundamentais de desenvolvimento mobile, manipulação de dados, comunicação entre componentes e templates, estruturas condicionais e programação assíncrona.

A utilização do Ionic em conjunto com o Capacitor estabelece uma base para o desenvolvimento multiplataforma a partir de uma mesma estrutura de código.

## 🎯 Objetivos

- Desenvolver uma aplicação utilizando Angular e Ionic.
- Aplicar conceitos de lógica de programação.
- Implementar operações matemáticas básicas.
- Trabalhar com entrada e processamento de dados.
- Utilizar Two-Way Data Binding.
- Explorar componentes de interface do Ionic.
- Trabalhar com estruturas condicionais.
- Implementar alertas interativos.
- Aplicar conceitos de programação assíncrona.
- Explorar fundamentos do desenvolvimento multiplataforma.

## ⚙️ Principais funcionalidades

### Entrada de dados

- Preenchimento de dois valores numéricos.
- Associação dos campos de entrada às propriedades do componente.
- Conversão dos valores recebidos para números.

### Seleção de operações

A aplicação disponibiliza quatro operações matemáticas por meio de um componente de seleção do Ionic.

- Soma.
- Subtração.
- Multiplicação.
- Divisão.

### Processamento dos cálculos

- Identificação da operação selecionada.
- Direcionamento para o método correspondente.
- Processamento dos valores informados.
- Conversão do resultado para apresentação textual.

### Apresentação dos resultados

- Criação de alertas utilizando o AlertController.
- Exibição do resultado da operação.
- Interação por meio de uma caixa de diálogo.
- Fechamento do alerta pelo usuário.

## ➗ Operações matemáticas

| Operação | Método | Exemplo | Resultado |
|---|---|---|---|
| Soma | `soma()` | 10 + 5 | 15 |
| Subtração | `subtracao()` | 10 - 5 | 5 |
| Multiplicação | `multiplicacao()` | 10 × 5 | 50 |
| Divisão | `divisao()` | 10 ÷ 5 | 2 |

As operações são implementadas em métodos independentes, permitindo separar a lógica de cada cálculo.

## 🛠️ Tecnologias utilizadas

### Desenvolvimento mobile e front-end

| Tecnologia | Aplicação |
|---|---|
| Angular 16 | Framework principal da aplicação |
| Ionic 7 | Desenvolvimento da interface mobile |
| TypeScript 5.0 | Linguagem principal de programação |
| HTML5 | Estruturação da interface |
| SCSS | Estilização dos componentes |
| Angular Forms | Gerenciamento dos valores de entrada |
| Ionicons 7 | Biblioteca de ícones disponível no projeto |
| RxJS 7.8 | Biblioteca de programação reativa |

### Desenvolvimento multiplataforma

| Tecnologia | Aplicação |
|---|---|
| Capacitor 5.2.2 | Base para integração com plataformas nativas |
| Capacitor App | Recursos relacionados ao ciclo de vida da aplicação |
| Capacitor Haptics | Suporte a respostas táteis |
| Capacitor Keyboard | Integração com o teclado do dispositivo |
| Capacitor Status Bar | Gerenciamento da barra de status |

Os plugins do Capacitor estão disponíveis entre as dependências do projeto.

### Qualidade de código e testes

| Tecnologia | Finalidade |
|---|---|
| Jasmine 4.6 | Framework de testes |
| Karma 6.4 | Ambiente de execução de testes |
| ESLint 7 | Análise estática de código |
| Angular ESLint | Regras específicas para Angular |
| TypeScript ESLint | Análise de código TypeScript |

### Ferramentas de desenvolvimento

- Angular CLI
- Ionic CLI
- Capacitor CLI
- Node.js
- npm
- Git
- GitHub

## 🏗️ Arquitetura da aplicação

O projeto utiliza a arquitetura baseada em componentes do Angular, separando a interface, a estilização e a lógica de processamento.

| Camada | Responsabilidade |
|---|---|
| Template HTML | Estrutura dos campos e componentes visuais |
| Stylesheet SCSS | Estilização da interface |
| HomePage | Gerenciamento dos dados e eventos |
| Métodos matemáticos | Processamento das operações |
| AlertController | Apresentação dos resultados |

### Visão geral da arquitetura

```mermaid
flowchart TD
    A[Usuario] --> B[Interface Ionic]
    B --> C[HomePage]
    C --> D[Entrada de dados]
    C --> E[Selecao da operacao]
    D --> F[Processamento]
    E --> F
    F --> G[Metodos matematicos]
    G --> H[Resultado]
    H --> I[AlertController]
    I --> J[Alerta interativo]
```

## 🔄 Fluxo de funcionamento

```mermaid
flowchart TD
    A[Inicio] --> B[Inserir primeiro numero]
    B --> C[Inserir segundo numero]
    C --> D[Selecionar operacao]
    D --> E[Clicar em Calcular]
    E --> F[Converter valores numericos]
    F --> G{Operacao selecionada}

    G -->|Soma| H[Adicionar valores]
    G -->|Subtracao| I[Subtrair valores]
    G -->|Multiplicacao| J[Multiplicar valores]
    G -->|Divisao| K[Dividir valores]

    H --> L[Resultado]
    I --> L
    J --> L
    K --> L

    L --> M[Exibir alerta]
    M --> N[Fechar alerta]
```

## 🧩 Componente HomePage

O componente `HomePage` concentra a lógica principal da aplicação.

### Propriedades

| Propriedade | Tipo declarado | Responsabilidade |
|---|---|---|
| `primeiroNumero` | number | Armazenar o primeiro valor |
| `segundoNumero` | number | Armazenar o segundo valor |
| `operacaoSelecionada` | string | Identificar a operação escolhida |

### Métodos

| Método | Responsabilidade |
|---|---|
| `calcular()` | Converter os valores e direcionar a operação |
| `soma()` | Realizar a adição |
| `subtracao()` | Realizar a subtração |
| `multiplicacao()` | Realizar a multiplicação |
| `divisao()` | Realizar a divisão |
| `exibirAlerta()` | Criar e apresentar o alerta com o resultado |

A separação das operações em métodos individuais contribui para a organização e a legibilidade da lógica de cálculo.

## 🔗 Data Binding

A aplicação utiliza mecanismos de associação entre o template HTML e a lógica TypeScript.

### Two-Way Data Binding

O recurso `ngModel` permite sincronizar os valores dos campos de entrada e do componente de seleção com as propriedades da classe HomePage.

Essa abordagem permite que alterações realizadas na interface sejam refletidas no componente.

### Event Binding

O evento de clique do botão de cálculo está associado ao método responsável por processar os dados e apresentar o resultado.

### Fluxo de comunicação

```mermaid
flowchart LR
    A[Campos HTML] <-->|ngModel| B[HomePage]
    C[Botao Calcular] -->|click| B
    B --> D[Processamento]
    D --> E[AlertController]
```

## 📱 Componentes Ionic

A interface utiliza componentes disponibilizados pelo Ionic Framework.

| Componente | Responsabilidade |
|---|---|
| `ion-content` | Área principal de conteúdo |
| `ion-item` | Organização dos campos |
| `ion-label` | Identificação dos elementos |
| `ion-select` | Seleção da operação matemática |
| `ion-select-option` | Definição das operações disponíveis |
| `ion-button` | Acionamento do cálculo |

Os campos numéricos utilizam elementos HTML associados ao modelo de dados do Angular.

## ⚡ Programação assíncrona

O projeto utiliza `async/await` no método responsável pela apresentação dos resultados.

O AlertController é disponibilizado ao componente por meio da injeção de dependências do Angular.

### Fluxo de apresentação

1. Processamento da operação matemática.
2. Recuperação do resultado.
3. Criação assíncrona do alerta.
4. Definição do título e da mensagem.
5. Apresentação do alerta na interface.
6. Fechamento pelo usuário.

Essa implementação permite explorar conceitos de Promises e gerenciamento de operações assíncronas.

## 📂 Estrutura do projeto

O código-fonte está localizado em um diretório interno do repositório.

```text
calculadora-app/
├── Documentos/
│   └── Mobile/
│       └── Calculadora/
│           ├── src/
│           │   └── app/
│           │       └── home/
│           │           ├── home.page.ts
│           │           ├── home.page.html
│           │           └── home.page.scss
│           └── package.json
└── README.md
```

### Principais arquivos

| Arquivo | Responsabilidade |
|---|---|
| `home.page.ts` | Lógica de cálculo e gerenciamento de eventos |
| `home.page.html` | Estrutura visual da calculadora |
| `home.page.scss` | Estilização da página |
| `package.json` | Dependências e scripts de execução |
| `README.md` | Documentação do projeto |

## 💡 Aspectos técnicos

- Desenvolvimento mobile com Ionic.
- Desenvolvimento de aplicações com Angular.
- Programação com TypeScript.
- Arquitetura baseada em componentes.
- Two-Way Data Binding.
- Event Binding.
- Injeção de dependências.
- Conversão de tipos.
- Estruturas condicionais.
- Operações aritméticas.
- Organização da lógica em métodos.
- Programação assíncrona.
- Manipulação de alertas.
- Gerenciamento de dependências.
- Versionamento de código.

## 📚 Conhecimentos explorados

O desenvolvimento deste projeto permitiu explorar conceitos relacionados a:

- Angular.
- Ionic Framework.
- TypeScript.
- Desenvolvimento mobile.
- Desenvolvimento multiplataforma.
- Component-Based Architecture.
- Two-Way Data Binding.
- Event Handling.
- Dependency Injection.
- Asynchronous Programming.
- Promises.
- Async/Await.
- Type Conversion.
- Lógica de programação.
- HTML5.
- SCSS.
- Git e GitHub.

## 🚀 Execução local

### Pré-requisitos

- Node.js em versão compatível com Angular 16
- npm
- Git

### Clonagem do repositório

```bash
git clone https://github.com/fernandalarocca/calculadora-app.git
cd calculadora-app/Documentos/Mobile/Calculadora
```

### Instalação das dependências

```bash
npm install
```

### Inicialização da aplicação

```bash
npm start
```

A aplicação poderá ser acessada, por padrão, em:

```text
http://localhost:4200
```

### Execução com Ionic CLI

Opcionalmente, é possível utilizar o Ionic CLI.

```bash
npm install -g @ionic/cli
ionic serve
```

## 📦 Build da aplicação

Para gerar os arquivos compilados:

```bash
npm run build
```

Para acompanhar alterações durante o desenvolvimento:

```bash
npm run watch
```

## 🧪 Qualidade de código e testes

O projeto possui dependências destinadas à execução de testes automatizados e análise estática de código.

### Execução de testes

```bash
npm test
```

### Análise estática

```bash
npm run lint
```

### Consulta da versão do Angular

```bash
npx ng version
```

## 📌 Escopo e limitações

A aplicação possui finalidade acadêmica e demonstrativa.

Sua implementação atual contempla as quatro operações matemáticas básicas entre dois valores.

O tratamento de entradas inválidas, campos vazios e divisão por zero representa uma possibilidade de aprimoramento da lógica existente.

O projeto não possui como proposta atual o armazenamento de históricos ou a realização de cálculos científicos.

## 🔮 Possibilidades de evolução

- Validação dos valores informados.
- Tratamento de campos vazios.
- Tratamento de divisão por zero.
- Validação da operação selecionada.
- Substituição dos campos de texto por entradas numéricas.
- Aprimoramento da interface.
- Implementação de teclado numérico.
- Histórico de cálculos.
- Suporte a porcentagens.
- Implementação de potenciação.
- Implementação de raiz quadrada.
- Formatação de resultados decimais.
- Implementação de tema claro e escuro.
- Aprimoramento da acessibilidade.
- Testes unitários para operações matemáticas.
- Separação da lógica de cálculo em um serviço.
- Atualização das dependências.
- Geração de uma versão Android.
- Publicação de uma demonstração online.

## 🎓 Contexto acadêmico

O Ionic Calculator foi desenvolvido como atividade prática da disciplina de Programação para Dispositivos Móveis.

A proposta permitiu aplicar conhecimentos fundamentais de lógica de programação em uma aplicação com interface mobile, explorando a comunicação entre templates e componentes, o processamento de dados e a apresentação de resultados.

O projeto representa uma etapa introdutória no aprendizado de Angular, Ionic e desenvolvimento multiplataforma.

## 👩‍💻 Autora

**Fernanda Larocca**

Desenvolvedora de Software | Analista de Sistemas

[![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fernandalarocca)
[![Portfólio](https://img.shields.io/badge/Portfólio-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-nu-steel-35.vercel.app/)

---

<div align="center">

  <sub>Desenvolvido por Fernanda Larocca.</sub>

  <br/>

  <sub>Angular • Ionic • TypeScript • Capacitor • Mobile Development</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=120&section=footer"/>
