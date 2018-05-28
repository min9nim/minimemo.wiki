사전에 파이어베이스 프로젝트(minimemo)가 생성되어 있어야 한다

1. 파이어베이스 CLI도구 설치
    ```
    ~ $ npm install -g firebase-tools
    ```

2. 로그인
    ```
    ~ $ firebase login
    ```
    cloud9 과 같은 클라우드IDE에서 로그인을 해야 하는 경우에는  `firebase login --no-localhost`

3. 프로젝트 폴더 생성 후 해당 폴더에서 minimemo 다운로드
    ```
    ~ $ mkdir minimemo
    ~ $ cd minimemo
    ~/minimemo $ git clone https://github.com/min9nim/minimemo.git public
    ```


4. 프로젝트 폴더에서 파이어베이스 초기화
    ```
    ~/minimemo $ firebase init
    ```
    아래와 같이 prompted 질문에 답)
    ```console
    ? Which Firebase CLI features do you want to setup for this folder? Press Space to select featu
    res, then Enter to confirm your choices. 
     ◯ Database: Deploy Firebase Realtime Database Rules
     ◯ Firestore: Deploy rules and create indexes for Firestore
     ◯ Functions: Configure and deploy Cloud Functions
    ❯◉ Hosting: Configure and deploy Firebase Hosting sites
     ◯ Storage: Deploy Cloud Storage security rules


     
    === Project Setup
    First, let's associate this project directory with a Firebase project.
    You can create multiple project aliases by running firebase use --add, 
    but for now we'll just set up a default project.

    ? Select a default Firebase project for this directory: 
      [don't setup a default project] 
    ❯ minimemo (minimemo-xxxxx) 
      [create a new project] 


    
    ? What do you want to use as your public directory? public
    ? Configure as a single-page app (rewrite all urls to /index.html)? No
    ? File public/404.html already exists. Overwrite? No
    i  Skipping write of public/404.html
    ? File public/index.html already exists. Overwrite? No
    ```



5. webpack 디펜던시모듈 설치
    ```
    ~/minimemo $ cd public
    ~/minimemo/public $ npm install    
    ```


6. minimemo 로컬서버 시작
    ```
    ~/minimemo $ firebase serve
    ```
    클라우드IDE 환경에서는 이렇게 `firebase serve -p 8080 -o 0.0.0.0`


7. 새로운 터미널 열고 webpack 시작
    ```
    ~/minimemo/public $ webpack
    ```

<br>

하지만,
c9 환경에서는 파이어베이스 로그인이 불가함(파이어베이스가 임의의 도메인은 지원하지 않음)
