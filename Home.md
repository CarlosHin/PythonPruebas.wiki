# Requisitos
## Indice
### 1.Introducción
#### 1.1 Propósito
#### 1.2 Ámbito del sistema
#### 1.3 Glosario
#### 1.4 Referencias
#### 1.5 Estructura del documento
### 2.Descripción general
#### 2.1. Entorno del sistema
#### 2.2 Características de los usuarios
#### 2.3 Requisitos de los usuarios
##### 2.3.1 Gestión de los usuarios
###### 2.3.1.1 Caso de uso: Darse de alta
###### 2.3.1.2 Caso de uso: Darse de baja
###### 2.3.1.3 Caso de uso: Iniciar sesión
###### 2.3.1.4 Caso de uso: Modificar datos
###### 2.3.1.5 Caso de uso: Visualizar tutorial
##### 2.3.2 Gestión de contactos
###### 2.3.2.1 Caso de uso: Añadir contacto
###### 2.3.2.2 Caso de uso: Eliminar contacto
###### 2.3.2.3 Caso de uso: Bloquear contacto
###### 2.3.2.4 Caso de uso: Editar alias de un contacto
#### 2.3.3 Gestión de chats
###### 2.3.3.1 Caso de uso: Seleccionar chat
###### 2.3.3.2 Caso de uso: Crear chat
###### 2.3.3.3 Caso de uso: Salirse del chat
###### 2.3.3.4 Caso de uso: Eliminar chat(creado por ti)
###### 2.3.3.5 Caso de uso: Añadir a usuario a un chat(creado por ti)
##### 2.3.4 Chat
###### 2.3.4.1 Caso de uso: Visualizar mensajes
###### 2.3.4.2 Caso de uso: Mandar mensaje
#### 2.4 Características de los administradores
#### 2.5 Requisitos de los administradores
##### 2.5.1 Gestión de la aplicación
###### 2.5.1.1 Caso de uso: Eliminar mensajes
###### 2.5.1.2 Caso de uso: Eliminar chat
###### 2.5.1.3 Caso de uso: Eliminar usuario
###### 2.5.1.4 Caso de uso: Crear administrador
###### 2.5.1.5 Caso de uso: Visualizar incidencias
###### 2.5.1.6 Caso de uso: Visualizar usuarios bloqueados
#### 2.6 Restricciones
##### 2.6.1 Sistema de almacenamiento
#### 2.7 Evolución del sistema
##### 2.7.1 Mejoras
##### 2.7.2 Otras plataformas




# 1. Introducción
## 1.1 Propósito
El propósito de este documento es el de presentar una descripción general (no detallada) de una plataforma de chat. Se describirá el objetivo y características del sistema, sus interfaces, sus funcionalidades, así como las restricciones bajo las que deberá operar.

El documento está dirigido a Javier Esparza el encargado de prácticas de la asignatura de Ingeniería del Software del título de Grado en Ingeniería en Informática, impartido en la Escuela Politécnica Superior de Alcoy de la Universidad
Politécnica de Valencia.

Este documento servirá como guión para diseñar, implementar y testear un sistema de chat y se pretende que el alumno adquiera destrezas en el desarrollo de software de calidad utilizando para ello técnicas y herramientas pertenecientes a la Ingeniería del Software.
## 1.2 Ámbito del sistema(Falta)
El sistema que se describe es un sistema de chat que denominaremos Sushi Chat a partir de aquí.
## 1.3 Glosario
Open Source: Codigo abierto, referente al software

SGBD: Sistema Gestor de Base de Datos
## 1.4 Referencias
MYSQL: Sistema gestor de bases de datos open source. https://www.mysql.com/

Apache: Servidor open source multiplataforma. https://www.apache.org/

JSON(JavaScript Object Notation): Formato para transmitir información basado en objetos javascript. https://www.json.org/

Debian: Sistema operativo open source basado en Linux. https://www.debian.org/index.es.html

## 1.5 Estructura del documento
En el resto del documento se proporciona una visión global del sistema, incluyendo su entorno/contexto, características de sus usuarios, una arquitectura preliminar, los requisitos de usuario (no de sistema), restricciones o requisitos no funcionales y finalmente ciertas recomendaciones que deberán ser tenidas en cuenta para soportar una fácil evolución del sistema.

# 2.Descripción general
## 2.1. Entorno del sistema(FALTA)
## 2.2 Características de los usuarios(FALTA)
## 2.3 Requisitos de los usuarios
### 2.3.1 Gestión de los usuarios
#### 2.3.1.1 Caso de uso: Darse de alta
##### Descripción:
El futuro usuario rellenará un formulario con una serie de campos tales como: nombre de usuario, contraseña y descripción. Posteriormente se enviará el formulario y este usuario ya podrá entrar al chat.

##### Pre-condiciones:
Ordenador con acceso a internet y un navegador web.

##### Escenario principal:

1. El futuro usuario busca en internet el chat.
2. Al mostrar la página principal, seleccionará el botón “nuevo usuario”.
3. Se muestra en pantalla el formulario en el que se rellenaran los datos del nuevo usuario (los campos marcados con un asterisco “\*” serán obligatorios).
4. Una vez completado el formulario se envía para su validación y almacenamiento.
5. El usuario ya estará dado de alta y podrá iniciar sesion en el chat.

##### Extensiones:
5.a.: En caso de que alguno de los campos marcados como obligatorios no se haya cumplimentado correctamente, se mostrará una notificación y la operación no se llevará a cabo. Se permitirá al futuro usuario corregir el formulario.
5.b: En caso de que el valor en el campo “nombre de usuario” ya exista en la base de datos, se mostrará una notificación y la operación no se llevará a cabo. Se permitirá al futuro usuario corregir el formulario.

#### 2.3.1.2 Caso de uso: Darse de baja
#### 2.3.1.3 Caso de uso: Iniciar sesión
#### 2.3.1.4 Caso de uso: Modificar datos
#### 2.3.1.5 Caso de uso: Visualizar tutorial
### 2.3.2 Gestión de contactos
#### 2.3.2.1 Caso de uso: Añadir contacto
#### 2.3.2.2 Caso de uso: Eliminar contacto
#### 2.3.2.3 Caso de uso: Bloquear contacto
#### 2.3.2.4 Caso de uso: Editar alias de un contacto
## 2.3.3 Gestión de chats
#### 2.3.3.1 Caso de uso: Seleccionar chat
#### 2.3.3.2 Caso de uso: Crear chat
#### 2.3.3.3 Caso de uso: Salirse del chat
#### 2.3.3.4 Caso de uso: Eliminar chat(creado por ti)
#### 2.3.3.5 Caso de uso: Añadir a usuario a un chat(creado por ti)
### 2.3.4 Chat
#### 2.3.4.1 Caso de uso: Visualizar mensajes
#### 2.3.4.2 Caso de uso: Mandar mensaje
## 2.4 Características de los administradores
## 2.5 Requisitos de los administradores
### 2.5.1 Gestión de la aplicación
#### 2.5.1.1 Caso de uso: Eliminar mensajes
#### 2.5.1.2 Caso de uso: Eliminar chat
#### 2.5.1.3 Caso de uso: Eliminar usuario
#### 2.5.1.4 Caso de uso: Crear administrador
#### 2.5.1.5 Caso de uso: Visualizar incidencias
#### 2.5.1.6 Caso de uso: Visualizar usuarios bloqueados
## 2.6 Restricciones
### 2.6.1 Sistema de almacenamiento
## 2.7 Evolución del sistema# Requisitos
### 2.7.1 Mejoras
### 2.7.2 Otras plataformas
