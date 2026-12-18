# À propos d'ngx-ode-libs
    
* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Edifice
* Financeur(s) : Edifice
* Développeur(s) : Edifice
* Description : framework frontend Angular Edifice, utilisé principalement pour la console d'administration d'entcore.

# NgxOdeLibs

Angular mono-repository for Edifice Angular libraries.

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 8.3.20 and has since been migrated to Angular 14 (`@angular/core` and `@angular/cli` 14.1.1).

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Production is the default configuration of the libraries (`ng build <lib_name>`, or `npm run build-ngx-ode-core|build-ngx-ode-sijil|build-ngx-ode-ui`).

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).

## Deploying

There is no application to serve (`angular.json` only declares libraries), so `ng serve` does not work. To build and deploy your modifications to your final app, please execute the following commands from ngx-ode-libs folder:
- ng build <lib_name>
- cp -r dist/<lib_name> <app_node_modules_path>/<lib_name>

Example:
- ng build ngx-ode-ui
- cp -r dist/ngx-ode-ui ../entcore/admin/src/main/ts/node_modules
