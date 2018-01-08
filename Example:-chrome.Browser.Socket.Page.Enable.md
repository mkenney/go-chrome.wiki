Enable page events for a tab. This is important as until they are explicityly enabled none of the [`Page` events](https://chromedevtools.github.io/devtools-protocol/tot/Page/#events) will be delivered to the devtools websocket. This is also true of various other functionality in Chrome. See the [documentation](https://chromedevtools.github.io/devtools-protocol/tot/) for details.

```go
package main

import (
	chrome "github.com/mkenney/go-chrome"
)

func main() {
	var err error

	// ... snip ... //

	// Enable Page events for this tab
	if enableResult := <-tab.Page().Enable(); nil != enableResult.Err {
		panic(enableResult.Err.Error())
	}
}
```
