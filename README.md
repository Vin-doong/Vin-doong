# 안녕하세요, Vin-doong입니다 👋

MES(제조실행시스템)를 제조업체에 맞춰 구축하는 **풀스택 개발자**입니다.
화면과 서버 개발부터 **현장 설비 데이터 수집, 예지보전 AI**, 운영 전환과 유지보수까지 맡고 있습니다.

- 🖥 **MES**: Java · Spring Boot · JPA / MyBatis · MariaDB · React · Vite
- 🏭 **설비 데이터·AI**: Python · FastAPI · scikit-learn · Modbus TCP

## 💼 실무 프로젝트

| 프로젝트 | 설명 | 기술 |
| :--: | :-- | :-- |
| [제조업체별 MES 구축](https://github.com/Vin-doong/portfolio/blob/main/mes.md) | 수주 · 자재 · 생산 · 품질 · 납품을 잇는 MES를 업체 요구에 맞춰 개발하고 **운영 전환과 유지보수까지** 담당. 구버전(React 16 · Spring Boot 2)에서 새 버전(React 19 · Spring Boot 4)으로 전환 중.<br>새 버전 **6개 업체 담당, 4곳 운영**. 설비 상태 화면이 멈추는 문제 해결(42초 → 1.2초), 공정검사 목록 조회 시간 단축(3.1초 → 0.5초). 운영 전 1년 치 자료로 15명이 동시에 사용하는 상황을 시험해 느려지는 기능 개선 | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/> <img src="https://img.shields.io/badge/MyBatis · JPA-555555?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"/> <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white"/> |
| [설비 예지보전 AI 시스템](https://github.com/Vin-doong/portfolio/blob/main/predictive-maintenance.md) | 고장 데이터 없이 설비마다 정상 가동 때의 진동을 학습해 이상을 감지하는 서버와 센서 데이터를 직접 수집하는 프로그램. **단독 설계·개발**, 운영 현장 1곳 · 상용 솔루션 비교 1곳 | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/> <img src="https://img.shields.io/badge/XGBoost-EB5424?style=flat-square&logo=xgboost&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Modbus TCP-555555?style=flat-square&logo=&logoColor=white"/> |
| [설비 데이터 수집기](https://github.com/Vin-doong/portfolio/blob/main/iot-collectors.md) | 현장 설비(Modbus TCP · RS-485 · 시리얼 통신)와 파일·DB에서 가동 상태와 생산 데이터를 모아 MES·설비 데이터 서버로 보내는 수집기.<br>11개 업체의 설비 가동 여부를 판단하던 코드(if 문 570줄)를 **설정으로 선택할 수 있는 판단 방식 7종**으로 정리. Modbus 장비는 새 현장도 설정만 추가. 연결이 끊기면 비가동으로 전환하고 재연결 시도 간격을 점차 늘리는 방식(백오프) 적용. Modbus 응답 검증. **모의 장비 13종으로 시험한 결과 잘못된 값 0건**. 2년 치 배치 기록 약 16,000건 누락 없이 적재.<br>**7개 현장 31대 운영** (단독) · 팀 수집기 8개 현장 66대 연동·안정화 참여 · OPC UA 브리지·Python 이식 시험 | <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/> <img src="https://img.shields.io/badge/Modbus TCP-555555?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/RS--485 / Serial-555555?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/OPC UA-0A6EB4?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/Apache POI-D22128?style=flat-square&logo=apache&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> |

> 회사 코드는 공개하지 않으며, 설계와 검증 과정을 [portfolio](https://github.com/Vin-doong/portfolio)에 정리했습니다.

## 🧪 개인 프로젝트

| 프로젝트 | 설명 | 기술 |
| :--: | :-- | :-- |
| [개인 자산관리 · 매매 판단 보조 시스템](https://github.com/Vin-doong/portfolio/blob/main/stock-analyzer.md) | 자산관리(실계좌 대조·공모주·가계부·결산)와 단기 매매 판단(실시간 손절 감시 포함)을 돕는 규칙 기반 명령줄 프로그램(CLI, 조회 전용). 생존 편향을 발견해 상장폐지 종목까지 포함한 12년 치 자료로 재검증. 매매 조건을 "시장도 함께 급락한 날에만 사서 약 1주 보유"로 좁힌 과정 소개. 코드는 계좌 연동 때문에 비공개 | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/> |
| [LAN Racing](https://github.com/Vin-doong/Racing) | FastAPI + WebSocket 실시간 멀티플레이 레이싱 게임. 실제 레이싱 서킷 GPS 데이터를 트랙으로 변환, AI 대전 지원 | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/Canvas-E34F26?style=flat-square&logo=html5&logoColor=white"/> |

## 🎓 교육 과정 · 캡스톤 프로젝트

| 구분 | 프로젝트명 | 프로젝트 설명 | 사용 기술스택 |
| :--: | :--------: | :----------- | :------------ |
| Team | [SuppleIT](https://github.com/Vin-doong/suppleit_docker_final) | 건강기능식품 추천 서비스, Docker 기반 풀스택 개발 및 API 연동 | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/> |
| Team | [QUAKKA-MUZIP](https://github.com/Vin-doong/QUAKKA-MUZIP) | Spotify API 기반 음악 추천 서비스, OpenWeather API 활용 | <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white"/> <img src="https://img.shields.io/badge/EJS-8C8C8C?style=flat-square&logo=ejs&logoColor=white"/> <img src="https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white"/> <img src="https://img.shields.io/badge/OpenWeather-FF7E00?style=flat-square&logo=openweathermap&logoColor=white"/> |
| 캡스톤 | [Smart Fishbowl](https://github.com/Vin-doong/smartfishbowl) | 라즈베리파이 IoT 스마트 어항. 수위·탁도·수온·조도 센서로 모니터링하고 급식·물 순환·물 공급을 자동 제어, 앱 연동. 🏆 **캡스톤 경진대회 우수상** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Raspberry Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white"/> <img src="https://img.shields.io/badge/TCP/IP-1572B6?style=flat-square&logo=w3c&logoColor=white"/> <img src="https://img.shields.io/badge/App Inventor-FF6F00?style=flat-square&logo=appinventor&logoColor=white"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/> |

## 📈 GitHub Stats

<p align="center"><img src="github-metrics.svg" alt="Vin-doong GitHub metrics" /></p>
