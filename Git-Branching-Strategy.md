## Github-flow
![image](https://user-images.githubusercontent.com/79739512/182026720-e7eb9c38-312b-4c25-a8d0-7dd453266d3d.png)

### 진행 방식
1. main 브랜치의 배포 상태 유지

> main 브랜치는 항상 최신 상태 유지, stable 상태로 product에 배포되는 브랜치

![image](https://user-images.githubusercontent.com/79739512/182026821-62054c45-4bd8-44c2-af36-da187162449a.png)

2. 명확한 브랜치 네이밍

> issue와 연결하여 브랜치 네이밍을 정하고 이슈 번호를 네이밍에 함께 부여한다.
> 예시) ```feature/1```

![image](https://user-images.githubusercontent.com/79739512/182026829-b33ae564-6cf3-44ce-ac9d-c98e18634242.png)

3. remote 저장소에 있는 브랜치로 수시로 push

> 다른 사람들의 Work 상태를 체크하고 문제 발생시 소스를 다운 받아 바로 작업할 수 있도록 한다.

4. 피드백이나 도움이 필요할 때, merge 준비가 완료된 상태일때 PR을 생성

> 코드 공유 및 리뷰

![image](https://user-images.githubusercontent.com/79739512/182027045-b0e2b255-bd79-4c37-bfa2-05175a78d03c.png)

5. 기능에 대한 리뷰 및 논의 완료 후 main으로 바로 merge

> 충분한 논의를 거친 후에 merge 해야한다.

![image](https://user-images.githubusercontent.com/79739512/182027084-6255e9e3-dea0-48a4-8f0a-4cb8893e8be9.png)

6. main으로 merge후에 즉시 배포 상태를 유지

> 자동 배포를 설정한다.

![image](https://user-images.githubusercontent.com/79739512/182027127-e3e44bbe-ff99-48bc-9791-060c1008292f.png)



