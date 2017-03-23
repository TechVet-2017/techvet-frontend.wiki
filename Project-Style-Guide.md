## Version History
[Version Policy](https://example.org)

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 22/03/2017 | Document creation and adaptation                           | Luiz Guilherme  |
| 0.2         | 22/03/2017 | Adding React Topics                                        | Gustavo Braz    |
| 0.3         | 23/03/2017 | Adding Some HTML/CSS topics                                | Luiz Guilherme  |

* This is an adapted guide based on the coding standard used by [Airbnb](https://example.org/) and [Google Style Guide](https://example.org/). It's utilization was adapted for utilization in the project [found here](https://github.com/luizguilherme5/tecprog-desenho). This guide can be used openly, even if is this version, an adaptation of the project cited above. 

* The reading and consult of this guide can be somewhat confusing for users that are not acquainted with [Java](http://example.org), [Javascript](https://example.org/), [ReactJS](https://example.org/), [JSX](https://example.org/) and [HTML/CSS](https://example.org/). It is recommended that you study them before utilizing this guide.

* It's also recommended the utilization of the [Eclipse IDE](https://example.org/) for Java development during the process of development and for ReactJS development it's recommended a text editor like [Atom](https://example.org/), [Sublime](https://example.org/) or [Webstorm](https://example.org/) because it is more intuitive, easy to use and well documented. As a web browser, we recommend [Google Chrome](https://example.org/).

* If you have any doubts in relation of a code pattern, utilize the search function from your browser(CTRL+F on Google Chrome) before start coding! 

* Alterations can be made without previous warning.

## Index
  1. [Basic Rules](#basic-rules)
     1. [Glossary](#glossary)
     1. [Naming](#naming)
     1. [Formatting](#formatting)
     1. [Comments](#comments)
     1. [Programming Practices](#programming-pratices)
  1. [Java Style Guide](#java-style-guide)
     1. [Java Annotations](#java-annotations)
     1. [Javadoc](#javadoc)
     1. [Instructions](#instructions)
     1. [Declarations](#declarations)
     1. [Getters and Setters](#getters-and-setters)
     1. [Switch Statements](#switch-statements)
  1. [JavaScript Style Guide](#javascript-style-guide)
     1. [Instructions](#instructions)
     1. [Declarations](#declarations)
     1. [Policies](#policies)    
     1. [JSDoc](#jsdoc)
  1. [ReactJS Style Guide](#reactjs-style-guide)
     1. [JSX](#jsx)
     1. [Instructions](#instructions)
     1. [Declarations](#declarations)
     1. [Ordering](#ordering)
     1. [Props](#props)
     1. [References](#references)
  1. [HTML and CSS Style Guide](#html-and-css-style-guide)
     1. [HTML Style Rules](#html-style-rules)
     1. [CSS Style Rules](#css-style-rules)
     1. [Document Structure](#document-structure)

## Basic Rules
### Glossary
### Naming
### Formatting
- Use soft-tabs with a two space indent. Spaces are the only way to guarantee code renders the same in any person’s environment.
### Comments
### Programming Practices

## Java Style Guide
### Java Annotations
### Javadoc
### Instructions
### Declarations
### Getters and Setters
### Switch Statements

## Javascript Style Guide
### Instructions
### Declarations
### Policies    
### JSDoc

## ReactJS Style Guide
### JSX
### Instructions
### Declarations
- Do not use displayName for naming components. Instead, name the component by reference.
```jsx
// bad
export default React.createClass({
  displayName: 'ReservationCard',
  // stuff goes here
});

// good
export default class ReservationCard extends React.Component {
}
```
### Ordering
- Ordering for class extends React.Component:

1. optional static methods
2. constructor
3. getChildContext
4. componentWillMount
5. componentDidMount
6. componentWillReceiveProps
7. shouldComponentUpdate
8. componentWillUpdate
9. componentDidUpdate
10. componentWillUnmount
11. clickHandlers or eventHandlers like onClickSubmit() or onChangeDescription()
12. getter methods for render like getSelectReason() or getFooterContent()
13. optional render methods like renderNavigation() or renderProfilePicture()
14. render
- How to define propTypes, defaultProps, contextTypes, etc...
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
- Ordering for React.createClass: eslint: [react/sort-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md) :

1. displayName
2. propTypes
3. contextTypes
4. childContextTypes
5. mixins
6. statics
7. defaultProps
8. getDefaultProps
9. getInitialState
10. getChildContext
11. componentWillMount
12. componentDidMount
13. componentWillReceiveProps
14. shouldComponentUpdate
15. componentWillUpdate
16. componentDidUpdate
17. componentWillUnmount
18. clickHandlers or eventHandlers like onClickSubmit() or onChangeDescription()
19. getter methods for render like getSelectReason() or getFooterContent()
20. optional render methods like renderNavigation() or renderProfilePicture()
21. render
### Props
- Always use camelCase for prop names.
```jsx
// bad
<Foo
  UserName="hello"
  phone_number={12345678}
/>

// good
<Foo
  userName="hello"
  phoneNumber={12345678}
/>
```
- Omit the value of the prop when it is explicitly true. eslint: [react/jsx-boolean-value](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md)
```jsx
// bad
<Foo
  hidden={true}
/>

// good
<Foo
  hidden
/>
```
- Always include an alt prop on <img> tags. If the image is presentational, alt can be an empty string or the <img> must have role="presentation". eslint: jsx-a11y/img-has-alt
```jsx
// bad
<img src="hello.jpg" />

// good
<img src="hello.jpg" alt="Me waving hello" />

// good
<img src="hello.jpg" alt="" />

// good
<img src="hello.jpg" role="presentation" />
```
- Do not use words like "image", "photo", or "picture" in <img> alt props. eslint: jsx-a11y/img-redundant-alt

Why? Screenreaders already announce img elements as images, so there is no need to include this information in the alt text.
```jsx
// bad
<img src="hello.jpg" alt="Picture of me waving hello" />

// good
<img src="hello.jpg" alt="Me waving hello" />
```
- Use only valid, non-abstract ARIA roles. eslint: jsx-a11y/aria-role
```jsx
// bad - not an ARIA role
<div role="datepicker" />

// bad - abstract ARIA role
<div role="range" />

// good
<div role="button" />
```
- Do not use accessKey on elements. eslint: jsx-a11y/no-access-key

Why? Inconsistencies between keyboard shortcuts and keyboard commands used by people using screenreaders and keyboards complicate accessibility.
```jsx
// bad
<div accessKey="h" />

// good
<div />
```
- Avoid using an array index as key prop, prefer a unique ID. (why?)
```jsx
// bad
{todos.map((todo, index) =>
  <Todo
    {...todo}
    key={index}
  />
)}

// good
{todos.map(todo => (
  <Todo
    {...todo}
    key={todo.id}
  />
))}
```
- Always define explicit defaultProps for all non-required props.

Why? propTypes are a form of documentation, and providing defaultProps means the reader of your code doesn’t have to assume as much. In addition, it can mean that your code can omit certain type checks.
```jsx
// bad
function SFC({ foo, bar, children }) {
  return <div>{foo}{bar}{children}</div>;
}
SFC.propTypes = {
  foo: PropTypes.number.isRequired,
  bar: PropTypes.string,
  children: PropTypes.node,
};

// good
function SFC({ foo, bar }) {
  return <div>{foo}{bar}</div>;
}
SFC.propTypes = {
  foo: PropTypes.number.isRequired,
  bar: PropTypes.string,
  children: PropTypes.node,
};
SFC.defaultProps = {
  bar: '',
  children: null,
};
```
### References
- Always use ref callbacks. eslint: react/no-string-refs
```jsx
// bad
<Foo
  ref="myRef"
/>

// good
<Foo
  ref={(ref) => { this.myRef = ref; }}
/>
```
## HTML and CSS Style Guide
### HTML Style Rules
- Paragraphs of text should always be placed in a `<p>` tag. Never use multiple `<br>` tags.
- Items in list form should always be in `<ul>`, `<ol>`, or `<dl>`. Never use a set of `<div>` or `<p>`.
- Every form input that has text attached should utilize a `<label>` tag. Especially radio or checkbox elements.
- Even though quotes around attributes is optional, always put quotes around attributes for readability.
- Avoid writing closing tag comments, like `<!-- /.element -->`. This just adds to page load time. Plus, most editors have indentation guides and open-close tag highlighting.
- Avoid trailing slashes in self-closing elements. For example, `<br>`, `<hr>`, `<img>`, and `<input>`.
- Don’t set tabindex manually on the browser to set the order.

    ```html
    <p class="line-note" data-attribute="106">
    This is my paragraph of special text.
    </p>
    ```
### CSS Style Rules
- Put spaces after : in property declarations.
- Put spaces before { in rule declarations.
- Put line breaks between rulesets.
- When grouping selectors, keep individual selectors to a single line.
- Place closing braces of declaration blocks on a new line.
- Each declaration should appear on its own line for more accurate error reporting.

### Document Structure

**[⬆ Back to the top](#table-of-contents)**