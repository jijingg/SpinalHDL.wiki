here two way of symmetric as a record:
1. merge symmetric and sat one step [code](https://github.com/jijingg/SpinalHDL/blob/symmetric/core/src/main/scala/spinal/core/SInt.scala#L129)
2. symmetric as a single step at last [code](https://github.com/jijingg/SpinalHDL/blob/dev/core/src/main/scala/spinal/core/SInt.scala#L365)
**way2 more elegant**, way1 Discard
![verilog](https://user-images.githubusercontent.com/6213885/76158002-e9badb00-614b-11ea-931c-846022a32085.png)
