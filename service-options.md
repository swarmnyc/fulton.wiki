# Fulton App Options
``` typescript
{
    appName?: string;

    providers?: Provider[];

    routers?: Provider[];

    services?: Provider[];

    /**
     * for automatic load modules, default is disabled, 
     * because we want to use Angular style, define types explicitly
     */
    loader?: {
        /**
         * the directory of the app, the default router loader use the value ({appDir}/routers)
         * default is the folder of the executed file like if run "node ./src/main.js",
         * the value of appDir is the folder of main.js
         */
        appDir?: string;

        /**
         * if true, Fulton will load routers based on routerDirs automaticly 
         */
        routerLoaderEnabled?: boolean;

        /**
         * the folder that router-loader looks at, default value is ["routers"], 
         */
        routerDirs?: string[];

        /**
         * the router loader, loads all routers under the folder of {appDir}/{routersDir}
         */
        routerLoader?: FultonClassLoader<FultonRouter>

        /**
         * if true, Fulton will load services based on routerDirs automaticly 
         */
        serviceLoaderEnabled?: boolean;

        /**
         * the folder that router-loader looks at, default value is ["services"], 
         */
        serviceDirs?: string[];

        /**
         * the router loader, loads all routers under the folder of {appDir}/{routersDir}
         */
        serviceLoader?: FultonClassLoader<FultonService>
    }

    /**
     * default logger options which use winstion logger options, the default value is null
     * @example
     * option.defaultLoggerOptions = {
     *      level: "debug",
     *      transports: []
     * }
     */
    defaultLoggerOptions?: FultonLoggerOptions;

    /**
     * the setting of http and https servers
     */
    server?: {
        /**
         * default is true
         */
        useHttp?: boolean,
        /**
         * default is false
         */
        useHttps?: boolean,

        /**
         * default is 3000
         */
        httpPort?: number,

        /**
         * default is 443
         */
        httpsPort?: number,

        /**
         * have to provide if useHttps is true.
         */
        sslOption?: https.ServerOptions,
    }
}
```