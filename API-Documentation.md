## JavaScript API (Imperative)

Most of the Angular Layout functionality is provided via Directives used **declaratively** in template HTML. 
There are two (2) programmatic features, however, that are published for programmatic usages:

* **[MediaObserver](https://github.com/angular/flex-layout/wiki/MediaObserver)**:  
Injectable service used to subscribe to MediaQuery activation changes. You can access
its observable through the `media$` property
```typescript
import {MediaObserver} from '@angular/flex-layout';
constructor(public mediaObserver: MediaObserver) { 
  mediaObserver.asObservable().subscribe(...);
}
```

* **[BREAKPOINT](https://github.com/angular/flex-layout/wiki/BreakPoints)**:  
Injection token used to override or extend the default breakpoints with custom MediaQuery breakpoints.
```typescript
import {BREAKPOINT} from '@angular/flex-layout';
providers: [{provide: BREAKPOINT, useValue: MY_CUSTOM_BREAKPOINTS, multi: true}]
```

## HTML API (Declarative)

The features of Angular Layout are best used declaratively in template HTML. This API has two (2) significant feature sets:

* **[Static API](https://github.com/angular/flex-layout/wiki/Declarative-API-Overview)**: Summary of static API 
features.
* **[Responsive API](https://github.com/angular/flex-layout/wiki/Responsive-API)**: Introducing Responsive API and 
BreakPoints details.

As each directive (aka API) within the library has its own constraints and options, 
the links below should be used to navigate to the specific documentation pages for each directive


### Containers

This API set applies CSS stylings for DOM **container elements** with 1 or more nested children:

* [**fxLayout**](https://github.com/angular/flex-layout/wiki/fxLayout-API): 
Defines the flow order of child items within a flexbox container
```html
<div fxLayout="row" fxLayout.xs="column"></div>
```
* **[fxLayoutGap](https://github.com/angular/flex-layout/wiki/fxLayoutGap-API)**:
Defines if child items within a flexbox container should have a gap
```html
<div fxLayoutGap="10px"></div>
```
* **[fxLayoutAlign](https://github.com/angular/flex-layout/wiki/fxLayoutAlign-API)**:
Defines how flexbox items are aligned according to both the main-axis and the cross-axis, within a flexbox container
```html
<div fxLayoutAlign="start stretch"></div>
```
* **[gdAlignColumns](https://github.com/angular/flex-layout/wiki/gdAlignColumns-API)**:
Aligns the items column-wise
```html
<div gdAlignColumns="start stretch"></div>
```
* **[gdAlignRows](https://github.com/angular/flex-layout/wiki/gdAlignRows-API)**:
Aligns the items row-wise
```html
<div gdAlignRows="start stretch"></div>
```
* **[gdAreas](https://github.com/angular/flex-layout/wiki/gdAreas-API)**:
Describes the areas the grid contains
```html
<div gdAreas="area1 | area2 | area3"></div>
```
* **[gdAuto](https://github.com/angular/flex-layout/wiki/gdAuto-API)**:
Controls the auto placement for the grid
```html
<div gdAuto="row dense"></div>
```
* **[gdColumns](https://github.com/angular/flex-layout/wiki/gdColumns-API)**:
Defines the line names and track sizing functions of the grid columns
```html
<div gdColumns="60px 60px"></div>
```
* **[gdRows](https://github.com/angular/flex-layout/wiki/gdRows-API)**:
Defines the line names and track sizing functions of the grid rows
```html
<div gdRows="60px 60px"></div>
```
* **[gdGap](https://github.com/angular/flex-layout/wiki/gdGap-API)**:
Defines the gap between grid items
```html
<div gdGap="60px 60px"></div>
```

### Child Elements within Containers

This API set applies CSS stylings for a DOM element nested within a DOM container:

* **[fxFlex](https://github.com/angular/flex-layout/wiki/fxFlex-API)**: 
This markup specifies the resizing of its host element within a flexbox container flow
```html
<div fxFlex="1 2 calc(15em + 20px)"></div>
```
* **[fxFlexOrder](https://github.com/angular/flex-layout/wiki/fxFlexOrder-API)**: 
Defines the order of a flexbox item
```html
<div fxFlexOrder="2"></div>
```
* **[fxFlexOffset](https://github.com/angular/flex-layout/wiki/fxFlexOffset-API)**: 
Offset a flexbox item in its parent container flow layout
```html
<div fxFlexOffset="20px"></div>
```
* **[fxFlexAlign](https://github.com/angular/flex-layout/wiki/fxFlexAlign-API)**: 
Works like fxLayoutAlign, but applies only to a single flexbox item, instead of all of them
```html
<div fxFlexAlign="center"></div>
```
* **[fxFlexFill](https://github.com/angular/flex-layout/wiki/fxFlexFill-API)**:  
Maximizes width and height of element in a layout container
```html
<div fxFlexFill></div>
```
* **[gdArea](https://github.com/angular/flex-layout/wiki/gdArea-API)**:
Marks the element as a CSS Grid area
```html
<div gdArea="area1"></div>
```
* **[gdColumn](https://github.com/angular/flex-layout/wiki/gdColumn-API)**:
Specifies a grid item's size and location within the grid column
```html
<div gdColumn="1 / span 2"></div>
```
* **[gdRow](https://github.com/angular/flex-layout/wiki/gdRow-API)**:
Specifies a grid item's size and location within the grid row
```html
<div gdRow="1 / span 2"></div>
```
* **[gdGridAlign](https://github.com/angular/flex-layout/wiki/gdRow-API)**:
Aligns a grid item within its container element
```html
<div gdGridAlign="start stretch"></div>
```


### Special Responsive Features

While the following APIs also add or remove DOM element inline styles, they are NOT FlexBox CSS specific. 

Instead these are **Responsive** APIs used to adjust specific, non-flexbox styles when a specific mediaQuery has 
activated:

* **[fxShow](https://github.com/angular/flex-layout/wiki/fxShow-API)**:
This markup specifies if its host element should be displayed (or not)
```html
<div fxShow [fxShow.xs]="isVisibleOnMobile()"></div>
```
* **[fxHide](https://github.com/angular/flex-layout/wiki/fxHide-API)**: 
This markup specifies if its host element should NOT be displayed
```html
<div fxHide [fxHide.gt-sm]="isVisibleOnDesktop()"></div>
```
* **[ngClass](https://github.com/angular/flex-layout/wiki/ngClass-API)** :
Enhances the **ngClass** directives with class changes based on mediaQuery activations
```html
<div [ngClass.sm]="{'fxClass-sm': hasStyle}"></div>
``` 
* **[ngStyle](https://github.com/angular/flex-layout/wiki/ngStyle-API)**: 
Enhances the **ngStyle** directive with style updates based on mediaQuery activations
```html
<div [ngStyle.xs]="{'font-size.px': 10, color: 'blue'}"></div>
```


