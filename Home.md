11

---

# SML (Save My Link)  

<img src="https://wakatime.com/badge/user/eab16459-c51d-412a-8a22-8b9056f6df54/project/e60715d4-f069-4ff9-a53c-33d15c0d0b61.svg" align="right"> 
<br>
<img src="https://img.shields.io/badge/-개발시간 정확하지 않음(참고만)-lightgrey.svg" align="right">

<br>
<br>
<img src="https://img.shields.io/badge/version-1.0.0-red.svg" align="right">
<br>
<br>

> 개인용 저장 링크 프로그램

<br>

## What is SML?

<br>

> 즐겨찾기 관리 프로그램?

<br>

개발이나 특정 자료를 인터넷에서 찾다보면 다양한 사이트를 방문하면서 해당 사이트를 브라우저에 탭으로 두거나 즐겨찾기 해두는데 시간이 조금만 지나면 관리하기 어려워진다.

그래서 **이것을 해결**하기 위해 만들게 되었다.

**일렉트론(Electron)** 으로 만들어졌으며 Mac에서 개발 및 테스트를 진행하였고, 윈도우 환경은 제한된 환경에서 테스트 진행을 하였다.

제공하는 기능은 다음과 같으며 기능 설명에서 좀 더 자세하게 다룬다.

<br>

* 링크 데이터
  * 저장 및 수정 삭제 기능 제공
  * 태그(일종의 소규모 카테고리) 기능 제공
  * 페이지와 검색 기능 제공
* 백업 기능
  * 백업은 현재 데이터를 JSON 형태의 파일로 제공한다.
* 복원
  * 백업에서 생성된 JSON 파일을 기반으로 데이터를 복원한다.
  * 현재 SML에 데이터가 없을 때 복원이 가능하다.
* 초기화
  * 현재 저장된 모든 데이터를 초기화한다.

<br>

--- 

<br> 

## How to install?

* [Release 페이지](https://github.com/elfinlas/SML/releases) 공개된 각 OS에 맞는 버전을 받아서 설치한다.

### Mac

[맥 설치 안내](https://github.com/elfinlas/SML/wiki/맥-설치-(Install-4-Mac))


### Window

[윈도우 설치 안내](https://github.com/elfinlas/SML/wiki/윈도우-설치-(Install-4-Window))

## 기능












## 기타

* 소스코드 오픈은 조만간 진행할 예정 
* 윈도우 설치 시 트로이잔 뜨는 부분에 대한 조사 및 처리 예정

--- 

## 다음 추가 구현 예정

[] 카테고리 기능 추가  
[ ] 일부 코드 정리 및 최적화 내용 추가