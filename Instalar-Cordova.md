###Instalar el generador cordova necesario para usar funcionalidades del teléfono y crear apps
```bash
$ npm install -g cordova
```

##Crear proyecto Cordova 
```bash
$ # Crea proyecto
$ cordova create eltiempo com.tunombre.eltiempo "eltiempo" && cd $_
$ # mover todos las carpetas creadas a la raiz del proyecto root ../
$ # Añadir plataforma
$ cordova platform add android
```

##Añadir la libreria cordova a nuestra app
```html
...   
 <script src="cordova.js"></script> 
    <script>
        document.addEventListener("deviceready", onDeviceReady, false);
        function onDeviceReady() {  console.log("Cordova is ready"); }
    </script>
</body>
```

## Añadir la librería [ngCordova](http://ngcordova.com/docs/)
Esta nos facilitará el uso de plugins
```bash
$ bower install ngCordova --save
```