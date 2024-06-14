# 1. ⚙️ Prometheus / Grafana의 역할

<div align="center">

|Prometheus|Grafana|
|:---:|:---:|
|<img src="https://github.com/mini-xi/ittyreadme/blob/a6bd6a757e8aa88db9c62752b6ceccd5519cacff/img/prometheus.png"/>|<img src="https://github.com/mini-xi/ittyreadme/blob/a6bd6a757e8aa88db9c62752b6ceccd5519cacff/img/grafana.png"/>|
|오픈 소스 모니터링 및 알림 도구. 시스템과 서비스의 성능을 실시간으로 감시하며, 주로 시간에 따른 데이터 포인트들을 수집하는 시계열 데이터베이스 형태로 작동. 다양한 설정 가능한 알림 규칙을 통해 문제가 발생했을 때 경고를 보낼 수 있음|다양한 데이터 소스를 연동하여 시각적으로 데이터를 보여주는 대시보드 및 그래픽 도구. Prometheus, InfluxDB 등과 같은 여러 모니터링 도구의 데이터를 통합하여 사용자가 시각적으로 이해하기 쉬운 그래프, 차트 등을 생성.|
</div>

<b> 프로메테우스는 실시간으로 서비스의 핵심 지표를 수집 및 저장, Grafana는 이 데이터를 시각적 대시보드로 변환해 관리자가 서비스 상태를 쉽게 모니터링. 시스템의 CPU, 메모리, 네트워크 사용량 등을 지속적으로 추적하며, 문제 발생 시 Slack을 통해 즉각적인 알림을 HOTELITY 관리자에게 제공.</b>

### 🔴 Error 발생 시

<b>Error 발생(ex: 과부하) 시에는 Slack으로 알림</b>
<div align="center">
	<img src="https://github.com/mini-xi/ittyreadme/blob/57d18277934536ec1be73660e8aa900c4cbcb4b9/img/%EC%83%81%ED%83%9C%EC%A1%B0%ED%9A%8C.png"/><br>
	→ Grafana로 상태 조회<br><br>
	<img src="https://github.com/mini-xi/ittyreadme/blob/57d18277934536ec1be73660e8aa900c4cbcb4b9/img/L_jenkinsR_server.png"/><br>
	→ Left(왼쪽)는 Jenkins, Right(오른쪽)는 Server를 나타냄<br><br>
	<img src="https://github.com/mini-xi/ittyreadme/blob/57d18277934536ec1be73660e8aa900c4cbcb4b9/img/testAlert.png"/><br>
        → Slack으로 오는 Test Alert. 추후에 오류에 대한 메세지(알림) 내용 추가 가능

</div>


# 2. Prometheus

<aside>
💡 Prometheus는 시스템 모니터링 및 경고 툴킷이며, 이를 사용하여 매트릭 수집 및 대시보드 구축이 가능하다. 실시간으로 시스템의 상태를 모니터링하고, 다양한 지표를 수집하여 시스템의 안정성과 성능을 보장 하기 위함이다.

</aside>

## 2.1. manifest 파일 생성</b><br>

- Prometheus 디렉토리 생성
- Kubernetes 실행을 위한 yml 파일 작성
    
    [prometheus-configmap.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/prometheus-configmap.yml)
    
    - 현재 이 시스템에서는 Backend와 Jenkins Server 모니터링을 진행함.
    
    ```yaml
        scrape_configs:
          - job_name: prometheus
            metrics_path: '/actuator/prometheus'
            static_configs:
              - targets: ['10.1.1.67:8888']       
    
          - job_name: jenkins
            metrics_path: '/prometheus/'
            static_configs:
              - targets: ['083f-183-109-114-170.ngrok-free.app']
            scheme: https
    ```
    
    - Backend 서버를 k8s로 실행시킨 후 kubectl describe {backend pods 이름}을 통해 IP를 확인함.
    - 해당 IP를 prometheus.static_configs.targes 쪽에 port 8888로 수정함.
    - jenkins 서버 모니터링을 위해 imac위에서 동작하고 있는 jenkins를 ngrok을 통해 주소를 Backend서버 targets 수정한것 처럼 수정한다.
    
    [prometheus-service.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/prometheus-service.yml)
    
    [prometheus-deployment.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/prometheus-deployment.yml)
    
    - service 파일에 다음과 같이 IP를 설정함
    - Backend Server에서 192.168.0.31:6379를 이용하여 서로 통신 가능 하게 적용

## 2.2. Kubernetes Prometheus 실행</b><br>

```bash
kubectl apply -f prometheus/
```

- redis 디렉토리 밖에서 위와 같은 명령어를 실행 하면 3개의 .yml 파일이 실행 됨

## 2.3. 실행 확인</b><br>

- 브라우저 환경에서 localhost:30090을 실행함.
- targets에 들어가 jenkins, backend가 configmap에서 설정한 주소로 접근이 가능한지 확인함

---

# 3. Grafana

<aside>
💡 시계열 매트릭 데이터를 시각화 하는데 가장 최적화된 대시보드를 제공해주는 오픈소스 툴킷. Prometheus에서 전달한 데이터를 대시보드에 시각적으로 표현함으로써, 관리자는 실시간으로 서비스의 상태를 확인하고 이상 현상을 즉시 파악 가능 함.

</aside>

## 3.1. manifest 파일 생성</b><br>

- grafana 디렉토리 생성
- Kubernetes 실행을 위한 yml 파일 작성
    
    [grafana-volume.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/grafana-volume.yml)
    
    - 애플리케이션 설정을 저장하는 데 사용되는 리소스
    
    [grafana-deployment.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/grafana-deployment.yml)
    
    [grafana-service.yml](https://github.com/mini-xi/ittyreadme/blob/d8ae941750f53d7537c904012273f5476bf30c9c/yml/grafana-service.yml)
    

## 3.2. Kubernetes Redis 실행</b><br>

```bash
kubectl apply -f grafana/
```

- redis 디렉토리 밖에서 위와 같은 명령어를 실행 하면 3개의 .yml 파일이 실행 됨

## 3.3. Dashboards 생성</b><br>

- localhost:30000으로 접속함.
- Prometheus에서 데이터를 전송받기 위해 data source → prometheus 클릭
- kubectl describe {prometheus pod 이름}을 통해 알아낸 ip주소를 작성한다.
    - http://{pod 주소}:9090
- Dashboards 새성 imports를 통해 모니터링 대시보드를 생성 가능 함.
    - 19004 → Spring Boot 3.x Statistics
    - 12646 → Jenkins


