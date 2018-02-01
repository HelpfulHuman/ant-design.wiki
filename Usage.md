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


