# 김동훈 · Donghun Kim

**인증을 통과하는 암호 제품을 만듭니다.**

데이터베이스와 파일을 암호화하는 제품, 그 안에 들어가는 암호모듈을 C/C++로 개발하고, 지금은 암호화팀을 이끌고 있습니다.

*I build encryption products that pass certification: database and file encryption and the cryptographic module inside them, in C/C++. I lead the team that ships them.*

### 맡아 온 일

**인증 제품 개발과 취득**<br>
KCMVP, CC, 보안기능확인서, GS 인증을 팀과 함께 받았습니다. 평가 기관과의 협의부터 문서, 구현, 시연까지 인증의 모든 단계를 직접 겪었습니다.

**세계의 보안 흐름과 국내 현장 사이 메우기**<br>
해외 표준이 먼저 움직이면 국내 제도와 현장이 어디까지 와 있는지 살피고, 그 사이에서 지금 쓸 수 있는 답을 찾습니다. 양자내성암호(PQC)는 [해외와 국내의 전환 일정](https://pelicanlife.dev/blog/pqc-transition-timeline-2035/)을 나란히 놓고, [하이브리드 TLS를 직접 붙여](https://pelicanlife.dev/blog/pqc-hybrid-tls-interop/) 무엇부터 바꿀지 재 봤습니다. 자동 업데이트를 설계할 때는 해외에서 쓰는 다운그레이드 방지 방식을 가져오고, 서명은 국내 인증이 인정하는 알고리즘으로 맞췄습니다.

**어느 서버에서나 같은 답을 내는 암호**<br>
AIX, HP-UX, Solaris, Linux, Windows를 함께 지원합니다. 컴파일러도 도구도 다른 11개 환경에서 같은 결과가 나와야만 출하되도록 검증을 자동화했습니다.

**이미 암호화된 데이터를 지키는 교체**<br>
암호 제품은 결과가 1바이트만 달라져도 고객이 자기 데이터를 읽지 못합니다. 그래서 새 구현은 출시된 버전과 바이트까지 같은지 확인하고 나서야 다음 단계로 넘깁니다.

**인터넷이 닿지 않는 망의 업데이트**<br>
하루에 열 대쯤 손으로 바꾸던 에이전트를 서명 검증과 자동 복구를 갖춘 업데이트로 바꿨고, 시험에서 50대를 2분 안에 올렸습니다. [글 읽기](https://pelicanlife.dev/blog/airgap-agent-auto-update/)

### 일하는 방식

2013년에 고객사를 다니며 제품을 설치하는 일로 시작했습니다. QA를 거쳐 개발자가 된 뒤에는 그때 손으로 하던 패치를 프로그램으로 만들었습니다. 지금도 불편을 견디기보다 원인을 없애는 쪽을 고릅니다.

요즘은 AI 코딩 에이전트와 함께 개발합니다. 코드는 AI가 쓰더라도 합격 여부는 AI가 아닌 시험이 정하게 합니다. 에이전트가 알아낸 것을 잊지 않게 하는 지식 저장소 [새록(Saerok)](https://github.com/poorants/saerok)은 오픈소스로 공개했습니다.

[블로그](https://pelicanlife.dev/blog/) · [LinkedIn](https://www.linkedin.com/in/donghun-kim-65a7623b2/)
