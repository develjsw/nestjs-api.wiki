
~~~
[ @nestjs/config ]  
 설정 정보를 분리하여 관리할 수 있도록 도와주는 패키지로  
 하드 코딩하지 않고 구성 정보를 환경 변수(.env파일)에서 load하여 사용할 수 있음  

 ex) 
  /src/config/configuration.local, 
  /src/config/configuration.development, 
  /src/config/configuration.production
~~~


~~~
[ @nestjs/cli ]
 어플리케이션 개발 할 때 필요한 도구 제공 패키지로 nest g [] [] 명령어와 같이 사용하여 프로젝트, 모듈, 컨트롤러, 서비스 구성 요소 등 생성 가능
 
 ex)
  nest new [프로젝트명]
  nest generate(=g) schematic [모듈/컨트롤러/서비스 명]
  nest generate(=g) module(=mo) [모듈명] && nest generate(=g) controller(=co) [컨트롤러명] && nest generate service [서비스명]
  nest generate(=g) module(=mo) [모듈명]
  nest generate(=g) controller(=co) [컨트롤러명]
  nest generate(=g) service [서비스명]
~~~


~~~
[ class-validator ]
 클래스 유효성 검사기로 DTO에서 주로 사용하며 ValidatePipe와 함께 사용됨
~~~


~~~
[ @nestjs/mapped-types ]
~~~