```go
package main

import (
    chrome "github.com/mkenney/go-chrome"
)

func main() {

    // ... snip ... //

    // Open a tab and navigate to the URL you want to screenshot
    tab, err := browser.NewTab("https://www.google.com")
    if nil != err {
        panic(err.Error())
    }
}
```