# Semana 01 — Fundamentos de React e Componentes

Entregável 1 de **Desenvolvimento de Interfaces Dinâmicas e Reativas**.

Primeira aplicação React criada com **Vite**, com componentes funcionais organizados em pastas e aplicando os conceitos iniciais de JSX e componentização.

## Como rodar

```bash
npm install
npm run dev
```

Depois abra o endereço que aparecer no terminal (normalmente `http://localhost:5173`).

## Estrutura do projeto

```
src/
├── components/
│   ├── Header/
│   │   ├── Header.jsx
│   │   └── Header.css
│   ├── Footer/
│   │   ├── Footer.jsx
│   │   └── Footer.css
│   ├── Card/
│   │   ├── Card.jsx
│   │   └── Card.css
│   └── Lista/
│       ├── Lista.jsx
│       └── Lista.css
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

## O que foi feito em cada parte

### Parte 1 — Manipulação e Validação de Dados (Exercício Guiado)
- Projeto criado com Vite usando o template React (`npm create vite@latest -- --template react`).
- Limpeza do boilerplate: removidos os logos, imagens de exemplo, o contador e os estilos padrão.
- Criada a pasta `src/components` para organizar os componentes.

### Parte 2 — Mini Projeto (Componentes Base)
- **`Header`**: exibe o título da página, recebido pela prop `titulo`.
- **`Footer`**: exibe o texto de rodapé.
- **`Card`**: recebe `titulo`, `descricao` e `imagem` via props.
- **`App`**: importa e renderiza os componentes, usando um **Fragment (`<> </>`)** como elemento raiz único.

### Parte 3 — Tarefa de Casa (Desafio)
- **`Lista`**: recebe um array de strings pela prop `itens` e renderiza uma `<ul>` usando `.map()`, passando uma prop `key` única para cada `<li>`.

### Dicas aplicadas
- `className` em vez de `class`.
- Todos os componentes começam com letra maiúscula.
- Todas as tags fechadas, inclusive as vazias (`<img />`).

## Parte 4 — Reflexão (Para Pensar)

> **Explique a diferença entre a abordagem imperativa (JavaScript puro/manipulação do DOM) e a declarativa (React). Por que o Virtual DOM otimiza a performance?**

### Imperativa x Declarativa

Na **abordagem imperativa**, com JavaScript puro, o desenvolvedor diz ao navegador *como* fazer cada passo. É preciso buscar o elemento (`document.querySelector`), criar nós (`document.createElement`), alterar textos e classes, adicionar ou remover filhos e, a cada mudança nos dados, lembrar de atualizar manualmente todas as partes da tela afetadas. Exemplo:

```js
const ul = document.querySelector('#lista')
ul.innerHTML = ''
itens.forEach((item) => {
  const li = document.createElement('li')
  li.textContent = item
  ul.appendChild(li)
})
```

Na **abordagem declarativa**, com React, o desenvolvedor descreve *o que* a tela deve mostrar para um determinado estado dos dados, e o React decide como chegar lá. O mesmo exemplo fica:

```jsx
<ul>
  {itens.map((item) => <li key={item}>{item}</li>)}
</ul>
```

Quando os dados mudam, basta atualizar o estado: o React renderiza de novo e a interface fica sempre sincronizada com os dados. O código fica mais curto, mais previsível, mais fácil de ler e de reutilizar em componentes.

### Por que o Virtual DOM otimiza a performance?

Mexer no DOM real é caro: cada alteração pode fazer o navegador recalcular estilos, layout e repintar a tela. O **Virtual DOM** é uma representação da interface em objetos JavaScript, guardada em memória, que é muito mais barata de criar e comparar.

Quando algo muda, o React:

1. Gera uma nova árvore do Virtual DOM.
2. Compara essa árvore com a anterior (processo chamado de **diffing/reconciliação**).
3. Aplica no DOM real **apenas as diferenças** encontradas, agrupando as alterações.

Assim, em vez de reconstruir a página inteira ou várias partes dela, só os elementos que realmente mudaram são atualizados. É por isso também que a prop `key` é importante em listas: ela ajuda o React a identificar qual item foi adicionado, removido ou reordenado, evitando recriar elementos sem necessidade.
