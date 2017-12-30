Enable page events for a tab

```go
package main

import (
    chrome "github.com/mkenney/go-chrome"
)

func main() {
    var err error

    // ... snip ... //

    // Enable Page events for this tab
    if err := tab.Socket().Page().Enable(); nil != err {
        panic(err.Error())
    }
}
```
