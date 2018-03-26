刚开始接触log4go项目时，没有注意到配置的重要性。

阅读了log4j、log4net、log4cpp、log4cplus的部分代码，发现它们都是以xml配置来驱动日志系统运行的。

## 多个源文件共享一个logger

最简单的方式是新建一个logger.go文件。

```go
package main

import (
	l4g "github.com/ccpaging/nxlog4go"
	"github.com/ccpaging/nxlog4go/color"
	"github.com/ccpaging/nxlog4go/file"
	"github.com/ccpaging/nxlog4go/socket"
)

var log = l4g.GetLogger()
```

`l4g.GetLogger()` 从nxlog4go中取出预定义的logger。

或者用`l4g.New(l4g.DEBUG)` 新建全局 Logger。

```go
var log = l4g.New(l4g.DEBUG)
```

## 初始化logger

可以在新建时直接链接配置函数。

```go
var log = l4g.GetLogger().SetCaller(false).SetPattern("[%T] [%L] (%s) %M\n")
```

或者在init()中配置，如果不使用配置文件的话。

```go
var log = l4g.GetLogger()

init() {
    log = log.SetCaller(false).SetPattern("[%T] [%L] (%s) %M\n")
}

```

* 打开 LogLog 内部日志

```go
	l4g.GetLogLog().SetLevel(l4g.TRACE)
``` 

缺省状态下，loglog 是 nil。调用`GetLogLog()`自动新建。源程序如下：

```go
// Return internal logger.
// This logger used to output log statements from within the package.
// Do not set any filters.
func GetLogLog() *Logger {
	if loglog == nil {
		loglog = New(_SILENT_).SetPrefix("nxlog4go").SetPattern("%T %P:%S %L %M\n").SetCaller(false)
	}
	return loglog
}
```

详见：

[loglog.go](https://github.com/ccpaging/nxlog4go/blob/master/loglog.go)

* 关闭 runtime.Caller

runtime.Caller 耗费 cpu 时间比较多。不适合生产环境下使用。

```go
    log.SetCaller(false)
```

source 参数可以用函数参数的方式传递。

如果使用了多个 package 共享 logger且含同一组 Appender，可以用prefix来记录模块名。

## 封装日志函数

一般来说，nxlog4go已经封装的日志函数足够用了。

在应用里做封装是因为关闭了runtime.Caller，需要传递source参数。

```go
func Debug(source string, arg0 interface{}, args ...interface{}) {
	log.Log(l4g.DEBUG, source, arg0, args ...)
}

func Info(source string, arg0 interface{}, args ...interface{}) {
	log.Log(l4g.INFO, source, arg0, args ...)
}

func Warn(source string, arg0 interface{}, args ...interface{}) {
	log.Log(l4g.WARNING, source, arg0, args ...)
}

func Error(source string, arg0 interface{}, args ...interface{}) {
	log.Log(l4g.ERROR, source, arg0, args ...)
}
```

## 用 xml 配置驱动

准备xml配置文件。详见：

[config.xml](https://github.com/ccpaging/nxlog4go/blob/master/examples/config.xml)

以 color term appender 为例

```xml
<logging>
	<filter enabled="true">
	    <tag>color</tag>
	    <level>DEBUG</level>
		<property name="pattern">[%D %T] [%L] (%s) %M%R</property>
	</filter>
</logging>
```

* enabled - filter attribute

  Filter或称为 Appender的使能属性。enabled = true，打开。enabled = false，关闭。

* tag

  在log4go里用了两个字段——tag和type。在 nxlog4go 中合并成一个，标识 Appender 的类型。

  在程序中，nxlog4go预装载（Preload）所有可能用到的 Appender，指定每个 Appender 的 tag。

  然后装载配置文件，用 tag 字段匹配 Appender。

  通过 Preload - tag - Load 机制，nxlog4go 可以用配置驱动未知的扩展 Appender。

* level

  日志过滤级别。nxlog4go仅处理大于等于 level 的日志。

* property - attribute

  每种 Appender 都有自己的 Options。
  
  例如上例中设置 PatternLayout 的Pattern。“%R”表示回车换行，即程序中的“\n”。

## xml 格式的日志文件

附带实现了xml格式的日志文件。简单的设置 Head, Foot, 和PatternLayout就可以。例如：

```go
	xa := filelog.NewAppender("_test.log", 0)
	xa.SetOption("head","<log created=\"%D %T\">%R")

	xa.SetOption("pattern", 
`	<record level="%L">
		<timestamp>%D %T</timestamp>
		<source>%S</source>
		<message>%M</message>
	</record>%R`)

	xa.SetOption("foot", "</log>%R")
```

生成的日志文件内容如下：

```log
<log created="2018/03/26 13:50:25">
    <record level="TRAC">
        <timestamp>2018/03/26 13:50:25</timestamp>
        <source>f:/go/src/github.com/ccpaging/nxlog4go/examples/xmlconfig.go</source>
        <message>Oh no!  2 + 2 = 4!</message>
    </record>
    <record level="INFO">
        <timestamp>2018/03/26 13:50:25</timestamp>
        <source>f:/go/src/github.com/ccpaging/nxlog4go/examples/xmlconfig.go</source>
        <message>About that time, eh chaps?</message>
    </record>
```

* 只有滚动日志文件时才会写入 Foot

## Preload appenders

## Configure logger

## Close logger

## Example

[jsonconfig.go](https://github.com/ccpaging/nxlog4go/blob/master/examples/jsonconfig.go)

[xmlconfig.go](https://github.com/ccpaging/nxlog4go/blob/master/examples/xmlconfig.go)