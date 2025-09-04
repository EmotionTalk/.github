# 🗨️ EmotionTalk - Backend & Frontend  

2024 안동대학교 캡스톤 디자인에 참가해 **대상**을 받은 EmotionTalk 코드입니다.  
EmotionTalk은 지적 장애인이 채팅을 통해 자신의 감정을 분석하고 피드백을 받을 수 있도록 돕는 **AI 기반 채팅 웹 서비스**입니다.  
**Spring Boot**를 활용하여 백엔드를 구축하였으며, **OpenAI API**를 이용해 감정 분석 및 적절한 대화 피드백을 제공합니다.  

<img width="900" alt="스크린샷 2024-10-07 오전 1 33 52" src="https://github.com/user-attachments/assets/0f13259d-54b9-45d0-9b69-5e2cf4ccf696" />

## 📌 프로젝트 소개  

EmotionTalk은 지능이 낮은 지적 장애인이 채팅을 하면서 자신의 감정을 분석하고, 이에 대한 피드백을 받을 수 있도록 설계된 서비스입니다.  
또한, 상대방의 채팅 감정을 분석하고 이에 대한 적절한 대응 방법을 제안하여 원활한 소통을 돕습니다.  

## ⏳ 개발 기간  

🗓 **2024.03.02 ~ 2024.08.01**  
- AI 감정 분석 및 피드백 기능 개발  
- OpenAI API 연동  
- JWT 기반 인증 및 보안 구현  
- 채팅 기능 및 메시지 저장  
- 감정 분석 모델 개선  
- WebSocket 기반 실시간 채팅 기능 구현  

## 🛠 기술 스택  

### ✅ Backend  
- **프레임워크:** Spring Boot  
- **데이터베이스:** MySQL (SQL) / MongoDB (NoSQL)  
- **ORM:** Spring JPA  
- **보안:** Spring Security, JWT  
- **AI 서비스:** OpenAI API  

### ✅ Frontend  
- **프레임워크:** React  
- **인증 및 보안:** JWT  
- **채팅:** WebSocket (Socket.io)  
- **스타일링:** Styled-components  
- **날짜 및 시간 처리:** moment, date-fns  
- **알림 및 UI 개선:** react-toastify  

## 🔥 주요 기능  

✅ **채팅 메시지 감정 분석 및 피드백 제공**  
✅ **상대방 감정 분석 및 적절한 대화 방법 추천**  
✅ **JWT 기반 인증 및 보안**  
✅ **사용자 관리 (회원가입, 로그인, 권한 관리 등)**  
✅ **WebSocket을 이용한 실시간 채팅 기능**  

## 📊 ERD

![erd](https://github.com/user-attachments/assets/d10c3218-3ba3-42e5-be6d-c93fa975a640)

## 👥 개발팀  

<table>
  <tr>
    <th>역할</th>
    <th>이름</th>
    <th>담당 업무</th>
  </tr>
  <tr>
    <td>🏆 Team Leader</td>
    <td><b>권건표</b></td>
    <td>AI Server 개발, 프로젝트 총괄</td>
  </tr>
  <tr>
    <td>⚙️ Backend Developer</td>
    <td><b>홍윤기</b></td>
    <td>Backend Server & Frontend 일부 개발</td>
  </tr>
  <tr>
    <td>🎨 Frontend Developer</td>
    <td><b>남주영</b></td>
    <td>Frontend Server & Web Design</td>
  </tr>
  <tr>
    <td>🖥️ Frontend Developer</td>
    <td><b>이유진</b></td>
    <td>Frontend Server 개발</td>
  </tr>
</table>

---

<div align="center">
  <h3>💝 EmotionTalk과 함께 더 나은 소통을 시작해보세요!</h3>
  <p>Made with ❤️ by EmotionTalk Team</p>
</div>
