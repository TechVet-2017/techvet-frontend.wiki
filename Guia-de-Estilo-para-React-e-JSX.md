* Guide based on the standardization of codes used by [AirBNB](http://airbnb.io/) for React and JSX, withe the translation made on the basis of [this repository](https://github.com/ronal2do/airbnb-react-styleguide). The utilization of the same was adapted for utilization in the project [found here](https://github.com/luizguilherme5/tecprog-desenho). This guide can be used publicly, even this version, an adaptation of the project quoted above. 

* The reading and consultation of this guide can be confusing for users that are not acquainted with [React](http://example.org) or [JSX](http://example.org). It is recommended the study of those before the utilization of this guide.

* If you have any doubts in relation to the standardization of code, utilize the search function in you browser (CTRL+F on Google Chrome) before you start coding! 

* Changes can be made without previous warning.

* For patterns related to [JSP/JSF](http://example.org), [Java](https://github.com/luizguilherme5/tecprog-desenho/wiki/Guia-de-Estilo-para-Java) or [HTML5/CSS](http://example.org) consult the other guides in this wiki! 

## Index

  1. [Basic Rules](#basic-rules)
  1. [Class vs `React.createClass` vs stateless](#class-vs-reactcreateclass-vs-stateless)
  1. [Nomenclature](#nomenclature)
  1. [Declaration](#declaration)
  1. [Indentation](#indentation)
  1. [Quotation Marks](#quotation-marks)
  1. [Spacing](#spacing)
  1. [Props](#props)
  1. [Refs](#refs)
  1. [Parenthesis](#parenthesis)
  1. [Tags](#tags)
  1. [Methods](#methods)
  1. [Priorities](#priorities)
  
## Basic Rules

  - Just **one** component per archive.
    - However, multiple components are allowed when they are dependent of one another and just one have return [Statefull ou Stateless ](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions)are allowed per archive. eslint: [`react/no-multi-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless).
    
    ```jsx
    function Hello(props) {
      return <div>Hello {props.name}</div>;
    }
    class HelloJohn extends React.Component {
      render() {
        return <Hello name="John" />;
      }
    }
    module.exports = HelloJohn;
    ```
  - Always use the JSX syntax.
  - Dont use `React.createElement` unless you are declaring starting from an archive that is not JSX.

## `Class` vs `React.createClass` vs `stateless`

  - Se você tem State interno e/ou refs, opte por `class extends React.Component` ao invés de `React.createClass` a menos que você tenha uma boa razão para usar um mixins. eslint: [`react/prefer-es6-class`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-es6-class.md) [`react/prefer-stateless-function`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-stateless-function.md)

    ```jsx
    // ruim
    const Listing = React.createClass({
      // ...
      render() {
        return <div>{this.state.hello}</div>;
      }
    });

    // ideal
    class Listing extends React.Component {
      // ...
      render() {
        return <div>{this.state.hello}</div>;
      }
    }
    ```

    E se você não tem `state` ou `refs` , prefira funções normais ( não arrow functions ) sobre as classes:

    ```jsx
    // ruim
    class Listing extends React.Component {
      render() {
        return <div>{this.props.hello}</div>;
      }
    }

    // ruim (relying on function name inference is discouraged)
    const Listing = ({ hello }) => (
      <div>{hello}</div>
    );

    // ideal
    function Listing({ hello }) {
      return <div>{hello}</div>;
    }
    ```
- **Nomeando componentes**: Use o mesmo nome do componente. Ex.: `MeuComponente.jsx` tem um nome que referência `MeuComponente`. No entanto, para os componentes de raiz de um diretório, use ` index.jsx` como o nome do arquivo e usar o nome de diretório como o nome do componente:
    
  * App     
      ├─┬ Footer     
      │ ├── index.jsx (O componente Footer está declarado na index)     
      │ ├── MeuComponente.jsx      
      │      
      ├─┬ Header     
      │ ├── index.jsx (O componente Header está declarado na index)     
      │ │     
      │ ├─┬ Meta     
      │ │ ├── index.jsx (O componente Meta está declarado na index)            
      │ │     
      │ ├─┬ Menu.jsx      
      │ │ ├── index.jsx      
      │ │ ├── Item.jsx      

    ```jsx
    // ruim
    import Footer from './Footer/Footer';

    // ruim
    import Footer from './Footer/index';

    // ideal
    import Footer from './Footer';
    ```
## Declaração

  - Não use ` displayName` para nomear componentes. Em vez disso, o nome do componente por referência.

    ```jsx
    // ruim
    export default React.createClass({
      displayName: 'MeuComponente',
      // alguma coisa aqui.
    });

    // ideal
    export default class MeuComponente extends React.Component {
      // todo 
    }
    ```

## Indentação

  - Siga estes estilos de indentação para sintaxe JSX. eslint: [`react/jsx-closing-bracket-location`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)

    ```jsx
    // ruim
    <Componente primeiroParametro="bar"
                maisUmParametro="baz" />

    // ideal
    <Componente
      primeiroParametro="bar"
      maisUmParametro="baz"
    />

    // Se for apenas um parâmetro coloque na mesma linha.
    <Componente bar="bar" />

    // children recebe indentação normal.
    <Componente
      primeiroParametro="bar"
      maisUmParametro="baz"
    >
      <ComponenteFilho />
    </Componente>
    ```

## Aspas

  - Sempre usa aspas duplas (`"`) para atributos, mas aspas simples para todos os outros JS usados no componente. eslint: [`jsx-quotes`](http://eslint.org/docs/rules/jsx-quotes)

    ```jsx
    // ruim
    <Componente bar='bar' />

    // ideal
    <Componente bar="bar" />

    // ruim
    <Componente style={{ left: "20px" }} />

    // ideal
    <Componente style={{ left: '20px' }} />
    ```


## Espaçamento

  - Sempre inclua um único espaço no fechamento de suas tags que não recebem `childrens`.

    ```jsx
    // ruim
    <Foo/>

    // tá de sacanagem né?
    <Foo                 />

    // ruim
    <Foo
     />

    // ideal
    <Foo />
    ```
## Props

  - Sempre use `camelCase` para prop names.

    ```jsx
    // ruim
    <Componente
      UserName="hello"
      phone_number={12345678}
    />

    // ideal
    <Componente
      userName="hello"
      phoneNumber={12345678}
    />
    ```

  - Quando o valor Booleano for `true` pode ser omitido. eslint: [`react/jsx-boolean-value`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-boolean-value.md)

    ```jsx
    // ruim
    <Component
      hidden={true}
    />

    // ideal
    <Component
      hidden
    />
    ```

  - Não precisa usar espaço dentro nas chaves de parâmetros de um componente. eslint: [`react/jsx-curly-spacing`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-curly-spacing.md)

    ```jsx
    // ruim
    <Foo bar={ baz } />

    // ideal
    <Foo bar={baz} />
    ```
 - Sempre inclua o parâmetro `alt` em suas `<img>` tags. E `alt` pode ser uma string vazia em `<img>` . eslint: [`jsx-a11y/img-has-alt`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/img-has-alt.md)

    ```jsx
    // ruim
    <img src="hello.jpg" />

    // ideal
    <img src="hello.jpg" alt="Me waving hello" />

    // ideal
    <img src="hello.jpg" alt="" />
    ```

  - Não use palavras como "image", "photo", ou "picture" no `alt` de sua `<img>` . eslint: [`jsx-a11y/img-redundant-alt`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/img-redundant-alt.md)

  > Sério? Screenreaders já interpretam `img` como um elemento de imagem, por isso não há necessidade de incluir esta informação no texto do alt.

    ```jsx
    // ruim
    <img src="hello.jpg" alt="Picture of me waving hello" />

    // ideal
    <img src="hello.jpg" alt="Me waving hello" />
    ```

  - Não use `accessKey` em seus elementos. eslint: [`jsx-a11y/no-access-key`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-access-key.md)

  > Sério? Inconsistências entre os atalhos de teclado e comandos de teclado usados ​​por pessoas que usam leitores de tela e teclados podem complicar a acessibilidade.

  ```jsx
  // ruim
  <div accessKey="h" />

  // ideal
  <div />
  ```

  - Evite usar `index` como `key` de props, opte por um ID. ([Sério?](https://medium.com/@robinpokorny/index-as-a-key-is-an-anti-pattern-e0349aece318))

  ```jsx
  // ruim
  {todos.map((todo, index) =>
    <Todo
      {...todo}
      key={index}
    />
  )}

  // ideal
  {todos.map(todo => (
    <Todo
      {...todo}
      key={todo.id}
    />
  ))}
  ```

## Refs

  - Sempre use `ref callbacks`. eslint: [`react/no-string-refs`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-string-refs.md)

    ```jsx
    // ruim
    <Foo
      ref="myRef"
    />

    // ideal
    <Foo
      ref={(ref) => this.myRef = ref}
    />
    ```

## Parenteses

  - Coloque Tags JSX entre parênteses quando eles abrangem mais de uma linha. eslint: [`react/wrap-multilines`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/wrap-multilines.md)

    ```jsx
    // ruim
    render() {
      return <Componente className="long body" foo="bar">
               <ComponenteFilho />
             </Componente>;
    }

    // ideal
    render() {
      return (
        <Componente className="long body" foo="bar">
          <ComponenteFilho />
        </Componente>
      );
    }

    // ideal, para uma linha.
    render() {
      const body = <div>hello</div>;
      return <Componente>{body}</Componente>;
    }
    ```

## Tags

  - Sempre que a Tag não possuir `children` use *self-close* ( <Ex /> ). eslint: [`react/self-closing-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/self-closing-comp.md)

    ```jsx
    // ruim
    <Foo className="stuff"></Foo>

    // ideal
    <Foo className="stuff" />
    ```

  - Se o seu componente tiver mais de uma linha de propriedades(props), feche a Tag em uma nova linha. eslint: [`react/jsx-closing-bracket-location`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)

    ```jsx
    // ruim
    <Foo
      bar="bar"
      baz="baz" />

    // ideal
    <Foo
      bar="bar"
      baz="baz"
    />
    ```

## Métodos (Methods)

  - Use arrow functions para variáveis locais.

    ```jsx
    function ItemList(props) {
      return (
        <ul>
          {props.items.map((item, index) => (
            <Item
              key={item.key}
              onClick={() => fazerAlgoCom(item.name, index)}
            />
          ))}
        </ul>
      );
    }
    ```

  - Manipuladores de evento do método render dentro do `constructor()` eslint: [`react/jsx-no-bind`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-bind.md)


    ```jsx
    // ruim
    class extends React.Component {
      onClickDiv() {
        // do stuff
      }

      render() {
        return <div onClick={this.onClickDiv.bind(this)} />
      }
    }

    // ideal
    class extends React.Component {
      constructor(props) {
        super(props);

        this.onClickDiv = this.onClickDiv.bind(this);
      }

      onClickDiv() {
        // do stuff
      }

      render() {
        return <div onClick={this.onClickDiv} />
      }
    }
    ```

  - Não use underscore prefix para métodos internos de um componente React.

    ```jsx
    // ruim
    React.createClass({
      _onClickSubmit() {
        // do stuff
      },

      // other stuff
    });

    // ideal
    class extends React.Component {
      onClickSubmit() {
        // do stuff
      }

      // other stuff
    }
    ```

  - Certifique-se de retornar um valor em seu método  `render`. eslint: [`require-render-return`](https://github.com/yannickcr/eslint-plugin-react/pull/502)

    ```jsx
    // ruim
    render() {
      (<div />);
    }

    // ideal
    render() {
      return (<div />);
    }
    ```

## Prioridades

  - Prioridades para  `class extends React.Component`:

  1. opcional `static`
  1. `constructor`
  1. `getChildContext`
  1. `componentWillMount`
  1. `componentDidMount`
  1. `componentWillReceiveProps`
  1. `shouldComponentUpdate`
  1. `componentWillUpdate`
  1. `componentDidUpdate`
  1. `componentWillUnmount`
  1. *clickHandlers ou eventHandlers* tipo `onClickSubmit()` ou `onChangeDescription()`
  1. *getter methods para o `render`* tipo `getSelectReason()` ou `getFooterContent()`
  1. *Métodos opcionais de render* tipo `renderNavigation()` ou `renderProfilePicture()`
  1. `render`

  - Como definir `propTypes`, `defaultProps`, `contextTypes`, etc...

    ```jsx
    import React, { PropTypes } from 'react';

    const propTypes = {
      id: PropTypes.number.isRequired,
      url: PropTypes.string.isRequired,
      text: PropTypes.string,
    };

    const defaultProps = {
      text: 'Hello World',
    };

    class Link extends React.Component {
      static methodsAreOk() {
        return true;
      }

      render() {
        return <a href={this.props.url} data-id={this.props.id}>{this.props.text}</a>
      }
    }

    Link.propTypes = propTypes;
    Link.defaultProps = defaultProps;

    export default Link;
    ```

  - Prioridades para `React.createClass`: eslint: [`react/sort-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md)

  1. `displayName`
  1. `propTypes`
  1. `contextTypes`
  1. `childContextTypes`
  1. `mixins`
  1. `statics`
  1. `defaultProps`
  1. `getDefaultProps`
  1. `getInitialState`
  1. `getChildContext`
  1. `componentWillMount`
  1. `componentDidMount`
  1. `componentWillReceiveProps`
  1. `shouldComponentUpdate`
  1. `componentWillUpdate`
  1. `componentDidUpdate`
  1. `componentWillUnmount`
  1. *clickHandlers ou eventHandlers* tipo `onClickSubmit()` ou `onChangeDescription()`
  1. *getter methods for `render`* tipo `getSelectReason()` ou `getFooterContent()`
  1. *Optional render methods* tipo `renderNavigation()` ou `renderProfilePicture()`
  1. `render`

**[⬆ back to top](#table-of-contents)**