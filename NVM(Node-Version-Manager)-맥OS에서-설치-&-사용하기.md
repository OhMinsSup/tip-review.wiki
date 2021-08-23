NVM(Node Version Manager) Qick Start
맥OS에서 NVM 사용하기

NVM 설치
1. 설치
$ sudo curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
nvm 설치

2. 확인
$ nvm ls

-bash: nvm: command not found
3. 당황하지 않고
$ vi ~/.bash_profile
vi 에디터로

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh" # This loads nvm
위 코드가 있는지 확인

4. 재시작
source ~/.bash_profile
5. 확인
$ nvm ls
->       system
node -> stable (-> N/A) (default)
iojs -> N/A (default)
Node 설치
1. 설치
$ nvm install 6.10.1
안정화된 최신 버전인 6.10.1 설치

2. 확인
$ nvm ls
->      v6.10.1
         system
default -> 6.10.1 (-> v6.10.1)
node -> stable (-> v6.10.1) (default)
stable -> 6.10 (-> v6.10.1) (default)
iojs -> N/A (default)
lts/* -> lts/boron (-> v6.10.1)
lts/argon -> v4.8.1 (-> N/A)
lts/boron -> v6.10.1
$ node -v
v6.10.1
다른 버전의 노드 설치 및 버전 변경
1. 설치
$ nvm install 7.7.4
가장 최신 버전인 7.7.4 설치

2. 확인
$ nvm ls
        v6.10.1
->       v7.7.4
         system
default -> 6.10.1 (-> v6.10.1)
node -> stable (-> v7.7.4) (default)
stable -> 7.7 (-> v7.7.4) (default)
iojs -> N/A (default)
lts/* -> lts/boron (-> v6.10.1)
lts/argon -> v4.8.1 (-> N/A)
lts/boron -> v6.10.1
$node -v
v7.7.4
3. node 버전 변경 및 확인
$ nvm use 6.10.1
다시 6.10.1 버전으로 변경

$ node -v
v6.10.1
그밖의 자세한 정보는
NVM 에서 확인할 수 있습니다.

그러나 터미널을 종료하면 다시 노드 v4.4.7로 변경되는데 이것은 NVM의 노드 기본버전이 v4.4.7로 설정되어 있기 때문이다. alias 옵션으로 기본 노드 버전을 변경할 수 있다. 이미 OS에 설치해 놓은 system 버전을 기본(default)으로 변경해 보자.

$ nvm alias default system
default -> system

https://hyeok999.github.io/2020/06/02/NVM/