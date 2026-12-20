<script setup lang="ts">
import { nextTick, ref } from 'vue';
import { ArrowUpRight, Plus, X } from 'lucide-vue-next';

type Point = { title?: string; body: string };

/** wide: 본문 폭 전체를 쓰고, 나머지 캡처는 그 아래 줄에 놓인다 */
type Shot = { src: string; alt: string; caption: string; width: number; height: number; wide?: boolean };

type Project = {
  name: string;
  kind: string;
  description: string;
  tags: string[];
  stats?: { label: string; value: string }[];
  links: { label: string; href: string }[];
  note?: string;
  shots?: Shot[];
  pointsLabel: string;
  points: Point[];
};

const routeStops = [
  { when: '2021', what: '금융 IT', detail: '온투업, 대부업 웹 개발', x: 15, y: 120 },
  { when: '2023', what: '커뮤니티 서비스', detail: '국내 10위권 커뮤니티 운영과 배포', x: 46, y: 160 },
  { when: '지금', what: '물류 포워딩', detail: '플랫폼 기획, 설계, 개발 주도', x: 78, y: 70, now: true },
];

const careerItems = [
  {
    period: '1~2년차',
    title: 'PHP/Laravel 기반 금융 IT',
    summary:
      '실무 개발을 시작하며 프레임워크 사용, Git 기반 협업, 도메인 이해와 코드 변경 영향도의 중요성을 배웠습니다.',
    tags: ['PHP', 'Laravel', 'Git', '금융 IT'],
  },
  {
    period: '3년차',
    title: '커뮤니티 서비스 유지보수와 운영',
    summary:
      'Python/Django 기반 API 작업과 Docker를 포함한 운영 환경을 경험했고, 배포, 서버 관리, 장애 대응, 레거시 유지보수를 함께 맡았습니다.',
    tags: ['Python', 'Django', 'Docker', '운영', '서버 관리', '장애 대응'],
  },
  {
    period: '4~5년차',
    title: 'Spring Boot/Vue 물류 포워딩 플랫폼',
    summary:
      '단가, 노선, 예약, 입출고, 수출입 흐름을 구현하며 데이터 생명주기와 상태 전이를 고려해 개발했습니다. ' +
      'Claude Code를 활용해 기획 문서를 바탕으로 개발하는 스펙 주도 개발(SDD)과 테스트 주도 개발(TDD)을 함께 적용했습니다.',
    tags: ['Spring Boot', 'Vue', 'JPA', 'DB 설계', '물류'],
  },
];

const coreStrengths: Point[] = [
  {
    title: 'DB 설계와 정합성',
    body: '실무 DB 설계 경험을 바탕으로 틀에 박힌 정규화에만 머무르지 않고, 유지보수 효율과 구조 변경 최소화를 고려해 확장성 있는 설계를 지향합니다.',
  },
  {
    title: '상태 전이 사고',
    body: '상용 프로그램에는 유스케이스와 업무 단계별로 다양한 행동, 취소, 변경, 예외 케이스가 존재합니다. 이를 여러 관점에서 함께 검토합니다.',
  },
  {
    title: '운영을 고려한 구현',
    body: '배포, 서버 관리, 장애 대응 경험을 바탕으로 운영 중 문제가 될 지점을 고려합니다.',
  },
  {
    title: '요구사항 검토',
    body: '개발 중인 프로그램을 내가 책임지는 제품으로 바라보고, 요구사항을 그대로 구현하기보다 데이터 구조와 운영 리스크 관점에서 의견을 제시합니다.',
  },
];

const softSkills: Point[] = [
  {
    title: '학습 태도',
    body: '부족한 도메인 지식은 실무자와 적극적으로 소통하며 빠르게 보완해왔고, 처음 활용하는 기술은 왜 필요한지부터 파고들며 습득했습니다.',
  },
  {
    title: '구조적 사고',
    body: '데이터 생명주기, 상태 변화, 후속 업무 영향을 먼저 확인하고, 불필요한 API 호출을 줄이면서 프론트엔드에 필요한 데이터를 효율적으로 전달하는 백엔드를 개발합니다.',
  },
  {
    title: '책임감',
    body: '프로그램의 성공이 곧 나의 성장이라고 믿고, 개발 이후의 배포, 운영, 유지보수 흐름까지 고려해 작업하려고 노력합니다.',
  },
];

const stackGroups = [
  { label: '실무 스택', items: ['Spring Boot', 'Vue', 'JPA', 'PHP/Laravel', 'Python/Django', 'Docker'] },
  { label: '운영 경험', items: ['서버 관리', '배포', '장애 대응', 'DB 백업/복구', 'Cloudflare', 'nginx'] },
  { label: '일하는 방식', items: ['문서 주도 개발', '요구사항 검토', '데이터 정합성', '운영 리스크 확인'] },
  { label: '주요 관심', items: ['AI 주도 개발', '백엔드', 'DB 설계', '운영 안정성', '확장성'] },
];

const projects: Project[] = [
  {
    name: 'AI 컴퍼니 오피스',
    kind: 'AI 에이전트 운영 프로젝트',
    description:
      '기획자, 디자이너, 개발자, QA, 마케터 같은 역할별 AI 에이전트를 직원처럼 두고 실제 업무를 맡기는 개인용 AI 회사입니다. 일을 지시하면 CEO 에이전트가 업무를 나눠 배정하고, 각 에이전트가 기획서, 디자인 시안, 코드 PR, 테스트를 만들어 올리면 제가 검토해 승인하거나 수정을 요청합니다. 오픈소스 에이전트 실행 엔진 Paperclip 위에 현황판, 오피스 화면, 검토 화면을 직접 만들었습니다. 제 PC에서만 돌아가는 비공개 도구라서 실제 화면으로 대신 소개합니다.',
    tags: ['Next.js', 'React', 'TypeScript', 'TanStack Query', 'SQLite', 'Docker', 'Vitest', 'Playwright', 'Claude Code'],
    stats: [
      { label: '역할별 에이전트', value: '17명' },
      { label: '부서 방', value: '11개' },
      { label: '자동 테스트', value: '1,739개' },
    ],
    links: [],
    note: '로컬 PC 전용 · 비공개 저장소',
    shots: [
      {
        src: '/projects/ai-office-board.webp',
        alt: '현황판의 업무 칸반. 대기 7, 진행 중 7, 막힘 2, 검토 4, 완료 8건의 업무 카드가 칸마다 쌓여 있고, 카드마다 담당 에이전트와 시각이 적혀 있다.',
        caption: '현황판 업무 칸반: 에이전트들이 맡은 일이 칸마다 쌓입니다 (예시 데이터)',
        width: 1200,
        height: 1182,
        wide: true,
      },
      {
        src: '/projects/ai-office-room.webp',
        alt: '사무실 전경. 앞벽을 걷어 낸 사무실 단면에 대표실과 경영, 재무, 법무, 기획, 디자인, 마케팅, 콘텐츠, 개발, QA, 데이터, 운영 방이 3층으로 늘어서 있고, 대표실을 뺀 모든 방에서 부서 색 로봇이 하나씩 책상에 앉아 노트북으로 일하고 있다. 방마다 팀 이름표가 붙어 있고 맨 아래층은 비어 있는 라운지다.',
        caption: '일을 맡은 에이전트는 자기 부서 자리에서 일합니다',
        width: 1416,
        height: 944,
      },
      {
        src: '/projects/ai-office-lounge.webp',
        alt: '라운지 그림. 부서마다 색이 다른 로봇 여러 대가 소파와 커피 머신 앞에 모여 있고, 각자 역할 이름표를 달고 있다.',
        caption: '맡은 일이 없으면 라운지에서 쉽니다',
        width: 944,
        height: 628,
      },
    ],
    pointsLabel: '만든 방식 6가지',
    points: [
      {
        title: '역할마다 다른 도구와 지시문',
        body: '역할 템플릿으로 에이전트를 채용하면 부서, 지시문, 도구 묶음이 함께 정해집니다. 개발자는 브랜치와 PR을, 디자이너는 HTML 시안을, 마케터는 문서 초안을 결과물로 남기도록 역할마다 쓸 수 있는 도구를 나눴습니다.',
      },
      {
        title: '업무마다 따로 만드는 작업 폴더',
        body: '에이전트가 같은 저장소에서 동시에 일해도 서로 덮어쓰지 않도록 업무마다 git worktree와 브랜치를 따로 만듭니다. 끝난 작업 폴더는 화면에서 골라 정리합니다.',
      },
      {
        title: '결과물을 화면에서 검토',
        body: '기획서는 이전 버전과 비교하고, HTML 시안은 스크립트를 막은 미리보기와 화면 폭별 스크린샷으로, 코드는 PR diff와 CI 결과로 확인합니다. main 병합은 사람이 누른 버튼으로만, 사람이 본 커밋 그대로 합니다.',
      },
      {
        title: '사용량과 위험을 막는 장치',
        body: '에이전트마다 하루 실행 한도를 두고, 업무 시간 보호와 PIN 잠금, 승인 대기 흐름을 넣었습니다. 외부 게시처럼 되돌리기 어려운 일은 사람이 승인해야 진행됩니다.',
      },
      {
        title: '위에서 내려다보는 오피스',
        body: '부서 방, 라운지, 대표실이 있는 사무실을 그리고, 에이전트가 상태에 따라 자리를 옮기게 했습니다. 부서마다 색이 다른 로봇 그림 158장을 이미지 생성으로 만들어 넣었습니다.',
      },
      {
        title: 'Mac과 Windows를 한 저장소로',
        body: 'Mac에서 만든 뒤 Windows에서도 그대로 돌도록 경로, 실행 파일, 줄바꿈 차이를 정리했습니다. 화면은 Docker로 띄우고, 프로젝트 저장소를 등록하면 그 저장소에서 바로 일을 시킬 수 있습니다.',
      },
    ],
  },
  {
    name: 'Pick2Code',
    kind: '크롬 웹스토어 출시',
    description:
      '이미 운영 중인 웹 서비스를 유지보수할 때 쓰는 크롬 익스텐션입니다. AI에게 "두 번째 카드 오른쪽 버튼"처럼 말로 설명하면 엉뚱한 곳이 고쳐지는 일이 잦아서 만들었습니다. 운영 화면에서 고칠 곳을 클릭하면 페이지 주소, 보이는 글자, 상위 요소, HTML이 번호와 함께 복사되고, AI 코딩 도구에 붙여넣으면 AI가 그 단서로 로컬 레포에서 코드를 찾습니다. 기획, 개발, 실측, 스토어 심사, 홍보 영상까지 Claude Code와 협업해 진행했습니다.',
    tags: ['Chrome Extension MV3', 'JavaScript', 'Shadow DOM', 'Puppeteer', 'Claude Code'],
    stats: [
      { label: '언어', value: '11개' },
      { label: '권한', value: '4개' },
      { label: '실측', value: '33/33' },
    ],
    links: [
      {
        label: 'Chrome Web Store',
        href: 'https://chromewebstore.google.com/detail/pick2code/cedihekbpdghinhghbcfianehbhalbed?hl=ko&utm_source=portfolio',
      },
      { label: 'GitHub', href: 'https://github.com/Parkseungje/element-picker' },
    ],
    shots: [
      {
        src: '/projects/pick2code-pick.webp',
        alt: 'Pick2Code 웹스토어 이미지. 예시 주문 관리 화면에서 고객 이름 칸과 환불 버튼에 1, 2번 선택 표시가 붙어 있고, 오른쪽 아래에 2개 선택과 복사 버튼이 보인다.',
        caption: '운영 화면에서 고칠 곳을 클릭해 고릅니다',
        width: 1088,
        height: 680,
      },
      {
        src: '/projects/pick2code-paste.webp',
        alt: 'Pick2Code 웹스토어 이미지. 고른 두 요소의 글자, 상위 경로, HTML이 번호별로 정리된 글과 그 아래 수정 요청 문장이 보인다.',
        caption: '고른 요소 정보를 AI 코딩 도구에 붙여넣고 요청합니다',
        width: 1088,
        height: 680,
      },
    ],
    pointsLabel: '만든 방식 6가지',
    points: [
      {
        title: '운영 빌드에서도 동작',
        body: '소스맵이나 개발 모드 정보에 기대지 않습니다. 화면에 보이는 글자, class, 속성, 상위 요소를 단서로 넘기고 파일 찾기는 레포를 검색하는 AI에게 맡겨, 이미 배포된 화면에서 바로 쓸 수 있습니다.',
      },
      {
        title: '레포 경로와 페이지 주소를 함께',
        body: '설정에 적어 둔 로컬 레포 경로와 지금 보고 있는 페이지 주소가 복사본에 들어갑니다. 비슷한 버튼이 여러 화면에 있어도 AI가 어느 레포의 어느 화면인지 알고 찾습니다.',
      },
      {
        title: '권한은 누른 탭 하나만',
        body: 'activeTab 권한만 써서 단축키나 아이콘을 누른 탭에서만 동작합니다. 설치할 때 "모든 웹사이트의 데이터 읽기" 경고가 뜨지 않고, 서버가 없어 고른 내용은 클립보드에만 들어갑니다.',
      },
      {
        title: '개인정보는 복사 전에 가림',
        body: '전화번호, 이메일, 카드번호, 입력칸에 적힌 값을 자동으로 가리고, 복사될 글을 미리보기로 먼저 보여 줍니다. 선택 중의 클릭은 페이지에 닿지 않아 결제 버튼을 골라도 눌리지 않습니다.',
      },
      {
        title: '실측과 자동 테스트',
        body: '직접 만든 작은 서비스 4개에서 무작위로 뽑은 요소 33개를 복사해 Claude Code가 맞는 파일과 줄을 찾는지 쟀고, 33개를 모두 찾았습니다. 한 번 잰 결과이며 큰 레포는 아직 재지 않았습니다. 실제 크롬에서 돌리는 자동 테스트 127개로 동작을 확인합니다.',
      },
      {
        title: '11개 언어, 빌드 없는 순수 JS',
        body: '영어권 사용자를 먼저 보고 만들어 기본 언어는 영어이고 한국어를 포함해 11개 언어를 지원합니다. 번들러 없이 순수 JavaScript와 Shadow DOM으로 만들어 스토어 심사에서 코드가 그대로 읽힙니다.',
      },
    ],
  },
  {
    name: '방문요양센터 홈페이지',
    kind: '운영 배포 프로젝트',
    description:
      '어머니가 실제 운영하는 방문요양센터의 홍보 홈페이지를 Codex와 협업해 개발했습니다. 보호자가 필요한 정보를 빠르게 찾고 전화 상담까지 이어질 수 있도록 메인, 센터 소개, 공지사항, 갤러리, 상세 페이지의 UI/UX를 개선했고 현재 운영 배포 중입니다.',
    tags: ['Vue3', 'Spring Boot', 'MySQL', 'Docker', 'GitHub Actions', 'Gabia'],
    links: [{ label: 'shcare.co.kr 보기', href: 'https://shcare.co.kr/' }],
    shots: [
      {
        src: '/projects/shcare-home.webp',
        alt: '선한이웃재가센터 홈페이지 첫 화면. 들판 사진 위에 부모님 돌봄이 필요할 때 함께한다는 제목과 전화 상담, 이용 절차 버튼이 있다.',
        caption: '운영 중인 shcare.co.kr 첫 화면',
        width: 1088,
        height: 680,
      },
    ],
    pointsLabel: '만든 방식 4가지',
    points: [
      {
        title: 'AI 협업 기반 UI/UX 개선',
        body: 'Frontend Design, UI/UX Pro Max 스킬을 참고해 보호자 관점의 정보 위계, 모바일 CTA, 색상 대비, 섹션 흐름을 Codex와 반복 개선했습니다.',
      },
      {
        title: 'Docker + GitHub Actions CI/CD',
        body: '프론트엔드와 백엔드를 Docker 이미지로 빌드하고, GitHub Actions를 통해 Docker Hub에 자동 푸시되는 배포 흐름을 구성했습니다.',
      },
      {
        title: 'Vue3 + Spring Boot + MySQL',
        body: '센터 소개, 공지사항, 갤러리, 상담 유도 흐름을 운영 가능한 화면으로 구성하고 MySQL 기반 데이터 흐름과 관리자 기능을 연결했습니다.',
      },
      {
        title: '실제 운영 서비스 배포',
        body: '어머니가 실제 운영하는 방문요양센터 홈페이지를 개발해 가비아 호스팅 도메인과 운영 서버에 연결하고 shcare.co.kr에서 서비스 중입니다.',
      },
    ],
  },
  {
    name: '벙비 계산기',
    kind: '운영 배포 프로젝트',
    description:
      '모임의 회비 정산을 자리에서 끝내려고 만든 서비스입니다. 차수마다 영수증 총액과 간 사람만 고르면 1인당 금액, 벙주가 메울 돈, 사람별로 보낼 돈과 돌려받을 돈이 계산되고, 카카오톡에 그대로 붙여넣을 정산 글까지 만들어 줍니다. 로그인 없이 모임을 만든 기기에만 수정 권한이 남으며, 실제 모임에서 쓰면서 계속 고쳐가고 있습니다.',
    tags: ['Next.js', 'React', 'TypeScript', 'Supabase', 'PostgreSQL', 'Vitest', 'Vercel'],
    stats: [
      { label: '운영비', value: '월 0원' },
      { label: '저장', value: '실시간 자동' },
      { label: '기록', value: '지난 모임 보관' },
    ],
    links: [{ label: '벙비 계산기 열어보기', href: 'https://bungbi-calculator.vercel.app/' }],
    shots: [
      {
        src: '/projects/bungbi-list.webp',
        alt: '벙비 계산기 휴대폰 화면. 날짜 아래 새 벙 만들기 버튼과 금요일 팀 회식 벙 하나가 6명, 2차까지, 총 215,000원으로 보인다.',
        caption: '그날 만든 벙 목록',
        width: 480,
        height: 800,
      },
      {
        src: '/projects/bungbi-rounds.webp',
        alt: '벙비 계산기 휴대폰 화면. 6명의 선입금 목록과 1차 영수증 130,000원, 1인당 21,600원, 벙주가 메울 돈 400원이 보인다.',
        caption: '차수마다 1인당 금액과 벙주가 메울 돈',
        width: 480,
        height: 800,
      },
      {
        src: '/projects/bungbi-settle.webp',
        alt: '벙비 계산기 휴대폰 화면. 최종 정산에서 사람별로 받을 돈과 돌려줄 돈, 아래에 카톡에 붙여넣을 글 복사 버튼이 보인다.',
        caption: '사람별로 받을 돈과 돌려줄 돈',
        width: 480,
        height: 800,
      },
    ],
    pointsLabel: '만든 방식 6가지',
    points: [
      {
        title: '저장 버튼이 없는 실시간 저장',
        body: '숫자를 치는 대로 바로 저장되고, 저장 중인지 저장됐는지를 화면이 그때그때 알려줍니다. 술자리에서 버튼을 찾을 필요 없이 금액만 넣으면 그 자리에서 계산이 끝납니다.',
      },
      {
        title: '지난 모임도 그대로 남습니다',
        body: '모든 값을 DB에 저장해 두기 때문에 지난 날짜의 모임을 언제든 다시 열어 그때 누가 얼마를 냈는지 확인할 수 있습니다.',
      },
      {
        title: '운영비 0원으로 호스팅',
        body: 'Supabase와 Vercel의 무료 플랜만으로 데이터베이스와 서버를 운영합니다. 비용을 늘리지 않으려고 함수 리전을 도쿄로 옮기고 화면 하나에 필요한 조회를 한 번으로 줄였으며, 무료 DB가 잠들지 않도록 하루 한 번 깨우는 cron을 두었습니다.',
      },
      {
        title: '정산 규칙은 순수 함수로',
        body: 'React와 DB를 모르는 순수 함수에 계산 규칙을 모으고, 130여 개의 Vitest 테스트로 "걷는 돈은 영수증 총액을 넘지 않는다"는 불변식을 모든 입력 조합에서 검증합니다.',
      },
      {
        title: 'DB까지 내려간 불변식',
        body: '같은 규칙을 Postgres 제약 트리거로도 막았습니다. 금액과 참여자를 나눠 쓰는 동안 생기는 중간 상태까지 검사되므로, 쓰는 순서를 금액 방향에 따라 바꿔 과다 징수가 남지 않게 했습니다.',
      },
      {
        title: '로그인 없는 권한 모델',
        body: '술자리에서 가입부터 시킬 수는 없어서, 모임을 만든 기기에만 남는 토큰으로 수정 권한을 가릅니다. 목록이 공개인 만큼 계좌번호 같은 민감 정보는 처음부터 저장하지 않았습니다.',
      },
    ],
  },
  {
    name: 'Claude 스킬 도감',
    kind: 'AI 활용 프로젝트',
    description:
      'AI를 실무 개발에 제대로 쓰려고 만든 도감입니다. GitHub에서 스타를 많이 받은 공개 스킬과 플러그인을 골라 Claude Code에 설치하고, 직접 만든 스킬까지 더해 한곳에 정리했습니다. 스킬마다 언제 쓰는지, 어떻게 부르는지, 쓰면 무엇이 달라지는지를 적어 두어 필요한 순간에 맞는 도구를 바로 꺼냅니다. 이렇게 갖춘 도구로 기획부터 리뷰까지 개발 속도와 결과물의 완성도를 함께 끌어올리고 있습니다.',
    tags: ['React', 'TypeScript', 'Vite', 'Canvas', 'Claude Code', 'Vercel'],
    stats: [
      { label: '정리한 스킬·도구', value: '178개' },
      { label: '카테고리', value: '12개' },
      { label: '복사해 쓰는 명령', value: '65개' },
    ],
    links: [{ label: 'Claude 스킬 도감 열어보기', href: 'https://claude-skill-atlas.vercel.app/' }],
    shots: [
      {
        src: '/projects/skill-atlas-map.webp',
        alt: 'Claude 스킬 도감 첫 화면. 짙은 남색 밤하늘에 카테고리별 별자리 8개가 이름과 스킬 수와 함께 그려져 있다.',
        caption: '스킬을 별로, 카테고리를 별자리로 그린 지도',
        width: 1088,
        height: 680,
      },
    ],
    pointsLabel: '만든 방식 6가지',
    points: [
      {
        title: '개발 단계마다 맞는 스킬',
        body: '기능 제안서 작성, 계획 수립, UI 설계, 디버깅, 코드 리뷰, 커밋까지 단계별로 어떤 스킬을 언제 부르는지 정리해 두고 실무 개발에 꺼내 씁니다.',
      },
      {
        title: '설치된 스킬을 파일에서 자동 수집',
        body: '스크립트가 설치 폴더의 스킬 파일과 플러그인 목록을 읽어 JSON 하나로 만듭니다. 스킬을 새로 설치하면 명령 한 번으로 도감이 갱신되고, 무엇이 추가되고 빠졌는지 커밋 이력에 남습니다.',
      },
      {
        title: '바로 복사해 쓰는 명령',
        body: '스킬 문서에 흩어져 있던 터미널 명령과 슬래시 명령을 스킬별로 모으고 복사 버튼을 붙였습니다. 영상 받기, 경쟁사 조사, 디자인 검사 같은 작업을 찾아보지 않고 바로 실행합니다.',
      },
      {
        title: '별자리 지도로 한눈에',
        body: '카테고리를 별자리로, 스킬을 별로 그린 지도를 차트 라이브러리 없이 Canvas로 직접 구현했습니다. 별에 마우스를 올리면 함께 쓰면 좋은 스킬이 점선으로 이어집니다.',
      },
      {
        title: '에이전트 병렬 작업으로 제작',
        body: 'Claude Code와 협업해 수집 스크립트, 화면, 배포까지 한 흐름으로 만들었습니다. 스킬 100여 개의 한국어 설명은 하위 에이전트 셋에 나눠 동시에 작성하게 하고 결과를 스크립트로 검증했습니다.',
      },
      {
        title: '커밋 규칙을 훅으로 강제',
        body: 'Conventional Commits 양식에 맞지 않는 커밋은 commit-msg 훅이 거절합니다. GitHub에 푸시하면 Vercel이 자동으로 빌드해 배포합니다.',
      },
    ],
  },
  {
    name: 'ReCheck',
    kind: '크롬 웹스토어 출시',
    description:
      '사용자가 인터넷에서 읽은 글을 바탕으로 AI가 질문과 힌트를 생성해, 글의 내용을 실제로 이해했는지 다시 확인할 수 있도록 돕는 Chrome 확장 프로그램입니다.',
    tags: ['Chrome Extension', 'AI'],
    links: [
      {
        label: 'Chrome Web Store',
        href: 'https://chromewebstore.google.com/detail/recheck/kljjgjpegdgbodipcgmmfhjjeidjiagi',
      },
      {
        label: '개발 회고록',
        href: 'https://velog.io/@psj0810/ReCheck-Chrome-%ED%99%95%EC%9E%A5-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EA%B0%9C%EB%B0%9C-%ED%9A%8C%EA%B3%A0%EB%A1%9D',
      },
    ],
    shots: [
      {
        src: '/projects/recheck-store.webp',
        alt: 'ReCheck 웹스토어 소개 이미지. 왼쪽에 읽었다는 이해했다가 아니라는 문구와 기능 세 가지, 오른쪽에 확장 프로그램 창이 원문 근거 질문과 힌트를 보여 준다.',
        caption: '웹스토어 소개 이미지: 글을 읽은 뒤 AI가 던지는 질문과 힌트',
        width: 1088,
        height: 680,
      },
    ],
    pointsLabel: '만든 방식 4가지',
    points: [
      { body: 'AI가 정답을 제공하지 않고 질문과 힌트만 제공' },
      { body: '본문 근거 기반 질문 생성과 원문 확인 흐름 구현' },
      { body: 'API 비용과 사용자 데이터 통제를 고려한 개인 API 키 방식' },
      { body: 'Chrome Web Store 배포 완료' },
    ],
  },
];

// 캡처 확대 보기: 누르면 화면 위에 크게 띄우고, 아무 곳이나 누르거나 Esc로 닫는다
const viewer = ref<HTMLDialogElement | null>(null);
const zoomed = ref<Shot | null>(null);

async function openShot(shot: Shot) {
  zoomed.value = shot;
  await nextTick();
  viewer.value?.showModal();
}

function closeShot() {
  viewer.value?.close();
}
</script>

<template>
  <header class="site-header">
    <nav class="wrap site-nav" aria-label="주요 구역">
      <a href="#top" class="site-name">박승제</a>
      <div class="site-links">
        <a href="#career">경력</a>
        <a href="#work">일하는 방식</a>
        <a href="#project">프로젝트</a>
        <a href="#contact">연락</a>
      </div>
    </nav>
  </header>

  <main id="top">
    <section class="hero">
      <div class="wrap hero-top">
        <div class="hero-text">
          <h1>박승제</h1>
          <p class="hero-role">현업을 파고들며 도메인 지식을 발굴하는 5년차 풀스택 개발자입니다.</p>
          <p class="hero-intro">
            금융 IT로 개발을 시작해 동시 접속자 5만 명 규모의 사이트 운영 및 배포 경험을 거쳐, Spring Boot와 Vue3
            기반 물류 포워딩 플랫폼을 기획, 설계, 개발한 경험이 있습니다. 현재는 Claude Code, Codex 등 MCP를
            연동하여 AI 에이전트를 효율적으로 활용한 개발을 진행 중입니다.
          </p>
          <div class="hero-actions">
            <a href="#career" class="button button-solid">경력 요약 보기</a>
            <a
              href="https://velog.io/@psj0810/%ED%97%98%EB%82%9C%ED%95%9C-%EC%A3%BC%EB%8B%88%EC%96%B4%EA%B0%9C%EB%B0%9C%EC%9E%90%EB%A1%9C%EC%9D%98-%EA%B8%B8"
              target="_blank"
              rel="noreferrer"
              class="button"
            >
              개발 전환기 읽기
              <ArrowUpRight class="icon" aria-hidden="true" />
            </a>
          </div>
        </div>
        <div class="hero-photo" role="img" aria-label="박승제 프로필 사진"></div>
      </div>

      <div class="route">
        <svg class="route-line" viewBox="0 0 1000 200" preserveAspectRatio="none" aria-hidden="true">
          <path
            d="M0,150 C80,150 110,120 150,120 C260,120 330,160 460,160 C600,160 640,70 780,70 C860,70 930,30 1000,20"
            vector-effect="non-scaling-stroke"
          />
        </svg>
        <ol class="route-stops">
          <li
            v-for="(stop, index) in routeStops"
            :key="stop.when"
            :class="{ 'is-now': stop.now }"
            :style="{ '--x': stop.x + '%', '--y': stop.y + 'px', '--i': index }"
          >
            <strong>{{ stop.when }}</strong>
            <span class="route-what">{{ stop.what }}</span>
            <span class="route-detail">{{ stop.detail }}</span>
          </li>
        </ol>
      </div>
    </section>

    <section id="career" class="wrap section">
      <div class="section-head">
        <h2>경력 흐름</h2>
        <p>
          단순 기능 구현을 하던 주니어 시절을 거쳐, 도메인을 이해하고 유지보수성과 확장성을 고려해 설계하는
          개발자로 성장했습니다. 현재는 AI와 MCP를 활용해 더 빠르고 일관된 개발 흐름을 만들고 있습니다.
        </p>
      </div>
      <ol class="career">
        <li v-for="item in careerItems" :key="item.period">
          <p class="career-period">{{ item.period }}</p>
          <div>
            <h3>{{ item.title }}</h3>
            <p class="body">{{ item.summary }}</p>
            <ul class="tags" aria-label="사용 기술">
              <li v-for="tag in item.tags" :key="tag">{{ tag }}</li>
            </ul>
          </div>
        </li>
      </ol>
    </section>

    <section id="work" class="wrap section">
      <div class="section-head">
        <h2>일하는 방식</h2>
      </div>
      <div class="work">
        <div>
          <h3 class="work-group">설계와 구현</h3>
          <dl class="points">
            <div v-for="point in coreStrengths" :key="point.title">
              <dt>{{ point.title }}</dt>
              <dd>{{ point.body }}</dd>
            </div>
          </dl>
        </div>
        <div>
          <h3 class="work-group">협업과 성장</h3>
          <dl class="points">
            <div v-for="point in softSkills" :key="point.title">
              <dt>{{ point.title }}</dt>
              <dd>{{ point.body }}</dd>
            </div>
          </dl>
        </div>
      </div>

      <dl class="stack">
        <div v-for="group in stackGroups" :key="group.label">
          <dt>{{ group.label }}</dt>
          <dd>
            <ul class="tags">
              <li v-for="item in group.items" :key="item">{{ item }}</li>
            </ul>
          </dd>
        </div>
      </dl>
    </section>

    <section id="project" class="wrap section">
      <div class="section-head">
        <h2>사이드 프로젝트</h2>
        <p>실제로 만들고 운영한 서비스입니다.</p>
      </div>

      <article v-for="project in projects" :key="project.name" class="project">
        <div class="project-head">
          <p class="project-kind">{{ project.kind }}</p>
          <h3>{{ project.name }}</h3>
          <ul v-if="project.links.length" class="project-links">
            <li v-for="link in project.links" :key="link.href">
              <a :href="link.href" target="_blank" rel="noreferrer">
                {{ link.label }}
                <ArrowUpRight class="icon" aria-hidden="true" />
              </a>
            </li>
          </ul>
          <p v-if="project.note" class="project-note">{{ project.note }}</p>
        </div>
        <div class="project-body">
          <p class="body">{{ project.description }}</p>
          <ul
            v-if="project.shots"
            class="shots"
            :class="{ 'shots-phone': project.shots[0].height > project.shots[0].width }"
            :style="{ '--cols': Math.max(1, Math.min(project.shots.filter((s) => !s.wide).length, 3)) }"
          >
            <li v-for="shot in project.shots" :key="shot.src" :class="{ 'shot-wide': shot.wide }">
              <figure>
                <button type="button" class="shot-open" :aria-label="`${shot.caption} 크게 보기`" @click="openShot(shot)">
                  <img
                    :src="shot.src"
                    :alt="shot.alt"
                    :width="shot.width"
                    :height="shot.height"
                    loading="lazy"
                    decoding="async"
                  />
                </button>
                <figcaption>{{ shot.caption }}</figcaption>
              </figure>
            </li>
          </ul>
          <dl v-if="project.stats" class="stats">
            <div v-for="stat in project.stats" :key="stat.label">
              <dt>{{ stat.label }}</dt>
              <dd>{{ stat.value }}</dd>
            </div>
          </dl>
          <ul class="tags" aria-label="사용 기술">
            <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
          </ul>
          <details>
            <summary>
              <Plus class="icon" aria-hidden="true" />
              {{ project.pointsLabel }}
            </summary>
            <dl class="points points-grid">
              <div v-for="point in project.points" :key="point.body">
                <dt v-if="point.title">{{ point.title }}</dt>
                <dd>{{ point.body }}</dd>
              </div>
            </dl>
          </details>
        </div>
      </article>
    </section>
  </main>

  <footer id="contact" class="contact">
    <div class="wrap contact-inner">
      <div>
        <h2>우수한 품질의 시스템을 개발하겠습니다.</h2>
        <p>
          백엔드 개발 역량과 DB 설계 경험을 바탕으로, 유지보수성과 운영 효율을 함께 고려하는 시스템을
          개발하겠습니다.
        </p>
      </div>
      <ul class="contact-links">
        <li>
          <span>이메일</span>
          <a href="mailto:tmdwprpdla@gmail.com">tmdwprpdla@gmail.com</a>
        </li>
        <li>
          <span>GitHub</span>
          <a href="https://github.com/Parkseungje" target="_blank" rel="noreferrer">github.com/Parkseungje</a>
        </li>
        <li>
          <span>블로그</span>
          <a href="https://velog.io/@psj0810/posts" target="_blank" rel="noreferrer">velog.io/@psj0810</a>
        </li>
      </ul>
    </div>
  </footer>

  <dialog ref="viewer" class="viewer" aria-label="캡처 크게 보기" @click="closeShot" @close="zoomed = null">
    <figure v-if="zoomed">
      <img :src="zoomed.src" :alt="zoomed.alt" :width="zoomed.width" :height="zoomed.height" />
      <figcaption>{{ zoomed.caption }}</figcaption>
    </figure>
    <button type="button" class="viewer-close" aria-label="닫기" @click.stop="closeShot">
      <X class="icon" aria-hidden="true" />
    </button>
  </dialog>
</template>
