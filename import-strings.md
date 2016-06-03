### Gotools `strings` Manipulation
  
  
### gto.Replace()

```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	t := gto.Replace(text, "Hello", "Goodbye", -1)
	gto.Print(t)
}
```
  

### gto.Contains()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	if gto.Contains(text, "User") {
		gto.Print("The string contains the word: User")
	}
}
```
  
  
### gto.Split()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Welcome User!"
	s := gto.Split(text, " ")
	beginning := s[0] // Welcome
	after := s[1] // User!
}
```
  

### gto.ToLower()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	t := gto.ToLower(text)
	gto.Print(t) // prints hello user!
}
```
  

### gto.ToUpper()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	t := gto.toUpper(text)
	gto.Print(t) // prints HELLO USER!
}
```
  

### gto.TrimPrefix()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	t := gto.TrimPrefix(text, "Hello ")
	gto.Print(t) // prints User!
}
```
  

### gto.TrimSuffix()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	t := gto.TrimSuffix(text, "!")
	gto.Print(t) // displays Hello User
}
```
  
  
### gto.HasPrefix()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	if gto.HasPrefix(text, "Hello") {
		gto.Print(t) // string has the prefix Hello
	} else {
		gto.Print("The string doesn't have the prefix Hello")
	}
}
```
  

### gto.HasSuffix()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	if gto.HasSuffix(text, "!") {
		gto.Print(t) // string has the suffix !
	} else {
		gto.Print("The string doesn't have the suffix !")
	}
}
```
  
  
### gto.Print()
```go
package main
import (
	"gotools"
)

func main() {
	text := "Hello User!"
	gto.Print(t) // displays Hello User!
}
```
  
**More coming from this package soon!**