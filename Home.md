Welcome to the FSharpLu wiki!

# Documentation

## [FSharpLu.Json](fsharplu.json)

This modules provides improved Json serialization over the default formatting used by
Newtonsoft's Json.Net. The generated Json is more compact and maps more closely to the corresponding value definition in F#.
For example the value `[Some 5; None; Some 6]` gets serialized to just 
```FSharp
val it : string = "[ 5, null, 6 ]"
```
instead of the rather verbose

```FSharp
(* Default Json.Net serialization *)
val it : string = "[
    {
        "Case": "Some",
        "Fields": [ 5 ]
    },
    null,
    {
        "Case": "Some",
        "Fields": [ 6 ]
    }
]"
```
If you are doing web development with [Giraffe](https://github.com/giraffe-fsharp) you can also set FSharpLu.Json as the [default serializer](https://github.com/giraffe-fsharp).

For more details see [documentation for module FSharpLu.Json](FSharpLu.Json).


## FSharpLu.TraceLogging

This modules offers F#-like strongly-typed logging helpers for the `System.Diagnostics` logging functions.
For instance instead of calling [`System.Diagnostics.TraceInformation`](https://www.bing.com/search?q=System.Diagnostics.TraceInformation&PC=U316&FORM=CHROMN) and providing untyped formatting parameters ala C# you can write instead:
```FSharp
Trace.info "Command '%s' with arguments %A exited with code: %d" command arguments exitCode
```
Another useful helper is `Trace.failwith` which behaves like F#'s `failwith` operator except that it also trace the error message using `System.Diagnostics.TraceError` before throwin an exception. Example:

```FSharp
if succeeds then
   someResult
else
   Trace.failwith "Something went wrong. Error message: %s" errorMessage
   
```

## FSharpLu.Logger

This module provides a general purpose strongly-typed logging class for use in situations where global trace logging is not desirable. This can be used for instance in a multi-agent/multi-threaded setting where each agent needs to log information to a separate output channel without interfering with each other and without requiring synchronizing access to a global logger entity. It lets you instantiate logging objects of type `Logger<'a,'s>` where `'a` is the type of messages being logged and `'s` is the type of the internal state maintained by the logger. You only need to provide a custom `Action` to be performed when a message is being logged and the `Logger` types provides all the strongly-typed logging helpers for you.

## FSharpLu.Option

Provides a set of common `option` type manipulation functions, including the `Maybe` monad.

## FSharpLu.Configuration

Provides access to application (`app.config`) and website (`web.config`) configuration file.
```FSharp
let MySetting = Microsoft.FSharpLu.Configuration.getConfigValue "MySettingName"
```

## FSharpLu.Diagnostics

Helpers for `System.Diagnostics`. For instance the `startProcessAsync` function allow you to start a system process within an `async` block and asynchronoulsy wait for it to terminate:

```FSharp
open Microsoft.FSharpLu.Diagnostics
async {
    let! exitCode = Process.startProcessAsync
                        command
                        arguments
                        workingDirectory
                        Process.ProcessStartFlags.None
                        Process.ProcessTimeoutAction.NoTimeout
    return exitCode = 0
}
```

## FSharpLu.Async and FSharpLu.Async.Synchronization

Defines combinators and operators to work with asynchronous workflows. 
The `Compete` operator for instance allows you to start multiple asynchronous operations simultaneously and return
as soon as one of them completes:

```FSharp
  let waitForNetworkOrCache = 
    Async.Compete 
        [
            async {
                let! networkResponse = AsyncReadFromNetwork()
                return networkResponse
            }
            async {
                let! cache = AsyncReadFromCache()
                return cache
            }
        ]   
```

The `Synchronization` sub-module implements classic thread synchronization objects like critical section, semaphore and events for use use with asynchronous computation.

```FSharp
open Microsoft.FSharpLu.Async
open Microsoft.FSharpLu.Async.Synchronization

let myTokenPool = new Async.Pool(10)
async {
    Trace.info "Acquiring token from the pool without timeout..."
    let! token = myTokenPool.AcquireAsync None
    Trace.info "Token acquired."
    return token
}
```
 
## FSharpLu.File

File manipulation utilities.

## FSharpLu.Parsing

Text parsing utilities.

## FSharpLu.Security

Security related utilities.

## FSharpLu.Text

String manipulation functions.

## FSharpLu.ErrorHandling

Active patterns used to handle .Net aggregated exceptions in F#.

## FSharpLu.Collection

Augments `Seq` module with additional sequence operators; provide F# helpers to operat on the `IDictionary` type.

