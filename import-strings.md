### Gotools `strings` Manipulation
  
  
```go
func Compare(a, b string) int
func Contains(s, substr string) bool
func ContainsAny(s, chars string) bool
func ContainsRune(s string, r rune) bool
func Count(s, sep string) int
func EqualFold(s, t string) bool
func Fields(s string) []string
func FieldsFunc(s string, f func(rune) bool) []string
func HasPrefix(s, prefix string) bool
func HasSuffix(s, suffix string) bool
func Index(s, sep string) int
func IndexAny(s, chars string) int
func IndexByte(s string, c byte) int
func IndexFunc(s string, f func(rune) bool) int
func IndexRune(s string, r rune) int
func Join(a []string, sep string) string
func LastIndex(s, sep string) int
func LastIndexAny(s, chars string) int
func LastIndexByte(s string, c byte) int
func LastIndexFunc(s string, f func(rune) bool) int
func Map(mapping func(rune) rune, s string) string
func Repeat(s string, count int) string
func Replace(s, old, new string, n int) string
func Split(s, sep string) []string
func SplitAfter(s, sep string) []string
func SplitAfterN(s, sep string, n int) []string
func SplitN(s, sep string, n int) []string
func Title(s string) string
func ToLower(s string) string
func ToLowerSpecial(_case unicode.SpecialCase, s string) string
func ToTitle(s string) string
func ToTitleSpecial(_case unicode.SpecialCase, s string) string
func ToUpper(s string) string
func ToUpperSpecial(_case unicode.SpecialCase, s string) string
func Trim(s string, cutset string) string
func TrimFunc(s string, f func(rune) bool) string
func TrimLeft(s string, cutset string) string
func TrimLeftFunc(s string, f func(rune) bool) string
func TrimPrefix(s, prefix string) string
func TrimRight(s string, cutset string) string
func TrimRightFunc(s string, f func(rune) bool) string
func TrimSpace(s string) string
func TrimSuffix(s, suffix string) string
```
  
  
## Some examples below.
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
  
  
**More coming from this package soon!**