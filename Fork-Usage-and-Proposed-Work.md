This document's purpose is to describe the proposed usage of the HelpfulHuman Fork of Ant Design. 

Ant Design has tentatively been selected as a supporting-layer for the Helpful UI Kit, as it provides a baseline of standard UI components, ready for use. It should be noted that this library provides its own opinion of component implementation and style. And, while this library provides broad coverage for many common components, there may be a need to forgo those opinions and create a custom solution to accomplish developer goals. This could be either stylistically, functionally, or both.

Fortunately, this library is relatively flexible in overriding component appearance, as well as behavior as dictated by CSS styling. 


## Usage

When importing a component for usage, its recommended to manually import the specific component you need. 

`import Button from 'antd/lib/button';`

This will improve network performance since it wont import all components, which is possible with...

`import { Button } from 'antd';`


## Styling

Styling can be accomplished in several ways, depending on whether you wish to build upon the existing styles or start from scratch.

Going with our button example...

`import 'antd/lib/button/style/css';`

...will import the specific styles for the button provided by Ant Design.

By default the components will have a set className-space...

`<Button size={'small'} type="primary">Primary</Button>`

looks like...

`<button type="button" class="ant-btn ant-btn-primary ant-btn-sm"><span>Primary</span></button>`

The button's classes are prefixed with `ant-btn`. Also note that the class modifiers, in this example, are tied to the provided props (this is likely not the case everywhere) i.e., `type={'primary'}` results in `ant-btn-primary` as modifier applied to the component.


### Styling from Scratch

In order to override the provided styles, you'll want remove the import of the button's stylesheet. The component can then be provided with the `prefixCls` property. This will replace the default className prefix with the one provided...

`<Button prefixCls={'hh-btn'} size={'small'} type="primary">Primary</Button>`

...looks like...

`<button type="button" class="hh-btn hh-btn-primary hh-btn-sm"><span>Primary</span></button>`

Now you can provide your own custom stylesheet to work with. 

`.hh-button {`

    color: #fff
    background: green

    &.hh-button-primary {
        background: blue
    }

    &.hh-button-danger {
        background: red

    }
    &:hover {
        background: yellow;
    }
`}`

It should also be noted that there may be some underlying default/reset styles applied through the stylesheets provided by Antd, which you could preserve by leaving the style sheet included and just working within your provided class name-space.

You can also import all the styles by adding import `'antd/dist/antd.css';` to App.js


## Proposed abstraction

In order for smoother development down the road, it may be advantageous to abstract some of the particulars of the custom styling away. For example...

`import Button from 'antd/lib/button';`

`export default class HHButton extends React.Component {`

    `... particulars `

    `render() {`
        `return <Button prefixCls={'hh-btn'} ...etc >Primary</Button>`
    `}`

`}`

However, this is most practical for development of additional/missing/veryCustom components, composed of smaller provided pieces.

## Work To Do

Using this library wont be without some additional work, in documentation, as well as possible component refactoring (larger more intricate components).

### Package Management
This modified library will need to be in its own npm package so that we can easily import it into our projects

### Work on Components
- In testing out more complex components (the provided Carousel component), it was discovered that simply changing the prefix className, and providing custom styles was not enough to get the expected result. This was due to the existence of elements that still possessed the `ant-` prefix that were ignored by the prop, thus they didn't get styled. Or, the provided classname was applied following the default classname prefix (which can easily be ignored by not importing the default stylesheets). Likely we will want to modify components like this to have full coverage of applied styles. 

  - Alternatively, we could just write overriding styles and take into account the remaining prefixes, and abstract the given component away.

- We may (at some point) need to modify existing components in order to meet cases not provided for. Though this can probably wait until the need arises, but this is another justification for why we want our own fork.

- In our fork, we should consider removing any unneeded or undesired dependencies/components. These could be dependencies that add extra bloat to the package, but are not necessary to accomplish the goal of component elements/kit. Or (and this will need testing and usage) in cases where any components are lacking in stability or usefulness.

### Importing Components

I noted that using the import statement...

`import { Button } from 'antd';`

...results in importing all components. 

This can apparently be avoided by using [babel-plugin-import](https://github.com/ant-design/babel-plugin-import)
which we can use to convert the above statement to `import { Button } from 'antd/lib/button';`
 
- We will either need to use this package, provided it will allow us to explicitly import multiple components at a time; or, we should alter our fork to properly export the components suited to our expectations.


### Style API
Though the prefixed classname can be overridden, the Ant Design documentation does not provide a CSS API, detailing the applied classNames or what component props are tied to applying modifiers therein. We can either leave it up to the developer to pour over the source-code and the provided docs; or, we can document them additionally, which will take time to review the components.

