# Automação de Testes com Playwright — Automation Exercise

Automação dos casos de teste **TC01 a TC10** do site [Automation Exercise](https://www.automationexercise.com/) utilizando **JavaScript** e **Playwright Test**.

O projeto tem como objetivo aplicar os conceitos de automação de testes, utilizando locators, ações e assertions para validar o funcionamento das funcionalidades do site.

## Tecnologias utilizadas

- **JavaScript:** linguagem utilizada para desenvolver os testes automatizados.
- **Playwright Test:** framework utilizado para implementar e executar os testes.
- **Node.js:** ambiente necessário para executar o projeto.
- **Git e GitHub:** ferramentas utilizadas para versionamento e compartilhamento do código.

## Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

- [Node.js](https://nodejs.org/) — versão LTS.
- [Git](https://git-scm.com/).
- [Visual Studio Code](https://code.visualstudio.com/) (recomendado).

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/yallerivika/atividade-playwright-ads.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd atividade-playwright-ads
   ```

3. Instale as dependências:

   ```bash
   npm install
   ```

4. Instale os navegadores do Playwright, caso necessário:

   ```bash
   npx playwright install
   ```

## Casos de teste automatizados

O projeto contempla os 10 primeiros casos de teste disponibilizados no site Automation Exercise.

| Código | Caso de teste |
|---|---|
| TC01 | Register User |
| TC02 | Login User with correct email and password |
| TC03 | Login User with incorrect email and password |
| TC04 | Logout User |
| TC05 | Register User with existing email |
| TC06 | Contact Us Form |
| TC07 | Verify Test Cases Page |
| TC08 | Verify All Products and product detail page |
| TC09 | Search Product |
| TC10 | Verify Subscription in home page |

## Execução dos testes

### Executar todos os testes

```bash
npx playwright test
```

### Executar os testes com o navegador visível

```bash
npx playwright test --headed
```

### Abrir a interface visual do Playwright

```bash
npx playwright test --ui
```

### Executar um arquivo específico

```bash
npx playwright test nome.spec.js
```

### Executar os testes em modo de depuração

```bash
npx playwright test --debug
```

## Relatório de execução

Após executar os testes, é possível visualizar o relatório HTML do Playwright.

```bash
npx playwright show-report
```

O relatório apresenta os resultados da execução, permitindo identificar os testes aprovados e aqueles que apresentaram falhas.

## Objetivo do projeto

Este projeto foi desenvolvido como atividade prática da disciplina **Teste e Qualidade de Software**, com o objetivo de aplicar os conhecimentos de automação de testes utilizando JavaScript e Playwright.

A automação permite executar cenários de teste de maneira padronizada e repetível, contribuindo para a identificação de possíveis falhas e para a validação das funcionalidades de uma aplicação web.

## Repositório

[GitHub — atividade-playwright-ads](https://github.com/yallerivika/atividade-playwright-ads)

---

**Atividade prática — Teste e Qualidade de Software**  
Análise e Desenvolvimento de Sistemas (ADS)