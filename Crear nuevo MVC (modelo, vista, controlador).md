
   

##### Cuando estamos en la carpeta de nuestra app, el comando que se presenta a continuación, nos creará la vista (html), el modelo (js) y el controlador (cambios en  /scripts/app.js) necesarios para crear una nueva página.

```bash
$ yo angular:route mimvc

#/views/mimvc.html
#/scripts/controllers/mimvc.js
```

##### Vamos a pasar datos desde js a html, en este caso será una simple variable, pero tambien podríamos hacer una petición desde js a una base de datos y seguidamente visulaizar los datos en la pantalla con el html, para ello:   

**/scripts/controllers/mimvc.js**
```javascript

angular.module('miappApp')
  .controller('MimvcCtrl', function ($scope) {
  	$scope.mivar = 'mi primera variable'
  });
```
**/views/mimvc.html**
```html

<div ng-controller="MimvcCtrl">
	<p>esto viene desde javascript: {{mivar}}</p>
</div>
```

_Todo lo que pongamos en el fichero js empezando con la palabra $scope podrá ser accedido desde html poniendo el nombre de la variables que sigue a $scope entre {{}}_