# Week 13 – Docker 실습

## 1. 프로젝트 개요

웹서비스설계 13주차 Docker 실습 과제입니다. Nginx 기반 정적 웹 서비스를 구축하고 이미지와 컨테이너의 관계, 포트 매핑, 파일 시스템 격리, 컨테이너 생명주기 및 이미지 버전 관리를 실습하였습니다.

## 2. 개발 환경

- OS: Windows
- Docker Desktop: 4.101.0
- Docker Engine: 29.10.1
- Base Image: nginx:1.28-alpine
- Shell: PowerShell

## 3. 프로젝트 구성

- Dockerfile: Docker 이미지 빌드 설정
- .dockerignore: 빌드 컨텍스트 제외 설정
- index.html: 정적 웹페이지
- README.md: 프로젝트 설명 및 실행 방법

## 4. 실행 방법

이미지 빌드:

```bash
docker build -t wsd13ko:v2 .
```

컨테이너 실행:

```bash
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저 접속:

http://127.0.0.1:18383

실행 상태 및 로그 확인:

```bash
docker ps
docker logs wsd13ko-v2
docker port wsd13ko-v2
```

## 5. 버전 변경 이력

| 버전 | 변경 사항 |
|---|---|
| v1 | 초기 정적 웹페이지 구현 및 이미지 빌드 |
| v2 | index.html의 릴리스 문구를 v1에서 v2로 변경하고 새로운 이미지 빌드 |

기존 v1 컨테이너는 로컬 HTML 파일을 수정하거나 v2 이미지를 빌드해도 영향을 받지 않는 것을 확인하였습니다.

현재 저장소의 index.html은 최종 v2 버전입니다.

## 6. 실습 결과

- Docker 이미지 빌드 및 컨테이너 실행
- HTTP 요청 로그 및 포트 매핑 확인
- 컨테이너 중지 및 시작
- 동일 이미지 기반 컨테이너 간 파일 시스템 격리 확인
- 재시작과 삭제 후 재생성의 차이 확인
- v1 및 v2 이미지 비교
- 실습 자원 정리

## 7. 자원 정리

```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

세부 실습 결과 및 증거 화면은 별도로 제출한 PDF 보고서에 첨부하였습니다.
