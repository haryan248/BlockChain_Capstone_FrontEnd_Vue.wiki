### ✔️ Blockchain Network - 구현 방식 및 진행 결과

1. 구현 방식
* 사용자 개인 Device가 아닌 Server에서 사용자의 DID를 팀의 Pool에 연결한 뒤 대신 발급하게끔 처리함. 이때 DID를 발급하는 방식은 Server에 Docker Container를 생성하여 컨테이너별로 진행함으로써 중앙화 문제 해결
* 사용자가 App에서 DID 발급 요청 -> Server에서 Docker 실행 -> Docker 내에 Pool 구축 및 연결 -> DID 발급 후 Server로 전송 -> Server에서 Web App으로 발급된 DID 전송

2.    진행 및 구현 결과
* 도커 내에서 진행되어야하는 Pool 구축과 Wallet 생성 및 재생성, DID 발급 및 재발급, 강의동 출입기록 Tx 발생 및 검색 코드 작성
* Shell을 활용하여 자동화 스크립트 구현
* 도커 내부 파일 업데이트 시 모든 도커 내부 파일 업데이트 자동화
