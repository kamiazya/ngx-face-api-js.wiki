# Manual Installation

## 1. Add dependencies

[![NPM](https://nodei.co/npm/ngx-face-api-js.png)](https://nodei.co/npm/ngx-face-api-js/)

### yarn

```bash
yarn add @angular/cdk ngx-face-api-js face-api.js
```

### npm

```bash
npm install -S @angular/cdk ngx-face-api-js face-api.js
```

## 2. Import `NgxFaceApiJsModule` to `AppMpdule`

```typescript
import { NgxFaceApiJsModule } from 'ngx-face-api-js';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
+    NgxFaceApiJsModule.forRoot({
+      modelsUrl: 'path/to/face-api.js/weights',
+    }),
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```

The default value of `modelUrl` is `https://raw.githubusercontent.com/justadudewhohacks/face-api.js/master/weights`.

### What's `modelUrl`?

ngx-face-api-js uses [face-api.js](https://github.com/justadudewhohacks/face-api.js) internally.

modelUrl needs to specify the path to load the learned model for face recognition in the face-api.js specification.

There are two ways to prepare a model.

- Download the following file and host it with your image files in your project. https://github.com/justadudewhohacks/face-api.js/tree/master/weights
- Use a file hosted on `raw.githubusercontent.com`.

It is recommended to specify 'https://raw.githubusercontent.com/justadudewhohacks/face-api.js/master/weights' for modelUrl because the second method is simple.


## 3. Add overlay Styles file

```sass
/* You can add global styles to this file, and also import other style files */

+@import '~@angular/cdk/overlay-prebuilt.css';
```

## 4. Add browser ignore package setting to `package.json`

```json
{
  "name": "app-name",
  "version": "0.0.0",
  ...
+  "browser": {
+    "fs": false,
+    "crypto": false
+  }
}
```