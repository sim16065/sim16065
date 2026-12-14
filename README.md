<br/>

<div align="center">

# 강승민

<sub>B A C K E N D　 D E V E L O P E R　 /　 C L O U D　 E N G I N E E R</sub>

<br/>

세상을 더 많이 알아야 세상을 바라보는 관점도 넓어진다고 생각합니다.<br/>
기술과 경험, 그리고 일상 속에서<br/>
새로운 가능성을 탐색 중입니다.

<br/><br/>

<img width="340" height="30" alt="" src="https://github.com/user-attachments/assets/409efa5c-0956-45a2-8e5c-fd4f2024afa8"/>

<br/><br/>

## Projects

<sub>만들어 온 것들</sub>

</div>

<br/>


### Ommia

<sub>2026.06 ~ 2026.08</sub><br/>
<sub>패션 커뮤니티 · 개인 프로젝트</sub><br/>
<sub>Java 21 · Spring Boot · JPA · MySQL</sub>

<br/>

Java와 Spring Boot를 공부하며 시작한 프로젝트입니다.
아직 해보고 싶은 것들이 남아 있어 프로젝트를 이어가고 있습니다.

<details>
<summary>프로젝트 회고</summary>

<br/>

#### 패션 커뮤니티를 만들게 된 이유

당시 패션 관련 회사의 컬처핏 관련 홍보 책자를 읽다가 문득 패션 커뮤니티를 만들어 보고 싶다는 생각이 들었습니다.

Java를 이론으로만 공부하다 실제 프로젝트에 사용한 것은 처음이었습니다. 특히 JPA라는 ORM 기술이 신기했고, 트랜잭션이라는 개념은 이해하기까지 꽤 오랜 시간이 걸렸습니다.

기존 백엔드 개발 경험 덕분에 새로운 언어와 프레임워크를 알아가는 과정은 즐거웠습니다. 다만 공부와 개발을 병행하다 보니 처음에 해보고 싶었던 것들을 모두 구현하지는 못했습니다.

<br/>

#### 백엔드에서 인프라까지

AWS를 사용해 본 경험은 있었지만, 이전에는 Public과 Private Subnet의 구분이나 보안 그룹 설정에 대해 깊이 고민하지 않았습니다. 지금 돌이켜 보면 꽤 아찔한 구성으로 서비스를 운영했던 것 같습니다.

이번에는 서버를 최대한 외부에 노출하지 않는 방향으로 인프라를 구성했습니다. 그러다 보니 Private Subnet에 위치한 서버에서 컨테이너 이미지를 가져오지 못하는 문제도 발생했는데요. 외부 접근은 제한하면서 필요한 통신은 어떻게 허용할 수 있을지 많이 고민했습니다.

CPU와 메모리를 인프라 자원이라는 관점에서 본격적으로 공부한 것도 이때였습니다. 한 달여 동안 Kubernetes를 공부했고, 실제로 클러스터를 구성하는 데에도 상당한 시간이 걸렸습니다.

재미있었던 것은 수강생마다 30만 원의 서버 비용을 지원받았는데, 생각보다 그 안에서 인프라를 운영하는 일이 쉽지 않았다는 점입니다. 저는 어떻게든 30만 원 안에서 마무리했습니다. 덕분에 AWS 청구서를 꽤 자주 들여다봤던 기억이 납니다.

<br/>

#### 아직 끝나지 않은 프로젝트

매일 새로운 것을 배우고 다양한 사람들과 어울리면서 제 에너지를 일정하게 유지하고 규칙에 적응하는 것도 기술을 배우는 것만큼이나 어려웠습니다. 나름 적응하고 나니 편해졌는데 역시 사람은 적응의 동물인가 봅니다. 저도 놀랐어요.

<br/>

</details>

<br/>

**핵심 기여**

- 조회수 Lost Update 재현 및 원자적 UPDATE 쿼리 적용
- 중복 좋아요 요청에 대한 동시성 처리
- Kubernetes, Helm, Argo CD 기반 GitOps 배포 환경 구성

<br/><br/>

<br/><br/>


### [KGB](https://kguidebook.site/about)

<sub>2026.08 ~ 2026.11</sub><br/>
<sub>AI 여행 가이드북 · 클라우드 인프라 담당</sub><br/>
<sub>AWS ECS on EC2 · Terraform · k6</sub>

<br/>

국내 여행 정보를 제공하고, AI로 개인 맞춤형 가이드북을 생성하는 서비스입니다. 6명 팀(AI 2·풀스택 2·클라우드 2)에서 클라우드 담당으로 Terraform 기반 AWS 인프라를 맡았습니다.

<details>
<summary>프로젝트 회고</summary>

<br/>

#### 각자의 관심사에서 시작된 프로젝트

일주일이라는 짧은 시간 안에 기획을 마쳐야 했습니다. 무엇을 만들지 고민하다가 팀원들이 각자 좋아하는 것들을 돌아가며 회고했고, 그 요소들을 하나씩 모아 지금의 프로젝트를 구상했습니다.

AI를 활용한 서비스를 만들어 보는 것도 처음이었기에 개인적으로 꽤 흥미로운 주제였습니다.

<br/>

#### 기술을 선택하고, 그 이유를 설명하는 일

그동안 해커톤과 여러 활동을 경험하면서 처음 만나는 사람들과 의견을 맞춰가는 일에도 조금씩 익숙해졌습니다.

하지만 최종 프로젝트는 정말이지 정신이 없었습니다. PL 미팅, PM 미팅, 매주 진행되는 타운홀 발표에 주말 팀 미팅까지. 어떤 기술을 선택했고, 왜 그렇게 구성했는지 끊임없이 설명해야 했습니다.

왕복 네 시간의 통학과 부족한 수면이 이어지면서 체력적으로도 쉽지 않은 시기였습니다.

이 과정에서 제가 기술을 이해하는 데 시간이 오래 걸리고, 이해한 내용을 다른 사람에게 전달하는 일에도 서툴다는 것을 알게 되었습니다.

다행히 함께한 팀원들에게 배울 점이 많았습니다. 복잡한 내용을 간결하게 설명하는 방법도, 자신의 업무를 보고하면서 다른 팀원의 기여를 함께 회고하는 모습도 인상 깊었습니다.

<br/>

#### 문서화라는 것

미팅이 많았던 만큼 작성한 문서의 양도 상당했습니다.

원래도 문서 작성에 시간이 오래 걸리는 편인데요. 팀원의 문서 양식을 참고하며 작성하는 방식을 조금씩 바꿔보았습니다.

작성 속도가 빨라졌다고 말하기는 어렵지만, 알고 있는 내용을 모두 담으려 했던 이전과 달리 이제는 어떤 정보가 필요한지, 무엇을 먼저 전달해야 하는지를 고민하게 되었습니다.

정보를 많이 담는 것과 잘 전달하는 것은 다른 일이었습니다. 그리고 정보를 전달하는 것만큼이나 그 안에 담긴 제 생각과 판단의 이유를 명확하게 설명하는 일도 중요하다는 것을 알게 되었습니다.

<br/>

#### 마지막까지 함께

2주 단위로 V1, V2, V3를 배포하며 인프라와 서비스 구조를 변경했습니다. 그만큼 고민할 것도, 기록할 것도 많았던 프로젝트입니다.

여섯 명이 함께 노력한 끝에 본선까지 진출할 수 있었습니다.

기술적으로도 많은 것을 배웠지만, 다른 사람의 일하는 방식을 가까이에서 관찰하고 배울 수 있었다는 점에서 기억에 남는 프로젝트입니다.

<br/>

</details>

<br/>

**핵심 기여**

- 단일 EC2 기반 백엔드를 ECS on EC2 및 RDS Multi-AZ 구조로 전환
- Terraform 기반 AWS 인프라 구성 및 관리
- Git Tree Hash 기반 이미지 승격 방식으로 검증된 컨테이너 이미지 재사용
- ECS Service Connect 기반 서비스 간 통신 구성
- 부하테스트, 모니터링 대시보드 구성
- RDS CPU와 HikariCP 커넥션 대기 지표를 기반으로 병목 후보 분석

<br/><br/>

<br/><br/>


### [Modonggu](https://github.com/sim16065/modonggu-backend)

<sub>2025.03 ~ 2025.11</sub><br/>
<sub>교내 동아리 플랫폼 · 팀 리더 및 백엔드 개발</sub><br/>
<sub>NestJS · PostgreSQL · Prisma · Docker</sub>

<br/>

졸업 전 활동했던 개발 동아리 모던애자일에서 진행한 프로젝트입니다. 5명 팀(프론트엔드 2·백엔드 3)에서 팀 리더와 백엔드 개발을 맡았습니다.

<details>
<summary>프로젝트 회고</summary>

<br/>

#### 왜 우리 학교 동아리는 한곳에서 볼 수 없을까?

당시 동아리를 운영하며 후배 기수를 모집하고 있었습니다. 학교 공식 동아리가 아닌 자율 동아리였기에 마땅한 홍보 수단이 없었는데요. 에브리타임에 3일마다 같은 홍보 글을 올리다가 문득 이런 생각이 들었습니다.

우리 학교에는 어떤 동아리가 있을까? 지금 몇 명이 활동하고 있고, 어떤 활동을 하고 있을까? 이런 정보를 한곳에서 볼 수 있으면 어떨까?

그렇게 시작한 프로젝트가 모동구입니다.

<br/>

#### 어려웠던 것들

인스타그램 클론 코딩 이후 두 번째 프로젝트였습니다. 기획에만 한 달 가까이 걸렸고, 디자이너가 없었기에 프론트엔드 팀원의 디자인 감각에 의지하기도 했습니다.

TypeScript도 처음이었습니다. 2주 정도 언어를 공부한 뒤 AI의 도움과 선배 기수분들의 코드 리뷰를 받으며 개발했습니다. 도메인을 나누고 권한을 분리하는 방법도 이때 많이 배웠습니다.

당시에는 자연스럽게 받았던 코드 리뷰였지만, 지금 생각해 보면 직장 생활을 하면서 후배들의 코드를 살펴봐 주는 일이 결코 쉽지 않았을 것 같습니다. 시간이 지날수록 감사한 경험입니다.

팀원 간의 기술적 격차를 어떻게 좁혀야 할지도 고민이었습니다. 기다리고 설명하기보다 직접 구현하는 쪽을 선택하기도 했습니다. 이후 타 프로젝트에서 반대로 제가 도움을 받는 입장이 되면서, 당시의 협업 방식을 다시 생각해 보게 되었습니다.

첫 팀 프로젝트에 가까웠던 만큼 아쉬움도 많지만, 개발과 협업에 대한 제 생각이 많이 달라진 프로젝트입니다.

<br/>

</details>

**핵심 기여**

- 도메인 모델 설계
- JWT 및 OAuth 기반 인증·인가
- SSE 기반 실시간 알림 구현
- Winston 및 CloudWatch 기반 구조화 로깅 처리
- GitHub Actions 기반 CI/CD 구축

<br/>

<div align = center>
<img width="340" height="30" alt="" src="https://github.com/user-attachments/assets/409efa5c-0956-45a2-8e5c-fd4f2024afa8"/>

  
## Skills

<sub>LANGUAGES</sub><br/>
<img src="https://img.shields.io/badge/Java-343A36?style=flat-square&logo=openjdk&logoColor=ED8B00"/>
<img src="https://img.shields.io/badge/TypeScript-343A36?style=flat-square&logo=typescript&logoColor=3178C6"/>

<sub>BACKEND</sub><br/>
<img src="https://img.shields.io/badge/Spring_Boot-343A36?style=flat-square&logo=springboot&logoColor=6DB33F"/>
<img src="https://img.shields.io/badge/NestJS-343A36?style=flat-square&logo=nestjs&logoColor=E0234E"/>

<sub>DATABASE</sub><br/>
<img src="https://img.shields.io/badge/MySQL-343A36?style=flat-square&logo=mysql&logoColor=4479A1"/>
<img src="https://img.shields.io/badge/PostgreSQL-343A36?style=flat-square&logo=postgresql&logoColor=6999C5"/>

<sub>INFRASTRUCTURE</sub><br/>
<img src="https://img.shields.io/badge/AWS-343A36?style=flat-square&logo=amazonaws&logoColor=FF9900"/>
<img src="https://img.shields.io/badge/Docker-343A36?style=flat-square&logo=docker&logoColor=2496ED"/>
<img src="https://img.shields.io/badge/Nginx-343A36?style=flat-square&logo=nginx&logoColor=009639"/>
<img src="https://img.shields.io/badge/Kubernetes-343A36?style=flat-square&logo=kubernetes&logoColor=326CE5"/>
<img src="https://img.shields.io/badge/Terraform-343A36?style=flat-square&logo=terraform&logoColor=9B7BEA"/>

<sub>DEVOPS & TOOLS</sub><br/>
<img src="https://img.shields.io/badge/GitHub_Actions-343A36?style=flat-square&logo=githubactions&logoColor=2088FF"/>
<img src="https://img.shields.io/badge/Argo_CD-343A36?style=flat-square&logo=argo&logoColor=EF7B4D"/>
<img src="https://img.shields.io/badge/Helm-343A36?style=flat-square&logo=helm&logoColor=7089CC"/>
<img src="https://img.shields.io/badge/Git-343A36?style=flat-square&logo=git&logoColor=F05032"/>
<img src="https://img.shields.io/badge/Notion-343A36?style=flat-square&logo=notion&logoColor=white"/>


<br/>

<img width="340" height="30" alt="" src="https://github.com/user-attachments/assets/409efa5c-0956-45a2-8e5c-fd4f2024afa8"/>

<br/>

## Favorite Quotes

<sub>좋아하는 문장들</sub>

<br/><br/>

<i>“삶의 고통은 피할 수 없다.<br/>
우리가 할 수 있는 것은 그것을 외면하지 않고,<br/>
겸허히 받아들이는 것뿐이다.”</i>

<sub>Arthur Schopenhauer</sub>

<br/><br/><br/>

<i>“춤추는 별을 탄생시키려면<br/>
내면에 혼돈을 간직하고 있어야 한다.”</i>

<sub>Friedrich Nietzsche</sub>

<br/><br/><br/>

<img width="340" height="30" alt="" src="https://github.com/user-attachments/assets/409efa5c-0956-45a2-8e5c-fd4f2024afa8"/>

<br/><br/>

## Contact

<a href="mailto:kangsengmin@naver.com">kangsengmin@naver.com</a>

<br/><br/>

</div>

<details>
<summary>GitHub Activity</summary>

<br/>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sim16065&show_icons=true&theme=rose_pine"/>
</div>

<br/>

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=sim16065&theme=flat&column=7"/>
</div>

</details>

<!--
### Git Farm

<div align="center">
  <a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=sim16065&utm_content=farm">
    <img src="https://render.gitanimals.org/farms/sim16065" width="450" height="300"/>
  </a>
</div>
-->
