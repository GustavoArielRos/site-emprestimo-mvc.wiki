# appsettings.json

* eu vou fazer uma nova tabela que armazena também o login do usuário

# Controllers

## LoginController.cs

![image](https://github.com/user-attachments/assets/9ed362c7-2a10-49bd-b9db-b4544afeda42)

![image](https://github.com/user-attachments/assets/5b989b12-1c97-430e-8c15-d2d6bfadc123)


# Views

## Login

### Registrar.cshtml

![image](https://github.com/user-attachments/assets/10a6ae7f-ec52-49f2-b0e8-87324dc8637f)

![image](https://github.com/user-attachments/assets/ca0da615-35d4-41e2-85c6-fc072c4dda18)

![image](https://github.com/user-attachments/assets/cf09dd6f-27e2-42ee-a630-c6b1eacf8e2b)

### Index.cshtml

![image](https://github.com/user-attachments/assets/5ae9b9ff-e8f1-45d0-8731-4b897aba0669)


# Models



## UsuarioModel

* senhas serão salvas no banco criptografadas
* senhahash --> senha criptografada
* senhaSalt --> é a chave na qual a senha foi criptografada
* a senha pode ser a mesma de dois usuários porém a chave de cada um é diferente

![image](https://github.com/user-attachments/assets/2f66bd85-5605-46d2-baa8-e4239ebabaf3)


## ResponseModel

* ele não vai ser uma tabela no sql
* é um modelo responsável por retornar os dados
* um único responseModel pode comportar todos os modelos
* retornando o Modelo, uma Mensagem e um Status

![image](https://github.com/user-attachments/assets/a2445afc-849a-44fd-98fa-337d7770f25e)

# Data

## applicationDbContext

![image](https://github.com/user-attachments/assets/063c6769-4e62-4702-bf79-925e8dd0d5e1)


# Dto

* serve para transferencia de dados

## UsuarioRegisterDto.cs

![image](https://github.com/user-attachments/assets/6b55bc2a-f333-4473-a13b-1c5e5699e015)

# Services

## LoginService

### LoginService.cs

![image](https://github.com/user-attachments/assets/751173a2-d859-446d-8a96-dd36747731e4)

![image](https://github.com/user-attachments/assets/31b93abd-15d4-4d15-8c35-b39a8602367c)

![image](https://github.com/user-attachments/assets/8100bd1e-9c2d-4f27-bd89-1902d86c74d2)


### ILoginInterface.cs

* a interface possui o nome do método o service possui a lógica do método

![image](https://github.com/user-attachments/assets/3c69536a-20ca-47d4-82b3-2de6884005f9)


## SenhaService



### ISenhaInterface

![image](https://github.com/user-attachments/assets/5ac3a231-7c3d-4eb9-8962-145079298f6d)


### SenhaService

![image](https://github.com/user-attachments/assets/9f709bc8-f0ef-48d8-9b15-54ac116be9d3)


# Program.cs

* fazendo a conexão da interface com o serviço

![image](https://github.com/user-attachments/assets/fa8b5ab9-5546-480a-b062-80fd56c1611f)


