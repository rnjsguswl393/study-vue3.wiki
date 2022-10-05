홈브류 (macOS)
macOS 를 사용하는 경우 [Homebrew](http://brew.sh/) 를 사용할 수 있습니다.

사실 이것은 단순한 node.js 버전 관리자가 아닙니다.

Mac에 Homebrew 를 설치하려면:

$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
Homebrew를 사용하여 node.js 및 npm 을 설치하려면 다음을 실행하십시오.

$ brew install node
나중에 다음을 사용하여 업데이트할 수 있습니다.

$ brew update && brew upgrade node
또한 node.js 버전 간에 전환 할 수도 있습니다.

$ brew switch node 0.10.26
npm 은 자동으로 업그레이드/다운그레이드됩니다.

# nvm-설치
그러면 먼저 NVM(Node Version Manager 이하 nvm)을 설치하도록 하겠습니다.
터미널을 열고 아래 스크립트를 실행합니다. 
(Homebrew 설치 가정)

1 | brew install nvm
-- | --

# nvm을 이용하여 Node.js 설치하기
nvm을 이용하여 다양한 버전의 Node버전을 관리할 수 있습니다.

명령어

$ nvm install v[설치버전]
ex)설치 : nvm install v11.10.1
$ nvm uninstall v[설치버전]
ex)삭제 : nvm uninstall v11.10.1

$ nvm use v[사용할 버전]
ex)사용 : nvm use v6.10.1, .nvmrc가 명시되어있다면 그냥 nvm use만 하셔도됩니다.

$ nvm ls
현재 설치된 노드 버전 리스트를 보여줍니다.

$ nvm alias default v[설치버전]
터미널 시작시 노드 기본버전 설정

$ node --v
노드 버전 확인

$ nvm --version
nvm 버전 확인

$ nvm use 0.10
.nvmrc 파일을 생성한 후 다음 명령을 사용하여 지정된 버전으로 전환할 수 있습니다.

$ nvm use
설치된 node.js 버전 목록을 보려면 다음을 사용하십시오.

$ nvm ls
설치할 수 있는 버전을 나열하려면:

$ nvm ls-remote

# nvm을 이용해서 프로젝트에 버전 명시하기
본격적으로 프로젝트에 노드 버전을 명시하도록 하겠습니다.

프로젝트 루트 위치에 .nvmrc 파일을 생성합니다.

터미널로 하여 touch 명령어를 사용하셔도 되고, 코드 편집기를 이용하여 파일 생성을 하셔도 됩니다.

.nvrmc 파일을 생성하고 버전을 명시한 후 저장하시면 됩니다.

# 참고 링크
홈브루 및 여러 프레임웤 소개: https://guseowhtjs.tistory.com/entry/NodeJS-%EB%B0%8F-NPM%EC%9D%84-%EB%8B%A4%EC%9D%8C-%EB%B2%84%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8%ED%95%98%EB%A0%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-%ED%95%A9%EB%8B%88%EA%B9%8C-1
nvm으로 노드버전 쉽게 변경 : https://hyeok999.github.io/2020/06/02/NVM/
nvm설치중 오류 : https://velog.io/@habasa/TIL-nvm-node.js-%EC%84%A4%EC%B9%98