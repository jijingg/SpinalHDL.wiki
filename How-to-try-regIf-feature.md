The regIf feature have not merged yet (Verification not completed）
But you can try and look it.

## clone my spinal fork 
```sh
git clone https://github.com/jijingg/SpinalHDL
cd SpinalHDL
git checkout regif
sbt clean publishLocal 
```

## creat new sbt project 
(sbt1.2.4, scala 2.11.12 are recommended for current Version)

```sh
spinal-workshop/src
├── main
│   └── scala
│       ├── regIFexample.scala
└── test
    └── scala
build.sbt
```
add SpinalHDL1.3.7(which have published to local) into build.sbt 
```scala
name := "spinal-workshop"

version := "0.1"

scalaVersion := "2.11.12"

libraryDependencies ++= Seq(
  "com.github.spinalhdl" % "spinalhdl-core_2.11" % "1.3.9",
  "com.github.spinalhdl" % "spinalhdl-lib_2.11" % "1.3.9"
)
```
## try and look 
add regIFexample.scala
```scala 
import spinal.core._
import spinal.lib._
import spinal.lib.bus.regif._
import spinal.lib.bus.amba3.apb._
import spinal.lib.bus.regif.AccessType._ 

class myRegIf extends Component{
  val slot_end, fram_end, dec_end = in Bool()
  val interrupt = out Bool()
  val ahb = slave(Apb3(Apb3Config(16,32)))

  val busif = BusInterface(ahb,(0x0200,100 Byte),0)

  val M_CRM = busif.newReg("clock reset")
  val M_TRIGGER = busif.newReg("start triggers")
  val M_TURBO_EARLY_QUIT    = busif.newReg(doc = "Turbo Hardware-mode register1")
  val early_quit  = M_TURBO_EARLY_QUIT.field(1 bit, RW, 0, doc = "CRC validate early quit enable").asOutput()
  val early_count = M_TURBO_EARLY_QUIT.field(2 bit, RW, 2, doc = "CRC validate early quit enable").asOutput()

  interrupt := InterruptFactory(busif,"M_NB",slot_end,fram_end,dec_end)
}

object genVerilog extends App{
  SpinalConfig(mode= Verilog,
    targetDirectory = "./"
  ).generate(new myRegIf)
}
```
then run `sbt "runMain genVerilog"`  
you will find `myRegIf.v, myRegIf.html` at current dir.
