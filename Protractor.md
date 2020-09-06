Protractor es un framework para realizar pruebas E2E especialmente diseñado para aplicaciones Angular y AngularJS. Este funciona gracias a un servidor Selenium para realizar las pruebas. Esta parte del taller se desarrollará realizando pruebas contra el tutorial de Angular que se encuentra acá utilizando Angular CLI para integrar las pruebas.
# Instalación
1. Descargue el código fuente del proyecto "tour-of-heroes-cli".<br>
<img src="https://user-images.githubusercontent.com/64454984/91646717-d3fde280-ea17-11ea-8f8d-b3d3da6aaea6.png" width="70%" heigth="30%"><br><br>
2. Instalar la aplicación por medio del comando "npm install".
<img src="https://user-images.githubusercontent.com/64454984/91646728-e9730c80-ea17-11ea-9955-3fee5d346929.png" width="70%" heigth="30%"><br><br>

# Ejecución de las pruebas
1. Instalar el paquete npm de Angular CLI con el comando "npm install -g @angular/cli".<br>
<img src="https://user-images.githubusercontent.com/64454984/91646733-f0018400-ea17-11ea-97f4-9e5a0f5278eb.png" width="70%" heigth="30%"><br><br>
2. Por medio del comando "ng e2e", se despliega la aplicación y se corre las pruebas e2e definidas con protactor.<br>
<img src="https://user-images.githubusercontent.com/64454984/91646739-f98aec00-ea17-11ea-8324-71c672250b94.png" width="70%" heigth="30%"><br><br>
3. El código completo lo puede encontrar en este línk.

### Pruebas "Buscar héroes"
Navegar a un héroe desde el dashboard, navegar a un héroe desde la lista de héroes y navegar a un héroe desde la búsqueda
* Adicionar el siguiente código en el archivo "app.e2e-spec.ts" ubicado en la carpeta "tour-of-heroes-cli-master\e2e\src".<br>
<img src="https://user-images.githubusercontent.com/64454984/91646749-0f98ac80-ea18-11ea-8ec7-de04282a8f1b.png" width="70%" heigth="30%"><br><br>

### Editar, eliminar un héroe
Prueba de las funcionalidades de búscar, actualizar y eliminar.
Adicioar el siguiente código en el archivo "app.e2e-spec.ts" ubicado en la carpeta "tour-of-heroes-cli-master\e2e\src".<br>
<img src="https://user-images.githubusercontent.com/64454984/91646755-16bfba80-ea18-11ea-8c4a-bc8c2df8a69f.png" width="70%" heigth="30%"><br><br>

### Resultado de la prueba
A continuación se visualiza como debe ser el restulado de las pruebas".<br>
<img src="https://user-images.githubusercontent.com/64454984/91646760-23441300-ea18-11ea-8591-9a6f9feb0f30.png" width="70%" heigth="30%"><br><br>

### Headless testing en Protractor
A continuación se visualiza el resultado de la prueba de manera _Headless_
<img src="https://user-images.githubusercontent.com/64454984/91646760-23441300-ea18-11ea-8591-9a6f9feb0f30.png" width="70%" heigth="30%"><br><br>


