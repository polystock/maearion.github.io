# 근거표 — cat-chronic-kidney-disease

작성: 2026-12-05 (일일 작업, 주제 큐 `cat-chronic-kidney-disease | health | 고양이 만성 신장병 — 초기 신호와 IRIS 단계`). 통설 판정 문서 아님.
서술 원칙(쓰기 전 고정): (1) 약 이름·용량은 쓰지 않는다(치료는 수의사 영역). (2) Marino 2014 유병률은 1단계 포함 넓은 기준·단일 병원·소표본이라는 한계와 함께만 쓰고 "고양이 절반" 식으로 일반화하지 않는다. (3) 생존 기간은 ISFM 표에 실린 연구별 중앙값만 쓰고 한 마리의 예후로 바꾸지 않는다. (4) IRIS 단계별 크레아티닌·SDMA 수치는 이번에 원문(PDF)을 열지 못했으므로 쓰지 않고, 기존 문서(pet-senior-health-changes)로 링크만 건다. (5) 열람 도구가 요약으로만 돌려준 부분은 쓰지 않는다.
열람 환경 메모: 셸에서 외부 사이트 접근 불가 → WebFetch(web-fetch 에이전트 경유). 출처 사이트 인용 길이 제한(125자)으로 긴 문장은 조각으로 받았다. 원문 그대로 받은 조각만 근거로 썼다.

## 열람한 자료

| # | 자료 | 열람 경로 | 상태 |
|---|---|---|---|
| S1 | Sparkes AH, Caney S, Chalhoub S, Elliott J, Finch N, Gajanayake I, Langston C, Lefebvre HP, White J, Quimby J. ISFM Consensus Guidelines on the Diagnosis and Management of Feline Chronic Kidney Disease. J Feline Med Surg 2016;18(3):219–239. doi:10.1177/1098612X16631234 (PMC11148907, PMID 26936494) | pmc.ncbi.nlm.nih.gov/articles/PMC11148907 | 본문 전체 원문 열람(참고문헌 끝부분 제외). 221쪽 IRIS 단계 상자는 텍스트에 없음 → 미사용. 근거 등급 표 미확인 |
| M1 | Marino CL, Lascelles BDX, Vaden SL, Gruen ME, Marks SL. Prevalence and classification of chronic kidney disease in cats randomly selected from four age groups and in cats recruited for degenerative joint disease studies. J Feline Med Surg 2014;16(6):465–472 (온라인 2013-11-11). doi:10.1177/1098612X13511446 (PMC4414065) | pmc.ncbi.nlm.nih.gov/articles/PMC4414065 | 앞쪽 약 4만 자(Abstract, Methods, Results, Discussion 앞부분) 원문 열람. 이후(Discussion 끝 문단 등)는 요약만 → 미사용 |
| I1 | International Renal Interest Society. IRIS Staging System (iris-kidney.com/iris-staging-system), IRIS Guidelines (iris-kidney.com/iris-guidelines-1). © 2025 IRIS Ltd. | 두 HTML 페이지 | HTML 원문 열람. 단계별 크레아티닌·단백뇨·혈압 표가 있는 2026 PDF·docx·Pocket Guide는 squarespace 정적 호스트로 302 후 열람 권한 미응답으로 실패 → 미열람 |

## 미열람·사용 안 함
- IRIS_staging_guidelines-2026.pdf / .docx, IRIS Pocket Guide (June 2026) — 미열람. 단계별 수치 사용 안 함.
- Acierno MJ et al. ACVIM consensus statement on systemic hypertension 2018 (PMC6050176) — 열람 권한 미응답으로 실패 → 미열람.
- PMC10816690 (고양이 CKD 진단·병기 종설, JFMS 2013 Suppl 추정) — 본문 일부 열람했으나 서지 정보(저자·제목·권호)를 열람 원문에서 확인하지 못함 → 사용 안 함.
- PMC6979089 표 1 — IRIS 단계표가 아닌 연구 대상 특성표 → 사용 안 함.
- 검색 결과의 IDEXX 소책자, Cornell, 블로그 등 2차·업체 자료 — 근거로 쓰지 않음.

## 문장별 근거

| 본문 문장(또는 수치) | 출처 | 원문 위치 | 원문 해당 내용 요지 |
|---|---|---|---|
| 만성 신장병은 고양이에게 흔한 병 | S1 | Introduction | "Chronic kidney disease (CKD) is a common feline disease." |
| 영국 1차 병원 신장병 유병률 약 4% | S1 | Introduction | "a large UK study estimated that the prevalence of feline renal disease in first opinion practices was ~4%" |
| 나이 든 고양이에서 더 흔하고 10세 넘은 고양이 30~40% 이상 | S1 | Introduction | "CKD is more common in older cats"; "may affect ⩾30–40% of cats over 10 years of age." |
| 영국 한 연구에서 5세 이상 고양이 가장 흔한 사망 원인 | S1 | Introduction | "Renal disease was the most common cause of mortality in cats ⩾5 years of age in a UK study" |
| 나이 외 뚜렷한 위험 요인 미확인 | S1 | Introduction | "Other than age, clear risk factors for development of CKD have not been identified in cats" |
| Marino: 단일 고양이 전문 병원, 네 나이대 각 25마리 무작위 선발(100마리), 소변 미채취·신장 미확인 14마리 제외, 86마리 분석 | M1 | Methods Part 1; Results Part 1; Discussion | "divided into four age groups..."; "This yielded a cohort of 100 cats with 25 cats that had been randomly selected in each age group."; "Fourteen cats were excluded from the study because either a urine sample was not collected for urine analysis or the kidneys were not visible on radiographs"; "Of the 86 remaining..."; "The RS group of cats was recruited from a single feline-only practice in the USA." |
| 요비중·방사선 신장 모양 등으로 평가, IRIS 단계 분류(1단계 포함) | M1 | CKD evaluation | "cats with a USG of 1.013–1.034 without other indicators of kidney disease were categorized as CKDneg"; "If the features of parenchymal mineralization, irregular margins and/or misshapen kidneys were seen radiographically..."; "Cats with CKD were staged according to the IRIS guidelines"; 1단계 13.9%(12/86) |
| 50%(43/86), 예상보다 높음 | M1 | Abstract; Results | "Of the RS cats, 50% (43/86) were CKDpos"; "higher than expected at 50%" |
| 15세 미만 세 나이대 37.5%, 40.9%, 42.1%로 비슷 | M1 | Discussion | "the prevalence of CKD in the three age groups <15 years was very similar (37.5%, 40.9%, 42.1%)" |
| 단일 병원(미국), 지역별 먹이·관리 차이 가능 | M1 | Limitations; Discussion | "The RS group of cats was recruited from a single feline-only practice in the USA."; "Feeding and maintenance of these cats may differ from other geographical locations" |
| 1~15세에서 흔함, 모든 나이 선별 검사 제안 | M1 | Abstract; Discussion | "CKD was common in cats between 1 and 15 years of age..."; "Our data indicate that cats of all ages should be screened for CKD" |
| 시사 소견: 체중 감소·마른 몸, 다음·다뇨, 설명 안 되는 탈수, 신장 크기 변화 | S1 | Introduction; Routine diagnosis | "weight loss or poor body condition, polyuria/polydipsia (PU/PD), higher creatinine concentrations, dehydration"; "Historical and clinical findings suggestive of CKD, such as weight loss, altered kidney size, unexplained dehydration, PU/PD" |
| 의무적 이뇨로 탈수되기 쉬움 | S1 | Managing hydration | "CKD is associated with variable obligatory diuresis, and affected cats may be predisposed to dehydration" |
| 요독 물질로 메스꺼움·구토·식욕 부진; 식욕 부진은 보호자의 삶의 질 걱정 | S1 | Managing inappetence, nausea and vomiting | "Cats with CKD can suffer from nausea, vomiting and inappetence as a result of uraemic toxins"; "Inappetence is a significant QoL concern for owners" |
| 일부는 고질소혈증 전에 농축 능력 저하 | S1 | Routine diagnosis | "Some cats have reduced urine concentrating ability before they develop overt azotaemia." |
| 간단·정확한 지표 없음 | S1 | Routine diagnosis | "A simple, accurate biomarker to assess renal function does not currently exist." |
| 진단 근거(첫 목록): 크레아티닌 >140 µmol/l(>1.6 mg/dl) + USG <1.035 + 몇 주~몇 달 지속(또는 지속 증상 병력). 기준 미충족 CKD(둘째 목록 "not all cats with CKD will meet these criteria"): 영상 구조 변화, 지속 신장성 단백뇨, 기준 대비 15% 초과 지속 상승 | S1 | Routine diagnosis | "An increased serum creatinine concentration >140 µmol/l (>1.6 mg/dl); together with"; "An inappropriately low USG (<1.035); and"; "Chronic kidney damage evidenced by structural changes to the kidney recognised on diagnostic imaging"; "Evidence that these changes are sustained (over several weeks or months)"; "A persistent and substantial (>15%) increase in serum creatinine from previously determined baseline values" |
| 정의 불명확하나 지속 손상(예: 3개월 이상) 증거 필요 | S1 | Routine diagnosis | "Although CKD has not been clearly defined in cats, similar principles should apply"; "there should be evidence of sustained functional or structural kidney damage (eg, ⩾3 months' duration)." |
| 크레아티닌은 근육량·수분 영향, 부정확 | S1 | Routine diagnosis | "Creatinine concentration is affected by lean tissue mass and hydration."; "Creatinine is an imprecise marker of GFR though;" |
| USG는 사료 영향, 일부 고질소혈증 고양이는 ≥1.035 | S1 | Routine diagnosis | "this can be affected by diet,"; "occasionally some cats with azotaemic CKD will produce a USG ⩾1.035." |
| SDMA: 크레아티닌보다 민감해 보임, 근육량 영향 없어 보임, 단독 선별 검사로는 권하지 않음 | S1 | SDMA | "It appears to offer greater sensitivity than creatinine for detection of early CKD"; "does not appear to be affected by muscle mass."; "Although it cannot currently be recommended as a single screening test for CKD," |
| SDMA 상한 14 μg/dl(개·고양이), 지속적으로 높으면 다른 소견 없어도 CKD 진단에 부합 | I1 | Staging System | "The upper limit of the reference interval for blood SDMA is 14 μg/dl for both dogs and cats."; "Persistently elevated blood SDMA above this level would be consistent with a diagnosis of CKD (even in the absence of any other findings)." |
| 단계 분류는 진단 방법 아님, 진단 후 | I1 | Staging System | "The logical steps of arriving at a diagnosis of CKD need to happen before a patient is staged."; "not a means of diagnosing CKD" |
| 안정된 CKD에만 적용 | I1 | Staging System | "the IRIS staging system is only applicable to dogs and cats with stable CKD" |
| 공복 크레아티닌, 안정 상태 두 번 이상 | I1 | Guidelines | "based initially on fasting blood creatinine, assessed on at least two occasions in the stable patient" |
| 수분 충분한 고양이에 적용 | S1 | Routine investigation and staging | "Staging is applicable in cats with confirmed, stable CKD that are well hydrated" |
| 크레아티닌·SDMA 불일치 시 더 높은 단계 | I1 | Staging System | "If in doubt, the IRIS Board advises that the higher stage be applied" |
| 가능하면 단백뇨·혈압으로 세분 | I1 | Staging System | "the IRIS Board recommends that dogs and cats be substaged whenever possible" |
| 크레아티닌 정상 범위 환자의 1단계 분류에는 다른 이상 필요 + 다섯 예 | I1 | Staging System | "for a patient to be classified in Stage 1, for example, some other abnormality must be detected"; 다섯 항목: 신장 외 원인 없는 농축 능력 부족, 지속 신장성 단백뇨, 촉진·영상 확인 신장 크기·모양 이상, 생검 이상, 수분 충분 상태에서 반복 측정 크레아티닌·SDMA 상승 |
| SDMA 15~17 μg/dl이면 1단계 | I1 | Staging System | "Dogs and cats with blood SDMA values of 15 to 17 would be placed in IRIS CKD Stage 1" |
| UPC <0.2 비단백뇨, 0.2–0.4 경계, >0.4 단백뇨 | S1 | Managing proteinuria | "Non-proteinuric: UPCR <0.2"; "Borderline proteinuric: UPCR 0.2–0.4"; "Overtly proteinuric: UPCR >0.4" |
| 단백뇨 지속 확인: 2주 이상 걸쳐 3회 이상 소변 | I1 | Staging System | "in three or more urine samples collected over at least a two-week period" |
| 고혈압: SBP 지속 >160–180 mmHg; 목표 <150–160 | S1 | Managing hypertension | "hypertension is usually defined as an SBP persistently >160–180 mmHg"; "treatment aims to reduce SBP to <150–160 mmHg." |
| 단계가 예후와 관련 | S1 | Routine investigation and staging | "the stage (severity) of disease is related to the prognosis for the patient" |
| 단계별 생존 중앙값(2/3/4단계): Boyd 1151/778/103, King 미도달/~500/~70, Syme 504/154/57, Geddes 490/263/20 | S1 | 표 2 | Studies evaluating IRIS stage and prognosis |
| UPC별 생존 중앙값 ~1000/~500/~400일, 다른 연구도 비슷 | S1 | Managing proteinuria | "cats with a UPCR <0.2 were reported to have a median survival time of ~1000 days compared with ~500 days for those with a UPCR of 0.2–0.4, and ~400 days for those with a UPCR >0.4."; "Very similar findings have also been reported elsewhere." |
| 관리는 대부분 보존·대증, 2·3단계 진행 늦추기 | S1 | Approach to management | "Management of CKD is largely focused on supportive and symptomatic therapy"; "slowing the progression of disease (especially in CKD stages 2 and 3)." |
| 처방식이 요독 증상 감소, 생존 유의하게 연장 | S1 | Protein and phosphate restriction | "renal diets have been shown to reduce clinical signs of uraemia"; "to significantly prolong longevity" |
| 처방식 생존 중앙값: Elliott 264 vs 633, Plantinga 210 vs 480, Ross ~730 vs 미도달 | S1 | 표 3 | median survival, days |
| 주로 인 제한 덕분으로 여겨짐; 고인산혈증은 진행과 관련; 단백질 제한만은 근거 적음 | S1 | Protein and phosphate restriction | "phosphate restriction is thought to be mainly responsible for the improved longevity seen."; "hyperphosphataemia is known to be associated with progression of CKD,"; "there is little evidence that this alone has a major effect on progression of CKD." |
| 물 자유 급여, 가능하면 습식 사료 | S1 | Managing hydration | "Free access to good quality water should be provided at all times"; "Feeding a wet diet rather than dry diet where possible is important, as it will also increase water intake." |
| 외래 피하 수액 반복 가능 | S1 | Managing hydration | "Repeated subcutaneous fluid therapy (75–150 ml every 1–3 days) can be used on an outpatient basis" (용량은 본문에 안 씀) |
| 고혈압이 진행 위험 요인인 것은 고양이에서 입증 안 됨 | S1 | Managing hypertension | "While hypertension is an independent risk factor for progressive CKD in dogs and people"; "this has not been proven in cats." |
| UPC >0.4면 단백뇨 치료(IRIS·ACVIM), RAAS 차단의 생존 이익 미입증 | S1 | Managing proteinuria | "currently IRIS and ACVIM guidelines suggest antiproteinuric therapy should be instituted in CKD cats with a UPCR >0.4."; "However, a survival benefit from RAAS blockade in cats has not been demonstrated." |
| 2·3단계 위약 대조 시험에서 구토 감소, 식욕·체중 증가 약 | S1 | Managing inappetence | "In placebo-controlled trials of cats with stage 2 or 3 CKD, maropitant ... was shown to reduce vomiting"; mirtazapine "reduced vomiting and also increased appetite and weight." (약 이름은 본문에 안 씀) |
| 대황·프리/프로바이오틱스 효과 없음 | S1 | Other nutrients | "Other dietary supplements, including Chinese rhubarb (Rheum officinale) and a prebiotic/probiotic combination, have not shown any beneficial effects." |
| 줄기세포 효과 없음, 권하지 않음 | S1 | Other treatments | "Pilot studies investigating stem cell therapy for feline CKD have not to date demonstrated beneficial effects"; "Consequently, this treatment is not currently recommended." |
| 단백 동화 스테로이드 정보 부족, 권하지 않음 | S1 | Other treatments | "Information regarding the efficacy of anabolic steroids for cats with CKD is lacking"; "their use is not currently recommended." |
| 항산화제 신장 보호 효과 미정 | S1 | Other nutrients | "Whether this results in any renoprotective effect remains to be determined." |
| 7세 초과 6개월마다 검진(체중·BCS·혈압), 적어도 연 1회 혈액·생화학·소변 | S1 | Routine diagnosis | "health checks every 6 months for cats >7 years of age"; "including evaluation of body weight, body condition score and blood pressure"; "selected diagnostic testing (including haematology, serum biochemistry screening and routine urinalysis) at least annually" (ICC/ISFM, AAFP, AAHA 권고로 소개) |
| 7세 초과에서 크레아티닌·SDMA 정기(예: 매년) 반복 측정 도움 | S1 | Routine diagnosis | "serial (eg, annual or bi-annual) assessment of serum creatinine or symmetric dimethylarginine"; "may be helpful in older cats (>7 years of age)" |

## 독립 검수 경과
- 1차(새 에이전트, 원고·참고문헌만 전달): 불일치 1(영상 구조 변화를 진단 기준 목록에 넣음), 출처에 없음 1("진찰이나 영상에서 확인" 괄호), 주의 1(Marino "작은 표본"은 한계 서술 맥락 아님), 단순화 3(지속 증상 병력 대안 누락, IRIS "If in doubt" 조건 누락, 단백 동화 스테로이드 부작용 이유 누락) → 모두 수정.
- 2차(다른 새 에이전트): 불일치 0, 부분 일치 1(CKD 고양이 장기 손상 간주는 표 5의 160–179 mmHg 행 한정), 출처에 없음 3(편집 해설: "둘 중 하나" 일반화 불가, 중앙값 해설, 15% 상승 확인 논리) → 규칙대로 4문장 모두 삭제.
- 외부 검수(PR #49 댓글, 6d4789f 대상): 불일치 2 — (1) Marino 무작위 선발 수(100마리)와 분석 수(86마리) 구분 누락, (2) §4 소제목 "1단계는 수치만으로 정하지 않는다"가 SDMA 지속 상승·15~17 μg/dl 1단계 규정과 어긋남 → 둘 다 수정(선발·제외·분석 수 명시, 소제목을 크레아티닌 한정으로 바꾸고 SDMA 1단계 문장 추가).
