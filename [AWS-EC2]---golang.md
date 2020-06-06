








### 1. golang 설치
```bash
yum install -y golang
```

### 2. 환경변수 설정

```bash
export GOROOT=/usr/lib/golang
export GOPATH=$HOME/'work directory'
export PATH=$PATH:$GOROOT/bin
```

### 3. 확인

```bash
go version
```

[참고 사이트 - blog](http://blog.naver.com/PostView.nhn?blogId=sory1008&logNo=221097615515&categoryNo=0&parentCategoryNo=80&viewDate=&currentPage=1&postListTopCurrentPage=1&from=postView)
[참고 사이트 - aws(postgresql)](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html)