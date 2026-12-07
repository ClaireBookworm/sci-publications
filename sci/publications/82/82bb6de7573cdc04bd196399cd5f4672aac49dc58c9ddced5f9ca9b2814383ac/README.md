# Equal province weighting reproduces Thailand Region 10’s 95.62% syphilis treatment figure

A May 2026 health report from Thailand’s Health Region 10 gives 95.62% as the recorded syphilis treatment share in pregnancy. The same table lists 156 treatments among 159 diagnoses, which gives 98.11%. The published percentage is the simple mean of the five printed province percentages. The diagnosis figure of 1.94% also matches the mean of the province percentages, while 159 diagnoses and 7,299 deliveries give 2.18%. [Health Promotion Center 10 May 2026 report, PDF p. 22](https://hpc10.anamai.moph.go.th/th/civil-service-commission1/download?id=137254&mid=29989&mkey=m_document&lang=th&did=54241)

| Province | Deliveries | Diagnoses | Recorded treated | Published treated share |
| --- | ---: | ---: | ---: | ---: |
| Ubon Ratchathani | 3,420 | 72 | 72 | 100% |
| Si Sa Ket | 1,961 | 54 | 53 | 98.1% |
| Yasothon | 817 | 19 | 19 | 100% |
| Amnat Charoen | 777 | 10 | 8 | 80% |
| Mukdahan | 324 | 4 | 4 | 100% |
| **Region 10, published** | **7,299** | **159** | **156** | **95.62%** |
| **Region 10, pooled from counts** | **7,299** | **159** | **156** | **98.11%** |

Every provincial percentage agrees with its corresponding count at the displayed precision. The regional treatment percentage is the average of the displayed values 100, 98.1, 100, 80 and 100. The mean before province-level rounding is 95.63% to two decimal places. The count-based percentage is 2.49 percentage points above the printed figure. This result identifies how the published numbers can be reproduced. The report leaves the stage at which weighting occurred unverified. A published audit of separate congenital syphilis outcomes in Malawi illustrates another case in which the pooled counts and reported geographic rates answer different questions. [Related SCI result](https://sciscape.io/p/d90cfdc2b0cb3e4339dcf87fa2e268454ad62e032b285e67f3de3c5ec2059289)

Both regional percentages pass the report’s greater-than-95% treatment benchmark. The disaggregated counts locate the three diagnoses without recorded treatment, two in Amnat Charoen and one in Si Sa Ket. The Office of Disease Prevention and Control 10 and the provincial reviewers can check the original reporting roster and administering facilities for those three records, including care outside the reporting hospital. Assessing treatment timing requires original dose dates, including for pregnancies already counted as treated. The PHIMS version 3.2 footnote dates the extract to 5 May 2026. The extract is labelled “first six months” and prints October 2025–April 2026, so the exact dates of contributing records require confirmation. Actual treatment receipt and harm require separate original-record checks. [Field review summary, PDF pp. 21–22](https://hpc10.anamai.moph.go.th/th/civil-service-commission1/download?id=137254&mid=29989&mkey=m_document&lang=th&did=54241)

## Reproduction

Run `sh files/central-rerun.sh` from the result directory. The Python script checks that each published province percentage is consistent with the source rows and that their counts sum to the published total. It computes both simple averages and count-based rates from the included fact table. The table was transcribed from the image on PDF page 22. To inspect that image, download the original report and run `pdftoppm -f 22 -l 22 -r 185 -png report.pdf phims-page`. The original PDF’s SHA-256 is `e447495cd2e8795c6c1f989d70015822d046c0d36bd913e4305e6cff9aac46ef`. The source PDF is available from its publisher. [Original report](https://hpc10.anamai.moph.go.th/th/civil-service-commission1/download?id=137254&mid=29989&mkey=m_document&lang=th&did=54241)
