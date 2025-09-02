### 개요

Gradle은 멀티 모듈을 위한 여러 기능을 제공한다. 그 중에서 아직까지도 많이 쓰이는 `allProjects {}`와 `subProjects {}` 블럭은 루트 `build.gradle`에서 모든 하위 프로젝트에 공통으로 설정을 해줄 수 있는 기능이다.

이 2개의 기능은 초창기 Gradle에서는 표준처럼 사용됐다. 하지만 Gradle이 발전하면서 성능 최적화 기법도 달라지고, 프로젝트 격리 기능이 강화되면서 **현재는 권장하지 않는 패턴이 되었다.**

현재는 **공식문서에서 컨벤션 플러그인 방식을 사용한 멀티모듈 공통 설정이 대체 표준**으로 설명되고 있다.

---

### 왜 권장하지 않을까?

1. 불필요한 설정이 전파된다.

```scss
root
 ├─ service-user        (Spring Boot, Java)
 ├─ service-inventory   (Spring Boot, Java)
 ├─ common-utils        (순수 Java)
```

```groovy
// 루트의 build.gradle
subprojects {
    apply plugin: "org.springframework.boot"
    apply plugin: "io.spring.dependency-management"
    apply plugin: "java"
}
```

위와 같은 모듈 구조를 가진 프로젝트가 있다고 가정해보자. 이때 `common-utils`는 Java로만 구성해도 전혀 문제없는 모듈이지만 Spring Boot 플러그인이 강제로 적용되게 된다.

2. MSA 환경과 맞지 않음

멀티모듈 안에는 보통 서비스 모듈과 라이브러리 모듈이 섞여있는 경우가 많다. MSA 환경에서는 각 서비스마다 잘 맞는 기술 스택이 다르기 때문에 모든 서비스가 동일한 기술 스택을 사용한다고 가정하면 안 된다.

이 말은 루트의 `build.gradle`에서 전역으로 설정을 일괄 적용하는 것은 불필요한 의존성이 강제되는 것이고, 특정 모듈의 독립성이 보장되지 않는다는 것이다. 

---

### 컨벤션 플러그인 방식을 사용하자

컨벤션 플러그인 방식은 공통 규칙을 플러그인으로 만들어서 필요한 모듈에서만 명시적으로 사용하는 방법이다. 이 방식은 기존의 `allProjects`와 `subProjects` 방식처럼 공통 설정은 한 곳에서 관리할 수 있고, 또 각 모듈에서 사용하는 설정을 명확하게 확인 가능한 방법이다.

#### 1. 루트 경로에 buildSrc 폴더 생성

#### 2. buildSrc/build.gralde 생성

```gradle
plugins {
    id 'groovy-gradle-plugin'
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:org.springframework.boot.gradle.plugin:3.5.5'
    implementation 'io.spring.gradle:dependency-management-plugin:1.1.7'
}
```

#### 3. 컨벤션 플러그인 생성 (얘가 공통 모듈로 사용될 플러그인, 얘를 각 모듈에 적용시켜야 함)

`buildSrc/src/main/groovy/java-common-conventions.gradle` 파일 생성: 파일명은 바꿔도 됨!

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot'
    id 'io.spring.dependency-management'
}

repositories {
    mavenCentral()
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

dependencies {
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testCompileOnly 'org.projectlombok:lombok'
    testAnnotationProcessor 'org.projectlombok:lombok'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

#### 4. 루트 build.gradle 수정

**변경 전:**

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.5'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'io'
version = '0.0.1'

allprojects {
    repositories {
        mavenCentral()
    }

    apply plugin: 'java'
    apply plugin: 'org.springframework.boot'
    apply plugin: 'io.spring.dependency-management'

    java {
        sourceCompatibility = JavaVersion.VERSION_21
        targetCompatibility = JavaVersion.VERSION_21
    }

    dependencies {
        compileOnly 'org.projectlombok:lombok'
        annotationProcessor 'org.projectlombok:lombok'

        testCompileOnly 'org.projectlombok:lombok'
        testAnnotationProcessor 'org.projectlombok:lombok'

        testImplementation 'org.springframework.boot:spring-boot-starter-test'
        testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    }

    tasks.named('test') {
        useJUnitPlatform()
    }
}
```

**변경 후:**

```gradle
group = 'io'
version = '0.0.1'
```

루트는 소스코드가 없기 때문에 빌드 대상이 아니라서 플러그인을 적용할 필요가 없다.

#### 5. 하위 모듈 build.gradle에 컨벤션 플러그인 적용

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
}
```

**변경 후:**

```gradle
plugins {
    id 'java-common-conventions'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
}
```
#### 6. settings.gradle 수정 (필요시)

`foojay-resolver-convention` 같은 settings 플러그인이 필요한 경우:

> foojay-resolver-convention은 자바 툴체인 자동 감지를 위한 컨벤션 플러그인
> 시스템에 설치된 자바 버젼을 확인하고, 만약 프로젝트하고 다른 자바 버젼이라고 하면 해당 버전을 자동으로 다운로드함
> 개발 환경을 일관적으로 세팅하는데 도움을 줌

```gradle
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

plugins {
    id 'org.gradle.toolchains.foojay-resolver-convention' version '0.7.0'
}

rootProject.name = 'inventory'
include 'api'
```

### 출처

- https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html#sec:using_buildsrc
- https://plugins.gradle.org/plugin/org.gradle.toolchains.foojay-resolver-convention

