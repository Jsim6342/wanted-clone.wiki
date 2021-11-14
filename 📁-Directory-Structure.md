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
      |                    ├── 📂 src  # 각 디렉토리에 model, Controller, Service, Provider, Dao 포함
      |                    |    ├── 📂 application  # 구현 x
      |                    |    ├── 📂 common 
      |                    |    ├── 📂 company 
      |                    |    ├── 📂 employment 
      |                    |    ├── 📂 profile 
      |                    |    ├── 📂 resume 
      |                    |    └── 📂 user 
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