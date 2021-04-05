# 원격 제어 프로그램

## 폴더 설명
gifs : 사용하는 gif파일이 위치
imags : 사용하는 이미지 파일이 위치
json : 사용하는 json파일이 위치

## python파일 설명
button : furnacePage에서 사용되는 버튼들 중 상태 변환이 필요한 버튼 class 2개가 존재
client : 서버와 연결하는 client 객체 선언부분, 공정에 대한 옵션을 서버로 전송할 때 사용
client_main : 원격제어 프로그램을 실행하고자 할 때 실행하는 부분 (python client_main으로 실행)
furnacePage : homepage에서 열처리로 선택 버튼을 눌렀을 때 보여지는 페이지
homepage : 메인 페이지
loadingGif : 공정 실행한 후부터 데이터베이스로 부터 공정 결과를 읽어오기까지 걸리는 시간동안 프로그램 작동을 잠시 정지시키기 위해 사용되는 객체 선언
output_receiver : 서버와 연결하는 OutputReceiver 객체 선언부분, 종료된 공정에 대한 정보를 서버로부터 받아올 때 사용
outputReceiver_main : 종료된 공정에 대해 결과를 입력하는 프로그램을 실행하고자 할 때 실행하는 부분, thread에서 호출함
parameter : 이 폴더에서 사용되는 변수가 위치
plot : fuancePage에서 사용되는 실시간으로 센서값을 보여주는 영역이 선언된 부분
RecvOutputWindow : outputReceiver_main에서 사용하는 gui의 ui구성요소가 선언된 부분
settingPage : furnacePage에서 사용하는 qcombobox의 구성 원소들을 설정하는 페이지
thread : 실시간으로 센서값을 받아오는 thread와 실시간으로 정상종료된 공정을 받아오는 thread가 선언된 부분
utils : 이 폴더에서 공통적으로 사용되는 함수가 선언
