<div align="center">

# AutoTEA V2

**Aspen Plus 시뮬레이션 결과를 올리면 장치별 CAPEX·OPEX와 생산단가를 계산해 주는 공정 경제성 평가(TEA) 웹 서비스**

[![demo](https://img.shields.io/badge/demo-tea--calculator.up.railway.app-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://tea-calculator.up.railway.app)

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI_(Python_engine)-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_+_TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

</div>

> 홍익대학교 공정 시스템 최적화 연구실 학부연구생 과정(2025 하반기)에서 기획, 개발, 배포를 혼자 맡은 프로젝트입니다. 이전 버전은 [AutoTEAProject/v1](https://github.com/AutoTEAProject/v1)에 있습니다.

## 왜 만들었나

TEA(Techno-Economic Analysis)는 장치 크기와 장치별 비용식, 물가 상승률로 장치 가격(CAPEX)을 구하고, 에너지·물질 수지로 운영비(OPEX)를 구하는 작업입니다. Aspen Plus의 자동 계산 기능(ATEA)은 오류가 잦아서, 연구실에서는 장치마다 크기와 사용 에너지를 확인해 엑셀에 직접 옮겨 적었습니다. 공정 하나를 평가하는 데 몇 시간이 걸렸고, 공정이 복잡할수록 더 늘었습니다.

## 버전별로 바뀐 것

| 버전 | 형태 | 바꾼 이유 |
|:--|:--|:--|
| v1 초기 | Python, 터미널 입력 | 리포트(.rep)를 파싱해 장치별 CAPEX·OPEX, 운영비 합계, 생산단가까지 출력 |
| v1 개선 | Python, 엑셀 시트 입력 | 연구실 미팅에서 터미널 입력이 불편하다는 의견을 듣고 변경. 공정별 파라미터 시트를 추가해 다른 공정에도 적용 |
| **V2 (이 저장소)** | 웹 서비스 | 석사 연구원에게 도구를 설치해 주면서 VS Code, Git, Python 가상환경 설정이 비개발자에게 진입장벽이라는 걸 확인. 링크 하나로 쓰도록 웹으로 옮김 |

| | 이전 | 지금 |
|:--|:--|:--|
| 평가 시간 | 공정 하나에 몇 시간 | **10분 이내** |
| 입력 | 장치별 값을 엑셀에 수작업 입력 | 리포트에서 추출해 자동 계산 |
| 사용 환경 | 개발 환경 설치 필요 | 설치 없이 브라우저에서 사용 |

작업 시간이 줄면서 장치 크기를 조금씩 바꿔 가며 공정 전체 비용이 어떻게 변하는지 보는 실험이 가능해졌고, 한 석사 연구원은 이 도구로 최적점을 찾는 연구를 해 논문을 썼습니다.

## 사용 흐름

1. Google 계정으로 로그인하고 평가할 케이스(공정)를 만듭니다.
2. **실행** 탭에서 Aspen Plus에서 뽑은 `input.xlsx`와 `input.rep`를 올리면 먼저 장치와 stream 목록만 파싱합니다.
3. **장치비 설정** 탭에서 장치 타입별 비용식을 정합니다. 직접 등록한 수식(FORMULA)과 Aspen이 계산한 값(ASPEN) 중 무엇을 쓸지 고를 수 있고, ASPEN 값이 리포트에 없으면 수식으로 자동 대체됩니다.
4. **Utility 설정**에서 유틸리티 단가를, **Stream 설정**에서 원료(입력)와 제품(출력) stream과 원료 단가를 고릅니다.
5. 계산을 실행하면 결과가 실행 이력에 쌓이고, `output.xlsx`로 내려받을 수 있습니다.

## 구조

```
frontend/  (React + TypeScript + Vite, nginx)
    │  REST, JWT
    ▼
backend/   (Spring Boot)  Google 로그인 검증, JWT 발급, 케이스·설정·실행 이력 관리
    │  HTTP multipart (파일을 요청/응답으로 직접 주고받음)
    ▼
python-engine/  (FastAPI)  /parse 장치·stream 추출, /calculate CAPEX·OPEX 계산과 output.xlsx 생성
    
PostgreSQL     업로드한 입력 파일과 계산 결과 저장, Flyway 마이그레이션(V1 ~ V7)
```

- 계산 로직은 v1에서 검증한 Python 코드(`python-engine/app/engine`)를 그대로 엔진으로 쓰고, 사용자 관리와 설정 저장은 Spring 백엔드가 맡습니다.
- Railway는 서비스끼리 디스크 볼륨을 공유할 수 없어서, backend와 python-engine이 파일을 HTTP로 주고받고 입력과 결과는 Postgres에 저장하도록 설계했습니다.
- python-engine은 공개 URL 없이 Railway 내부 네트워크로만 열려 있습니다.
- 배포 구성(서비스, Dockerfile 빌드, healthcheck, 서비스 간 참조 변수)은 `.railway/railway.ts`에 코드로 관리하고, 비밀값은 파일에 넣지 않았습니다.

## 실행

로컬에서는 Docker Compose로 전체 서비스를 띄웁니다.

```bash
cp infra/.env.example infra/.env   # JWT_SECRET, GOOGLE_CLIENT_ID 등 입력
make          # docker compose -f infra/docker-compose.yml up -d --build
make clean    # 중지
```

배포 방법은 [DEPLOY.md](./DEPLOY.md)에 정리했습니다.
