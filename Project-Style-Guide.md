## Version History
[Version Policy](https://example.org)

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 22/03/2017 | Document creation and adaptation                           | Luiz Guilherme  |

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
- Only include one React component per file.
- However, multiple Stateless, or Pure, Components are allowed per file. eslint: react/no-multi-comp.
- Always use JSX syntax.
- Do not use React.createElement unless you're initializing the app from a file that is not JSX.
### Glossary
### Naming
### Formatting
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
```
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
### Props
### References

## HTML and CSS Style Guide
### HTML Style Rules
### CSS Style Rules
### Document Structure

**[⬆ Back to the top](#table-of-contents)**