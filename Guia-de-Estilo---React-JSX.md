# Guia de Estilo para React/JSX

* Guia adaptado baseado na padronização de códigos usada pela [AirBNB](http://airbnb.io/) para React e JSX, com a traducão feita com base [nesse repositório](https://github.com/ronal2do/airbnb-react-styleguide). A utilização do mesmo fora adaptada para utilização no projeto [aqui encontrado](https://github.com/luizguilherme5/tecprog-desenho)

* A leitura e consulta desse guia pode ser um pouco confusa para usuários que não têm familiaridade com [React](http://example.org) ou [JSX](http://example.org). Recomenda-se o estudo dos mesmos antes da utilização deste guia.

* Caso tenha alguma dúvida em relação à um padrão de código, utilize a busca do seu navegador (CTRL+F no Google Chrome) antes de realmente codificar! 

* Para padrões relacionados à [JSP/JSF](http://example.org), Java ou HTML5/CSS consulte os outros guias nessa wiki! 

## Índice

  1. [Regras Básicas](#regras-básicas)
  1. [Class vs `React.createClass` vs stateless](#class-vs-reactcreateclass-vs-stateless)
  1. [Nomenclatura](#nomenclatura)
  1. [Declaration](#declaration)
  1. [Indentação](#indentacao)
  1. [Aspas](#aspas)
  1. [Espaçamento](#espacamento)
  1. [Props](#props)
  1. [Refs](#refs)
  1. [Parenteses](#parenteses)
  1. [Tags](#tags)
  1. [Métodos (Methods)](#métodos-methods)
  1. [Prioridades](#prioridades)
  1. [`isMounted`](#ismounted)
  
## Regras Básicas

  - Apenas **um** componente por arquivo.
    - Contudo, múltiplos componentes são permitidos quando são dependentes um do outro e apenas 1 tem retorno [Statefull ou Stateless ](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions)são permitidos por arquivo. eslint: [`react/no-multi-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless).
    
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
  - Sempre use a sintaxe JSX.
  - Não use `React.createElement` a não ser que você estaja declarando a partir de um arquivo que não seja JSX.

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
