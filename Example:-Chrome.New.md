```go
import (
	"github.com/mkenney/go-chrome/protocol/emulation"
	"github.com/mkenney/go-chrome/protocol/page"
	"github.com/mkenney/go-chrome/socket"
)

func main() {
    // Start a headless chrome instance with remote debugging enabled
    browser := chrome.New(&chrome.Args{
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
    }, "", "", ""),
}
```