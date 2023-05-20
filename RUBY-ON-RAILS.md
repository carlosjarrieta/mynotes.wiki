**Variables (ENV) to Rails Credentials**

`EDITOR='code --wait' bin/rails credentials:edit`

# Cómo podemos tener un objeto disponible en todas las partes del proyecto rails
Esto es muy útil cuando queremos por ejemplo pasar el **current_user** o cualquier dato dentro de un módulo, class o un worker de sidekiq:

Se crea una clase dentro de app/models llamada **current.rb**. El código es el siguiente:
class Current < ActiveSupport::CurrentAttributes
  attribute :account, :user
end

En éste ejemplo, teemos disponible el objeto account y user. Para asignar su valor inicila serría: **Current.user = current_user**




# Manejo de namespaces y módulos
Para crear folders o namespaces en rails debemos crear la estructura de la siguiente forma: Por ejemplo queremos crear un módulo llamado **Services** 

/app/services/my_api.rb
El módulo se escribiría asi:

module MyApi
  class MyClass
   ...
  end
end

**Note:**
Si el nuevo módulo no carga y arroja el error: **NameError: Uninitialized constant** debemos correr el comando: **bin/spring stop** y en la consola de rails (rails console) iria: 2.6.0 :001 > ActiveSupport::Dependencies.autoload_paths <--|

