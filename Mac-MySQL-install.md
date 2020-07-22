검색해서 나오는 방법대로 하면 안되서 수많은 시행착오 끝에 성공해서 올린다.

일단 홈브루부터 설치하고 오자 (있으면 brew update 입력)
https://brew.sh/index_ko

### 5.7 버젼 설치
> brew install mysql@5.7


설치 끝나고 나면 콘솔에 위 스샷의 내용들이 나오는데, echo로 시작하는 환경변수 등록하는 코드를 복붙해도 내 맥에서는 환경변수가 등록이 안됬다.
이 문제 때문에 추후 명령어들이 다 안먹혔고 이에 다른 방법으로 환경변수를 등록해서 해결했다.

### 프로필을 vi로 열어서 mysql 5.7 버젼 경로를 입력하자
> vi ~/.profile

경로(콘솔창에 써있던 PATH경로에서 = 뒤에 쌍따옴표 뺀거) 복붙하고 저장하고 나가자
> export PATH=/usr/local/opt/mysql@5.7/bin:$PAT

### 프로필 적용
> source ~/.profile

### mysql 서비스 실행
> brew services start mysql@5.7


### mysql 접속(현재 비밀번호 없는 상태)
> mysql -u root

비밀번호 설정할꺼면 콘솔로 빠져나와서 아래와 같이 입력한다.
입력하고 엔터치면 처음에 비밀번호를 물어보는데 현재 비밀번호 없으므로 그냥 엔터치면 됨
mysqladmin -u root -p password '따옴표안에비밀번호를넣자'

비밀번호 입력하고 접속하기
mysql -u root -p


접속 성공

[참고 사이트 (1)](https://likejirak.tistory.com/163)