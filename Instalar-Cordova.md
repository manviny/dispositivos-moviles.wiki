###Instalar el generador cordova necesario para usar funcionalidades del teléfono y crear apps
```bash
$ npm install -g cordova
```

##Crear proyecto Cordova 
```bash
$ # Crea proyecto
$ cordova create eltiempo com.tunombre.eltiempo "eltiempo" && cd $_
$ # mocwr todos las carpetas creadas a la raiz del proyecto root ../
$ # Añadir plataforma
$ cordova platform add android
$ # Añadir plugin
$ cordova plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-device-orientation.git
```