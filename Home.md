##Preparación del entorno de trabajo para hacer apps.  
La primera tarea es preparar un entorno de trabajo ideal que nos ayude en el desarrollo de las app para móviles. Algunas de estas herramientas serán totalmente nuevas para tí, pero estas no se van a separar de tu lado en tu vida como programador. Vamos a crear un entorno de trabajo usado por profesionales y empresas alrededor del mundo y que además son gratuitas.

###Instalar en el orden indicado.

* Instalar un servidor [Nodejs](http://nodejs.org/) en tu ordenador.
* Instalar [YO](http://yeoman.io/).
* Instalar [Sublime Text](http://www.sublimetext.com/) versión 3.
* Crear una cuenta en [Github](https://github.com/)
* Instalar el programa github para [mac](https://mac.github.com/), [windows](https://windows.github.com/) o linux dependiendo de tu versión.

###Crear la primera app.

    Prerrequisitos.  
    * Node.js v0.10.x+
    * npm (which comes bundled with Node) v1.4.3+
    * git (no es necesario porqué usaremos el entorno gui)

Desde [este enlace](http://yeoman.io/codelab/setup.html) de la página de yeoman nos muestra un ejemplo del workflow de trabajo que debemos seguir para empezar a programar nuestra app.

```bash
$ node --version && npm --version  
$ git --version  
$ npm install --global yo  
$ yo --version && bower --version && grunt --version 
$ npm install --global generator-angular@0.9.2  
$ mkdir mytodo && cd mytodo  
$ yo angular  
$ grunt serve   
``` 

###Aprender Bootstrap.
Una de las herramientas que usaremos para desarrollar nuestras app será el framework bootstrap V3+, para ello es aconsejable ver varios videotutoriales como por ejemplo [devcode](http://www.youtube.com/watch?v=Qkiw1mZH_sk&list=PLQCgNGUqLK4n0rd3a6Lozw9ys_A-wSuwg)


####Pasos mínimos para instalar una app (usando el generator-angular)
```bash
$ mkdir myapp && cd myapp  (sustituir myapp por el nombre de nuestra app)
$ yo angular  (seleccionar los valores por defecto)
$ grunt serve   
```  