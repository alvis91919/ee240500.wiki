# Topics
* Accelerometers
* Web framework like ruby on rails, django, etc

## Accelerometers
* Introduction
  加速度計顧名思義就是偵測物品(自身)的加速度，比較多廠商採用的方式是在封裝內配置兩個電容點，
  並且在中間使用一個可導電並且可晃動的物質，並且透過偵測導電物質移動改變兩個電容點的電壓，藉此
  計算感測器的移動狀態。不過加速度計只能偵測物體的移動行為，並不具備精確偵測物體角度改變的能力。
  
  在查加速度計時另外找到了陀螺儀，又名角速度計，可用以偵測物體水平改變的狀態，但無法計算物體
  移動的劇烈程度。故我們可以將兩者微機電結合，做出類似像Wii的東西，這也是我第一次知道原來這些電子
  產品背後的原理是這些。

* Related to our labs
  這次我們所用的FRDM-KL25Z，是一個三軸加速度計，另外還有一個觸控的Sensor及一個LED燈。
  且其programming及Communication是透過USB的介面來達成。

### Web framework like ruby on rails, django, etc 
* Introduction
  