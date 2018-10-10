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

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/4.png" width="50%">

들어가면 대상에 프로그램의 절대경로가 보입니다.

``` C:\Users\[USER_NAME]\AppData\Local\Programs\Python\Python37\python.exe ``` <br>
<br>
대상의 주소는 이렇지만 마지막 역슬레시의 뒷부분인 **python.exe** 를 제외한 <br>
<br>
``` C:\Users\[USER_NAME]\AppData\Local\Programs\Python\Python37 ``` <br>
만 복사(ctrl + c)합니다.

#### 5. 이제 환경변수에 추가해줄 차례입니다. 바탕화면의 내컴퓨터를 오른쪽으로 클릭해서 속성으로 들어갑니다. 그러면 아래와 같은 창이 뜨는데 왼쪽에 보이는 고급 시스템 설정을 클릭합니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/5.png" width="100%">

#### 6. 아래와 같은 창이 뜨는데 여기서 환경변수를 클릭합니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/6.png" width="50%">

#### 7. 환경변수를 클릭하면 아래와 같은 창이 뜹니다. 빨간색 네모칸 있는 부분에서 변수이름이 Path로 되어있는 부분을 찾아 한번 클릭합니다. 그리고 바로 오른쪽에 있는 편집을 클릭합니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/6-1.png" width="50%">

#### 8. 편집을 클릭하면 이러저러한 내용이 여러개 나오는데 그냥 새로만들기로 아래와 같이 4번과정에서 복사해둔 경로를 붙여넣기 합니다.

``` C:\Users\[USER_NAME]\AppData\Local\Programs\Python\Python37 ``` <br>
반드시 4번 과정에서 얻은 경로를 붙여넣기 해야 합니다.
그리고 확인을 누릅니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/7.png" width="50%">


#### 9. 이제 윈도우키 + R을 동시에 눌러 실행창에 powershell을 입력하고 엔터를 칩니다. 그러면 파란창이 뜹니다.

#### 10. 그 파란창에 다음과 같이 python을 입력하고 엔터를 눌렀을 때 아래의 사진과 비슷하게 나오면 일단 성공입니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/9.png" width="100%">

위 사진에는 3.6.2로 나오는데 앞선 과정을 그대로 따라하면 3.7.0이 나와야 합니다.

#### 11. >>> 가 떠있을 텐데 exit() 을 통해 python을 빠져 나옵니다.

#### 12. 이제 beautifulsoup 패키지를 설치해야 합니다. 그 전에 pip 라는 것을 업그레이드를 먼저 해 줍니다.

파란 창에 이제 ```>>>``` 가 사라지고 ```PS C:\Users\[USER_NAME]``` 이 떠있을 것입니다. <br>
그 상태에서 ```python -m pip install --upgrade``` 를 입력하고 엔터를 누릅니다. <br>
알아서 무언가 진행이 다 될때까지 기다립니다.

### 13. 이제 beatifulsoup 패키지를 설치할 차례입니다. 아래와 같이

```python -m pip install beautifulsoup4``` 를 입력하고 엔터를 누르면 또 12번 과정과 같이 콘솔창이 알아서 무언가를 합니다.<br>
저는 이미 설치가 되어있어 약간 다르게 나옵니다. 기다리고 완료가 되면 드디어 사용할 준비를 모두 마치게 되었습니다.

<img src="https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/11.png" width="100%">

### 14. [여기](https://github.com/MrKwon/PythonScrapper/blob/master/.gitignore/Scrapper.py) 에 있는 코드를 실행하면 됩니다.