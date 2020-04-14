NgxRepository is an Angular library to make a software DAO layer to access resource over some protocols

## Summary

* [Installation](#installation)
* [How to use](#how-to-use)


## Installation

For installing the library in your Angular with NPM, just run this command :

```shell script
npm i ngx-repository
```

## How to use

The first step is to import the ```typescript NgxRepository ``` module : 

```typescript
import {NgxRepositoryModule} from 'ngx-repository';

@NgModule({
  declarations: [
    AppComponent,
    LibrariesComponent,
    LibraryComponent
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