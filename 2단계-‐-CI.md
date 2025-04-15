<h2 data-start="124" data-end="156" class="">🛠️ 2단계: Jenkins 기반 CI 자동화 설계</h2>
<hr data-start="158" data-end="161" class="">
<h3 data-start="163" data-end="177" class="">📌 아키텍처 개요</h3>
<ul data-start="179" data-end="298">
<li data-start="179" data-end="213" class="">
<p data-start="181" data-end="213" class=""><strong data-start="181" data-end="213">GitHub → Jenkins → 빌드 결과물 생성</strong></p>
</li>
<li data-start="214" data-end="263" class="">
<p data-start="216" data-end="263" class="">Jenkins는 GitHub Webhook 또는 Polling으로 변경 사항 감지</p>
</li>
<li data-start="264" data-end="298" class="">
<p data-start="266" data-end="298" class="">빌드 완료 후 결과물을 저장하거나 수동 배포용 서버로 전송</p>
</li>
</ul>
<p data-start="300" data-end="309" class=""><strong data-start="300" data-end="309">지원 대상</strong></p>
<ul data-start="310" data-end="389">
<li data-start="310" data-end="337" class="">
<p data-start="312" data-end="337" class="">백엔드: Spring Boot (<code data-start="330" data-end="336">.jar</code>)</p>
</li>
<li data-start="338" data-end="363" class="">
<p data-start="340" data-end="363" class="">프론트엔드: React (<code data-start="354" data-end="362">build/</code>)</p>
</li>
<li data-start="364" data-end="389" class="">
<p data-start="366" data-end="389" class="">AI 서버: FastAPI (<code data-start="382" data-end="388">.zip</code>)</p>
</li>
</ul>
<hr data-start="391" data-end="394" class="">
<h3 data-start="396" data-end="415" class="">🔁 자동화 파이프라인 흐름</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
단계 | 설명 | 도구 | 실행 조건
-- | -- | -- | --
1 | GitHub 변경사항 감지 | GitHub Webhook / Poll SCM | main 브랜치 push
2 | 의존성 설치 | pip / gradle / npm | requirements.txt, build.gradle, package.json
3 | 빌드 실행 | gradlew / npm / python | 결과물 생성: .jar, build/, .zip
4 | 테스트 실행 | JUnit / Pytest | 실패 시 중단
5 | 결과물 저장 또는 전송 | S3 / EC2 전송 / Jenkins Artifacts | 성공 시 자동 진행

</div></div>
<hr data-start="1509" data-end="1512" class="">
<h3 data-start="1514" data-end="1552" class="">⛓️ 다음 단계: 왜 3단계(EC2 수동 배포)로 가야 하나?</h3>
<p data-start="1554" data-end="1614" class="">현재 Jenkins는 <strong data-start="1566" data-end="1572">빌드</strong>까지만 처리 가능. 다음 단계는 <strong data-start="1590" data-end="1608">배포 대상 서버에서의 실행</strong>이 필요함.</p>
<p data-start="1616" data-end="1623" class=""><strong data-start="1616" data-end="1623">사유:</strong></p>
<ul data-start="1624" data-end="1755">
<li data-start="1624" data-end="1673" class="">
<p data-start="1626" data-end="1673" class=""><code data-start="1626" data-end="1632">.jar</code> / <code data-start="1635" data-end="1641">.zip</code> 등 빌드 산출물을 실제 EC2에서 작동시키는 작업은 수동</p>
</li>
<li data-start="1674" data-end="1696" class="">
<p data-start="1676" data-end="1696" class="">자동 배포(CD)는 아직 미도입 상태</p>
</li>
<li data-start="1697" data-end="1755" class="">
<p data-start="1699" data-end="1755" class="">다음 단계에서는 <code data-start="1708" data-end="1713">scp</code>, <code data-start="1715" data-end="1720">ssh</code>, <code data-start="1722" data-end="1731">실행 스크립트</code> 기반의 EC2 수동 배포 절차 설계가 필요</p>
</li>
</ul>
<hr data-start="1757" data-end="1760" class="">
<h3 data-start="1762" data-end="1771" class="">📌 요약</h3>
<ul data-start="1773" data-end="1891">
<li data-start="1773" data-end="1808" class="">
<p data-start="1775" data-end="1808" class="">Jenkins 기반 CI 도입은 필수적인 자동화 기반을 마련</p>
</li>
<li data-start="1809" data-end="1835" class="">
<p data-start="1811" data-end="1835" class="">안정성·일관성·속도 면에서 수작업 대비 월등</p>
</li>
<li data-start="1836" data-end="1891" class="">
<p data-start="1838" data-end="1891" class=""><strong data-start="1838" data-end="1891">단, 아직 배포(CD)는 직접 해야 하므로 3단계에서 EC2 배포를 실습하고 설계해야 함</strong></p></li></ul>