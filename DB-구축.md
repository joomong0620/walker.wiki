# 📌 DB 구축
스마트 안전 보행기 시스템의 모든 센서·AI 감지·사용자 데이터를 통합 관리하기 위해<br>
PostgreSQL 기반 데이터베이스를 설계하고 구축하였다. <br>
본 페이지는 ERD, 테이블 구조, 실제 구축 코드, 연동 방식까지 정리한 문서이다.\


---


## 📄 ERD 구성
**Users** : 사용자(고령자) 정보<br>
**Guardians** : 보호자 정보<br>
**Walker** : 보행기 장치 정보<br>
**Obstacle / Pothole / Lane** : YOLO 감지 데이터<br>
**HeartRate** : 심박 센서 데이터<br>
**Accelerometer** : 가속도 센서 데이터(낙상/경사 판단)<br>
**GPS** : 실시간 위치 데이터<br>
**ActivityTime** : 활동 시간 누적 데이터<br>


## ⌨️ code
<details>
<summary>freeBoard.Controller</summary>

```
class User(Base):
    __tablename__ = "users"
    user_id = Column(String(100), primary_key=True)
    name = Column(String(25))
    contact = Column(String(25))
    birth = Column(String(25))

class Guardian(Base):
    __tablename__ = "guardians"
    guardian_id = Column(String(100), primary_key=True)
    name = Column(String(25))
    contact = Column(String(25))
    birth = Column(String(25))
    user_id = Column(String(100))


```
</details>

## 🔎 View
<details>
<summary>Image</summary>

<img width="1420" height="972" alt="보행기" src="https://github.com/user-attachments/assets/dd3f1126-9c71-434b-9f23-5674b0933ae3" />


</details>


