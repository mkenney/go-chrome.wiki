```go
import (
    chrome "github.com/mkenney/go-chrome"
)

func main() {

    // ... snip ... //

    // Open a new browser tab and navigate to a specified URL
    if tab, err := browser.NewTab("https://www.google.com"); nil != err {
        panic(err.Error())
    }
}
```