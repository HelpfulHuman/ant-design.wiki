This document's purpose is to describe the proposed usage of the HelpfulHuman Fork of Ant Design. 

Ant Design has tentatively been selected as a supporting-layer for the Helpful UI Kit, as it provides a baseline of standard UI components, ready for use. It should be noted that this library provides its own opinion of component implementation and style. And, while this library provides broad coverage for many common components, there may be a need to forgo those opinions and create a custom solution to accomplish developer goals. This could be either stylistically, functionally, or both.

Luckily this library is relatively flexible in overriding component appearance, as well as behavior as dictated by CSS styling. 

NOTE: BUILDING BIGGER PIECES FROM SMALL PIECES; abstraction

## Usage

When importing a component for usage, its recommended to manually import the specific component. 

`import Button from 'antd/lib/button';`

NOTE: On Importing: babel-plugin-import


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



NOTE: Need to document CSS API, includes the details of what class modifiers are exposed by props, and what are not

