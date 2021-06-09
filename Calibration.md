# 測定器A (プラしん)

- compton edgeをerror functionでfittingすることについて

    クライン仁科の公式を参照すると、あんまり良くないと思う。  
    が、前回の班のgaussian fittingよリは良くなると考えて採用した。

## Na

- AとCでcoincidenceを取った
  - 15分ぐらいで12000 events
- error functionでfittingした
- Cのgaussianのfitting結果をerror functionの初期値に使った
- data
  - Na_run01, 02, 03

![A_Na](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/Na_CE_OSN(A).svg)

## Cs

- コインし取ってない
- 部屋を暗くして測定した
- 数分で10000 events
- Error functionでfittingした　きれい
- data
  - A_Cs_1900V_24mV_dark

![A_Cs](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/A_Cs_1900V.svg)

## Co

- AとCでコインし取った
- この検出器は2つのcompton edgeを分離できない程度の分解能
- Coの崩壊の原理より, 光電ピークによって2つのcompton edgeを分離した
- data
  - Co_run01, 02
  - 27時間ぐらい測定した

<img src="https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/Co_run1%2B2%20area1.svg" alt="A_Co_CE" style="zoom:50%;" /> <img src="https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/Co_run1%2B2%20area4.svg" alt="A_Co_PE" style="zoom:50%;" />

<img src="https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/Co_run1%2B2%20left%20area4.svg" alt="A_Co_CE_left" style="zoom:50%;" /> <img src="https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/Co_run1%2B2%20right%20area4.svg" alt="A_Co_CE_right" style="zoom:50%;" />

## 直線

- 切片が大きい
- 手作りであることが原因と考えられる
- 波形データの積分をいじるとよくなるかも

![A_clb](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/A_prop.svg)

# 測定器B (NaI)

- どの線源に関してもcoincidenceを取ってないので測定時間は数分

## Na

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/B_Na_1800V_30mV.svg)



## Cs

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/B_Cs_1800V_35mV.svg)

## Co

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/B_Co_1800V_30mV.svg)

## 直線

![B_calb_liner](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/B_prop.svg)

# 測定器C (Nal)

どの線源に関してもcoincidenceを取ってないので測定時間は数分

## Na

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/C_Na_1600V.svg)

## Cs

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/C_Cs_1600V.svg)

## Co

![](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/C_Na_1600V.svg)

## 直線

![B_calb_liner](https://github.com/hmdyt/b4ex_NaI/blob/main/img/calibration/C_prop.svg)
