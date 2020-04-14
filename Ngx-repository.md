NgxRepository is an Angular library to make a software DAO layer to access resource over some protocols

## Summary

* [Installation](#installation)
* [How to use](#how-to-use)
    * [Import module](#import-module)


## Installation

For installing the library in your Angular with NPM, just run this command :

```shell script
npm i ngx-repository
```

## How to use

### Import module

The first step is to import the ` NgxRepository` module : 

```typescript
// ...
import {NgxRepositoryModule} from 'ngx-repository';
// ...

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    NgxRepositoryModule
  ],
  bootstrap: [AppComponent]
})
export class AppModule {
}
```