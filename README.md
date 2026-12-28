# PHUPI

This article provides executables of all frameworks and all datasets used in our research of Prelarge-based High Utility Pattern analysis approach with Indexed List.

The executables include all the frameworks, such as PHUPI, PIHUPM, IIHUM, IIMHAUP*, PIHAUPA*, and PULM* and all the datasets which are used in our experiments: Amazon, Reddit, RottenTomato, Twitter and T10I4D200K—T10I4D1000K.

All executables were compiled to run on 64-bit architectures.

Please refer to the following guide:

1. Note that the name of the executable for each algorithm is as follows:

| Original Name   | PHUPI | PIHUPM | IIHUM | IIMHAUP* | PIHAUPA* | PULM* |
| --------------- | ----- | ------ | ----- | -------- | -------- | ----- |
| Executable Name | PHUPI | PIHUPM | IIHUM | IIMHAUP  | PIHAUPA  | PULM  |

2. The parameters of the executables are as follows:

 for PHUPI, PIHUPM, PIHAUPA*, and PULM*
```bash
[0]          [1]                  [2]                  [3]                       [4]                           [5]            [6]               [7]
[Executable] [Upper Threshold(%)] [Lower Threshold(%)] [Utility Data Path(.txt)] [Transaction Data Path(.txt)] [ODB-Ratio(%)] [Division Number] [Output File Name(.txt)]
```
 for IIHUM and IIMHAUP*
```bash
[0]          [1]                  [2]                       [3]                           [4]            [5]               [6]
[Executable] [Upper Threshold(%)] [Utility Data Path(.txt)] [Transaction Data Path(.txt)] [ODB-Ratio(%)] [Division Number] [Output File Name(.txt)]
```

3. Next, the characteristics of each dataset are as follows:

|  Dataset     | Number of Transactions| Number of Items | Average Transaction Length |
| ------------ | --------------------- | --------------- | -------------------------- |
| Amazon       | 999,999               | 215,924         | 15.2                       |
| Reddit       | 151,673               | 25,760          | 7.1                        |
| RottenTomato | 1,000,000             | 116,663         | 14.7                       |
| Twitter      | 416,795               | 75,172          | 11.4                       |
| T10I4D200K   | 200,000               | 1,000           | 10.0                       |
| T10I4D400K   | 400,000               | 1,000           | 10.0                       |
| T10I4D600K   | 600,000               | 1,000           | 10.0                       |
| T10I4D800K   | 800,000               | 1,000           | 10.0                       |
| T10I4D1000K  | 1,000,000             | 1,000           | 10.0                       |

The datasets can be found at https://drive.google.com/file/d/12y3Iw2QIMsy5YgaohnhSDwZCXWg5_52N/view?usp=sharing.

4. For example
```bash
PHUPI.exe 0.20 0.08 "../Data/Amazon(Util).txt" "../Data/Amazon.txt" 99.91 9 PHUPI.txt 
```
will run PHUPI on Amazon, with the upper threshold and lower threshold set to 0.20 and 0.08, respectively, the original data ratio set to 99.91%, the division number set to 9, and the output file specified as PHUPI.txt.

```bash
IIHUM.exe 0.04 "../Data/Reddit(Util).txt" "../Data/Reddit.txt" 99.91 9 IIHUM.txt
```
will run IIHUM on Reddit, with the upper threshold set to 0.04, the original data ratio set to 99.91%, the division number set to 9, and the output file specified as IIHUM.txt.

5. The output directory "/out" is required for writing result patterns for all algorithms.

6. The brute-force algorithm and the complete results of the brute-force evaluation are provided in the Brute-force folder.