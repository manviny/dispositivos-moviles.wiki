
   

##### Cuando estamos en la carpeta de nuestra app, el comando que se presenta a continuación, nos creará la vista (html), el modelo (js) y el controlador (cambios en  /scripts/app.js) necesarios para crear una nueva página.

```bash
$ yo angular:route mimvc

#/views/mimvc.html
#/scripts/controllers/mimvc.js
```

##### Vamos a pasar datos desde js a html, en este caso será una simple variable, pero tambien podríamos hacer una petición desde js a una base de datos y seguidamente visulaizar los datos en la pantalla con el html, para ello:   

### Ejemplo de como pasar datos de js a html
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


### Otro ejemplo con ng-repeat y datos en formato JSON  

```javascript
angular.module('miappApp')
  .controller('AeropuertosCtrl', function ($scope) {
	$scope.mivar = 'mi primera variable';

	$scope.friends = [
	  {name:'John', age:25, gender:'boy'},
	  {name:'Jessie', age:30, gender:'girl'},
	  {name:'Johanna', age:28, gender:'girl'},
	  {name:'Joy', age:15, gender:'girl'},
	  {name:'Mary', age:28, gender:'girl'},
	  {name:'Peter', age:95, gender:'boy'},
	  {name:'Sebastian', age:50, gender:'boy'},
	  {name:'Erika', age:27, gender:'girl'},
	  {name:'Patrick', age:40, gender:'boy'},
	  {name:'Samantha', age:60, gender:'girl'}
	]

  });
```
```html
<div ng-controller="AeropuertosCtrl">
	<p>esto viene desde javascript: {{mivar}}</p>
	
	<ons-list >
	 
	  <ons-list-item ng-repeat="friend in friends">{{friend.name}}</ons-list-item>

	</ons-list>

</div>

```

_Todo lo que pongamos en el fichero js empezando con la palabra $scope podrá ser accedido desde html poniendo el nombre de la variables que sigue a $scope entre {{}}_