Welcome to the PythonScrapper wiki!

### 네이버 뉴스 검색시 나오는 기사제목, 언론사, 링크를 csv 파일로 만들어주는 스크래퍼

이용한 package
1. [beautifulsoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
2. [urllib (내장 패키지)](https://docs.python.org/3/library/urllib.html)
3. re (내장 패키지)
4. csv  (내장 패키지)

### 사용법은 다음과 같습니다. (윈도우10 기준 - PowerShell 이용)
#### 1. 먼저 파이썬을 설치합니다. ([파이썬 설치 페이지로 이동](https://www.python.org/downloads/release/python-370/) 2018.10.10 기준 최신 버전 - 3.7.0)

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/1.png" width="60%">

그냥 Install Now 로 설치 진행하면 됩니다.

#### 2. 설치가 진행됩니다. 프로그래스바가 다 찰때까지 기다리면 됩니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/2.png" width="60%">

#### 3. 이제 시작 메뉴에서 Python 3.7(새로 설치됨) 폴더를 펼칩니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/3.png" width="40%">

빨간 밑줄을 Python3.7 이라는 이름을 가진 검정색 아이콘을 바탕화면으로 끌어다 놓습니다.

#### 4. 바탕화면의 아이콘을 오른쪽 버튼으로 클릭하고 속성창으로 들어갑니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/4.png" width="60%">

들어가면 대상에 프로그램의 절대경로가 보입니다.

``` C:\Users\[USER_NAME]\AppData\Local\Programs\Python\Python37\python.exe ``` <br>
대상의 주소는 이렇지만 마지막 역슬레시의 뒷부분인 **python.exe** 를 제외한
``` C:\Users\[USER_NAME]\AppData\Local\Programs\Python\Python37 ``` <br>
만 복사(ctrl + c)합니다.

#### 5. 이제 환경변수에 추가해줄 차례입니다. 바탕화면의 내컴퓨터를 오른쪽으로 클릭해서 속성으로 들어갑니다. 

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/5.png" width="80%">