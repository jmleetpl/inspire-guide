# INSPIRE 자료를 쓰려는 참가자 안내

INSPIRE는 서울대병원이 공개한 수술 환자 자료입니다. 랄프톤 자료에 없는 수술 중 기록이 들어 있습니다. INSPIRE 전체는 2011–2020년 모든 과의 수술 약 13만 건입니다. 이 안내는 버전 1.4.2 기준이고, 비율은 그중 일반외과 18세 이상 환자의 첫 수술 약 30,860명으로 셌습니다.

## 이용 조건

1. **승인은 각자 받습니다.** PhysioNet 계정, CITI 교육(Data or Specimens Only Research), 이용 서약 서명이 필요합니다. 승인까지 며칠 걸릴 수 있습니다.
2. **자료는 남에게 줄 수 없습니다.** 팀원도 각자 승인받아야 볼 수 있습니다. 주최 측도 자료를 나눠 드릴 수 없습니다.
3. **AI 분석은 대회 Bedrock 환경에서만 합니다.** INSPIRE도 랄프톤 자료와 같이, 자료를 AI로 살펴보고 분석하는 일은 대회가 제공하는 AWS Bedrock 환경에서만 합니다. PhysioNet은 ChatGPT, Claude 같은 채팅 서비스에 자료를 붙여 넣는 것을 제3자 공유로 봅니다.
4. **두 자료의 환자는 서로 다른 사람입니다.** 다른 병원 자료라 환자끼리 짝지을 수 없습니다.

신청: [INSPIRE 공식 페이지](https://physionet.org/content/inspire/1.4.2/) · [이용 서약](https://physionet.org/content/inspire/view-dua/1.4.2/)

## 두 자료 한눈에

|  | 랄프톤 | INSPIRE (일반외과 첫 수술) |
| --- | --- | --- |
| 환자 수 | 약 28,320명, 2개 병원 | 약 30,860명, 1개 병원 |
| 검사·측정값 | 실제 값 | 약 20개 구간으로 묶인 값 |
| 수술 중 기록 | 출혈량 58%, 소변 16% | 출혈량 60%, 소변 45%, 혈압·심박·수액·승압제 |
| 수혈 | 수술 전·수술 후 72시간 | 수술 중만 |
| 재입원 | 30·90일 | 다시 수술한 입원만 |
| 흡연 | 있음 | 없음 |
| 림프구·호중구(NLR) | 없음 | 수술 전 78% |

## 사건 빈도 비교

| 사건 | 랄프톤 (약 28,320명) | INSPIRE (약 30,860명) |
| --- | --- | --- |
| AKI, 수술 후 크레아티닌을 잰 사람 중 | 800 / 18,740 (4.3%) | 900 / 14,710 (6.1%) |
| AKI, 전체 환자 중 | 800 (2.8%) | 900 (2.9%) |
| 병원 안 사망 | 180 (0.65%) | 200 (0.6%) |
| 90일 사망 | 270 (0.95%) | 370 (1.2%) |
| 새로 시작한 투석 | 90 (0.31%, 30일) | 140 (0.5%, 입원 중) |
| 폐렴, 30일 | 80 (0.28%) | 60 (0.2%) |
| 패혈증, 30일 | 70 (0.24%) | 20 (0.06%) |
| 오래 인공호흡 | 40 (0.14%) | 약 40 (0.1%) |
| 30일 재입원 | 710 (2.5%) | 480 (1.6%), 다시 수술한 입원만이라 비교 불가 |

두 자료 모두 건수는 10 단위로 반올림했고, 비율은 반올림 전 숫자로 계산했습니다. 두 자료의 정의가 완전히 같지는 않습니다.

**참고**

- 사망, 투석, 폐렴, 패혈증은 두 자료 모두 1% 안팎입니다.
- AKI 비율은 분모에 따라 다릅니다. 수술 후 크레아티닌을 잰 사람 중에서는 INSPIRE가 높고, 전체 환자 중에서는 비슷합니다. 수술 뒤 크레아티닌을 잰 비율은 INSPIRE 48%, 랄프톤 66%입니다.
- INSPIRE 크레아티닌은 약 20가지 값으로 묶여 있습니다.

## 약 정보 비교

두 자료 모두 약을 같은 종류로 묶어 맞출 수 있습니다. 평소 먹던 약(혈압약, 스타틴, 항응고제, 당뇨약)은 비율이 비슷합니다. 진통제·위장약·수액은 랄프톤이 훨씬 많고, 항생제는 INSPIRE가 더 많습니다.

|  | 랄프톤 | INSPIRE |
| --- | --- | --- |
| 담긴 정보 | 처방했는지 여부(예/아니요), 24종류 | 약 코드(ATC), 투약 시각, 경로(먹는 약/주사/바르는 약) |
| 용량 | 없음 | 없음 |
| '수술 전' 기간 | 정의서에 적혀 있지 않음 | 직접 정할 수 있음 (아래는 30일) |
| 수술 후 약 | 없음 | 있음 |

| 약 종류 | 랄프톤, 수술 전 | INSPIRE, 수술 전 30일 |
| --- | --- | --- |
| 항생제 | 60.7% | 75% |
| 정맥 수액(결정질) | 37.4% | 2.0% |
| 마약성 진통제 | 26.7% | 7.2% |
| 위산 억제제(PPI) | 16.7% | 4.7% |
| 소염진통제(NSAID) | 13.5% | 1.5% |
| 진정제 | 12.4% | 11.2% |
| 항응고제 | 8.5% | 6.3% |
| 칼슘통로차단제(CCB) | 8.3% | 7.9% |
| 스타틴 | 7.4% | 4.2% |
| ACEI·ARB | 7.2% | 4.0% |
| 스테로이드 | 5.8% | 3.9% |
| 이뇨제 | 5.6% | 3.4% |
| 인슐린 | 4.9% | 2.2% |
| 구토 억제제 | 4.6% | 2.8% |
| 베타차단제 | 4.2% | 3.7% |
| 먹는 당뇨약 | 3.7% | 아직 안 셈 |
| 항혈소판제 | 3.5% | 0.9% |
| 알부민·교질액 | 3.2% | 수술 전 기록 없음 |
| 승압제·강심제 | 1.6% | 2.4% |
| 아미노글리코사이드·반코마이신 | 0.8% | 최대 1.4% |

INSPIRE에서 수술 전과 수술 후를 함께 센 약입니다.

| 약 | 수술 전 30일 | 수술 후 7일 |
| --- | --- | --- |
| 소염진통제(NSAID) | 470 (1.5%) | 9,480 (30.7%) |
| 이뇨제 | 1,040 (3.4%) | 2,370 (7.7%) |
| ACEI·ARB | 1,220 (4.0%) | 1,840 (6.0%) |
| 반코마이신 | 200 (0.6%) | 290 (0.9%) |
| 아미노글리코사이드 | 220 (0.7%) | 50 (0.2%) |

**참고**

- 랄프톤에서 '수술 전'이 며칠 전부터인지는 정의서에 적혀 있지 않습니다. 마취제가 2.8% 들어 있어, 수술 당일 처방도 포함됐을 수 있습니다.
- INSPIRE 항생제에는 수술 직전에 주는 예방 항생제가 섞여 있습니다.
- INSPIRE 스테로이드와 승압제에는 바르는 약이나 코에 뿌리는 약도 섞여 있습니다. 경로(route) 칸으로 구분할 수 있습니다.
- 수술 후 약 기록은 INSPIRE에만 있습니다.

## INSPIRE에 들어 있는 표

INSPIRE는 표 6개로 되어 있습니다. 환자는 subject\_id, 수술은 op\_id로 이어집니다.

| 표 | 무엇이 있나 | 한 줄의 단위 |
| --- | --- | --- |
| operations | 나이, 성별, 키·몸무게, ASA, 응급, 마취 종류, 수술 코드, 각종 시각, 사망 시각 | 수술 1건 |
| labs | 검사 38종 (이름은 item\_name 칸) | 검사 1번 |
| vitals | 수술 중 활력징후, 출혈량, 소변량, 수혈, 수액, 마취약, 승압제 (73종) | 수술 중 5분 간격 기록 |
| ward\_vitals | 병동 활력징후, 인공호흡·투석·ECMO 사용, 의식 수준 (16종) | 병동 기록 1번 |
| medications | 약 이름, ATC 코드, 경로, 투약 시각 (용량은 없음) | 투약 1번 |
| diagnosis | 진단 코드 (ICD-10 앞 3자리), 날짜 | 진단 1건 |

- **한 사람이 여러 번 들어 있습니다.** 한 환자의 수술마다 한 줄씩입니다. 랄프톤은 환자당 한 줄입니다.
- **값이 구간으로 묶여 있습니다.** 검사와 활력징후 값은 개인정보 보호를 위해 약 20개 값으로 묶여 공개되었습니다.

## 두 자료에 모두 있는 변수

아래 변수는 두 자료에서 같은 뜻으로 맞출 수 있습니다. 비율은 INSPIRE에서 수술 전 30일 안에 값이 있는 환자의 비율입니다.

| 종류 | 랄프톤 칸 | INSPIRE 칸 | INSPIRE에서 값이 있는 비율 |
| --- | --- | --- | --- |
| 환자 | age\_at\_op, sex | operations.age, sex | 거의 전원 |
| 환자 | height\_cm, weight\_kg | operations.height, weight | 99% |
| 수술 | asa\_class, emergency\_flag | operations.asa, emop | 거의 전원 |
| 수술 | anesthesia\_type, department | operations.antype, department | 거의 전원 |
| 수술 시각 | or\_in, op\_start, op\_end, anes\_start, anes\_end, or\_out (\_min) | operations.orin, opstart, opend, anstart, anend, orout (\_time) | 거의 전원 |
| 수술 종류 | icd9cm\_code | operations.icd10\_pcs | 코드 체계가 다름 (아래 '맞출 때 알아둘 점') |
| 진단 | icd10\_code (주진단 1개) | diagnosis.icd10\_cm (여러 개) | 둘 다 앞 3자리 |
| 신장 검사 | Lab\_Creatinine, eGFR | labs.creatinine (eGFR은 계산) | 거의 전원 |
| 혈액 검사 | Lab\_Hemoglobin, Hematocrit, Platelet, WBC | labs.hb, hct, platelet, wbc | 약 83% |
| 간 검사 | Lab\_ALT, AST, Total\_bilirubin, Albumin | labs.alt, ast, total\_bilirubin, albumin | 약 83% |
| 기타 검사 | Lab\_BUN, Glucose, Sodium, Potassium, Prothrombin\_time | labs.bun, glucose, sodium, potassium, ptinr | 77\~86% |
| 기타 검사 | Lab\_C\_reactive\_protein, HbA1c | labs.crp, hba1c | 33%, 12% |
| 드문 검사 | Lab\_CK\_MB, Lactic\_acid | labs.ckmb, lacate (철자 그대로) | 3\~4% |
| 수술 전 활력징후 | VATAL\_SBP, DBP, MBP, RR, BT | ward\_vitals.nibp\_sbp, nibp\_dbp, nibp\_mbp, rr, bt | 수술 전 기록에서 뽑기 |
| 수술 전 약 | dr\_ 약 18종 (혈압약, 당뇨약, 스타틴, 항응고제, 진통제 등) | medications.atc\_code | 약마다 0.2\~11% |
| 수술 중 | ebl\_ml, intraop\_urine\_ml | vitals.ebl, uo | 60%, 45% |
| 수술 중 수혈 | TRI\_RBC, TRI\_Fresh Frozen Plasma | vitals.rbc, ffp | 받은 사람 약 2% |
| 수술 후 검사 | LAB\_AFTER, LAB\_3ITEMS | labs (잰 시각 포함) | 수술 후 0\~7일 |
| 수술 후 활력징후 | VITAL\_AFTER (하루 값) | ward\_vitals (4\~6시간 간격) | 97% |
| 결과 | aki\_48h, aki\_3D\_7D | labs.creatinine으로 직접 계산 |  |
| 결과 | death\_30d, death\_90d, in\_hospital\_death | operations.allcause\_death\_time, inhosp\_death\_time |  |
| 결과 | hospital\_los\_days, postop\_los\_days | operations.admission\_time, discharge\_time |  |
| 결과 | new\_rrt\_30d | ward\_vitals.crrt | 새 투석 140명 (0.5%) |

## INSPIRE에만 있는 변수

수술 중 기록이 가장 큰 차이입니다. 랄프톤 자료에는 수술 중 혈압이나 심박이 없습니다.

| 종류 | INSPIRE 칸 | 값이 있는 비율 |
| --- | --- | --- |
| 수술 중 활력징후 | vitals.hr, spo2, nibp\_sbp·dbp·mbp, bt, rr (5분 간격) | 거의 전원 |
| 수술 중 동맥압 | vitals.art\_sbp·dbp·mbp | 35% |
| 마취 깊이 | vitals.bis (15분 간격) | 68% |
| 수술 중 수액 | vitals.hs, ns, psa, d5w, alb5, alb20, hes 등 | 93% |
| 수술 중 승압제 | vitals.nepi, epi, phe, eph, vaso | 40% |
| 수술 중 마취약 | vitals.ppf(프로포폴), ftn·rfti(진통제), mdz(미다졸람) 등 |  |
| 인공호흡 설정 | vitals.vt, peep, fio2, etco2 등 |  |
| 수술 중 혈소판 등 수혈 | vitals.pc, pheresis, cryo | 적음 |
| 개복·복강경 | operations.icd10\_pcs의 5번째 글자 | 전원 |
| 림프구·호중구 | labs.lymphocyte, seg (NLR 계산 가능) | 78% |
| 동맥혈 가스 | labs.ph, paco2, pao2, hco3, be, sao2, ica |  |
| 그 밖의 검사 | labs.alp, aptt, calcium, chloride, ck, d\_dimer, fibrinogen, phosphorus, total\_protein, troponin\_i |  |
| 병동 장비 사용 | ward\_vitals.vent(인공호흡), crrt(투석), ecmo, iabp (예/아니요) |  |
| 의식 수준 | ward\_vitals.gcs\_e, gcs\_m, gcs\_v |  |
| 수술 후 약 | medications (투약 시각 포함, 용량 없음) |  |
| 진단 목록 | diagnosis (입원 기간의 모든 진단과 날짜) |  |

## 랄프톤 자료에만 있는 변수

아래 정보는 INSPIRE에 없거나, 있어도 기록 방식이 다릅니다.

| 종류 | 랄프톤 칸 | INSPIRE 사정 |
| --- | --- | --- |
| 병원 2곳 | hospital (01, 02) | 서울대병원 1곳 |
| 흡연 | smoking\_status | 칸이 없음 |
| 혈액형, 입원 경로 | abo\_blood\_type, admit\_route | 칸이 없음 |
| 회복실 퇴실 시각 | pacu\_out\_min | 칸이 없음 |
| 드문 검사 | Lab\_Procalcitonin, NT\_proBNP, Cystatin\_C | 검사가 없음 |
| 고감도 트로포닌 | Lab\_High\_sensitivity\_troponin\_T | 20명만 있고, 고감도인지 알 수 없음 |
| 수술 전 알부민 투여 | dr\_ALBUMIN\_COLLOID | 수술 중 기록만 있음 |
| 수술 전 수혈 | TRB\_RBC, TRB\_Platelet, TRB\_FFP | 수술 중 수혈만 있음 |
| 수술 후 수혈 | TRANSFUSION\_AFTER, postop\_transfusion\_72h | 수술 중 수혈만 있음 |
| 중환자실 종류 | ICU.icu\_type | 칸이 없음. 입실 시각도 설명과 안 맞는 기록이 있음 |
| 예정에 없던 중환자실 입실 | unplanned\_icu\_7d | 만들 수 없음 |
| 재입원 | readmission\_30d, readmission\_90d | 다시 수술한 입원만 보임 |

## 두 자료의 차이

1. **수술 단위:** INSPIRE는 한 사람의 수술이 여러 줄이고, 랄프톤은 환자당 한 줄입니다. 이 안내의 INSPIRE 비율은 첫 수술 기준입니다.
2. **수술 코드:** 랄프톤은 ICD-9-CM, INSPIRE는 ICD-10-PCS입니다. 정의서의 '수술명\_묶음' 탭에 위절제술, 대장절제술 같은 묶음이 있습니다.
3. **구간 값:** INSPIRE 크레아티닌은 약 20가지 값뿐이라, 같은 기준으로 AKI를 계산해도 결과가 조금 다를 수 있습니다.
4. **결과 변수:** 랄프톤은 합병증이 계산되어 들어 있고, INSPIRE는 검사·진단·사망 시각만 있습니다. 랄프톤의 정의는 정의서 '테이블정의서' 탭에 있습니다.
5. **약:** INSPIRE 약은 ATC 코드와 경로(route)로 기록되어 있습니다.
6. **진단 날짜:** INSPIRE 진단 날짜는 하루 단위이고, 퇴원 뒤에 기록된 진단도 있습니다.
7. **투석:** INSPIRE 투석 기록에는 수술 전부터 투석하던 환자(약 70명)도 들어 있습니다. 입원 중 기록만 있습니다.
8. **칸 이름 철자:** INSPIRE의 젖산 칸 이름은 lactate가 아니라 lacate입니다.

## 주제 예시

두 자료로 다룰 수 있는 주제의 예입니다.

| 주제 | 어느 자료로 | 쓰는 변수 |
| --- | --- | --- |
| 수술 전 정보로 수술 후 신장 손상 예측하고, 다른 병원에서 맞는지 보기 | 두 자료 함께 | 나이, 성별, ASA, 응급, 수술 묶음, 크레아티닌, 알부민, 혈색소, 나트륨, 당뇨, 혈압약 |
| 수술 전 정보로 90일 사망 예측 | 두 자료 함께 | 위와 같음 + 사망 시각 |
| 수술 뒤 오래 입원할 환자 예측 | 두 자료 함께 | 위와 같음 + 입·퇴원 시각 |
| 수술 전에 먹던 약과 합병증의 관계 | 두 자료 함께 | 베타차단제, 스타틴, 항응고제, 혈압약 등 + 신장 손상·사망 |
| 출혈량·소변량과 합병증의 관계 | 두 자료 함께 | 출혈량, 소변량 + 신장 손상·재원 기간 |
| 수술 중 저혈압과 수술 후 신장 손상 | INSPIRE | 수술 중 혈압 (5분 간격) + 크레아티닌 |
| 수술 전 NLR(호중구÷림프구)과 합병증 | INSPIRE | 림프구, 호중구 + 사망·재원 기간 |
| 개복과 복강경 수술의 합병증 비교 | INSPIRE | 수술 코드 5번째 글자 + 결과 |
| 수술 중 수액·승압제 양과 합병증 | INSPIRE | 수액, 승압제 + 신장 손상 |

재입원, 예정에 없던 중환자실 입실, 수술 후 수혈, 흡연, 두 병원 비교는 랄프톤 자료에만 있습니다.

## INSPIRE에 없는 것

계획되지 않은 ICU 입실, 수술 부위 감염(진단코드 앞 3자리뿐), 약 용량, 조영제, 수술 후 수혈은 INSPIRE에 없습니다.
