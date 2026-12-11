# 안녕하세요, Vin-doong입니다 👋

MES(제조실행시스템) 회사에서 고객사별 MES를 구축하는 **풀스택 개발자**입니다.
그중 **설비 데이터 수집과 예지보전 AI**를 중점적으로 맡고 있습니다.

- 🖥 **MES**: Java · Spring Boot · JPA / MyBatis · MariaDB · React · Vite
- 🏭 **설비 데이터·AI**: Python · FastAPI · scikit-learn · Modbus TCP

## 💼 실무 프로젝트

| 프로젝트 | 설명 | 기술 |
| :--: | :-- | :-- |
| [설비 예지보전 AI 시스템](https://github.com/Vin-doong/portfolio/blob/main/predictive-maintenance.md) | 고장 데이터 없이 설비별 "정상"을 학습하는 진동 이상탐지 서버와 센서 직수집기. **단독 설계·개발**, 운영 현장 1곳 · 상용 솔루션 비교 1곳 | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/> <img src="https://img.shields.io/badge/XGBoost-EB5424?style=flat-square&logo=xgboost&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Modbus TCP-555555?style=flat-square&logo=&logoColor=white"/> |
| [설비 데이터 수집기](https://github.com/Vin-doong/portfolio/blob/main/iot-collectors.md) | 현장 설비(Modbus TCP · RS-485 · 시리얼 통신)와 파일·DB 등 다양한 소스에서 가동 상태와 생산 데이터를 모아 MES·설비 데이터 서버로 보내는 수집기.<br>업체 11곳마다 코드에 박혀 있던 가동 판단(if 문 570줄)을 **설정 기반 판단 방식 7종**으로 재구성해 새 현장은 설정만 추가. 재연결 백오프·끊김 시 비가동 전환·Modbus 응답 검증으로 **가짜 장비 13종 시험 잘못된 값 0건**, 2년치 배치 기록 약 16,000건 누락 없이 적재.<br>**5개 현장 21대 운영** (단독) · 팀 수집기 8개 현장 66대 연동·안정화 참여 · OPC UA 브리지·Python 이식 시험 | <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/> <img src="https://img.shields.io/badge/Modbus TCP-555555?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/RS--485 / Serial-555555?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/OPC UA-0A6EB4?style=flat-square&logo=&logoColor=white"/> <img src="https://img.shields.io/badge/Apache POI-D22128?style=flat-square&logo=apache&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> |

> 회사 코드는 공개하지 않으며, 설계와 검증 과정을 [portfolio](https://github.com/Vin-doong/portfolio)에 정리했습니다.

## 🧪 개인 프로젝트

| 프로젝트 | 설명 | 기술 |
| :--: | :-- | :-- |
| [개인 자산관리 · 매매 판단 보조 시스템](https://github.com/Vin-doong/portfolio/blob/main/stock-analyzer.md) | 실계좌 대조·공모주·가계부·결산 같은 자산관리와 단기 매매 판단(실시간 손절 감시 포함)을 돕는 규칙 기반 CLI(조회 전용). 생존 편향을 찾아 상장폐지 포함 12년치로 재검증하고 "시장이 같이 급락한 날에만 사서 약 1주 보유"로 좁힌 과정 중심. 코드는 계좌 연동 때문에 비공개 | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/> |
| [LAN Racing](https://github.com/Vin-doong/Racing) | FastAPI + WebSocket 실시간 멀티플레이 레이싱 게임. 실제 레이싱 서킷 GPS 데이터를 트랙으로 변환, AI 대전 지원 | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/Canvas-E34F26?style=flat-square&logo=html5&logoColor=white"/> |

## 🎓 교육 과정 · 캡스톤 프로젝트

| 구분 | 프로젝트명 | 프로젝트 설명 | 사용 기술스택 |
| :--: | :--------: | :----------- | :------------ |
| Team | [SuppleIT](https://github.com/Vin-doong/suppleit_docker_final) | 건강기능식품 추천 서비스, Docker 기반 풀스택 개발 및 API 연동 | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/> |
| Team | [QUAKKA-MUZIP](https://github.com/Vin-doong/QUAKKA-MUZIP) | Spotify API 기반 음악 추천 서비스, OpenWeather API 활용 | <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white"/> <img src="https://img.shields.io/badge/EJS-8C8C8C?style=flat-square&logo=ejs&logoColor=white"/> <img src="https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white"/> <img src="https://img.shields.io/badge/OpenWeather-FF7E00?style=flat-square&logo=openweathermap&logoColor=white"/> |
| 캡스톤 | [Smart Fishbowl](https://github.com/Vin-doong/smartfishbowl) | 라즈베리파이 IoT 스마트 어항. 수위·탁도·수온·조도 센서로 모니터링하고 급식·물 순환·물 공급을 자동 제어, 앱 연동. 🏆 **캡스톤 경진대회 우수상** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Raspberry Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white"/> <img src="https://img.shields.io/badge/TCP/IP-1572B6?style=flat-square&logo=w3c&logoColor=white"/> <img src="https://img.shields.io/badge/App Inventor-FF6F00?style=flat-square&logo=appinventor&logoColor=white"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/> |

## 📈 GitHub Stats

<p align="center"><img src="github-metrics.svg" alt="Vin-doong GitHub metrics" /></p>
