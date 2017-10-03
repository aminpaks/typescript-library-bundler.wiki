## Angular components' styles
Typescript Library Bundler inlines your Angular components' styles. At this moment it supports `LESS`, `SCSS` and `CSS` styles.  
You also can take advantage of advance `@import` from node modules folder.
You can follow the (webpack) convention of adding a tilde in the beginning of import source to achieve this. For example if in your project you're using a node module package that has some styles and you would like to include them in your library, you simply import them as following example below, and your component will include all these styles on run-time:
```less
@import "~a-node-module-lib/less/button.less";
@import (inline) "~another-module/css/simple.css";
```
