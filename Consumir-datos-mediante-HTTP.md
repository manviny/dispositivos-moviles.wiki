## Vamos a consumir datos proporcionados por un servidor externo mediante $http

Cualquier aplicación interesante debe consumir datos actualizados dinámicamente desde otros servicios propios o públicos, independientemente del tipo de servidor y BD, estos deben devolver los datos en formato JSON.

$http.get('/someUrl')
.success(function(data) {

}).