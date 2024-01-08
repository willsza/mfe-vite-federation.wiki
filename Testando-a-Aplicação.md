# Configuração e Execução de Testes com Jest em uma Aplicação Vite, React e TypeScript

## Introdução

Esta documentação detalha o processo de configuração, implementação e execução de testes em um projeto React com TypeScript utilizando o Vite e Jest.

## Configuração do Jest

### Instalação

Instale o Jest, as bibliotecas relacionadas e as dependências para TypeScript:

```bash
npm install --save-dev jest @types/jest ts-jest babel-jest @babel/preset-env @babel/preset-react @babel/preset-typescript react-test-renderer
```

## Configuração do Babel

Crie ou atualize o arquivo .babelrc na raiz do seu projeto com o seguinte conteúdo para suportar React e TypeScript:

```javascript
{
  "presets": ["@babel/preset-env", "@babel/preset-react", "@babel/preset-typescript"]
}
```

## Configuração do Jest

Crie ou atualize o arquivo jest.config.js na raiz do seu projeto com a configuração para TypeScript:

```javascript
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts'],
  testMatch: ['**/?(*.)+(spec|test).[tj]s?(x)'],
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json', 'node'],
};
```

## Configuração de Testes

### Setup de Testes

Crie um arquivo setupTests.ts na pasta src para configurar o ambiente de testes, incluindo @testing-library/jest-dom:

```javascript
import '@testing-library/jest-dom';
```

## Estrutura de Testes

Organize seus testes em pastas e arquivos que reflitam a estrutura do seu projeto em TypeScript. Por exemplo:

```javascript
src/
|-- components/
    |-- Button/
        |-- Button.tsx
        |-- Button.test.tsx
```

## Implementação de Testes

### Exemplo de Teste

Um exemplo de teste para um componente Button em Button.test.tsx:

```javascript
import React from 'react';
import { render, screen } from '@testing-library/react';
import Button from './Button';

test('renders the button with the text', () => {
  render(<Button>Click me</Button>);
  expect(screen.getByText('Click me')).toBeInTheDocument();
});
```

## Executando Testes

Adicione o script de teste no seu package.json:

```javascript
"scripts": {
  "test": "jest"
}
```

Execute os testes com:

```javascript
npm test
```

## Considerações Adicionais

Adicione o script de teste no seu package.json:

- Utilize @testing-library/user-event para simulação de eventos de usuário.
- Para mock de requisições HTTP, considere nock ou msw.
- Implemente testes de integração e end-to-end conforme a necessidade do projeto.