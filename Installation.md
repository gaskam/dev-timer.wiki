There are two ways to install the package.
You can easely install it using the command below :

> ⚠️ This library is not yet compatible with imports with script tag.

### npm

( Recomended ) The easy way 😎
```
npm i dev-timer
```

NodeJS usage
```js
const { Timer } = require("dev-timer");
```

### ESM

Dev Timer can be imported as ES modules for browsers that support it. The specifics differ depending on the CDN, but here's a pattern for including the ES module where supported, and falling back to a UMD version for older browsers.

HTML5
```html
<script type="module" src="index.js"></script>
```

JS ( index.js )
```js
import { Timer } from "https://unpkg.com/dev-timer@0.2.10/ES/Timer.js"
```