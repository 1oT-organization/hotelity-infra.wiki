# 1. Jenkins

- 💡 Jenkins는 지속적인 통합(Continuous Integration, CI) 및 지속적인 전달(Continuous Delivery, CD)를 가능하게 하는 오픈 소스 자동화 도구. 소프트웨어 개발 및 배포 프로세스를 자동화하여 개발자 및 팀이 효율적으로 작업할 수 있는 환경을 구축하기 위해 적용함.

# 2. ArgoCD
- 💡 


## 2. Jenkins를 통한 Pipeline 구축, CI/CD(요약)


<b>Jenkins Schedule 및 구현</b>

1. Jenkins 설치: Jenkins를 서버에 설치. 이를 통해 공식 웹사이트에서 다운로드 가능한 패키지나 컨테이너 이미지를 사용<br>
- 필수 플러그인 설치: Git, Maven, Docker, Slack Notification...<br>
 
2. 소스 코드 관리<br>
- 저장소 연결: GitHub, Bitbucket 등의 소스 코드 저장소와 Jenkins를 연결. 웹훅(webhook)을 설정하여 소스 코드에 변경이 발생할 때마다 Jenkins가 자동으로 빌드를 트리거.<br>

3. 빌드 트리거<br>
- 스케줄 설정: Jenkins의 빌드 트리거 기능을 사용하여, 정기적으로 빌드가 실행되도록 스케줄을 설정.<br>
- 푸시 트리거: 소스 코드가 변경될 때마다 자동으로 빌드가 시작되도록 설정.<br>

4. 빌드 파이프라인 구성<br>
- 파이프라인 스크립트 작성: Jenkinsfile을 작성하여 빌드, 테스트, 배포의 각 단계를 코드로 정의. Declarative Pipeline 또는 Scripted Pipeline 방식을 사용. ITTY 서비스는 "Declarative Pipeline"을 사용(Declarative Pipeline: 구조화된 문법을 사용, 각 파이프라인은 stages와 steps로 구성)<br>
- 다단계 빌드 파이프라인: 빌드, 테스트, 배포를 단계별로 나누어 각 단계에서의 성공 여부에 따라 다음 단계를 실행하거나 중단.<br>

5. 배포 자동화<br>
- 컨테이너화 및 배포: Docker, Kubernetes 등을 사용하여 애플리케이션을 컨테이너화하고, 자동으로 프로덕션 환경에 배포.<br>

6. 모니터링 및 알림<br>
- 모니터링 도구 통합: Prometheus, Grafana 등을 사용하여 애플리케이션의 성능을 실시간으로 모니터링.<br>
- 알림 설정: Slack, 이메일 등을 통해 이슈에 대해서 알림을 받아볼 수 있음.<br>