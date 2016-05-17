# Topics
* Short range and low power wireless protocols (e.g., zigbee)
* AT commands

## Short range and low power wireless protocols (e.g., zigbee)
* Introduction

  ZigBee是基於IEEE802.15.4標準的低功耗局域網協議。根據國際標準規定，ZigBee技術是一種短距離、低功耗的無線通信技術。其特點是近距離、低複雜度、自組織、低功耗、低數據速率。主要適合用於自動控制和遠程控制領域，可以嵌入各種設備。簡而言之，ZigBee就是一種便宜的，低功耗的近距離無線組網通訊技術。ZigBee是一種低速短距離傳輸的無線網絡協議。ZigBee協議從下到上分別為物理層 (PHY)、媒體訪問控制層(MAC)、傳輸層(TL)、網絡層 (NWK)、應用層 (APL)等。其中物理層和媒體訪問控制層遵循IEEE 802.15.4標準的規定。

* Related to our Lab
  應用於車子的遠端通信。

### AT commands
* Introduction

  海斯命令集（Hayes command set；AT command set）原本是為了海斯智慧300數據機所開發的一種命令語言。這些命令集是由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作。大部分的數據機都跟隨海斯命令集所制定的規則。

 可以被區分為四個群組：

* 基本指令集：一個大寫字元跟著一個數值，例如：M1
* 延伸指令集：一個"&"以及一個大寫字元跟著一個數值，這是基本指令集的延伸，例如：&M1
* 特殊指令集：通常用一個倒斜線（"\"）或一個百分比符號（"%"）；這很廣泛使用在數據機製造廠商
* 暫存器指令集：Sr＝n 其中 r 代表是暫存器的編號，n代表是要指定給暫存器的數值

* Related to our Lab
  利用AT指令集來設定並操控Xbee的內容。