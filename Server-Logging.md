# Logging

the FultonLog wraps [winston](https://github.com/winstonjs/winston)

# Usage
``` typescript
FultonLog.log(level, msg, args)
FultonLog.info(msg, args)
FultonLog.debug(msg, args)
FultonLog.warn(msg, args)
FultonLog.debug(msg, args)
FultonLog.error(msg, args)
FultonLog.createLogger(options)
FultonLog.getLogger(name)
FultonLog.addLogger(name, options)
```

## Change Default Logger
``` typescript
// method 1
class MyApp extends FultonApp {
    protected onInit(options: FultonAppOptions): void | Promise<void> {
        options.defaultLoggerOptions = {} // winston options
    }
}

// method 2
FultonLog.configure({ // winston options
    level: "debug",
    transports: [new (winston.transports.Memory)({ level: "debug" })]
});
```

## Create a New Logger
``` typescript
// mothod 1
let logger = FultonLog.createLogger(options); // not add to collection

// method 2
let logger = FultonLog.addLogger(name, options); // add to collection

logger.info(msg);
```

## Get a Logger from collection
``` typescript
let logger = FultonLog.getLogger(name);
logger.info(msg);
```

