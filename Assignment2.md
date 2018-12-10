## PRAK02
### UNF
**formID**|**formName**|**semester**|**session**|**studName**|**matricNo**|**organization**|**lecName**|**lecID**|**TotalA**|**TotalB**|**TotalC**|**TotalD**|**TotalE**|**TotalF**|**SectA**|**SectB**|**Total**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
1001|Lecturer Evaluation Form|8|A181|Tan Sze Yun|239333|Microsoft Corporation|Ali|572698|15|10|14|18|9|5|25|46|71
1002|Lecturer Evaluation Form|8|A181|Yew Chian Li|254357|Google|Ali|572698|14|9|13|19|7|2|23|41|64
1003|Lecturer Evaluation Form|7|A181|Yap Wei Jian|253070|IBM|Ali|572698|13|7|15|17|8|3|20|43|63
1004|Lecturer Evaluation Form|7|A181|Na Yong Teck|254989|Oracle Corporation|Ali|572698|12|8|12|15|6|4|20|37|57
1005|Lecturer Evaluation Form|8|A181|Lee Kai QI|244892|Youtube|Ali|572698|15|9|13|16|5|5|24|39|63

### 1NF
**formID**|**formName**|**studName**|**matricNo**|**semester**|**session**|**organization**|**SectA**|**SectB**|**Total**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
1001|Lecturer Evaluation Form|Tan Sze Yun|239333|8|A181|Microsoft Corporation|25|46|71
1002|Lecturer Evaluation Form|Yew Chian Li|254357|8|A181|Google|23|41|64
1003|Lecturer Evaluation Form|Yap Wei Jian|253070|7|A181|IBM|20|43|63
1004|Lecturer Evaluation Form|Na Yong Teck|254989|7|A181|Oracle Corporation|20|37|57
1005|Lecturer Evaluation Form|Lee Kai QI|244892|8|A181|Youtube|24|39|63


**lecName**|**lecID**|**TotalA**|**TotalB**|**TotalC**|**TotalD**|**TotalE**|**TotalF**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Ali|572698|15|10|14|18|9|5
Ali|572698|14|9|13|19|7|2
Ali|572698|13|7|15|17|8|3
Ali|572698|12|8|12|15|6|4
Ali|572698|15|9|13|16|5|5

### 2NF
| formID | formName                 | MatricNo | LecID  | SectA | SectB | Total |
|--------|--------------------------|----------|--------|-------|-------|-------|
| 1001   | Lecturer Evaluation Form | 239333   | 572698 | 25    | 46    | 71    |
| 1002   | Lecturer Evaluation Form | 254357   | 572698 | 23    | 41    | 64    |
| 1003   | Lecturer Evaluation Form | 253070   | 572698 | 20    | 43    | 63    |
| 1004   | Lecturer Evaluation Form | 254989   | 572698 | 20    | 37    | 57    |
| 1005   | Lecturer Evaluation Form | 244892   | 572698 | 24    | 39    | 63    |

| matricNo | studName     | semester | session | organization          |
|----------|--------------|----------|---------|-----------------------|
| 239333   | Tan Sze Yun  | 8        | A181    | Microsoft Corporation |
| 254357   | Yew Chian Li | 8        | A181    | Google                |
| 253070   | Yap Wei Jian | 7        | A181    | IBM                   |
| 254989   | Na Yong Teck | 7        | A181    | Oracle Corporation    |
| 244892   | Lee Kai QI   | 8        | A181    | Youtube               |

| lecID  | lecName | matricNo | TotalA | TotalB | TotalC | TotalD | TotalE | TotalF |
|--------|---------|----------|--------|--------|--------|--------|--------|--------|
| 572698 | Ali     | 239333   | 15     | 10     | 14     | 18     | 9      | 5      |
| 572698 | Ali     | 254357   | 14     | 9      | 13     | 19     | 7      | 2      |
| 572698 | Ali     | 253070   | 13     | 7      | 15     | 17     | 8      | 3      |
| 572698 | Ali     | 254989   | 12     | 8      | 12     | 15     | 6      | 4      |
| 572698 | Ali     | 244892   | 15     | 9      | 13     | 16     | 5      | 5      |

### 3NF
| formID | formName                 | MatricNo | LecID  | SectA | SectB | Total |
|--------|--------------------------|----------|--------|-------|-------|-------|
| 1001   | Lecturer Evaluation Form | 239333   | 572698 | 25    | 46    | 71    |
| 1002   | Lecturer Evaluation Form | 254357   | 572698 | 23    | 41    | 64    |
| 1003   | Lecturer Evaluation Form | 253070   | 572698 | 20    | 43    | 63    |
| 1004   | Lecturer Evaluation Form | 254989   | 572698 | 20    | 37    | 57    |
| 1005   | Lecturer Evaluation Form | 244892   | 572698 | 24    | 39    | 63    |

| matricNo | studName     | semester | session | organization          |
|----------|--------------|----------|---------|-----------------------|
| 239333   | Tan Sze Yun  | 8        | A181    | Microsoft Corporation |
| 254357   | Yew Chian Li | 8        | A181    | Google                |
| 253070   | Yap Wei Jian | 7        | A181    | IBM                   |
| 254989   | Na Yong Teck | 7        | A181    | Oracle Corporation    |
| 244892   | Lee Kai QI   | 8        | A181    | Youtube               |

| MatricNo | TotalA | TotalB | TotalC | TotalD | TotalE | TotalF |
|----------|--------|--------|--------|--------|--------|--------|
| 239333   | 15     | 10     | 14     | 18     | 9      | 5      |
| 254357   | 14     | 9      | 13     | 19     | 7      | 2      |
| 253070   | 13     | 7      | 15     | 17     | 8      | 3      |
| 254989   | 12     | 8      | 12     | 15     | 6      | 4      |
| 244892   | 15     | 9      | 13     | 16     | 5      | 5      |

| lecID  | lecName |
|--------|---------|
| 572698 | Ali     |

## PRAK01
### UNF
**formID**|**formName**|**semester**|**session**|**StaffID**|**StaffName**|**StudName**|**MatricNo**|**Organization**|**TA**|**TB**|**TC**|**TD**|**TE**|**TF**|**SA**|**SB**|**T**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
2001|Organization Evaluation Form|8|A181|789456|Abu|Tan Sze Yun|239333|Microsoft Corporation|18|9|14|15|14|19|27|62|89
2002|Organization Evaluation Form|8|A181|789456|Abu|Yew Chian Li|254357|Google|17|7|15|14|15|20|24|64|88
2003|Organization Evaluation Form|7|A181|789456|Abu|Yap Wei Jian|253070|IBM|20|8|14|14|13|18|28|59|87
2004|Organization Evaluation Form|7|A181|789456|Abu|Na Yong Teck|254989|Oracle Corporation|18|9|13|15|14|17|27|86|113
2005|Organization Evaluation Form|8|A181|789456|Abu|Lee Kai QI|244892|Youtube|19|7|14|13|15|19|26|61|87

### 1NF
**formID**|**formName**|**semester**|**session**|**StudName**|**MatricNo**|**Organization**|**SA**|**SB**|**T**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
2001|Organization Evaluation Form|8|A181|Tan Sze Yun|239333|Microsoft Corporation|27|62|89
2002|Organization Evaluation Form|8|A181|Yew Chian Li|254357|Google|24|64|88
2003|Organization Evaluation Form|7|A181|Yap Wei Jian|253070|IBM|28|59|87
2004|Organization Evaluation Form|7|A181|Na Yong Teck|254989|Oracle Corporation|27|59|86
2005|Organization Evaluation Form|8|A181|Lee Kai QI|244892|Youtube|26|61|87

**StaffID**|**StaffName**|**TA**|**TB**|**TC**|**TD**|**TE**|**TF**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
789456|Abu|18|9|14|15|14|19
789456|Abu|17|7|15|14|15|20
789456|Abu|20|8|14|14|13|18
789456|Abu|18|9|13|15|14|17
789456|Abu|19|7|14|13|15|19

### 2NF

| formID | formName                     | MatricNo | StaffID | SA | SB | T  |
|--------|------------------------------|----------|---------|----|----|----|
| 2001   | Organization Evaluation Form | 239333   | 789456  | 27 | 62 | 89 |
| 2002   | Organization Evaluation Form | 254357   | 789456  | 24 | 64 | 88 |
| 2003   | Organization Evaluation Form | 253070   | 789456  | 28 | 59 | 87 |
| 2004   | Organization Evaluation Form | 254989   | 789456  | 27 | 59 | 86 |
| 2005   | Organization Evaluation Form | 244892   | 789456  | 26 | 61 | 87 | 

| matricNo | studName     | semester | session | organization          |
|----------|--------------|----------|---------|-----------------------|
| 239333   | Tan Sze Yun  | 8        | A181    | Microsoft Corporation |
| 254357   | Yew Chian Li | 8        | A181    | Google                |
| 253070   | Yap Wei Jian | 7        | A181    | IBM                   |
| 254989   | Na Yong Teck | 7        | A181    | Oracle Corporation    |
| 244892   | Lee Kai QI   | 8        | A181    | Youtube               |

| StaffID | StaffName | MatricNo | TA | TB | TC | TD | TE | TF |
|---------|-----------|----------|----|----|----|----|----|----|
| 789456  | Abu       | 239333   | 18 | 9  | 14 | 15 | 14 | 19 |
| 789456  | Abu       | 254357   | 17 | 7  | 15 | 14 | 15 | 20 |
| 789456  | Abu       | 253070   | 20 | 8  | 14 | 14 | 13 | 18 |
| 789456  | Abu       | 254989   | 18 | 9  | 13 | 15 | 14 | 17 |
| 789456  | Abu       | 244892   | 19 | 7  | 14 | 13 | 15 | 19 |

### 3NF
| formID | formName                     | MatricNo | StaffID | SA | SB | T  |
|--------|------------------------------|----------|---------|----|----|----|
| 2001   | Organization Evaluation Form | 239333   | 789456  | 27 | 62 | 89 |
| 2002   | Organization Evaluation Form | 254357   | 789456  | 24 | 64 | 88 |
| 2003   | Organization Evaluation Form | 253070   | 789456  | 28 | 59 | 87 |
| 2004   | Organization Evaluation Form | 254989   | 789456  | 27 | 59 | 86 |
| 2005   | Organization Evaluation Form | 244892   | 789456  | 26 | 61 | 87 |

| matricNo | studName     | semester | session | organization          |
|----------|--------------|----------|---------|-----------------------|
| 239333   | Tan Sze Yun  | 8        | A181    | Microsoft Corporation |
| 254357   | Yew Chian Li | 8        | A181    | Google                |
| 253070   | Yap Wei Jian | 7        | A181    | IBM                   |
| 254989   | Na Yong Teck | 7        | A181    | Oracle Corporation    |
| 244892   | Lee Kai QI   | 8        | A181    | Youtube               |

| MatricNo | TA | TB | TC | TD | TE | TF |
|----------|----|----|----|----|----|----|
| 239333   | 18 | 9  | 14 | 15 | 14 | 19 |
| 254357   | 17 | 7  | 15 | 14 | 15 | 20 |
| 253070   | 20 | 8  | 14 | 14 | 13 | 18 |
| 254989   | 18 | 9  | 13 | 15 | 14 | 17 |
| 244892   | 19 | 7  | 14 | 13 | 15 | 19 |

| StaffID | StaffName |
|---------|-----------|
| 789456  | Abu       |

**Video presentation** : https://www.youtube.com/watch?v=QZQSv_8wnjk&feature=youtu.be

**Reference**

Staff Report.Employee Evaluation Checklist.(March 23, 2001).Retrieved from https://www.workforce.com/2001/03/23/employee-evaluation-checklist/