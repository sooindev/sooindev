# Sooin · Backend Engineer

Java와 Spring으로 서버를 만들고, 만든 서비스는 배포 이후까지 직접 운영합니다.

---

인천 · 우송대학교 컴퓨터공학

[Velog](https://velog.io/@alwayswithsound/posts) · [Tistory](https://alwayswithsound.tistory.com/) · [solved.ac](https://solved.ac/alwayswithsound) · [App Store](https://apps.apple.com/kr/app/codeslice/id6752849706) · [sooinwithsound@gmail.com](mailto:sooinwithsound@gmail.com)

---

## About

서버가 느려지면 원인을 찾을 때까지 쿼리 로그와 프로파일링을 뒤집니다. 라이브러리를 고르기 전에 그 안에서 무슨 일이 일어나는지 먼저 확인하는 편이고, 톰캣이 궁금해서 소켓 통신부터 스레드 풀까지 순수 Java로 직접 구현해 본 적이 있습니다.

만든 것은 배포로 끝내지 않습니다. 팬 아카이브 서비스 한 개를 클라우드에서 실운영 중이고, iOS 앱 한 개를 App Store에 출시해 관리하고 있습니다.

관심 분야는 마이크로서비스 아키텍처, 성능 최적화, 클라우드 네이티브 개발입니다.

## Tech

| | |
| --- | --- |
| **Language** | Java 8+, Dart, JavaScript, Python |
| **Backend** | Spring Framework, Spring Boot, MyBatis |
| **Database** | MySQL 8.0, MariaDB 10.x, Redis |
| **Client** | Flutter, React |
| **Infra** | AWS (EC2 · RDS · S3), Nginx, Apache Tomcat, Linux, GitHub Actions |
| **Tools** | IntelliJ IDEA, VS Code, DBeaver, Git, iTerm2 |

## Projects

| 프로젝트 | 설명 | 스택 |
| --- | --- | --- |
| **[YETI-125](https://github.com/SooinDev/YETI-125)**<br/>[yeti-125.com](https://yeti-125.com/) | 버츄얼 스트리머 팬 아카이브 플랫폼. chzzk Open API를 연동해 실시간 방송 상태와 인기 클립, 다시보기를 주기적으로 수집하고 방송 일정 캘린더와 관리자 기능을 붙였습니다. 클라우드 서버에 HTTPS로 배포해 운영 중입니다. | Spring · MyBatis · MariaDB · Tomcat 9 |
| **[CodeSlice](https://apps.apple.com/kr/app/codeslice/id6752849706)** | Wi-Fi 비밀번호, 연락처, URL, 텍스트를 QR 코드로 바로 바꿔주는 iOS 앱. 화면을 최소한으로 줄이는 데 집중했고 App Store에 정식 출시했습니다. | Flutter · Dart · iOS 13.0+ |
| **[AutoFinder](https://github.com/SooinDev/AutoFinder)** | 예산과 용도, 선호 조건을 입력받아 중고차를 추천하는 서비스. Python 추천 엔진을 Spring 백엔드와 연동하고 검색·가격 분석·리뷰 화면을 React로 구현했습니다. | Spring Boot · MyBatis · MySQL · NLP |
| **[JobBridge](https://github.com/SooinDev/jobbridge-backend)** | 이력서와 채용공고에서 NLP로 직무 키워드를 추출해 적합도 기준으로 매칭하는 취업 플랫폼. 맞춤 채용 알림과 통계 대시보드를 제공합니다. | Spring Boot · MyBatis · MySQL · NLP |
| **[tiny-tomcat](https://github.com/SooinDev/tiny-tomcat)** | 톰캣의 핵심 동작 원리를 외부 라이브러리 없이 순수 Java로 구현한 학습용 프로젝트. TCP 소켓 통신, HTTP 파싱, 서블릿 구조, 스레드 풀을 밑바닥부터 만들었습니다. | Java · Socket · HTTP · Thread Pool |

## Architecture

실제로 운영 중인 YETI-125의 요청 흐름입니다.

```mermaid
flowchart LR
    U([Client]) -->|HTTPS| N[Nginx<br/>TLS · Reverse Proxy]
    N --> T[Apache Tomcat]

    subgraph APP [Spring MVC]
        direction TB
        C[Controller] --> S[Service]
        S --> D[(MariaDB)]
    end

    T --> C
    S -. cache aside .-> R[(Redis)]
    S -. scheduled poll .-> X{{chzzk Open API}}
```

## Coding Activity

<!--START_SECTION:waka-->
![Code Time](http://img.shields.io/badge/Code%20Time-585%20hrs%2016%20mins-blue?style=flat)

![AI Code Time](http://img.shields.io/badge/AI%20Code%20Time-148%20hrs%2054%20mins-blue?style=flat)

![Profile Views](http://img.shields.io/badge/Profile%20Views-5-blue?style=flat)

![Lines of code](https://img.shields.io/badge/From%20Hello%20World%20I%27ve%20Written-279.46%20thousand%20lines%20of%20code-blue?style=flat)

**🐱 My GitHub Data** 

> 📦 228.2 kB Used in GitHub's Storage 
 > 
> 🏆 338 Contributions in the Year 2026
 > 
> 🚫 Not Opted to Hire
 > 
> 📜 14 Public Repositories 
 > 
> 🔑 25 Private Repositories 
 > 
**I'm a Night 🦉** 

```text
🌞 Morning                290 commits         ███████░░░░░░░░░░░░░░░░░░   27.72 % 
🌆 Daytime                163 commits         ████░░░░░░░░░░░░░░░░░░░░░   15.58 % 
🌃 Evening                452 commits         ███████████░░░░░░░░░░░░░░   43.21 % 
🌙 Night                  141 commits         ███░░░░░░░░░░░░░░░░░░░░░░   13.48 % 
```
📅 **I'm Most Productive on Thursday** 

```text
Monday                   150 commits         ████░░░░░░░░░░░░░░░░░░░░░   14.34 % 
Tuesday                  121 commits         ███░░░░░░░░░░░░░░░░░░░░░░   11.57 % 
Wednesday                106 commits         ███░░░░░░░░░░░░░░░░░░░░░░   10.13 % 
Thursday                 307 commits         ███████░░░░░░░░░░░░░░░░░░   29.35 % 
Friday                   83 commits          ██░░░░░░░░░░░░░░░░░░░░░░░   07.93 % 
Saturday                 148 commits         ████░░░░░░░░░░░░░░░░░░░░░   14.15 % 
Sunday                   131 commits         ███░░░░░░░░░░░░░░░░░░░░░░   12.52 % 
```


📊 **This Week I Spent My Time On** 

```text
🕑︎ Time Zone: Asia/Seoul

💬 Programming Languages: 
Java                     5 hrs 54 mins       ████████████████░░░░░░░░░   64.91 % 
Markdown                 1 hr 52 mins        █████░░░░░░░░░░░░░░░░░░░░   20.64 % 
CSS                      44 mins             ██░░░░░░░░░░░░░░░░░░░░░░░   08.10 % 
Other                    14 mins             █░░░░░░░░░░░░░░░░░░░░░░░░   02.70 % 
JavaScript               8 mins              ░░░░░░░░░░░░░░░░░░░░░░░░░   01.48 % 

🔥 Editors: 
IntelliJ IDEA            6 hrs 24 mins       ██████████████████░░░░░░░   70.35 % 
Claude Code              2 hrs 42 mins       ███████░░░░░░░░░░░░░░░░░░   29.65 % 

🐱‍💻 Projects: 
odolog_ios               6 hrs 37 mins       ██████████████████░░░░░░░   72.71 % 
YETI-125                 2 hrs 27 mins       ███████░░░░░░░░░░░░░░░░░░   27.00 % 
user                     1 min               ░░░░░░░░░░░░░░░░░░░░░░░░░   00.29 % 

💻 Operating System: 
Mac                      9 hrs 6 mins        █████████████████████████   100.00 % 
```

🤖 **AI Coding This Week** 

```text
⏱ AI Coding Time: 7 hrs 18 mins (80.28%)

✍️ 5,252 lines written by AI, 9 lines written by hand (99.83% AI-written)

🔤 1,578,572 Input Tokens, 576,458 Output Tokens

💵 $42.55 Estimated AI Cost This Week

🧠 23 AI Sessions, 216 AI Prompts

Opus                     4,562 lines         ███████████████████░░░░░░   75.52 % 
GPT                      1,479 lines         ██████░░░░░░░░░░░░░░░░░░░   24.48 % 

🔎 AI Coding Insights:
🤖 AI-Driven — 99.83% of written lines came from AI
📝 Concise Prompter — average 409 characters per prompt
🔁 Iterative Prompter — average 9 prompts per session
🚀 High AI Trust — 0.15% of changed lines were hand-edited
```

**I Mostly Code in Java** 

```text
Java                     21 repos            █████████████░░░░░░░░░░░░   51.22 % 
Dart                     7 repos             ████░░░░░░░░░░░░░░░░░░░░░   17.07 % 
Swift                    3 repos             ██░░░░░░░░░░░░░░░░░░░░░░░   07.32 % 
HTML                     3 repos             ██░░░░░░░░░░░░░░░░░░░░░░░   07.32 % 
TypeScript               1 repo              █░░░░░░░░░░░░░░░░░░░░░░░░   02.44 % 
```



**Timeline**

![Lines of Code chart](https://raw.githubusercontent.com/sooindev/sooindev/main/assets/bar_graph.png)


 Last Updated on 07/12/2026 05:07:48 UTC
<!--END_SECTION:waka-->

---

백엔드 포지션과 사이드 프로젝트 협업 모두 열려 있습니다. [sooinwithsound@gmail.com](mailto:sooinwithsound@gmail.com)
