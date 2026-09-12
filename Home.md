# MyCalendar

내가 쓰려고 만든 데스크톱 캘린더 위젯이다. 바탕화면 위에 항상 떠 있으면서도 다른 창들보다는
항상 뒤에 깔려서, 작업을 방해하지 않으면서 날짜와 일정을 바로바로 확인할 수 있게 만들었다.

<img width="960" height="540" alt="바탕화면에 떠 있는 MyCalendar 전체 화면 이미지" src="https://github.com/user-attachments/assets/385684f2-4098-4fb5-a617-231cc8b439e2" />

## 주요 기능

### 달력 스타일 4종
- **변동 월 / 고정 월**: 흔히 보는 월간 달력 형태.

<img width="960" height="700" alt="변동 월 스타일 화면 이미지" src="https://github.com/user-attachments/assets/983a456f-479c-44f3-9515-897bd016ac9d" />

- **변동 주 / 고정 주**: 한 주를 0~23시 시간표로 펼쳐서 보여준다(구글 캘린더의 "주" 보기와
  비슷한 느낌).

<img width="960" height="700" alt="24시간 시간표(변동 주) 스타일 화면 이미지" src="https://github.com/user-attachments/assets/5fa486a0-d792-4db7-b7f9-9927bc6872d7" />

### 메모(일정)
- 날짜 칸을 더블클릭하면 메모를 추가할 수 있다. 종일 메모와 시작·종료 시간이 있는 메모를
  둘 다 지원한다.
- 색상을 지정할 수 있고, 이 색은 구글 캘린더의 이벤트 색상과 동일한 팔레트를 쓴다.
- 기존 메모의 글자를 클릭하면 삭제 후 재생성이 아니라 그 메모를 그대로 고칠 수 있다.

<img width="960" height="700" alt="메모 추가, 편집 창 이미지" src="https://github.com/user-attachments/assets/db8df024-9de4-48b7-8001-5258dd71fd77" />

### 날짜 칸 다중 선택 + 복사·붙여넣기
- 탐색기처럼 클릭/Ctrl+클릭/Shift+클릭/드래그로 여러 날짜를 한 번에 선택할 수 있다.
- 선택한 날짜들의 메모를 Ctrl+C로 복사하고, 다른 날짜를 선택한 뒤 Ctrl+V로 붙여넣으면
  선택했던 첫 날짜를 기준으로 한 날짜 간격을 그대로 유지한 채 메모가 복제된다(예: 월~토
  6일치를 복사해서 다음 주 화요일에 붙여넣으면 각 메모가 정확히 같은 요일 간격으로 옮겨진다).

<img width="960" height="700" alt="여러 날짜를 드래그로 선택한 화면 이미지" src="https://github.com/user-attachments/assets/bed3a045-d75a-48c3-bd83-d1300faea28e" />

### 그 외
- 음력 날짜, 공휴일(양력 고정 공휴일 + 음력 명절) 자동 표시.
- 메모에 등록한 시간이 되면 알림(풍선 알림 + 알람음).
- 글꼴(캘린더/메모 각각), 색상, 배경(이미지 포함), 셀 간격 등 화면 요소를 세세하게 커스터마이징
  가능.
- Windows 시작프로그램 등록 지원 - 컴퓨터를 켜면 자동으로 실행되게 할 수 있다.

<img width="820" height="720" alt="환경설정 화면 이미지" src="https://github.com/user-attachments/assets/d3209546-f49e-4d84-b82c-679d4fd34f8a" />

