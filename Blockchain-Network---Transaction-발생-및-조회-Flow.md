1. 블록체인 네트워크에서 Transaction을 발생시키기 위해 DID를 Trustee로 등록
1. Trustee로 등록된 DID는 Transaction을 발생시킬 수 있고, 조회도 가능
1. 발생된 Transaction은 블록체인 네트워크(Ledger)에 기록
1. 기록된 Transaction을 DID를 사용하여 조회
1. 조회된 Transaction을 바탕으로 결과를 Json 파일로 Dump 후 API서버에 전달
1. API서버에 Json파일 파싱  후 User Device로 전달

<p align='center'>
<img src='https://user-images.githubusercontent.com/51049245/127655570-73fbbab3-e172-4527-b336-938c175617a1.png' />
</p>
