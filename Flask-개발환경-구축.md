# Python 설치하기

**1. https://www.python.org/ 접속 및 설치파일 다운로드**

![image](https://user-images.githubusercontent.com/76911564/160039170-05641684-dee3-4066-90db-93b8450bdaff.png)

**2. 설치파일 실행**<br>
본격적으로 설치 작업을 하기 전에 반드시 아래쪽에 있는 <Add Python 3.8 to PATH> 옵션을 선택 후 <Install Now> 선택<br>

![image](https://user-images.githubusercontent.com/76911564/160040660-111482f2-7890-4b19-b258-b6a4cf73e11b.png)<br>

> 파이썬이 설치된 경로를 시스템이 인식해야 명령 프롬프트 어느 위치에서나 python 명령을 실행할 수 있음<br>
> 따라서 Add Python 3.8 to PATH 옵션을 체크했는지 반드시 확인하고 설치 필요<br>

<br>

**3. Python 설치 확인하기**<br>

![image](https://user-images.githubusercontent.com/76911564/160041675-a7822b6d-c85e-453d-9b91-4910707002be.png)<br>
<br>
<br>
<br>
# Flask 개발환경 준비

**1. 가상환경**<br>

하나의 데스크톱 안에 독립된 가상 환경을 여러 개 만들 수 있음<br>
즉, 프로젝트 P-1을 위해 가상 환경 V-1을 만든 다음 파이썬 2.7 버전을 설치하고, 프로젝트 P-2를 위해 가상 환경 V-2를 만든 다음 파이썬 3.8버전을 설치해서 사용 가능<br>

<img width="579" alt="image" src="https://user-images.githubusercontent.com/76911564/160053559-d573e857-6eec-4f89-bf29-8c0e98c1ec96.png"><br>

<br>

**2. 가상환경 디렉터리 생성**<br>


가상환경을 생성할 임의의 디렉토리 지정<br>

**3. 가상환경 생성하기**<br>

명령에서 python -m venv는 파이썬 모듈 중 venv라는 모듈을 사용한다는 의미<br>
그 뒤의 myproject는 여러분이 생성할 가상 환경의 이름<br>

![image](https://user-images.githubusercontent.com/76911564/160054407-bccc0403-5927-41d6-8b4f-29c9c2e0563a.png)<br>

명령이 정상적으로 실행된 경우 수순 2에서 지정한 디렉터리 아래에 myproject라는 디렉터리가 생성되며 이 폴더가 가상환경이 됨<br>

**4. 가상환경진입하기**<br>

생성한 가상 환경 폴더 > Scripts > activate 실행<br>

![image](https://user-images.githubusercontent.com/76911564/160054770-f948311d-012b-4bd7-b381-390510d5ec86.png)<br>

왼쪽에 (프로젝트이름) 이라는 프롬프트가 추가되서 표시되면 정상적으로 가상환경 진입<br>

![image](https://user-images.githubusercontent.com/76911564/160054796-95f6d16d-07b6-4922-8447-b2a31dc6720e.png)<br>

**5. 가상환경 벗어나기**<br>

가상환경에 진입한 상태에서 deactivate 실행<br>

![image](https://user-images.githubusercontent.com/76911564/160055027-d86802f3-a79c-446d-ab7e-1a0b4a29772a.png)<br>

<br>
<br><br>

# Flask 설치<br>

**1. 가상환경 진입**<br>

생성한 가상 환경 폴더 > Scripts > activate 실행<br>

**2. 가상 환경에서 플라스크 설치하기**<br>

진입한 가상환경에서 pip install Flask 실행<br>

![image](https://user-images.githubusercontent.com/76911564/160055248-283c2dbe-4844-4d92-a8e3-dbf79ed74c1e.png)<br>

<br>
<br><br>

# PyCharm 설치

**1. PyCharm 설치파일 다운로드 후 설치하기**<br>

https://www.jetbrains.com/ko-kr/pycharm/download/#section=windows<br>

![image](https://user-images.githubusercontent.com/76911564/160056451-d20c6451-1f4d-44ab-8528-95c1c4a7d5bb.png)<br>



**2. 생성한 가상환경 프로젝트 열기**<br>

![image](https://user-images.githubusercontent.com/76911564/160057649-b050101d-fe15-4d71-9c35-a4427d1ce751.png)


**3. 파이참 인터프리터 설정하기**<br>

[File > Settings]에서 해당 프로젝트의 "Python Interpreter"가 생성한 가상환경으로 지정되어 있는지 확인 

![image](https://user-images.githubusercontent.com/76911564/160057828-36e4e875-c6f8-4d91-981f-786f5cbb8883.png)


<br>
<br><br>

# 프로젝트 생성하기

**1. myproject 폴더에 "pybo.py" 파일 생성**

```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_pybo():
    return 'Hello, Pybo!'
```


<br>
<br><br>

# Flask 서버 실행

**1. 생성한 가상환경에 진입하여 flask run 실행**

![image](https://user-images.githubusercontent.com/76911564/160062009-e6a50ac5-bc1e-42e2-b109-7010008eee7c.png)


"FLASK_APP" 환경 변수 설정이 되어 있지 않아 에러 발생


**2. "FLASK_APP" 환경 변수 설정**

"FLASK_APP"에 pybo(생성한 프로젝트의 파일명) 어플리케이션 지정 후 플라스크 서버 재실행

![image](https://user-images.githubusercontent.com/76911564/160062996-5e97e979-37d0-46a9-831c-a53e016f0ebf.png)


**3. 플라스크 서버를 개발 환경으로 실행하기**

ctrl+c를 눌러 구동 중인 플라스크 서버 중지<br>

"set FLASK_ENV=development" 실행

![image](https://user-images.githubusercontent.com/76911564/160063414-a09b2d4d-af95-4d22-82e6-2233ca3e59ca.png)


**4. 웹 브라우저에서 localhost:5000 동작확인**

![image](https://user-images.githubusercontent.com/76911564/160063520-1ffb23c2-24b2-44ba-9699-7c260a640bd8.png)


[출처] https://wikidocs.net/80350