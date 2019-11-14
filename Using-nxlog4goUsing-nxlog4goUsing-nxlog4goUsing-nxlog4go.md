# Using nxlog4go  

## Import nxlog4go package

```
import (
    logger "github.com/ccpaging/nxlog4go"
}
```

## Package Level Logging

* Standard logging

```    
    logger.Debug(format, args...)
    logger.Info(format, args...)
    logger.Warn(format, args...)
    logger.Error(format, args...)
    ...
```

* Standard logging with key, value...

```
    logger.With(key, value...).Debug(format, args...)
    logger.With(key, value...).Info(format, args...)
    logger.With(key, value...).Warn(format, args...)
    logger.With(key, value...).Error(format, args...)
    ...
```

* Compatible go standard lib

```
    logger.Print(v ...interface{})
    logger.Println(v ...interface{})
    logger.Printf(format string, v ...interface{})
    ...
```

## User Logger

* Creating user logger

```
    log := logger.NewLogger(key, value...)
```

Or getting package standard logger

```
    log := logger.StdLogger()
```

* Setting user logger

```
    std.SetOutput(w io.Writer)
    std.SetPrefix(prefix string)
    std.SetLayout(layout Layout)

    std.Set(key, val...)
    std.SetOptions(key, val) error
```

## Entry Logging

* Creating and using Entry

```
    std := logger.StdLogger()
    elog := logger.NewEntry(std)
    elog.Prefix = "prefix"
    elog.Source = "foo"
```

* Entry logging

```
    elog.Debug(message, key, value...)
    elog.Info(message, key, value...)
    elog.Warn(message, key, value...)
    elog.Error(message, key, value...)
    ...
```
