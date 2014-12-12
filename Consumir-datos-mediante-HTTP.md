## Vamos a consumir datos proporcionados por un servidor externo mediante $http

Cualquier aplicación interesante debe consumir datos actualizados dinámicamente desde otros servicios propios o públicos, independientemente del tipo de servidor y BD, estos deben devolver los datos en formato JSON.


### En el siguiente ejemplo usaremos [OpenWeatherMap](http://openweathermap.org/)
```javascript
angular.module('miappApp')
.controller('AeropuertosCtrl', function ($scope) {

    $http.get('/someUrl')
    .success(function(misCiudades) {
        $scope.ciudades = misCiudades;
    })

  });
```
```html
<div ng-controller="AeropuertosCtrl">
	<p>esto viene desde javascript: {{mivar}}</p>
	
	<ons-list >
	 
	  <ons-list-item ng-repeat="ciudad in ciudades">{{ciudad.name}}</ons-list-item>

	</ons-list>

</div>

```