[MONACA](https://monaca.io/)
===========================
### Prepara entorno para usar angularjs  
**Borrar index.html y pegar este código**
```html
<!DOCTYPE HTML>
<html ng-app="myApp">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
    <script src="components/loader.js"></script>
    <link rel="stylesheet" href="components/loader.css">
    <link rel="stylesheet" href="css/style.css">
    
    <script src="js/app.js"></script>
    <script src="js/services.js"></script>
    <script src="js/controllers.js"></script>
    <script src="js/directives.js"></script>
    <script src="js/filters.js"></script>
    
    <script>
        
    </script>
</head>
<body>
    <ons-tabbar var="tabbar">
        <ons-tabbar-item
            icon="home"
            label="Home"
            page="navigator.html"
            active="true"></ons-tabbar-item>
        <ons-tabbar-item
            icon="comment"
            label="Comments"
            page="page2.html"></ons-tabbar-item>
        <ons-tabbar-item
            icon="gear"
            label="Settings"
            page="page3.html"></ons-tabbar-item>
    </ons-tabbar>

</body>
</html>
```
**Crear carpeta js y añadir dentro fichero app.js**  
--www  
----css  
----js  
```js
var app = angular.module('myApp', ['onsen']);
```
** El siguiente paso no es necesario pero sí interesante si nuestras aplicación es compleja. Crear los siguientes ficheros en la carpeta js e importarlos en el index después de app.js 
```html
    <script src="js/services.js"></script>
    <script src="js/controllers.js"></script>
    <script src="js/directives.js"></script>
    <script src="js/filters.js"></script>
```
### Crear portada con imagen de fondo.  
Añadir carpeta img y subir fondo que usaremos como fondo
--www  
----css  
----js  
----img  
En style.css pegamos lo siguiente:
```css
#home {
  background: url(../img/clouds.jpg) no-repeat center center fixed; 
  -webkit-background-size: cover;
  -moz-background-size: cover;
  -o-background-size: cover;
  background-size: cover;
  color: #fff;
  height:100%;
}
#intro {
  padding: 80px 40px 40px;
}
.title {
  float: left;
  color: #fff;
  font-size: 2.5em;
  line-height: 0.9em;
  text-shadow: 0.05em 0.05em 0.14em black;
}
.sub {
  line-height: 1.2em;
  text-shadow: 0.1em 0.1em 0.2em black;
}
.clearfix{
  clear: both;
}
```
y en nuestro .html de la portada, esto:  
```html
<ons-page>
 
  <div  id="home">
    <div id="intro">
        <h1 class="title">El Tiempo</h1>
        <p class="sub clearfix">... allá donde estés</p>
    </div>
  </div>

</ons-page>
```


```js
### Conectar datos entre javascript y html y viceversa  
    $scope
###Comunicar con una api de terceros mediante $http ( en este caso openweather)
    $http
###Extraer los datos requeridos desde un objeto JSON
[editor online](http://jsoneditoronline.org/)  
[json](http://www.json.org/)  

###Acceder al GPS de nuestro terminal móvil
###Presentar un mapa en nuestra app
añadir:  
* leaflet.css  
* leaflet.js  
* angular-leaflet-directive.min.js  
* 'leaflet-directive' al módulo  
crear la vista el controlador y corregir css para que el mapa ocupe el 100% de la pantalla

###Poner un marcador en un mapa
###Empaquetar la app para instalarla en un móvil
