"Clone"은 복제를 의미하며, GitHub에 저장된 프로젝트 파일들을 본인의 PC로 복사해오는 것을 의미합니다. <u>Git 사용에 익숙하신 경우에 이 방법을 추천</u>하며, 익숙하지 않더라도 사용해보고싶은 경우 아래 내용을 차근차근 따라오면 됩니다. <u>Git 사용을 원하지 않는다면, 권한을 요청하여 Clone하지 않고 파일을 수정</u>하시면 됩니다. 해당 내용은 [프로젝트 권한 요청하기](https://github.com/Inha-Venture-Club/Inha-Venture-Club.github.io/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B6%8C%ED%95%9C-%EC%9A%94%EC%B2%AD%ED%95%98%EA%B8%B0)을 참고해주시길 바랍니다.

<br>

## 1. VSCode 설치

> 터미널만을 사용하여 프로젝트 파일들을 관리할 수도 있지만 매우 불편하므로, 에디터를 사용하여 프로젝트 파일을 관리하는 것을 추천합니다. 여기서는 [VSCode](https://code.visualstudio.com/)를 기본 에디터로 사용하지만 사용자 기호에 따라 다른 에디터를 사용해도 좋으며, 에디터가 달라도 기본적인 사용방법은 동일함을 알립니다.

<u>[VScode 홈페이지](https://code.visualstudio.com/)에 접속하여 Visual Studio Code를 다운로드</u>받습니다.

<br>

<br>

## 2. 프로젝트 Clone해오기

1. VSCode 프로그램을 실행합니다.

2. [File]-[Open Folder]를 클릭한 뒤, 파일들을 저장할 폴더(e.g., `/C/Users/dazory/Development`)를 열어줍니다.

3. [Terminal]-[New Terminal]을 클릭하여 Terminal창을 열어줍니다.

   ![image-20211016191704192](https://user-images.githubusercontent.com/81455416/137589389-caa9594c-8901-4f8d-8ca5-b7f9be537768.png)

4. terminal창에 아래를 입력하여 GitHub로부터 레포지토리를 다운로드받습니다.

   ```bash
   git clone https://github.com/Inha-Venture-Club/Inha-Venture-Club.github.io.git
   ```

   ![image-20211016192337722](https://user-images.githubusercontent.com/81455416/137589402-819b087d-78af-40e5-84d9-552d0886377d.png)


   ※ 만일, 위 명령어를 입력했는데 git을 찾을 수 없다는 에러가 뜬다면, [Git 홈페이지의 Git 설치 가이드](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%84%A4%EC%B9%98)를 참고하여 설치를 완료한 뒤 터미널을 재실행하여 명령어를 실행해보시길 바랍니다. ※

<br>

<br>

## 3. Jekyll 설치

GitHub pages는 단순히 파일들을 호스팅하여 사이트를 생성해주는 역할만을 한다. 따라서 ***Jekyll***이라는 <u>정적 사이트 생성기</u>를 함께 이용해야한다.

Jekyll은 Ruby를 통해 설치할 수 있다. 따라서 먼저, [Ruby 설치 페이지](https://www.ruby-lang.org/ko/)에 접속하여 본인 개발환경에 맞게 <u>Ruby를 다운</u>받는다. Windows환경이라면 [RubyInstaller](https://rubyinstaller.org/)를 사용하여 WITH DEVKIT 2.4 버전 이상을 다운로드하면된다. <u>기본 세팅 그대로 설치</u>를 완료하면 된다.

끝까지 Next를 클릭하면 아래와 같이 커맨드창이 나오는데, 3을 입력하여 설치를 마치며 된다.

![image-20210704110358262](https://dazory.github.io/files/image-20210704110358262.png)

설치 완료 후, <u>설치된 `Start Command Prompt with Ruby` 프로그램을 실행</u>한 뒤 명령창에 다음과 같이 입력하여 인코딩을 부여해준다. 명령어 오류가 발생하지 않도록 해주는 명령어이다.

```ruby
chcp 65001
```

이후 아래 명령어를 통해 미리 <u>jekyll과 bundler를 다운로드</u>받아준다.

```ruby
gem install jekyll
gem install bundler
```

아래의 명령어를 통해 jekyll이 제대로 설치되었는지 확인할 수 있다.

```ruby
jekyll -v
```

설치가 제대로 되었다면 `jekyll 4.1.1`과 같이 jekyll의 버전이 출력된다.

<br>

<br>

## 4. 로컬에서 블로그 실행해보기

VSCode의 Terminal에서 <u>프로젝트 경로로 이동</u>해준다.

![image-20211016193423842](https://user-images.githubusercontent.com/81455416/137589404-0bf26ee7-4dc6-4760-9237-adfb6cfa81d5.png)

> 만일 이미 프로젝트 경로(`Inha-Venture-Club.github.io`)에 위치해 있다면 그냥 냅둬도 된다. 만일 프로젝트 경로에 위치하지 않았다면, `cd Inha-Venture-Club.github.io`와 같은 명령어를 통해 이동해준다.

이후 아래 명령어를 통해 <u>패키지를 설치</u>한다.

```bash
bundle install
```

이후 아래 명령어를 이용하여 <u>로컬에서 블로그 서버를 실행</u>해본다.

```bash
jekyll serve
```

>  만일 위 명령어에서 에러가 발생하면 `bundle exec jekyll serve` 명령어를 입력한다.

아래와 같이 출력되면 성공이다.

![image-20211016193818799](https://user-images.githubusercontent.com/81455416/137589405-a4b332dc-9af3-4b54-84f3-6d5bd9d85d96.png)


> 4000번 port가 아닌 다른 포트 번호를 사용하고 싶다면 `bundle exec jekyll serve --port 8001`과 같은 명령어를 이용할 수 있다. 이 경우에는 브라우저 주소 접속시 [localhost:8001](http://localhost:8001/)로 접속해야한다.

이후 브라우저를 열고 주소창에 [localhost:4000](http://localhost:4000/)을 입력하여 접속한다. 아래와 같이 홈페이지가 보이면 성공이다.

![image-20211016194103203](https://user-images.githubusercontent.com/81455416/137589407-c5b3b620-4a6b-4cc5-b6fc-7980f97690d8.png)


<br>

<br>

## 5. 앞으로 사용 방법

위 과정까지 성공적으로 마쳤다면 무사히 clone이 완료된 것이다. 초기에는 위 1~4번 과정을 차례로 마쳐야하지만, 앞으로는 위 과정을 모두 거칠 필요가 없다. 여기서는 앞으로의 사용 방법에 대해 소개한다.

VSCode를 실행하면, 가장 최근에 작업한 경로에 들어와있을 것이다. 그 경로가 "Inha-Venture-Club.github.io"이라면 상관없지만 만일 그렇지 않다면 [File]-[Open Folder]을 클릭한 뒤, clone해온 <u>"Inha-Venture-Club.github.io" 폴더를 클릭하여 작업 경로로 들어와준다.</u>

![image-20211016194350582](https://user-images.githubusercontent.com/81455416/137589410-bfd5102f-23e4-4a9e-bd78-e7b766184cde.png)


<u>작업 경로로 진입한 뒤, 원하는 작업을 실행</u>하면 된다.

<br>

<br>


