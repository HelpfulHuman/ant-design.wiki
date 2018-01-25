This document's purpose is to describe the proposed usage of the HelpfulHuman Fork of Ant Design. 

Ant Design has tentatively been selected as a supporting-layer for the Helpful UI Kit, as it provides a baseline of standard UI components, ready for use. It should be noted that this library provides its own opinion of component implementation and style. And, while this library provides broad coverage for many common components, there may be a need to forgo those opinions and create a custom solution to accomplish developer goals. This could be either stylistically, functionally, or both.

Luckily this library is relatively flexible in overriding component appearance, as well as behavior as dictated by CSS styling. 

### Usage

When importing a component for usage, its recommended to manually import the specific component. 

`import Button from 'antd/lib/button';`

Note: On Importing: babel-plugin-import


### Styling

Styling can be accomplished in several ways, depending on whether you wish to build upon the existing styles or start from scratch.

Going with our button example...

`import 'antd/lib/button/style/css';`

This will import the specific styles for the button.
