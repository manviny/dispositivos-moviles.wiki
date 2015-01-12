[MONACA](https://monaca.io/)
===========================
### 1.- Prepara entorno para usar angularjs  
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
    
     <script> angular.module('myApp', ['onsen']);</script>
     
     <script src="js/app.js"></script>
     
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

### 2.- Crear portada con imagen de fondo.  
Añadir carpeta img y subir fondo que usaremos como fondo
--www  
----css  
----js  
----img  
En style.css que encontramos dentro de la carpeta CSS pegamos lo siguiente:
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
y en nuestro page1.html, esto:( renombrar la pagina page1.html por portada.html y tambien cambiar el nombre dentro del fichero en navigator.html para que apunte a la página renombrada portada.html  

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



### 3.- Conectar datos entre javascript y html. 
Para ver un ejemplo de como comunicar nuestro código **javascript con html**, vamos a crear una pantalla que nos indicará la temperatura de un municipio.  
Aprovechamos la página denominada page2.html y la renombremos por **eltiempo.html**, en el index.html debemos cambiar tambien el nombre para que apunte a esta nueva página.    
*eltiempo.html*    

```html
<ons-page class="center">

    <ons-toolbar>
        <div class="center">El Tiempo</div>
    </ons-toolbar>

</ons-page>
```  

En este paso vamos a pasar datos a desde javascript a html, para ello seguimos dos pasos:  
1.- crear un controlador con nuestro código javascript  
Para crear una variable, añadimos este código
*app.js*     

```js
   /**
     * El Tiempo Ctrl
     */ 
    app.controller('ElTiempoCtrl', function($scope, $http) {  
        $scope.mitemperatura ="Temperatura en Valencia: 25 ºC"
    });
```  
2.- presentar los datos en el HTML
*eltiempo.html*
```html
<ons-page class="center"  ng-controller="ElTiempoCtrl">

    <ons-toolbar>
        <div class="center">El Tiempo</div>
    </ons-toolbar>

    <p>Temperatura y ciudad =>  {{mitemperatura}}</p>
       
</ons-page>
````
En el paso 1 hemos creado una variable, esta debe estar precedida por el conector **$scope** para hacerla accesible en nuestro código html. En el segundo paso accedemos al valor de la variable mediante {{mivariable}}.   

| javascript           	| HTML          	|
|----------------------	|---------------	|
| $scope.mitemperatura 	| {{mitemperatura}} 	|   


**Muy importante** prestar especial atención en los dos ficheros a la palabra **ElTiempoCtrl**, pues és la que hace de conector entre ambos. 

###4.- Comunicar con una api de terceros mediante $http 

Para que nuestra app sea dinámica debemos consumir datos de fuentes externa en este caso lo haremos desde el servicio openweather que nos devuelve datos del tiempo de una o varias localidades en formato JSON.  

En nuestro caso vamos a pedirle datos de Valencia, para ello debemos hacer la siguiente llamada, *http://api.openweathermap.org/data/2.5/weather?q=Valencia,uk&units=metric&lang=sp*. Si pusieramos esta linea en la url de nuestro navegador, veremos que nos devuelve datos en formato json
```json
{"coord":{"lon":-2.78,"lat":53.44},"sys":{"message":0.0748,"country":"United Kingdom","sunrise":1421050866,"sunset":1421079478},"weather":[{"id":500,"main":"Rain","description":"lluvia ligera","icon":"10n"}],"base":"cmc stations","main":{"temp":9.831,"temp_min":9.831,"temp_max":9.831,"pressure":1009.64,"sea_level":1014.88,"grnd_level":1009.64,"humidity":82},"wind":{"speed":13.06,"deg":238.002},"clouds":{"all":88},"rain":{"3h":1},"dt":1421043078,"id":2639928,"name":"Prescot","cod":200}
``` 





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