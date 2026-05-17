# OP Universal - Schema Go

Golang schema types for [Operation Protocol](https://github.com/thumbrise/op)

## Example: 

```go
package main

import (
	"github.com/thumbrise/op-universal-schema-go/schema"
)

func Decode(input []byte) (*schema.Instruction, error) {
	ins := &schema.Instruction{}

	err := json.Unmarshal(input, ins)
	if err != nil {
		return ins, fmt.Errorf("cannot unmarshal instruction: %w", err)
	}

	return ins, nil
}
```