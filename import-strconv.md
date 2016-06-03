## Gotools `strconv` Manipulation
  

### `gto.NumError`
> is the same as `strconv.NumError` Records a failed conversation.
  
STRUCTURE:  
```go
type NumError struct {
        Func string // the failing function (ParseBool, ParseInt, ParseUint, ParseFloat)
        Num  string // the input
        Err  error  // the reason the conversion failed (ErrRange, ErrSyntax)
}
```
  
  
```go
package main

import (
	"gotools"
)

func main() {
	str := "Not a number"
	if _, err := gto.ParseFloat(str, 64); err != nil {
		e := err.(*gto.NumError)
		fmt.Println("Func:", e.Func)
		fmt.Println("Num:", e.Num)
		fmt.Println("Err:", e.Err)
		fmt.Println(err)
	}
}

```
  
  
### gto.String()
> is the same as `strconv.Itoa()`  

```go
package main
import (
	"gotools"
)

func main() {
	mint := 32
	io, err := gto.String(mint)
	if err == nil {
		gto.Print("Converted int to string: "+io)
	}
}
```
  
  
### gto.Integer()
> is the same as `strconv.Itoa()`  

```go
package main
import (
	"gotools"
)

func main() {
	text := "32"
	io, err := gto.Integer(mint)
	if err == nil {
		integer := io // displays 32 as integer
	}
}
```

**More coming soon from this package**