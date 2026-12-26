# supervivo-rates

Supervivo(적자생존) 앱이 해외 결제의 예상 원화 금액을 셀 때 쓰는 환율 파일입니다.

- `rates.json`: `date`는 환율 고시일, `checkedAt`은 마지막으로 확인한 때(휴일에도 갱신). 가장 최근 영업일의 한국수출입은행 현재환율(전신환매도율 `tts`, 매매기준율 `deal`, 전신환매입률 `ttb`). `unit`이 100이면 100단위 고시(JPY, IDR).
- `history/YYYY-MM-DD.json`: 날짜별 같은 형식, 최근 60일 치.
- GitHub Actions가 영업일 하루 한 번 12:10(KST)에 갱신합니다(그 밖의 Actions는 쓰지 않습니다). 인증키는 저장소 Secret `KEXIM_AUTHKEY`에만 있고, 이 저장소의 파일에는 없습니다.
- 출처: 한국수출입은행 Open API. 참고용 값이며 카드사가 실제로 청구하는 금액과 다를 수 있습니다.

## 연말정산 카드 공제 규칙

- `tax-rules.json`: 앱의 "연말정산 미리 보기"가 쓰는 연도별 숫자. 사람이 법을 확인하고 직접 고칩니다(자동 갱신 없음).
- `years`의 키는 돈을 쓴 해. `thresholdPercent`는 총급여에서 공제가 시작되는 비율, `creditPercent`는 신용카드, `debitPercent`는 체크카드·현금영수증 공제율(%).
- `limitsUpToLine`은 총급여가 `salaryLine` 이하일 때, `limitsAboveLine`은 넘을 때의 기본 한도(원). 순서는 자녀 0명, 1명, 2명 이상.
- `marketPercent`는 전통시장, `transitPercent`는 대중교통(0이면 따로 공제하지 않고 낸 방법대로 계산), `culturePercent`는 책·공연·영화·헬스장 등의 공제율(%). `cultureOnlyUpToLine`이 true면 총급여가 `salaryLine` 이하일 때만 적용합니다. `extraLimit…`은 기본 한도를 넘었을 때의 추가 한도(원).
- 근거: [조세특례제한법 제126조의2](https://www.law.go.kr/lsLinkCommonInfo.do?chrClsCd=010202&lsJoLnkSeq=1026416055), 2027년분은 [법률 제22152호](https://www.law.go.kr/lsRvsRsnListP.do?lsId=001584)까지 확인. 예상 금액 계산용이며 실제 공제액과 다를 수 있습니다.
