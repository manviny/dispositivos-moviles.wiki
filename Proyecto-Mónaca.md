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
