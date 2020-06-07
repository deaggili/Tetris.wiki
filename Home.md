---------
# Tetris 프로젝트
- 각기 다른 모양의 7가지 블록을 이용하는 게임으로 2차원 화면에 러시아 전통음악이 배경음악으로 삽입된 게임이다.

## 게임 기능개발
1. 배경음악 삽입 및 BGM ON/OFF 
2. Start/Reset 버튼추가
3. 랭킹시스템 추가 

### 배경음악 삽입 및 BGM ON/OFF
- 재생할 wav 파일을 실행 경로의 BGM 폴더 아래에 위치
- ControlPanel.java에 JButton 2개를 추가
- On 버튼 클릭 시 배경음악을 재생하기 위해서 addActionListener 이벤트를 등록
- System.getProperty("user.dir") 를 사용하여 BGM파일을 현재 실행 경로로 가져옴
- AudioInputStream을 사용하고 해당 wav 파일을 읽어와서 audio 변수에 저장
- Clip 변수를 static으로 선언
- 음악이 무한 재생 할 수 있도록 clip.loop(Clip.LOOP_CONTINUOUSLY) 설정
- clip.start(), clip.stop()명령어를 통하여 해당음악이 동작
- tetris.requestFocus() 로 테트리스 클래스에 포커스를 유지

### Start/Reset 버튼추가
- ControlPanel.java에 JButton gameStart = new JButton("START"); JButton gameReset = new JButton("RESET"); 버튼추가
- gameStart.addActionListener 버튼 이벤트를 등록
- 게임이 끝났거나, 새로운 게임이라면 tetris.allGameReset(); 를 호출
- Change Game Start Button(enter -> Button)을 이용하여 enter 키 대신에 start 버튼으로 시작

### 랭킹시스템 추가 
- 랭킹 시스템을 도입하기 위해 FileStore.java, iStore.java, Store.java 를 추가
- ControlPanel.java에 JTextField로 username을 입력할 수 있게 하고 JLabel을 만들어 랭킹 정보를 추가  
- static Store store = new Store(new FileStore())를 선언
- getRankUser 함수를 호출
- ControlPanel에 setUpdateRankUser 함수를 통해서 랭킹 정보를 업데이트
- board.isValidAndEmpty 함수에서 게임 여부를 판단
- 게임이 끝난 후 Tetris의 Level과 Score를 이전 랭킹 정보와 비교 후 업데이트
- 바뀐 랭킹 리스트로 파일 시스템에 저장
- getRankUser 함수를 통해서 ControlPanel의 랭킹 정보를 업데이트