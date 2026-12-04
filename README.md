# Alura React com TypeScript

Repositório de estudos e projeto prático do curso **React: integrando TypeScript em projetos**, da Alura. O projeto principal é uma aplicação de adoção de pets construída com React, TypeScript, Vite e Tailwind CSS.

## Propósito

Registrar o aprendizado sobre o uso de TypeScript em projetos React, aplicando tipagem em props, estados, entidades, DTOs, contextos, rotas e chamadas assíncronas de API.

## Aprendizados

- definição de entidades com `interface`, como `Pet` e `User`;
- criação de props tipadas para componentes React;
- uso de propriedades opcionais com `?` e união de tipos;
- criação de DTOs com os tipos utilitários `Pick` e `Omit`;
- composição de tipos com intersections (`&`);
- tipagem de estados com `useState` e arrays de entidades;
- criação de funções genéricas reutilizáveis por meio de parâmetros de tipo;
- uso de `Record` para tipar objetos de cabeçalhos HTTP;
- tipagem de operações assíncronas com `Promise<T>`;
- uso de contextos e hooks customizados para usuários e pets;
- configuração de rotas com React Router;
- integração com uma API usando `fetch` e `json-server`;
- criação de componentes reutilizáveis com props e eventos tipados.

## Organização dos exemplos

| Arquivo ou diretório | Conceito principal |
| --- | --- |
| `react-adopet-app-master/tsconfig.json` | configuração do compilador TypeScript para o projeto Vite |
| `react-adopet-app-master/src/types/index.ts` | interfaces `Pet` e `User`, além dos DTOs de login e cadastro |
| `react-adopet-app-master/src/utils/index.ts` | função genérica `fetchData<T, U>` e uso de `Record` e `Promise` |
| `react-adopet-app-master/src/contexts/pets/pets.tsx` | contexto tipado de pets, estado com `Pet[]` e hook customizado |
| `react-adopet-app-master/src/contexts/users/users.tsx` | contexto de usuários, DTOs e operações de autenticação |
| `react-adopet-app-master/src/contexts/index.tsx` | composição dos providers de usuários e pets |
| `react-adopet-app-master/src/components/Input/Input.tsx` | props tipadas e evento `ChangeEvent` |
| `react-adopet-app-master/src/components/Button/Button.tsx` | união literal para os tamanhos do botão e callback tipado |
| `react-adopet-app-master/src/components/Card/Card.tsx` | componente tipado para exibir um `Pet` |
| `react-adopet-app-master/src/pages/` | páginas de login, cadastro, listagem de pets, perfil, contato e erro |
| `react-adopet-app-master/src/routes/index.tsx` | rotas da aplicação e composição de layout com componentes React |
| `react-adopet-app-master/src/main.tsx` | ponto de entrada, providers e `RouterProvider` |
| `react-adopet-app-master/server.json` | dados usados pelo `json-server` durante o desenvolvimento |

## Como executar

Com o Node.js instalado, entre no diretório da aplicação e instale as dependências:

```bash
cd react-adopet-app-master
npm install
```

Em um terminal, inicie a API local com os dados de exemplo:

```bash
npm run server
```

Em outro terminal, inicie o servidor de desenvolvimento do Vite:

```bash
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
```
