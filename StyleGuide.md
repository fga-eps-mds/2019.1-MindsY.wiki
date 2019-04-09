|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|08/04/2019|1.0.0|Documento inicial|Filipe Dias|

## Python Style

Use:
```Python
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
```

Não use **camelCase**
```Python
class Person(models.Model):
    FirstName = models.CharField(max_length=20)
    Last_Name = models.CharField(max_length=40)
```

```Python
# Alinhado com o delimitador de abertura.
foo = long_function_name (var_one, var_two,
                          var_three, var_four)

# Adicione 4 espaços (um nível extra de recuo) para distinguir os argumentos do restante.
def long_function_name (
         var_one, var_two, var_three,
         var_four):
     print (var_one)

# Recuos suspensos devem adicionar um nível.
foo = long_function_name (
     var_one, var_two,
     var_three, var_four)
```

* Para docStrings use:

```Python
def foo():
    """
    This is the docString.
    """
    ...
```

* Classes inseridas dentro de outras devem ser separadas com uma linha da sua classe mãe:

```Python
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)

    class Student:
        address = input('Your address here: ')
```

