## Vamos a consumir datos proporcionados por un servidor externo mediante $http

Cualquier aplicación interesante debe consumir datos actualizados dinámicamente desde otros servicios propios o públicos, independientemente del tipo de servidor y BD, estos deben devolver los datos en formato JSON.


### En el siguiente ejemplo usaremos [OpenWeatherMap](http://openweathermap.org/)
```javascript
angular.module('miappApp')
.controller('ElTiempoCtrl', function ($scope, $http) {

    $http.get('http://api.openweathermap.org/data/2.5/find?q=Mislata,es&units=metric&lang=sp')
    .success(function(datosTiempo) {
        $scope.miCiudad= datosTiempo;
    })

  });
```
```html
<div ng-controller="ElTiempoCtrl">
	
    <p>Temperatura: {{miCiudad.list[0].main.temp}}</p>
    <p>Presión: {{miCiudad.list[0].main.pressure}}</p>
    <p>Humedad: {{miCiudad.list[0].main.humidity}}</p>
</div>

```