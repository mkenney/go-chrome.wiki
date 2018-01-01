```go
package main

import (
    chrome "github.com/mkenney/go-chrome"
)

func main() {

    // Define a chrome instance with remote debugging enabled.
    browser := chrome.New(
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
        "/usr/bin/google-chrome",
        "",
        "",
        "",
    )

    // Start the chrome process.
    if err := browser.Launch(); nil != err {
        panic(err.Error())
    }
}
```