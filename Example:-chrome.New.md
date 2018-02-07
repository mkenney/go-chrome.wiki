```go
package main

import (
    chrome "github.com/mkenney/go-chrome/tot"
)

func main() {

    // Define a chrome instance with remote debugging enabled.
    browser := chrome.New(
        // See https://developers.google.com/web/updates/2017/04/headless-chrome#cli
        // for details about startup flags
        &chrome.Flags{
            "addr":               []interface{}{"localhost"},
            "disable-extensions": nil,
            "disable-gpu":        nil,
            "headless":           nil,
            "hide-scrollbars":    nil,
            "no-first-run":       nil,
            "no-sandbox":         nil,
            "port":               []interface{}{9222},
            "remote-debugging-address": []interface{}{"0.0.0.0"},
            "remote-debugging-port":    []interface{}{9222},
        },
        "/usr/bin/google-chrome", // Path to the chrome binary
        "", // Working directory
        "", // STDOUT location, defaults to `os.Stdout`
        "", // STDERR location, defaults to `os.Stderr`
    )

    // Start the chrome process.
    if err := browser.Launch(); nil != err {
        panic(err.Error())
    }
}
```