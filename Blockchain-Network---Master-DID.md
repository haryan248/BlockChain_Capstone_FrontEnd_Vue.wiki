1. Master DID
* 학생들의 정보는 Indy Pool 상에 기록되어야 함
* 따라서 지정된 특별한 관리자(Master)가 자신의 DID를 통해 학생들의 정보를 Pool에 기록하는 Tx를 발생
* 이때 등록되는 학생 정보는 해싱된 값이므로 담당자라고 하여도 학생들의 개인정보를 탈취할 수 없음

2. Master DID 생성 과정
* Master DID는 자동화 스크립트를 통해 발급 받는 것이 아닌, Indy-Cli 상에서 특정한 seed를 설정함과 동시에 수동으로 설정
* Master DID의 seed는 13p의 설명과 같이 Cold-Storage에 저장하여 관리자가 별도로 보관

3. 구현 결과
* Master DID의 seed를 생성하기 위한 12가지 mnemonic 단어 생성 코드 작성
* Cold-Storage에 저장된 Master의 정보를 통해 Master DID를 인증된 타 디바이스에 Import하는 코드 작성
* 학생들의 해싱된 정보를 Tx로 발생시키는 코드 작성
