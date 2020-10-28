# Sentry 
## Developed using Nextjs
### Configuration
Using yarn:

```javascript
yarn add @sentry/react @sentry/tracing
```

### Initialization
You need to import and initialize the Sentry module. So, create a sentry.jsx file in the project root with the following code:
```javascript
import React from "react";
import ReactDOM from "react-dom";
import * as Sentry from "@sentry/react";
import { Integrations } from "@sentry/tracing";
import App from "./App";

Sentry.init({
  dsn: "https://cacca9dabb3a48ae843cc31a268a91b8@o467302.ingest.sentry.io/5493494",
  integrations: [
    new Integrations.BrowserTracing(),
  ],

  // We recommend adjusting this value in production, or using tracesSampler
  // for finer control
  tracesSampleRate: 1.0,
});

ReactDOM.render(<App />, document.getElementById("root"));

// Can also use with React Concurrent Mode
// ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```
