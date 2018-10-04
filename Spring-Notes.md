* Model View Controller is a plus

* variety of components to work together

* Standart request/response procedure for web apps

* Custom controllers

![](https://github.com/fatiharaci/springMVC/blob/master/72153b31-862d-4143-a7dd-3d847aec9965.jpeg?raw=true)


### Data Binding
* When a request comes it brings parameters and these are name and data duos
* Eğer bir class'ın constructor'ı yoksa pojo deniyor: plain old java object
* Data binding solves data binding problems caused by pojo classes


### View 
* Good Resolution for diff env
* Render data in pdf excel and JSON


### Project Structure
* Appinitialier is under src/main/java
* Initial entry point for app
* First build IOC container -> root Container
* Second create a application context
* Add webapp directory using File/Project Structure Menu


### Maven 
* Solves dependency problem


=======================================================================
## 0.Web XML
* Old format to config spring
* Still in use


## 1.Annotation
* Replaced from XML to hyrid Annotation
* Easy to read
* ComponentScan is deeply related with 

### EnableWebMvc Annotation

### ComponentScan Annotation


## 2. Java Based Configuration
* Model based architecture 
* Enforces type safety


## 3.SpringBoot Configuration
* Faster approach development
* Convention over Configuration
* Manages dependecy versioning
* Embeded Servlet Containers.


## 3.Spring Java Classes

### DispatcherServlet Class
* Uygulamanın endpointlerinin yönlendirilmesini sağlar
* web.xml dosyası içerisinden yönetilir.
* DispatcherServlet bizi webapplication context (controller view vs)'lere bağlıyor.
* https://docs.spring.io/spring/docs/3.0.0.M4/reference/html/ch15s02.html

### AnnotationConfigWebApplicationContext
* AppConfig.class ya da xml dosyası ile spring config'in okunduğu ve başladığı yer.


# Spring Terms
### Model
### View
### Controller
### Context
### Annotation
### Bean
### Dispatcher
### Servlet
### IOC (Inversion at Control)
* Serves Dependency Injection
### Dependecy
* We need to add dependency using pom.xml
### 
### 
### 
### 
### 
### 
