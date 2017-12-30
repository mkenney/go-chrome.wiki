```go
import (
    chrome "github.com/mkenney/go-chrome"
)

func main() {

    // ... snip ... //

    if tab, err := browser.NewTab("https://www.google.com"); nil != err {
        panic(err.Error())
    }
}
```