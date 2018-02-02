## Work To Do

Using this library wont be without some additional work, in documentation, as well as possible component refactoring (larger more intricate components).

### Package Management
This modified library will need to be in its own npm package so that we can easily import it into our projects

### [Build Missing Components](https://github.com/HelpfulHuman/ant-design/wiki/Missing-Components)

### Work on Components*
- In testing out more complex components (the provided Carousel component), it was discovered that simply changing the prefix className, and providing custom styles was not enough to get the expected result. This was due to the existence of elements that still possessed the `ant-` prefix that were ignored by the prop, thus they didn't get styled. Or, the provided classname was applied following the default classname prefix (which can easily be ignored by not importing the default stylesheets). Likely we will want to modify components like this to have full coverage of applied styles. 

  - Alternatively, we could just write overriding styles and take into account the remaining prefixes, and abstract the given component away.

- We may (at some point) need to modify existing components in order to meet cases not provided for. Though this can probably wait until the need arises, but this is another justification for why we want our own fork.

- In our fork, we should consider removing any unneeded or undesired dependencies/components. These could be dependencies that add extra bloat to the package, but are not necessary to accomplish the goal of component elements/kit. Or (and this will need testing and usage) in cases where any components are lacking in stability or usefulness.

### Importing Components

I noted that using the import statement...

`import { Button } from 'antd';`

...results in importing all components. 

This can apparently be avoided by using [babel-plugin-import](https://github.com/ant-design/babel-plugin-import)
which we can use to convert the above statement to `import Button from 'antd/lib/button';`
 
- We will either need to use this package, provided it will allow us to explicitly import multiple components at a time; or, we should alter our fork to properly export the components suited to our expectations.


### Style API
Though the prefixed classname can be overridden, the Ant Design documentation does not provide a CSS API, detailing the applied classNames or what component props are tied to applying modifiers therein. We can either leave it up to the developer to pour over the source-code and the provided docs; or, we can document them additionally, which will take time to review the components.