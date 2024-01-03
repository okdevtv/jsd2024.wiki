# SDKman
- java version manager
- https://sdkman.io
- open bash shell
- `curl -s "https://get.sdkman.io" | bash`
- restart bash shell
- Windows need [Git Bash](https://git-scm.com/)
- zip in Windows/System32 folder
  - http://stahlworks.com/dev/index.php?tool=zipunzip
- `sdk list java`
- q | quit
- `sdk install java 17.0.9-amzn`
- `java -version`

# Java

* 1995 James Gosling
* 1996 Sun Microsystems > Oracle Corporation(2010)

## JDK, JRE
* Java Development Kit
* Java Runtime Environment
* JDK = JRE + javac

## Version LTS

| Release Family | End Of Support Life (EOSL)|
|---|---|
| 21 LTS | September 2031 |
| 20 | September 2023 |
| 19 | March 2023 |
| 18 | September 2022(1)|
| 17 LTS | September 2029|
| 16 | September 2021|
| 15 | March 2021|
| 14 | September 2020|
| 13 | March 2020|
| 11 LTS | September 2026|
| 10 | September 2018|
| 9 | March 2018|
| 8 LTS | **December 2030** |
| 7 LTS | July 2022|
| 6 LTS | December 2018|
| 5 LTS | July 2015|
| 4 LTS | March 2013|
| 3 LTS | April 2011|
| 2 LTS | December 2003|
| 1 LTS | October 2002|

* from: https://java.com/releases/

## Install
* [sdkman](https://okdevtv.com/mib/sdkman) recommended
* https://github.com/ojdkbuild/ojdkbuild

## 기본 용어
* 패키지(package)
* 클래스(class)
* 메소드(method)
* 명령문(statement)

* 자바의신 1권 20p
* 들여쓰기(indent)
* 예약어(reserved word)

## Build tools
* [maven](https://okdevtv.com/mib/java/maven)
* [gradle](https://okdevtv.com/mib/java/gradle)
* [ant](https://okdevtv.com/mib/java/ant)

## Other topic
* [inheritance](https://okdevtv.com/mib/java/inheritance)
* [interface](https://okdevtv.com/mib/java/interface)
* [generic](https://okdevtv.com/mib/java/generic)
* [autoboxing](https://okdevtv.com/mib/java/autoboxing)
* [annotation](https://okdevtv.com/mib/java/annotation)
* [lambda](https://okdevtv.com/mib/java/lambda)
* [future](https://okdevtv.com/mib/java/future)
* [jdbc](https://okdevtv.com/mib/java/jdbc)
* [junit](https://okdevtv.com/mib/java/junit)
* [tomcat](https://okdevtv.com/mib/java/tomcat)
* [war](https://okdevtv.com/mib/java/war)
* [deploy](https://okdevtv.com/mib/java/deploy)
* [lombok](https://okdevtv.com/mib/java/lombok)
* [httpclient](https://okdevtv.com/mib/java/httpclient)
* [excel](https://okdevtv.com/mib/java/excel)

## related
- [servlet](https://okdevtv.com/mib/java/servlet)
- [jsp](https://okdevtv.com/mib/java/jsp)

## 실행 경로
```java
public class CheckDirectory {
    public static void main(String args[]) {
        Path currentPath = Paths.get("");
        String path = currentPath.toAbsolutePath().toString();
        System.out.println("현재 작업 경로: " + path);
    }
}
```
* from: https://7942yongdae.tistory.com/121
