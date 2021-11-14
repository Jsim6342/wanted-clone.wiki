```
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 example         	
      |               └── 📂 demo
      |                    ├── 📂 com  	
      |                    |    ├── 📂 advice 
      |                    |    |    └── 📄 ControllerAdvice.java
      |                    |    ├── 📂 annotation
      |                    |    |    └── 📄 UnAuth.java 
      |                    |    ├── 📂 config
      |                    |    |    ├── 📄 WebConfig.java
      |                    |    |    └── 📄 WebSecurityConfig.java
      |                    |    ├── 📂 exception
      |                    |    |    ├── 📄 BaseException.java
      |                    |    |    └── 📄 BaseResponseStatus.java
      |                    |    ├── 📂 interceptor
      |                    |    |    └── 📄 LoginCheckInterceptor.java
      |                    |    ├── 📂 response
      |                    |    |    └── 📄 BaseResponse.java
      |                    |    └── 📂 secret
      |                    |         └── 📄 Secret.java
      |                    ├── 📂 src
      |                    |    ├── 📂 application # 구현 x
      |                    |    ├── 📂 common # model, Controller, Service, Provider, Dao 포함
      |                    |    ├── 📂 company # model, Controller, Service, Provider, Dao 포함
      |                    |    ├── 📂 employment # model, Controller, Service, Provider, Dao 포함
      |                    |    ├── 📂 profile # model, Controller, Service, Provider, Dao 포함
      |                    |    ├── 📂 resume # model, Controller, Service, Provider, Dao 포함
      |                    |    └── 📂 user # model, Controller, Service, Provider, Dao 포함
      |                    ├── 📂 utils
      |                    |    ├── 📄 AES128.java
      |                    |    ├── 📄 JwtService.java
      |                    |    └── 📄 ValidationRegex.java
      ├                    └── 📄 DemoApplication.java
      └── 📂 resources
           ├── 📄 applicaiton.yml
           ├── 📄 logback-spring.xml
           └── 📄 mysql.yml
 
📄 .gitignore    
📄 build.gradle                                                                          
📄 README.md
```