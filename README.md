# XBRL 작성기준 점검 도구


DART XBRL 작성기로 만든 `.ixd` 파일을 읽어, 금융감독원 「DART XBRL 재무제표 본문·주석 작성 가이드(2026)」와 표준 택사노미가 정한 **작성 구조를 지켰는지**를 점검하고, HTML·CSV 보고서를 만듭니다.

숫자(금액)의 정확성이 아니라 **표·축·멤버·행을 어떻게 구성했는지**를 봅니다.

## 사용법

1. 릴리스 첨부파일 `XBRL_check_v1.02.zip`(버전마다 파일 이름의 번호가 바뀝니다)을 내려받습니다.
2. **압축을 풉니다**(파일 오른쪽 클릭 → 모두 압축 풀기). zip 안에서 바로 실행하면 필요한 파일이 없어 오류가 납니다.
3. 풀린 `XBRL_check` 폴더 안의 `XBRL_check.exe`를 실행해 파일을 고르거나, 점검할 `.ixd` 파일을 `XBRL_check.exe` 위로 끌어다 놓습니다.
4. `.ixd` 파일과 같은 폴더에 `점검_<회사명>_<기준일>.html`과 `.csv`가 만들어지고, 보고서가 브라우저로 열립니다.

폴더 안의 다른 파일(DLL, `data`, `rules` 등)은 실행에 필요하니 지우거나 옮기지 마세요. 폴더째 원하는 곳에 두고, 바탕화면에는 바로가기를 만들어 쓰면 편합니다.

`.ixd` 파일은 읽기만 하며 고치지 않습니다.

## 다른 회사 공시 XBRL 점검하기

DART에 공시된 다른 회사의 XBRL도 점검할 수 있습니다. 받은 **zip 파일을 그대로** 넣으면 됩니다(v1.01부터).

1. [DART](https://dart.fss.or.kr)에서 회사를 검색하고, 공시 목록의 보고서명 옆 **XBRL Viewer** 단추를 누릅니다.
2. XBRL 뷰어 오른쪽 위의 **다운로드**를 누릅니다.
3. 파일 목록에서 **`[회사명]보고서명_IFRS(원문XBRL)(날짜).zip`** 을 내려받습니다(`_재무제표(…)_ko.xlsx`는 필요 없음).
4. 내려받은 zip을 `XBRL_check.exe` 위로 끌어다 놓거나, 실행 후 파일 선택창에서 고릅니다. 압축을 푼 **폴더**를 끌어다 놓아도 됩니다.
5. zip(또는 폴더)과 같은 곳에 `점검_<회사명>_<기준일>.html`과 `.csv`가 만들어집니다.

공시된 XBRL에는 작성기 정보(주석 번호·제목 등)가 없어 일부 안내가 제출용 ixd를 점검할 때보다 덜 자세할 수 있습니다.

## 실행 시 경고가 뜨면

- **Windows SmartScreen** "Windows의 PC 보호" 창이 뜨면, [추가 정보] → [실행]을 누르세요. 코드 서명을 하지 않은 무료 프로그램이라 나오는 안내이며, 파일 자체에는 문제가 없습니다.
- Microsoft Defender 등 일부 백신이 이런 형식의 실행 파일을 오진할 수 있습니다(아래 "보안·바이러스 확인").

## 보안·바이러스 확인

이 프로그램이 안전한지 직접 확인하실 수 있습니다.

- **VirusTotal 검사 결과**: 전 세계 여러 백신으로 검사한 공개 결과입니다. 누구나 아래에서 직접 확인할 수 있습니다.
  - 내려받는 `XBRL_check_v1.02.zip`: https://www.virustotal.com/gui/file/4636b377900018856e5362bc0f8544fbe9321b3df7cf7b3a726296fc0442f380 (탐지 없음, 0/65)
  - 압축을 푼 `XBRL_check.exe`(v1.02): https://www.virustotal.com/gui/file/87a9e109d52fcf7c6b3d30532f3b47214988d9aa034bce433aca0825be3bfeb7 (탐지 없음, 0/71)
  - v1.0 실행 파일은 Microsoft Defender가 `Trojan:Win32/Wacatac.B!ml`로 탐지한 적이 있습니다. 끝의 `!ml`은 **기계학습 추정**이라는 표시로, 파이썬을 변환해 만든 실행 파일에서 자주 나오는 오진입니다. v1.01부터는 Microsoft를 포함한 백신 모두 "탐지 없음"이었지만, PC의 백신이 따로 판단해 막을 수도 있습니다.
  - Defender가 파일을 격리하면 Windows 보안 → 바이러스 및 위협 방지 → 보호 기록에서 "허용"하거나, 소스에서 직접 빌드해 쓰실 수 있습니다(아래 "소스에서 실행·빌드").
- **파일 지문(SHA-256)**: 내려받은 `XBRL_check_v1.02.zip`이 위변조 없이 원본 그대로인지 아래 값과 대조하세요.
  - `4636b377900018856e5362bc0f8544fbe9321b3df7cf7b3a726296fc0442f380`
  - 확인 방법(PowerShell): `Get-FileHash XBRL_check_v1.02.zip -Algorithm SHA256`
  - 압축을 푼 `XBRL_check.exe`: `87a9e109d52fcf7c6b3d30532f3b47214988d9aa034bce433aca0825be3bfeb7`
  - 위 값과 다르면 받는 중 손상됐거나 변조된 파일이니 쓰지 마세요.

> 참고: 이 프로그램은 파이썬을 기계어로 변환(Nuitka)해 만들었습니다. 이런 형식의 실행 파일을 일부 백신이 드물게 오진하는 경우가 있는데, 바이러스가 아니라 형식을 보고 의심하는 것입니다. 위 VirusTotal 결과와 공개된 소스로 직접 확인하실 수 있습니다.

## 보고서 보는 법

검출된 항목은 6단계로 나뉩니다. 이 단계는 보고서를 먼저 볼 순서를 정하려고 **작성 가이드와 금융감독원 설명회 교재에 적힌 내용을 근거로** 나눈 것이며, **금융감독원의 공식 판단이 아닙니다.**

- 근거 쪽수(p)는 금융감독원 「DART XBRL 재무제표 본문·주석 작성 가이드(2026)」의 인쇄 쪽 번호입니다.

## 소스에서 실행·빌드

이 저장소에는 exe를 만드는 소스가 모두 들어 있습니다(Python 3.13 이상, Windows).

```
pip install -r requirements.txt
```

1. 릴리스 첨부파일 `std_taxonomy.db.zip`(DART 표준 택사노미를 가공한 DB)을 내려받아 압축을 풀고 `data/std_taxonomy.db`로 둡니다.
2. 실행: `python run_app.py` (파일 선택창) 또는 `python run_app.py <파일.ixd>`
3. exe 만들기(Nuitka):

```
pip install nuitka pefile ordered-set zstandard
python -m nuitka --standalone --windows-console-mode=disable --enable-plugin=tk-inter ^
  --experimental=force-dependencies-pefile ^
  --nofollow-import-to=ssl,_ssl,socket,_socket,hashlib,_hashlib,bz2,_bz2,lzma,_lzma,compression.zstd,_zstd,decimal,_decimal,_pydecimal,unicodedata,email,http,urllib.request,lxml.objectify,lxml.sax,lxml.builder,_wmi ^
  --include-data-files=data/std_taxonomy.db=data/std_taxonomy.db ^
  --include-data-files=rules/guide_axis_members.csv=rules/guide_axis_members.csv ^
  --include-data-files=rules/guide_examples.csv=rules/guide_examples.csv ^
  --include-data-files=rules/dart_ifrs_pairs.csv=rules/dart_ifrs_pairs.csv ^
  --windows-product-name="XBRL Check" --windows-file-version=1.0.2.0 --windows-product-version=1.0.2.0 ^
  --output-filename=XBRL_check.exe run_app.py
```

빌드 결과 `run_app.dist` 폴더가 배포본입니다(폴더 이름을 `XBRL_check`로 바꿔 zip으로 묶음).

### 구성

| 경로 | 내용 |
|---|---|
| `src/ixd/parse.py` | `.ixd`(zip)를 읽어 표·축·멤버·행 구조를 임시 DB로 정리 |
| `src/compliance/checks.py` | 기본 점검과 단계(1~6단계) 분류 |
| `src/compliance/guide_checks.py` | 작성 가이드 규칙별 점검(함수 하나 = 규칙 하나) |
| `src/compliance/examples.py` | 가이드 모범사례에 나온 구조는 허용 |
| `src/compliance/report.py` | HTML 보고서 |
| `rules/` | 가이드 모범사례의 축·멤버·요소 목록(쪽 번호), dart·ifrs-full 같은 뜻 짝 목록(`dart_ifrs_pairs.csv`, 데이터 타입·차변/대변·기간유형이 같은 쌍만) |

## 변경 내역

- **v1.03 (준비 중, 아직 배포 전)**
  - 재무제표끼리 전용 요소를 섞어 쓴 경우(현금흐름 요소를 재무상태표·손익계산서·자본변동표에, 자본변동표 요소를 현금흐름표에)를 모두 2단계로 안내합니다(설명회 교재: 재무제표 간 항목 혼용 금지). 주석의 변동내역 표는 제외합니다.
- **v1.02**
  - 실행하면 새 버전이 있는지 확인하고, 있으면 다운로드 페이지를 열지 묻습니다.
    - GitHub에 최신 버전 번호만 물어봅니다. 점검하는 파일의 내용은 어디로도 보내지 않습니다.
    - 프로그램이 스스로 파일을 받거나 자신을 바꾸지 않습니다. 새 버전은 열린 페이지에서 직접 받으세요.
    - 인터넷이 없거나 막혀 있으면 확인을 건너뛰고 그대로 점검합니다.
    - 확인을 끄려면 환경 변수 `XBRL_CHECK_NO_UPDATE=1`을 설정하세요.
  - 새 점검: 같은 뜻의 ifrs-full 요소가 있는데 dart 요소만 쓴 경우 'ifrs-full 우선 적용'을 안내합니다(작성가이드 p79·p134, 3단계).
    - 짝 목록은 `rules/dart_ifrs_pairs.csv`(63쌍)입니다. 데이터 타입·차변/대변·기간유형이 같고, 영문 이름·정의로 보아 뜻이 같은 것(표현만 다르거나 dart 쪽에 '금융수익'·'판관비' 같은 소속 표시만 붙은 것)만 둡니다.
    - 범위가 다른 것, 이익만 vs 이익(손실), 총액 vs 순액, 가이드 모범사례가 dart 요소를 쓰는 것, ifrs-full 요소가 금융업 전용인 것은 짝으로 보지 않습니다.
    - 연결·별도는 따로, 본문·주석은 함께 봅니다. 같은 쪽에서 짝 ifrs-full 요소도 쓰고 있으면 검출하지 않습니다.
    - dart 요소를 쓴 목차의 표준 서식이 그 자리에 dart 요소를 준 경우(가이드 p134 가. '용도에 맞는 요소')와, 그렇게 쓴 dart 요소를 다른 곳에서 그대로 따라 쓴 경우는 검출하지 않습니다.
  - 자본변동표에 현금흐름 요소(자기주식의 처분, 재무활동 배당금 지급 등)를 쓴 경우, 바꿔 쓸 요소를 자동으로 찾지 못해도 2단계로 안내합니다(설명회 교재: 자본변동표·현금흐름표 항목 혼용 금지).
  - 안내 문구 수정: '이익 행에 음수 금지' 점검에서 수익 요소(공사수익 등)에 음수를 쓴 경우 "손실 행에 양수로" 대신 "수익 요소는 음수로 쓰지 않음. 변동표의 감소라면 변동 전용 행 사용"으로 안내합니다.
  - 같은 파일을 다시 점검하면 일부 안내(후보 행·비슷한 멤버 목록)나 목록 순서가 달라지던 것을 고쳤습니다. 이제 언제 점검해도 결과 파일이 같습니다('표준 목차의 한정 행' 점검은 회사가 이미 쓴 행을 우선 안내).
  - 오탐 수정: '이익 행에 음수 금지' 점검이 이름 중간에만 '이익·수익·차익'이 들어간 행(예: '과세되지 않는 수익의 법인세효과', '단기간 매매차익을 위해 보유하는 배출권', '이연수익'), 앞에 '(-)'가 붙은 차감 행, 이익·손실 겸용 요소(주당이익 등)를 이익 행으로 잘못 보던 것
  - 오탐 수정: '주석 차감계정 양수 입력' 점검이 '가산할(차감할) 일시적차이'를 차감계정으로 잘못 보던 것
  - 오탐 수정: '총액 요소를 순액 자리에 사용' 점검이 단기·장기 총액 요소(단기매출채권·장기선급금 등)에 유동·비유동 요소를 대체 요소로 안내하던 것
- **v1.01**
  - DART 공시 XBRL zip(`…_IFRS(원문XBRL)(…).zip`)을 압축을 풀지 않고 바로 점검
  - 오탐 수정: '주식 수는 Shares 타입' 점검이 주식 수가 아닌 요소(배당금·액면총액·일수 등)를 주식 수로 잘못 인식하던 것
  - 같은 원인으로 놓치던 위반도 잡도록 보완(범주 축 아래 종류 멤버, 변동 행 이름, 무형자산 영업권 포함 여부, 만기분석 행)
- **v1.0** 첫 배포

## 라이선스·책임

- [PolyForm Noncommercial 1.0.0](LICENSE.md) — **비상업적 목적**이면 누구나 보고, 고치고, 다시 배포할 수 있습니다. 판매하거나 유료 제품·서비스에 넣는 등 **상업적 이용은 허용하지 않습니다.**
- 점검 결과는 참고용이며, 작성·공시의 최종 책임은 사용자에게 있습니다. 결과의 정확성을 보증하지 않으며, 사용으로 생긴 문제에 대해 제작자는 책임지지 않습니다.
- 문의·오류 제보는 이 저장소의 Issues에 남겨 주세요.
