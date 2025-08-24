<h3>#1 CSS</h3>

전략 | 핵심 아이디어 | 장점 | 단점 | 이런 팀에 추천
-- | -- | -- | -- | --
SCSS + 미니 유틸리티 레이어 | 기존 Sass 유지 + 100~200줄 유틸 클래스로 간격/레이아웃/타이포 표준화 | 새 러닝커브 거의 없음, 일관성↑, 번들 작음 | 유틸을 직접 관리해야 함 | Sass에 익숙, 빠른 생산성 원함


<h3>#2 폴더 구조</h3>
<pre><code class="language-markdown">src/
  shared/
    styles/
      _spacing.scss      # spacing scale
      _variables.scss    # 토큰(CSS 변수)만
      _theme.scss        # 라이트/다크 테마 맵 + 적용
      _base.scss         # 베이스 리셋 + 기본 버튼/토글
      global.scss        # 위 3개를 모아 로드

</code></pre>
<!-- notionvc: 4fa274a5-ed85-4a02-afe6-1d0b5bbf4da4 -->