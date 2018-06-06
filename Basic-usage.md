### create component
```text
ng g component [directory/]<my-component-name>
```

### use component
1. Used in components
```text
<my-component-selector></my-component-selector>
```
2. Used in routing
```text
// Add in src/app/app-routing.module.ts file
{
  path: 'my-component-path',
  component: 'my-component',
}
```

### Component Description
```text
**.scss    // component style
**.ts      // component data
**.html    // component display structure
**.spec.ts // component test file (This file will be ignored when it is officially released)
```