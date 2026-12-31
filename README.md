<p align="center">
<picture><source media="(prefers-reduced-motion: reduce) and (max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/still-mobile-dark.svg"><source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="images/still-mobile-light.svg"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="images/still-dark.svg"><source media="(prefers-reduced-motion: reduce)" srcset="images/still-light.svg"><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/banner-mobile-dark.svg"><source media="(max-width: 640px)" srcset="images/banner-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg"><img src="images/banner-light.svg" alt="Geonyoung Shin · Backend Engineer · Identity Verification, Payments, Payroll · Java, Spring Boot / 신건영 · 백엔드 엔지니어 · 본인확인 · 결제 · 급여" width="100%"></picture>
</p>

<p align="center">
<a href="https://github.com/Almondshin/ilogbook-showcase"><picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/ilogbook-mobile-dark.svg"><source media="(max-width: 640px)" srcset="images/ilogbook-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="images/ilogbook-dark.svg"><img src="images/ilogbook-light.svg" alt="iLogbook — Private family photo album · iOS, Android / 가족만 보는 사진 앨범"></picture></a>
<a href="https://github.com/Almondshin/lvtest-showcase"><picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/lvtest-mobile-dark.svg"><source media="(max-width: 640px)" srcset="images/lvtest-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="images/lvtest-dark.svg"><img src="images/lvtest-light.svg" alt="lvtest — Developer level test based on your resume / 이력서 기반 개발자 레벨 테스트"></picture></a>
<a href="https://github.com/Almondshin/payment-error-guide"><picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/payment-mobile-dark.svg"><source media="(max-width: 640px)" srcset="images/payment-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="images/payment-dark.svg"><img src="images/payment-light.svg" alt="Payment Error Guide — From an error log to next steps / 결제 오류 로그로 원인과 조치 확인"></picture></a>
</p>

<details name="lang">
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="images/ko-dark.svg"><img src="images/ko-light.svg" alt="한국어" width="144" height="44" align="absmiddle"></picture></summary>
<br>

백엔드 엔지니어 신건영입니다. 본인확인, 결제, 급여처럼 틀리면 안 되는 시스템을 주로 다룹니다.

- **현재:** 드림티원에서 급여·정산 시스템을 2인 팀으로 개발하며 급여 영역을 맡고 있습니다.
- **이전:** 드림시큐리티에서 연간 1.5억 건 이상의 인증을 처리하는 본인확인 플랫폼을 약 4년간 개발하고 운영했습니다.

## 주요 작업

- 통신사와 인증수단마다 다른 처리 흐름을 분리해, 새 사업자를 추가할 때 핵심 코드를 고치지 않아도 되는 구조로 개선
- 처리를 멈추고 기다리던 Kafka 재시도를 재시도 토픽과 DLQ 방식으로 변경
- 가맹점 등록과 키 발급을 운영 화면으로 옮겨 처리 시간을 약 15분에서 5분으로 단축
- 제휴사 결제 모듈을 사실상 단독으로 개발하고 웹훅 중복 수신 문제 처리

회사에서 한 작업이라 코드는 공개하지 않습니다.

## 직접 만들어 출시한 것

- **[아이로그북](https://ilogbook.app)**: 가족이 함께 보는 비공개 사진·영상 앨범 앱입니다. 기획과 디자인부터 서버, 웹, iOS·Android 앱 개발, [App Store](https://apps.apple.com/kr/app/id6843250947)와 [Google Play](https://play.google.com/store/apps/details?id=app.ilogbook.android) 출시까지 직접 했습니다.
- **[lvtest](https://agensi.io/skills/developer-level-test-resume-based-mock-tech-interview)**: 이력서를 바탕으로 질문하고 7개 역량을 1~5점으로 평가하는 개발자 레벨테스트입니다.

[링크드인](https://www.linkedin.com/in/geonyoung-shin/)

</details>

<details name="lang" open>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="images/en-dark.svg"><img src="images/en-light.svg" alt="English" width="144" height="44" align="absmiddle"></picture></summary>
<br>

Backend engineer. I work on systems that have to be right: identity verification, payments and payroll.

- **Now:** Dreamt1, building the payroll side of a payroll and settlement system in a two-person team
- **Before:** Dream Security, about four years on an identity verification platform handling 150M+ verifications a year

[LinkedIn](https://www.linkedin.com/in/geonyoung-shin/)

## Selected work

- Split carrier- and method-specific verification flows so a new provider can be added without changing the core code
- Replaced blocking Kafka retries with retry topics and a dead-letter queue
- Moved merchant registration and key issuance into an admin UI, cutting the task from about 15 minutes to 5
- Built a partner payment module, largely on my own, including handling of duplicate webhooks

This work belongs to my employers, so the code is not public.

## Things I have shipped

- **[iLogbook](https://ilogbook.app)**: a private family photo and video album app, live on the [App Store](https://apps.apple.com/app/id6843250947) and [Google Play](https://play.google.com/store/apps/details?id=app.ilogbook.android). I did the planning, design, server, web, iOS and Android apps, and both releases. SvelteKit, TypeScript, Swift, Java
- **[lvtest](https://agensi.io/skills/developer-level-test-resume-based-mock-tech-interview)**: a developer level test that interviews you on your own resume and grades seven skill areas from 1 to 5. Python, MCP

</details>

## Stack

<p align="center">
<picture><source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/stack-mobile-dark.svg"><source media="(max-width: 640px)" srcset="images/stack-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="images/stack-dark.svg"><img src="images/stack-light.svg" alt="기술 스택 / Stack — Java 11/17 · Spring Boot · Spring MVC · JPA · QueryDSL · MyBatis · MariaDB · Redis · Kafka · Resilience4j · ShedLock · ELK · JUnit 5 · TypeScript · React · Python" width="100%"></picture>
</p>
