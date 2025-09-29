### 도커를 왜 쓸까?

도커를 사용하는 가장 큰 이유는 '이식성' 때문이다. 어떤 프로그램을 설치하려고 할 때 많은 에러들을 마주칠 수 있다. 도커를 사용한다면 항상 일관되게 프로그램을 설치할 수 있다. 또한 각 프로그램들이 독립적인 환경에서 실행되기 때문에 프로그램들끼리 충돌하지 않는다.

## 이미지

- 실행할 애플리케이션과 환경을 패키징해둔 것
- `Dockerfile`을 작성해서 이미지를 빌드할 수 있다.

**최신 버전 이미지 다운로드**
```shell
$ docker pull {이미지명}
```
- 이미지는 Dockerhub라는 곳에서 다운로드 받는다.
- 도커허브는 깃허브처럼 이미지를 다운로드할 수 있도록 하는 저장소 역할을 하고 있다.

**특정 버전 이미지 다운로드**
```shell
$ docker pull 이미지명:태그명
$ docker pull mysql:oraclelinux9
```
- 특정 버전을 나타내는 걸 **태그**라고 한다.
- 태그명은 도커 허브에서 확인할 수가 있다.

**다운받은 이미지 전체 조회**
```shell
$ docker image ls
```

<img width="559" height="60" alt="Pasted image 20250912131427" src="https://github.com/user-attachments/assets/d2e365d3-5848-4599-870f-a4121fadb792" />

- `ls`: list의 약자
- `REPOSITORY`: 이미지 이름
- `TAG`: 이미지 태그(버전)
- `IMAGE ID`: 이미지 ID
- `CREATED`: 이미지가 생성된 날짜 (이미지를 다운받은 날짜가 아님)
- `SIZE`: 이미지 사이즈

**특정 이미지 삭제**
```shell
$ docker image rm {이미지 ID}
```
- `rm`: remove의 약자
- `이미지 ID`는 실제로 매우 길다. 그렇기 때문에 ID의 앞에서부터 일부만 입력해도 괜찮다.
- 컨테이너에서 사용하고 있지 않은 이미지만 삭제가 가능하다.

**중지된 컨테이너에서 사용 중인 이미지 강제 삭제하기**
```shell
$ docker image rm -f {이미지 ID}
```
- 실행 중인 컨테이너에서 이미지를 사용 중이라면 그 이미지는 강제로도 삭제가 불가능하다.

**컨테이너에서 사용 중이지 않은 이미지 전체 삭제**
```shell
$ docker image rm $(docker images -q)
```
- `docker images -q`: 시스템에 있는 모든 이미지의 ID를 반환한다. `-q` 옵션은 quite를 의미한다. 이렇게 하면 이미지의 고유한 ID만 표시한다.

---
## 컨테이너

- 이미지 바탕으로 실제로 실행하는 역할
- OS 위에서 격리된 환경으로 실행된다.

**컨테이너를 생성만 하기**
```shell
# docker create {이미지명}:{태그명}
$ docker create mysql:8.0.38
```
- 로컬 환경에 컨테이너를 생성할 때 필요한 이미지가 없다면 자동으로 Dockerhub에서 이미지를 다운로드해서 컨테이너를 생성한다.

**컨테이너 실행**
```shell
# docker start {컨테이너명 또는 컨테이너 ID}
$ docker start cd8
```

<img width="876" height="77" alt="Pasted image 20250912132557" src="https://github.com/user-attachments/assets/3d8bb8db-a927-47f7-9786-058affeaa93b" />

- `STATUS`가 `Created`인 컨테이너를 실행한다.

**실행 중인 컨테이너 조회**
```shell
$ docker ps
```
- 실행 중인 컨테이너를 조회한다.
- `ps`: `process status`라는 뜻

**모든 컨테이너 조회 (실행 중 + 중지)**
```shell
$ docker ps -a
```
- 존재하는 모든 컨테이너를 조회한다.
- `-a`: `all`이라는 뜻

**실행 중인 컨테이너 중지**
```shell
$ docker stop {컨테이너명 또는 컨테이너 ID}
```
- 실행 중인 컨테이너를 중지시킨다.

**중지된 컨테이너 삭제**
```shell
$ docker rm {컨테이너명 또는 컨테이너 ID} 
```

**이미지 삭제**
```shell
$ docker image rm {이미지명}
```

**컨테이너를 생성하고 실행하기**
```shell
# docker run {이미지명}:{태그명}
$ docker run {이미지명} 
```
- 로컬 환경에 다운받은 이미지가 없으면 Dockerhub에서 이미지를 다운받아서 실행시킨다.
- run 이미지를 그냥 실행하면 포그라운드 환경으로 실행된다.

#### 포그라운드와 백그라운드

- 포그라운드: 내가 실행시킨 프로그램의 내용이 화면에서 실행되고 출력되고 있어서 다른 프로그램을 할 수가 없는 상태

- 백그라운드: 내가 실행시킨 프로그램이 컴퓨터 내부적으로 안 보이게 실행되고 있어서 다른 프로그램도 할 수 있고, 명령어도 칠 수 있는 상태

**컨테이너를 생성하고 실행하기 (백그라운드)**
```shell
# docker run -d {이미지명}
$ docker run -d nginx
```
- 컨테이너를 백그라운드 모드로 실행
- `-d`: `detached (떨어져있는)`이라는 뜻
- 웹 서버 같은 건 필수로 해줘야 한다. 안 쓰면 터미널이 컨테이너 로그 보는 것에 잡혀있게 된다.

**컨테이너에 이름 붙여서 실행하기**
```shell
# docker run --name {컨테이너명} -d {이미지명}
$ docker run --name mynginx -d nginx
```
- 컨테이너에 이름을 붙여서 실행할 수 있다.
- 이렇게 안 하면 랜덤으로 이름이 붙는다.

**포트 바인딩해서 실행하기**
```bash
# docker run -d -p {호스트 포트}:{컨테이너 포트} {이미지명}
$ docker run -d -p 8080:80 nginx
```
- `p`: `publish`라는 뜻
- 호스트 8080 포트를 컨테이너 80 포트로 연결한다.

<img width="623" height="290" alt="Pasted image 20250912141855" src="https://github.com/user-attachments/assets/3b525959-cb5e-44c3-9614-da2f592b7a43" />

**환경변수 설정해서 실행하기**
```shell
# docker run -d -e {환경변수 키}:{환경변수 값} {이미지명}
$ docker run -d -e MYSQL_ROOT_PASSWORD=root mysql
```
- `-e`: `enviroment`라는 뜻

**보통 잘 쓰는 docker run 조합**
```bash
docker run -d \
  --name mymysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  -v /my/host/data:/var/lib/mysql \
  mysql:8
```
- MySQL 컨테이너를 백그라운드에서 실행하고,
- 환경변수 비밀번호를 지정하고,
- 포트 바인딩을 설정하고,
- 볼륨으로 데이터를 영속화한다.

**컨테이너 중지**
```shell
$ docker stop {컨테이너명 또는 컨테이너 ID}
$ docker kill {컨테이너명 또는 컨테이너 ID} 
```
- `stop`: 정상적으로 종료
- `kill`: 미상의 이유로 정상적으로 종료 안 될 때 강제로 종료

**컨테이너 삭제**
```shell
$ docker rm {컨테이너명 또는 컨테이너 ID}
$ docker rm -f {컨테이너 명 또는 컨테이너 ID}
```
- `rm`: 중지된 컨테이너를 삭제
- `rm -f`: 실행 중인 컨테이너도 삭제

**중지되어 있는 모든 컨테이너 삭제**
```shell
$ docker rm $(docker ps -qa)
```

**실행되고 있는 모든 컨테이너 삭제**
```shell
$ docker rm -f $(docker ps -qa)
```

#### 컨테이너 로그

- 컨테이너를 실행하고 나서 해당 컨테이너가 잘 실행되고 있는지, 에러는 없는지 확인할 수 있어야 된다. 이때 제일 먼저 봐야 하는 게 `로그`다.

**특정 컨테이너의 모든 로그 조회**
```shell
# docker logs {컨테이너 명 또는 컨테이너 ID}

$ docker run -d nginx
$ docker logs {컨테이너 ID}

# 최신 로그 30라인만 조회
# docker logs --tail {표시할 라인 수} {컨테이너 ID}
$ docker logs --tail 30 {컨테이너 ID}
```

**기존 로그 조회 + 실시간 로그 조회**
```shell
# docker logs -f {컨테이너 ID}

# nginx 컨테이너에 실시간으로 쌓이는 로그 조회
$ docker run -d -p 80:80 nginx
$ docker logs -f
```
- `-f`: `follow`라는 뜻

**기존 로그는 조회 X, 실시간 로그는 조회**
```shell
$ docker logs --tail 0 -f {컨테이너 ID}
```

#### 컨테이너에 접속하기

컨테이너는 호스트 컴퓨터 내에 이미지를 실행하는 인스턴스다. 인스턴스는 본인의 공간이 다 따로 있다. 만약 Nginx을 실행하고 있는 컨테이너라고 한다면 Nginx 관련 설정을 위해서 컨테이너에 접속할 필요가 있다.

**실행중인 컨테이너에 접속하기**
```bash
# docker exec -it {컨테이너 명 또는 컨테이너 ID} bash

$ docker run -d nginx
$ docker exec -it {실행시킨 컨테이너 ID} bash
$ ls # 컨테이너 내부 파일/폴더 목록 조회
$ cd /etc/nginx
$ cat nginx.conf

$ exit # 컨테이너 빠져나오기
```
- `bash`: Shell의 일종
- `-it`: 2개의 옵션이 합쳐진 것이다.
- `-i`: `interactive`라는 뜻. 표준 입력을 열어뒀다는 건데 사용자의 키보드 입력을 컨테이너 내부로 보낼 수 있게 해준다.
- `-t`: `tty`라는 뜻. `tty`는 가상의 터미널이라는 뜻인데 보기 편하게 해주는 터미널 UI를 설정해준다.

---
## 볼륨

- 컨테이너의 데이터를 영속화하기 위한 방법
- 컨테이너만 써도 애플리케이션 자체는 잘 동작한다. 하지만 문제는 컨테이너는 휘발성이라서 껐다 켜면 데이터가 사라지는 문제가 있다.
- 데이터 휘발 문제 + 여러 컨테이너의 데이터 공유를 위해서는 `볼륨`이 필요하다.

**MySQL 컨테이너**
- MySQL 컨테이너만 실행한다면 데이터는 컨테이너 내부의 `/var/lib/mysql` 같은 디렉토리에 저장된다.

<도커의 MySQL 데이터 기본 경로>
<img width="1199" height="60" alt="Pasted image 20250912154016" src="https://github.com/user-attachments/assets/da6c0f38-7e0b-4a56-9933-80d3c2bcc9c0" />


- 그런데 컨테이너를 재시작하거나 삭제한다면 MySQL 데이터는 날아간다.
- 이때 볼륨을 마운트해주면 데이터는 호스트 혹은 볼륨 스토리지에 저장되고, 컨테이너는 껐다가 켜도 데이터를 유지한다.

**볼륨을 설정하고 컨테이너를 실행**
```shell
$ docker run -v {호스트의 디렉토리 절대경로}:{컨테이너의 디렉토리 절대경로} {이미지명}:{태그명}
```
- 만약 `호스트 디렉토리 절대경로`가 존재한다면 호스트의 디렉토리가 컨테이너의 디렉토리를 덮어쓰기 한다.
- `호스트 디렉토리 절대경로`가 존재하지 않는다면 도커가 `호스트 디렉토리 절대경로`에 디렉토리를 만들고, `컨테이너 디렉토리 절대경로`에 있는 파일들을 `호스트 디렉토리 절대경로`로 복사한다.

**환경변수 설정 + 포트 매핑 + 볼륨 마운트 설정한 MySQL 컨테이너 실행**
```shell
docker run \
	-e MYSQL_ROOT_PASSWORD=root \
	-p 3306:3306 \
	-v /Users/sy/Documents/Develop/study/mysql:/var/lib/mysql \
	-d mysql
```

`-e MYSQL_ROOT_PASSWORD=root`
- 환경변수를 설정한다.
- MySQL 이미지는 최초 실행할 때 반드시 `MYSQL_ROOT_PASSWORD`라는 환경변수를 설정해야 한다.
- 이 값이 컨테이너 내부의 root 계정의 비밀번호가 된다.

`-p 3306:3306`
- 포트 매핑한다.
- `호스트 포트:컨테이너 포트`
- 컨테이너 안의 MySQL 기본 포트는 `3306`
- `-p 3306:3306`은 호스트의 `3306` 포트와 컨테이너의 `3306` 포트를 연결한다는 것이다.
- 호스트 PC에서 `localhost:3306`으로 접속하면 컨테이너 안에 MySQL로 접속 가능하다.

`-v /Users/sy/Documents/Develop/study/mysql:/var/lib/mysql`
- 볼륨을 마운트한다.
- `/var/lib/mysql`은 MySQL 이미지를 사용하는 컨테이너 내부의 MySQL 데이터를 저장하는 경로다.
- 이 경로를 호스트의 디렉토리인 `/Users/sy/Documents/Develop/study/mysql`과 연결하는 것이다.
- 이로 인해 DB 데이터가 호스트 경로에 그대로 저장되고, 컨테이너를 지워도 데이터를 호스트에 남아있기 때문에 새로 컨테이너를 만들고 실행해도 그대로 복구가 가능하다.

---
## Dokerfile

- Docker 이미지는 Dockerhub에서 다운받아서 사용한다.
- Dockerhub에 있는 이미지들고 누군가가 만들어서 Dockerhub에 올려둔 것이다.
- 이 이미지를 만들 때 쓰는 게 바로 **Dockerfile**이다.
- 이 파일에 작성되는 라인들이 Dockerfile 이미지의 레이어가 되고 이 레이어들이 쌓여서 최종 이미지가 되는 것이다.

### FROM

- 베이스 이미지를 지정하는 명령
- Dockerfile의 첫 줄에 작성
- 빌드와 런타임 환경을 결정한다.

```docker
FROM {이미지명}:{태그명}
```
- FROM은 태그명 적는 것을 추천한다. 안 적으면 자동 업데이트가 되는데 캐시가 깨지기도 하고, 버전 고정을 해서 다른 사람들이랑 버전 관리를 원활하게 하는 게 더 나은 선택이다.

### COPY
- 호스트 컴퓨터에 있는 파일을 복사해서 컨테이너 내부로 복사하는 명령

```docker
COPY {호스트 컴퓨터에 있는 복사할 파일 경로} {컨테이너에서 파일이 복사될 경로}

# 상대 경로
COPY app.txt /app.txt
```

- COPY할 때 폴더 자체를 복사하고 싶을 때
```dockerfile
# 호스트 PC의 src 폴더에는 file1.txt, file2.txt가 있다.

COPY src/ /app/  # 결과: /app/file1.txt /app/file2.txt
COPY src /app/   # 결과: /app/src/file1, file2.txt
COPY src /app/myfolder # 결과: /app/myfolder/file1, file2
```

### ENTRYPOINT
- 컨테이너 실행 시점에 실행되는 명령어
- 컨테이너가 생성되고 최초로 실행할 때 수행되는 명령어
- 즉 컨테이너가 켜지고 최초로 실행시키고 싶은 명령어를 적으면 됨

```dockerfile
ENTRYPOINT [명령문...] # 진짜 형태가 이렇게 생겼음

ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### RUN
- 이미지 빌드 시점에 실행되는 명령어
- 컨테이너를 실행하기 전에 이미지 안에 필요한 상태를 만들어 두는 것이 목적
- 예를 들면 패키지 설치, 디렉토리 생성, 환경설정 파일 복사 후 수정 같은 작업들

```dockerfile
RUN [명령문...]

RUN chmod +x gradlew
```

### WORKDIR
- Dockerfile에서 작업 디렉토리를 지정하는 명령어
- 이후 나오는 `RUN`, `ENTRYPOINT`, `COPY`, `ADD` 같은 명령들은 모두 WORKDIR의 디렉토리를 기준으로 실행됨
- 매번 `RUN cd /app` 같은 명령으로 작업 위치를 지정할 필요가 없다.
- 만약 `/app` 디렉토리가 없다면 자동으로 만들어진다.

```dockerfile
WORKDIR /app # 하위 명령문들은 app 디렉토리 내부에서 실행됨
```

### EXPOSE
- 컨테이너 내부에서 어떤 포트에 어떤 프로그램이 실행되고 있는지를 문서화하는 역할
```dockerfile
EXPOSE [포트 번호]

EXPOSE 3000
```

---
## Docker Compose

- 여러 Docker 컨테이너들을 하나의 서비스로 구성해서 하나의 묶음으로 관리할 수 있도록 도와주는 툴
- 실무를 생각해보면 MySQL도 띄워야 하고, Spring boot도 띄워야 하고 이 뿐만 아니라 많은 컨테이너가 필요하다.
- 이때 여러 컨테이너를 하나의 환경에서 실행하고 관리 가능하다면 훨씬 간단하게 컨테이너 관리를 할 수 있을 것이다.
- 또한 복잡한 명령어를 간소화해준다. MySQL 이미지를 실행시킬 때의 명령어를 생각해보자.
```bash
docker run -e MYSQL_ROOT_PASSWORD=pw123 -d -p 3306:3306 -v D:\docker-mysql\mysql_data:/var/lib/mysql mysql
```
- 위 명령어를 `Docker Compose`를 사용한다면 `docker compose up` 명령어로 간소화시킬 수 있다.

```yml
services: # 여러 컨테이너를 정의하는 블럭의 시작  
  my-web-server: # 서비스의 이름 (원하는 이름으로 저장할 수 있음)  
    container_name: web-server # 실제 컨테이너의 이름 지정 (없으면 자동으로 생성)  
    image: nginx # 사용할 이미지 (태그가 없다면 latest)    ports:  
      - 80:80 # 호스트의 80 포트 : 컨테이너의 80 포트로 연결 (포트 포워딩)
```
- 작성한 yml 파일이 있는 곳에서 `docker compose up` 명령어를 치면 작성한 compose 파일의 내용을 실행한다.
- 종료하려면 `docker compose down`으로 컨테이너를 종료시키면 된다.