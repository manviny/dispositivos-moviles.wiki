###Instalar el generador cordova necesario para usar funcionalidades del teléfono y crear apps
```bash
$ npm install -g cordova
```

##Create Cordova project
```bash
$ # Create and go to new project
$ cordova create valencia24 com.patrimonio24.valencia24 "Valencia24" && cd $_
$ # Add platform
$ cordova platform add android
$ # Add plugin
$ cordova plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-device-orientation.git
```