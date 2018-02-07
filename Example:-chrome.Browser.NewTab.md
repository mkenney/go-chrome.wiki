```go
package main

import (
    chrome "github.com/mkenney/go-chrome/tot"
)

func main() {

    // ... snip ... //

    // Open a tab and navigate to a URL
    tab, err := browser.NewTab("https://www.google.com")
    if nil != err {
        panic(err.Error())
    }
}
```