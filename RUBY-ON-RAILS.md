# Manejo de namespaces y módulos
Para crear folders o namespaces en rails debemos crear la estructura de la siguiente forma: Por ejemplo queremos crear un módulo llamado **Services** 

/app/services
El módulo se escribiría asi:
**module Services**
  **class MyClass**
  **end**
**end**

**Note:**
Si el nuevo módulo no carga y arroja el error: **NameError: Uninitialized constant** debemos correr el comando: **bin/spring stop** 

