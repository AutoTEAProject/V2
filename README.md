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

## 실행 가이드

처음 보는 사람도 그대로 따라 할 수 있게 로컬에서 띄우는 과정을 단계별로 적었습니다. 아래 화면은 모두 Ubuntu에서 실제로 실행해 찍은 것입니다. macOS와 Windows(WSL2)에서도 명령은 같습니다.

### 준비물

| 도구 | 설치 | 확인 명령 |
|:--|:--|:--|
| Git | macOS는 `xcode-select --install`, Ubuntu는 `sudo apt install git` | `git --version` |
| Docker Desktop (Docker Compose 포함) | [docker.com](https://www.docker.com/products/docker-desktop/)에서 설치 후 실행 | `docker compose version` |
| make | macOS는 Git과 함께 설치됨, Ubuntu는 `sudo apt install make` | `make --version` |

Java, Node.js, Python은 따로 설치하지 않아도 됩니다. 백엔드, 프런트엔드, 계산 엔진, DB가 모두 Docker 컨테이너 안에서 빌드되고 실행됩니다.

### 1단계. 코드 받기

```bash
git clone https://github.com/AutoTEAProject/V2.git autotea-v2
cd autotea-v2
```

<img src="https://github.com/user-attachments/assets/946a0450-de13-4664-9a13-5de69e5fba06" width="720" alt="1단계: git clone">

### 2단계. 환경 변수 파일 만들기

예시 파일을 복사해 `infra/.env`를 만듭니다.

```bash
cp infra/.env.example infra/.env
```

<img src="https://github.com/user-attachments/assets/c2a35bc2-f12b-440c-8017-463827f3822e" width="720" alt="2단계: .env 복사 후 내용">

`infra/.env`를 편집기로 열어 아래 세 줄을 채웁니다.

| 항목 | 넣을 값 |
|:--|:--|
| `JWT_SECRET` | `openssl rand -base64 48` 실행 결과 (32바이트 이상 무작위 문자열) |
| `GOOGLE_CLIENT_ID` | Google Cloud Console에서 만든 OAuth 클라이언트 ID (웹 애플리케이션). 승인된 JavaScript 출처에 `http://localhost:5174`를 추가 |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5174` (Docker로 띄운 프런트엔드 주소. 예시 파일의 5173은 `npm run dev`로 따로 띄울 때 주소) |

<img src="https://github.com/user-attachments/assets/7df43022-f864-4292-bbe9-a1f5ca2e7160" width="720" alt="2단계: 채운 값 확인">

### 3단계. 전체 서비스 띄우기

```bash
make
```

처음에는 이미지 내려받기와 빌드 때문에 몇 분 걸립니다. 마지막에 컨테이너 4개가 모두 `Started`로 바뀌면 끝난 것입니다.

<img src="https://github.com/user-attachments/assets/528e37cb-0f37-4859-a3f1-c39d9e8a1b95" width="720" alt="3단계: make 실행 결과">

### 4단계. 제대로 떴는지 확인하기

```bash
docker compose -f infra/docker-compose.yml ps
```

`db`, `python-engine`은 `healthy`, `backend`, `frontend`는 `Up`이면 정상입니다.

<img src="https://github.com/user-attachments/assets/3184da4f-5ba3-42ea-9a1f-9137f4afc89b" width="720" alt="4단계: 컨테이너 상태">

백엔드는 헬스체크 주소로 확인합니다. `"status":"UP"`이 나오면 됩니다.

```bash
curl http://localhost:8081/actuator/health
```

<img src="https://github.com/user-attachments/assets/82228548-8674-45e3-98fd-acf43129bcfd" width="720" alt="4단계: 헬스체크">

백엔드 로그에서 `Started BackendApplication`이 보이면 DB 마이그레이션까지 끝난 상태입니다.

```bash
docker compose -f infra/docker-compose.yml logs backend
```

<img src="https://github.com/user-attachments/assets/1e060536-53c3-4a31-8aee-51f7bf285f31" width="720" alt="4단계: 백엔드 기동 로그">

| 주소 | 용도 |
|:--|:--|
| http://localhost:5174 | 웹 화면 (프런트엔드) |
| http://localhost:8081 | 백엔드 API |
| localhost:5432 | PostgreSQL (DB 이름, 계정, 비밀번호 모두 `autotea`) |

### 5단계. 로그인

브라우저에서 http://localhost:5174 를 열고 **Google 계정으로 로그인**을 누릅니다.

<img src="https://github.com/user-attachments/assets/3581416a-42d5-4011-bb20-7e7132646e97" width="720" alt="5단계: 로그인 화면">

> 아래 6~8단계 화면은 구글 로그인을 거치지 않고 DB에 넣은 테스트 사용자(`README 데모`)로 찍었습니다. 직접 실행할 때는 2단계에서 넣은 OAuth 클라이언트로 로그인하면 같은 화면이 나옵니다.

### 6단계. 프로젝트(공정) 만들기

로그인하면 프로젝트 목록이 나옵니다. 처음에는 비어 있습니다.

<img src="https://github.com/user-attachments/assets/64cc4a8a-1f5a-472e-82e3-8e81898cfe88" width="860" alt="6단계: 빈 프로젝트 목록">

이름과 설명을 적고 **프로젝트 생성**을 누릅니다.

<img src="https://github.com/user-attachments/assets/a2feb644-cfaa-4805-ab91-4518147f7733" width="860" alt="6단계: 프로젝트 입력">

목록에 새 프로젝트가 생기면 이름을 눌러 들어갑니다.

<img src="https://github.com/user-attachments/assets/e8b76ed9-0260-465c-b05f-ce36addd7370" width="860" alt="6단계: 프로젝트 생성됨">

### 7단계. 탭별 설정

프로젝트 화면에는 탭이 네 개 있습니다.

**실행** 탭에서는 Aspen Plus에서 뽑은 `input.xlsx`와 `input.rep`를 골라 **업로드 및 장치 파싱**을 누릅니다. 먼저 장치와 stream 목록만 읽어 오고, 아래 실행 이력에 기록이 쌓입니다.

<img src="https://github.com/user-attachments/assets/ac64d542-888e-4631-a949-832524f12c52" width="860" alt="7단계: 실행 탭">

**장치비 설정** 탭에서는 장치 타입(가열기, 열교환기, 압축기, 반응기)마다 쓸 비용식과 기본 수식을 고릅니다. 직접 등록한 수식 대신 Aspen Plus 계산값을 쓰도록 바꿀 수도 있고, **+ 새 수식 추가**로 수식을 늘릴 수 있습니다.

<img src="https://github.com/user-attachments/assets/102bb884-23bb-458c-b769-41d43733cce6" width="860" alt="7단계: 장치비 설정 탭">

**Utility 설정** 탭에서는 냉각수, 가열, 전력, 스팀 단가를 고치고, 장치 타입별로 어떤 utility를 계산에 넣을지 고릅니다. 단가는 모든 프로젝트에 같이 적용됩니다.

<img src="https://github.com/user-attachments/assets/d86da7d9-7d62-4d46-9633-1ddfb698408f" width="860" alt="7단계: Utility 설정 탭">

**원료/제품 설정** 탭에서는 연간 가동 시간과 감가상각 내용연수를 정하고, 파일을 올린 뒤에는 원료(입력)와 제품(출력) stream과 원료 단가를 고릅니다.

<img src="https://github.com/user-attachments/assets/05adb593-eaaf-4870-b20d-5e502e9d145f" width="860" alt="7단계: 원료/제품 설정 탭">

### 8단계. 계산하고 결과 받기

설정을 저장한 뒤 **실행** 탭의 실행 이력에서 계산을 돌리면, 끝난 실행에서 `output.xlsx`를 내려받을 수 있습니다.

> 연구실 공정 데이터는 공개할 수 없어서 `input.xlsx`, `input.rep`를 올린 뒤의 화면과 결과 파일은 캡처하지 않았습니다. 두 파일은 Aspen Plus 시뮬레이션에서 내보낸 결과(엑셀)와 리포트(.rep)이고, 이름을 꼭 `input.xlsx`, `input.rep`로 맞춥니다.

### 9단계. 끄기

```bash
make clean     # 컨테이너 끄기 (DB 데이터는 볼륨에 남음)
make fclean    # 컨테이너와 DB 볼륨, 빌드한 이미지까지 삭제
```

<img src="https://github.com/user-attachments/assets/9a937841-a504-4262-893a-a178a5ab4c30" width="720" alt="9단계: make clean">

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| `make` 할 때 `JWT_SECRET must be set` 또는 `GOOGLE_CLIENT_ID must be set` | `infra/.env`에 값이 비어 있습니다. 2단계를 다시 확인합니다. |
| 화면은 뜨는데 로그인 뒤 목록을 못 불러옴 | 백엔드가 프런트엔드 주소를 허용하지 않은 경우입니다. `CORS_ALLOWED_ORIGINS`가 `http://localhost:5174`인지 확인하고 `make`를 다시 실행합니다. |

배포 방법은 [DEPLOY.md](./DEPLOY.md)에 정리했습니다.
